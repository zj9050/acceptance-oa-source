# 验收统计 OA（Acceptance OA）

> 面向工程验收场景的轻量级内网归档系统：把每一条安装验收记录、验收报告与安装回执图片集中登记、检索、导出，并支持多账号分级权限与一键备份还原。
>
> 基于 **Flask + SQLite + 原生前端**，单容器 Docker 部署，可直接在飞牛 fnOS 上以 fpk 安装包运行。

---

## ✨ 功能特性

### 📋 记录管理
- 验收记录全字段登记：**业主名称、项目名称、任务单号/安装人员、安装内容、验收时间、验收报告、安装回执**。
- 新增、编辑、删除记录；删除记录时自动清理其关联图片。
- 列表固定筛选栏与表头，随浏览器窗口缩放自动铺满，长文本悬停气泡展示完整内容。

### 🖼️ 图片附件
- 每条记录可上传多张「验收报告」「安装回执」图片，支持点击选择与拖拽上传。
- 上传后自动规范化压缩（最长边 1600px、JPEG 质量 82），支持 jpg / jpeg / png / gif / bmp / webp / tif / tiff，单张上限 20MB。
- 多图缩略图在右上角以 `+N` 角标标示剩余数量；点击进入大图预览。
- 预览大图时滚动滚轮仅缩放图片，不带动下层页面；支持复制图片到剪贴板、下载原图、删除单张图片。

### 🔍 检索与排序
- 关键词模糊搜索（业主 / 项目 / 单号 / 安装内容），并可按业主名称、项目名称、任务单号单独过滤。
- 支持按验收时间区间筛选、按「含图片 / 无图片」过滤。
- 「验收时间」列三态排序：源表顺序 → 升序 → 降序；未填写日期的记录始终排在末尾。

### 👥 多账号分级权限
| 功能 | 超级管理员 admin | 编辑员 editor | 普通用户 viewer |
|---|:---:|:---:|:---:|
| 浏览、检索筛选、查看图片、导出 Excel | ✅ | ✅ | ✅ |
| 新增 / 编辑 / 删除记录、上传与删除图片 | ✅ | ✅ | ❌ |
| 账号与权限管理、存储位置设置、备份 / 恢复 | ✅ | ❌ | ❌ |

- 所有账号可自行修改本人密码（需校验原密码）；超管可重置任意账号密码、分配角色、新增 / 删除账号。
- 安全约束：至少保留一个超级管理员；不能删除当前登录账号。

### 📤 数据导出与备份迁移
- **导出 Excel**：按当前筛选条件导出 `.xlsx`，报告与回执图片按顺序横向嵌入对应行。
- **完整备份**：超管一键下载备份 zip，内含数据库（记录 + 账号）、全部图片与清单文件 `manifest.json`。
- **一键恢复**：上传备份 zip 即可覆盖还原；还原前自动在本机留存一份当前数据快照，可回退；内置包校验与防路径越界（zip slip）防护。
- 换机、更换飞牛或重装 Docker 后，安装应用并导入备份 zip 即可还原全部数据。

### 🖥️ 界面体验
- 登录页左右分栏风格，内置密码可见性切换。
- 响应式表格布局，固定表头与筛选区；操作反馈以轻提示（toast）呈现。

---

## 🧱 技术栈

| 层 | 技术 |
|---|---|
| 后端 | Python 3.11、Flask 3.0.3 |
| 数据库 | SQLite（单文件 `oa.db`，免独立数据库服务） |
| 图片处理 | Pillow 10.4.0 |
| 表格导出 | openpyxl 3.1.5 |
| 前端 | 原生 HTML / CSS / JavaScript 单页应用（无前端构建链） |
| 部署 | Docker（`python:3.11-slim-bookworm`）、Docker Compose |

---

## 🚀 快速开始

### 方式一：源码方式构建并运行

```bash
# 1. 进入后端目录
cd app

# 2. 构建镜像
docker build -t acceptance-oa:latest .

# 3. 启动容器（容器内 8080，宿主机映射 10000；./data 持久化数据库与图片）
docker run -d --name acceptance-oa --restart always \
  -p 10000:8080 \
  -v ./data:/app/data \
  acceptance-oa:latest

# 4. 浏览器访问
#    http://<NAS或服务器IP>:10000/
```

也可参考 `app/docker-compose.yml` 编写本机 Compose 编排。数据持久化在挂载的数据目录（容器内 `/app/data`），包含 `oa.db` 与 `uploads/` 图片。

### 方式二：飞牛 fnOS fpk 安装包

- 在 fnOS 应用中心 →「手动安装」→ 上传 `.fpk` 安装包。
- 安装包内已附带完整源码与离线镜像，内网环境无需联网拉取镜像。
- 安装完成后从桌面图标或浏览器访问 `http://<NAS_IP>:10000/`。

