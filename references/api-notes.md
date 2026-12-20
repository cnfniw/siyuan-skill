# 思源 HTTP API 实测备注

> 实测环境：SiYuan 3.7.3，Docker（群晖），2026-12-20。
> 本文件记录**官方回复正常但行为反直觉**的接口，避免重复踩坑。

---

## 资源上传必须用 `file[]` 字段

`POST /api/asset/upload`

| 项 | 要求 |
|---|---|
| Header | `Authorization: Token <token>` |
| Content-Type | `multipart/form-data` |
| 文件字段名 | **`file[]`（带方括号）** |
| 表单参数 | `assetsDirPath=/assets/` |

### 最容易踩的坑

字段名写成 `file`、`files`、`assets` 时，服务端**返回 HTTP 200、`code: 0`、`errFiles: null`，但 `succMap` 是空对象 `{}`**。

不会报错，不会提示，就是静默丢弃。排查时极易误判为权限或路径问题。

```python
# ✅ 正确
requests.post(f"{BASE}/api/asset/upload", headers=H,
              files={"file[]": ("name.jpg", data, "image/jpeg")},
              data={"assetsDirPath": "/assets/"})

# ❌ 静默失败：200 + succMap={}
files={"file": ...}      # 错
files={"assets": ...}    # 错
```

### 返回结构

```json
{"code":0,"data":{"errFiles":null,
 "succMap":{"原始名.jpg":"assets/照烧鸡腿排-20261220171917-yru5gz5.jpg"}}}
```

- key = 客户端提交的原始文件名
- value = 服务端实际存储路径，**已自动重命名**

---

## 资源命名由服务端自动生成

格式：`{原文件名}-{14位时间戳}-{7位base36随机码}{扩展名}`

例：`keyboard-layout-20261208135133-evas07z.png`

- 时间戳 `%Y%m%d%H%M%S`
- 随机码字符集 `0-9a-z`
- **不带尺寸后缀**，不要自己拼尺寸，否则与思源原生命名不一致
- 交给服务端命名即可，天然防重名

---

## `/api/asset/renameAsset` 不可靠

返回 200 但**不会移动文件**，旧路径仍可访问、新路径 404，也**不会更新文档内的引用**。

需要改名时：重新上传，然后改文档引用，再删旧资源。

---

## 静态资源访问

- `GET /assets/<name>` 带 Token 即可读，中文名同样正常
- 通过 SMB 直接往 `data/assets/` 放文件后，**无需重启或重建索引**，`/assets/` 立即可读
- 但资源面板/索引是否登记另说；批量迁移老图后建议在思源里执行一次资源重建索引

---

## 文档写入的两个副作用

1. `createDocWithMd` 若 markdown 正文自带 `title:` frontmatter，会与文档名重复，产生双标题
2. `exportMdContent` 返回的内容带 frontmatter，**回写前必须剥离**，否则再喂给 `createDocWithMd` 会出现重复 `title:`

---

## 建子文档：`path` 必须用标题路径，不能传文档 ID

`POST /api/filetree/createDocWithMd`

```json
{"notebook":"<boxID>", "path":"/父文档标题/新文档标题", "markdown":"..."}
```

- ✅ `path: "/微微一叮料理盒 说明书/03 规格参数"`
  → 正确挂到父文档下，`hpath` = `/微微一叮料理盒 说明书/03 规格参数`
- ❌ `path: "/20261220174419-de1uudc/03 规格参数"`（传了父文档 ID）
  → 服务端把这段 ID 当成**标题**去匹配，匹配不到就**新建一个空壳父节点**，
  实际路径变成 `/20261220181834-xxxxxx/20261220181834-yyyyyy.sy`，侧边栏层级错乱

### `/api/filetree/moveDocs` 假成功，但 `moveDocsByID` 不是

两个同名接口行为完全不同，别混用：

