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

## 临时兜底：SMB 直写

思源部署在 NAS 时，可直接写入其 `data/assets` 目录：

```
\\<nas-ip>\docker\siyuan\data\data\assets
```

已实测：写入后 HTTP 立即可读。适用于思源服务异常、或需要一次性迁移大量历史图片的场景。**日常仍应走 API**，因为只有 API 会做规范命名与重名保护。