> fpk 工程结构、生命周期脚本与打包方式见仓库 `fpk/` 目录；打包工具为 fnOS 官方 `fnpack`。

---

## 🔑 默认账号

| 账号 | 默认密码 | 角色 | 说明 |
|---|---|---|---|
| `admin` | `ABab12..` | 超级管理员 | 全部权限，含账号管理与备份恢复 |
| `editor` | `ABab12..` | 编辑员 | 记录与图片的增改删 |
| `viewer` | `ABab12..` | 普通用户 | 只读浏览与导出 |

> ⚠️ 首次登录后请尽快在「设置 → 账号与权限管理」中修改默认密码。

---

## 📁 目录结构

```
acceptance-oa/
├── app/
│   ├── main.py                 # 后端 Flask 应用：路由、权限、CRUD、备份恢复、Excel 导出
│   ├── requirements.txt         # Python 依赖清单
│   ├── Dockerfile               # 镜像构建脚本
│   ├── docker-compose.yml       # 编排参考文件
│   └── templates/
│       └── index.html          # 前端单页面
├── fpk/                        # fnOS fpk 打包工程（manifest / cmd / config / ui / 离线镜像）
├── data/                       # 运行时数据（oa.db + uploads/，不纳入版本库）
├── cert/                       # 可选 HTTPS 证书（不纳入版本库）
└── README.md
```

---

## ⚙️ 配置说明

| 环境变量 | 默认值 | 说明 |
|---|---|---|
| `DATA_DIR` | `/app/data` | 数据库与图片存储目录 |
| `CERT_DIR` | `/app/cert` | 若目录内存在 `server.crt` 与 `server.key`，自动启用 HTTPS；否则以 HTTP 运行 |
| `SECRET_KEY` | 内置默认值 | Flask 会话签名密钥，生产环境建议通过环境变量覆盖 |

- 服务监听端口：容器内 `8080`，Compose / fpk 对外映射 `10000`。
- 图片目录：`${DATA_DIR}/uploads/<记录ID>/<字段>/`。

---

## 🔌 主要接口一览

| 方法 | 路径 | 权限 | 说明 |
|---|---|---|---|
| POST | `/api/login` | 公开 | 登录，建立会话 |
| POST | `/api/logout` | 登录 | 退出登录 |
| GET | `/api/me` | 登录 | 当前登录用户与可编辑标识 |
| PUT | `/api/me/password` | 登录 | 修改本人密码 |
| GET | `/api/records` | 登录 | 记录列表（关键词 / 筛选 / 排序） |
| POST | `/api/records` | 编辑 | 新增记录 |
| PUT | `/api/records/<rid>` | 编辑 | 更新记录 |
| DELETE | `/api/records/<rid>` | 编辑 | 删除记录及图片 |
| POST | `/api/records/<rid>/images/<field>` | 编辑 | 上传图片（field：验收报告 / 安装回执） |
| DELETE | `/api/records/<rid>/images/<field>/<filename>` | 编辑 | 删除单张图片 |
| GET | `/uploads/<rid>/<field>/<filename>` | 登录 | 访问图片 |
| GET / POST | `/api/users` | 超管 | 账号列表 / 新增账号 |
| PUT / DELETE | `/api/users/<uid>` | 超管 | 编辑重置 / 删除账号 |
| GET / PUT | `/api/settings` | 超管 | 读取 / 保存存储位置等设置 |
| GET | `/api/backup.zip` | 超管 | 下载完整备份 |
| POST | `/api/restore` | 超管 | 上传备份包一键还原 |
| GET | `/api/export.xlsx` | 登录 | 导出当前筛选结果为 Excel |

---

## 💾 备份与迁移

1. **备份**：旧机「设置 → 数据存储 → 下载完整备份」，得到含数据库、账号与全部图片的 zip。
2. **迁移**：新机 / 新容器部署本应用后，「设置 → 数据存储 → 导入恢复」，上传该 zip 即可还原。
3. 导入为覆盖式操作，开始前会自动在当前数据目录留存一份 `.restore-backup-<时间戳>` 快照，便于回退。

---

## 🛠️ 二次开发

```bash
# 进入后端目录
cd app

# 安装依赖（建议虚拟环境）
pip install -r requirements.txt

# 本地直接运行（默认 HTTP，端口 8080）
python main.py
```

- 修改后端逻辑：`app/main.py`；修改界面：`app/templates/index.html`。
- 重新构建镜像：在 `app/` 目录执行 `docker build -t acceptance-oa:1.0.0 .`。
- 离线导出镜像：`docker save acceptance-oa:1.0.0 | gzip > acceptance-oa.tar.gz`。

---

## 📝 说明与免责

- 本项目为内网自用的轻量业务系统，默认账号密码仅用于首次登录，上线前请务必修改。
- 备份包与导出文件包含业务数据，请按内部数据规范妥善保管与传输。
- 仅随附应用源码与离线运行所需内容，不包含任何真实业务数据。