| 接口 | 参数 | 实测 |
|---|---|---|
| `moveDocs` | `fromPaths` / `toNotebook` / `toPath` | 报 `{"code":-1,"msg":"block not found"}`；路径带 `.sy`、不带 `.sy`、传纯 ID 都失败 |
| `moveDocsByID` | `{"fromIDs":[...], "toID":"<父文档ID>"}` | `code 0` **且真写盘**，文档被重写，目录项顺序按 `fromIDs` 数组顺序改变 |

返回 `{"code":0}` 但 `path` 字段纹丝不动的情况仍存在，判成败只能回读 `listDocsByPath` 或 `query/sql`。

**结论**：位置建错只能 `removeDocByID` 后按标题路径重建。重建时不要用 `exportMdContent` 拿正文
（会带回 frontmatter，导致二次污染），直接用手上原始的 markdown 源。

---

## 子文档排序：改标题编号 + `moveDocsByID`，别碰 `.sy`

子文档在侧边栏的显示顺序，既不是标题名也不是 `blocks.sort`，而是**磁盘目录里的文件项顺序**。

| 尝试 | 结果 |
|---|---|
| `changeSort`（`paths` 带 `.sy` / 不带 / 用存储路径 / 纯 ID） | 四种写法全部 `code 0`，`blocks.sort` 恒为 0，假成功 |
| 手改 `.sy` 的 `Properties.sort` | ⚠️ **会让文档彻底加载失败**，见下 |
| `moveDocsByID`（`fromIDs` 按目标顺序排列，`toID` 传父文档） | ✅ 生效，目录项顺序随之改变 |

用户侧「文档树 → 更多 → 重建索引」重读 `.sy` 后，目录项顺序**不变**，可放心执行。
详见 [troubleshooting.md - 文档索引问题](troubleshooting.md#-文档索引问题内核索引不是向量索引)。

**手改 `.sy` 极其危险**：文档属性原本只有 `id / title / type / updated` 四个字段，多写一个
`"sort"` 就会导致思源重启后拒绝解析该文档。表现极具欺骗性——`blocks` 表里文档行还在、
`Children` 数组完整、`SELECT count(*)` 子块齐全，但 `getBlockKramdown` 与 `getBlockDOM`
双双返回空串，容易误判成"索引没建完"。恢复方法：`docker stop` → 用备份覆盖 `.sy` → `docker start`，
内容立刻回来。**永远不要往 `.sy` 里加字段，改内容一律走 API。**


---

## 判断"未使用资源"用官方接口，别查 `assets` 表

`POST /api/asset/getUnusedAssets`（空 body）返回真正未被引用的资源：

```json
{"code":0,"data":[{"item":"assets/xxx.jpg","name":"xxx.jpg"}]}
```

而 SQL `select * from assets` 在资源量大时**明显滞后**：实测磁盘 3207 个文件，
`assets` 表只有 64 条记录，用表做差集会误判"资源已被删除"。

核对资源是否还在，最可靠的是直接列磁盘目录：

```powershell
Get-ChildItem -LiteralPath "\\<nas>\docker\siyuan\data\data\assets" -File
```

---

## 临时兜底：SMB 直写

思源部署在 NAS 时，可直接写入其 `data/assets` 目录：

```
\\<nas-ip>\docker\siyuan\data\data\assets
```

已实测：写入后 HTTP 立即可读。适用于思源服务异常、或需要一次性迁移大量历史图片的场景。**日常仍应走 API**，因为只有 API 会做规范命名与重名保护。

---

## 图片 alt 文字里不要出现英文双引号

Markdown 的 `![alt](assets/xxx.webp)` 一旦 alt 中含英文双引号 `"`，解析会提前结束，
落库后 alt 只剩引号前那半句。

```
![下单前必看：含"美的 ≤20L 转盘微波炉不适用"等说明](assets/a.webp)
→ 实际写入 ![下单前必看：含](assets/a.webp)
```

改用中文全角双引号，或直接去掉引号。写完务必 `getBlockKramdown` 回读比对 alt 全句。
