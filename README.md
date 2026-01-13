# Image Publisher

> Claude Code 技能：一键将本地图片上传至图床，获取可访问的图片链接

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Code-black)](https://claude.com/claude-code)

---

## 概述

Image Publisher 是一个为 Claude Code 设计的技能，让你通过简单的自然语言指令即可完成图片上传。

**一句话上传：**

```bash
上传图片 ~/Desktop/screenshot.png
```

**立即获取链接：**

```
https://cdn.jsdelivr.net/gh/username/repo@master/images/screenshot.png
```

---

## 支持的图床

| 图床类型 | 状态 | 说明 |
|---------|------|------|
| GitHub | ✅ | 免费、稳定、自带 jsDelivr CDN |
| S3 兼容存储 | ✅ | 支持七牛云、阿里云 OSS、腾讯云 COS、缤纷云等 |

---

## 快速开始

### 1. 安装技能

```bash
git clone https://github.com/maoruibin/image-publisher.git
cp -r image-publisher ~/.claude/skills/
```

### 2. 配置

```bash
cd ~/.claude/skills/image-publisher
cp .env.example .env
```

编辑 `.env` 文件，选择你要使用的图床：

**GitHub 图床：**

```bash
PROVIDER_TYPE=github

GITHUB_TOKEN=your_github_token
GITHUB_USER=your_username
GITHUB_REPO=your_repo
GITHUB_BRANCH=master
GITHUB_IMAGES_DIR=images
GITHUB_PATH_MODE=flat
```

**S3 图床（七牛云/阿里云 OSS/腾讯云 COS/缤纷云等）：**

```bash
PROVIDER_TYPE=s3

S3_ACCESS_KEY_ID=your_access_key_id
S3_SECRET_ACCESS_KEY=your_secret_access_key
S3_BUCKET=your_bucket
S3_ENDPOINT=s3.bitiful.net
S3_REGION=cn-east-1
S3_IMAGES_DIR=images
S3_PATH_MODE=flat

# 可选：自定义 CDN 域名
S3_DOMAIN=https://cdn.example.com
```

> **注**：`.env` 文件已加入 `.gitignore`，不会泄露你的凭证。

### 3. 获取 GitHub Token

1. 访问 https://github.com/settings/tokens
2. 点击 "Generate new token" → "Generate new token (classic)"
3. 勾选 `repo` 权限
4. 复制生成的 Token 到 `.env` 文件

### 4. 安装 S3 依赖（如使用 S3 图床）

```bash
pip install boto3
```

---

## 使用方式

### 在 Claude Code 中使用

```
我: 上传图片 ~/Desktop/screenshot.png
Claude: 上传成功！URL: https://...
```

### 直接使用脚本

```bash
python3 scripts/upload.py /path/to/image.png
```

---

## 配置说明

### 通用配置

| 变量 | 必需 | 说明 |
|------|------|------|
| `PROVIDER_TYPE` | 是 | 图床类型：`github` 或 `s3` |

### GitHub 配置

| 变量 | 必需 | 默认值 | 说明 |
|------|------|--------|------|
| `GITHUB_TOKEN` | 是 | - | GitHub Personal Access Token |
| `GITHUB_USER` | 是 | - | GitHub 用户名 |
| `GITHUB_REPO` | 是 | - | 仓库名称 |
| `GITHUB_BRANCH` | 否 | `master` | 分支名 |
| `GITHUB_IMAGES_DIR` | 否 | `images` | 图片存放目录 |
| `GITHUB_PATH_MODE` | 否 | `flat` | 路径模式 |

### S3 配置

| 变量 | 必需 | 默认值 | 说明 |
|------|------|--------|------|
| `S3_ACCESS_KEY_ID` | 是 | - | Access Key ID |
| `S3_SECRET_ACCESS_KEY` | 是 | - | Secret Access Key |
| `S3_BUCKET` | 是 | - | 存储桶名称 |
| `S3_ENDPOINT` | 是 | - | S3 Endpoint |
| `S3_REGION` | 否 | `us-east-1` | 区域 |
| `S3_IMAGES_DIR` | 否 | `images` | 图片存放目录 |
| `S3_PATH_MODE` | 否 | `flat` | 路径模式 |
| `S3_DOMAIN` | 否 | - | 自定义域名（CDN） |

### 路径模式

| 模式 | 说明 | 示例路径 |
|------|------|----------|
| `flat` | 平铺模式 | `images/screenshot.png` |
| `date` | 按日期 | `images/2026/01/14/screenshot.png` |

---

## 常用 S3 Endpoint

| 服务商 | Endpoint | Region |
|--------|----------|--------|
| 七牛云 | `s3.cn-south-1.qiniucs.com` | `cn-south-1` |
| 阿里云 OSS | `oss-cn-hangzhou.aliyuncs.com` | `cn-hangzhou` |
| 腾讯云 COS | `cos.ap-guangzhou.myqcloud.com` | `ap-guangzhou` |
| 缤纷云 | `s3.bitiful.net` | `cn-east-1` |

---

## 支持的图片格式

`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`, `.bmp`, `.ico`

---

## 返回结果

上传成功后返回以下信息：

```json
{
  "provider": "github",
  "filename": "screenshot.png",
  "path": "images/screenshot.png",
  "raw_url": "https://raw.githubusercontent.com/user/repo/master/images/screenshot.png",
  "cdn_url": "https://cdn.jsdelivr.net/gh/user/repo@master/images/screenshot.png"
}
```

---

## 项目结构

```
image-publisher/
├── .env.example          # 配置模板
├── .gitignore
├── LICENSE               # MIT 许可证
├── README.md             # 本文件
├── SKILL.md              # Claude Code 技能定义
├── scripts/
│   └── upload.py         # 上传脚本
└── references/
    └── config.md         # 配置参考
```

---

## 为什么选择 Image Publisher？

| 对比项 | Image Publisher | 其他图床工具 |
|--------|-----------------|--------------|
| 集成 Claude Code | ✅ 原生集成 | ❌ 需要手动操作 |
| 支持多图床 | ✅ GitHub + S3 | 通常单一 |
| 配置简单 | ✅ 单文件配置 | 复杂 |
| 开源 | ✅ MIT 许可 | 部分闭源 |
| 专注功能 | ✅ 只做上传 | 功能冗余 |

---

## 使用场景

```
# 写 Markdown 文章时
我: 上传图片 ~/Desktop/diagram.png
Claude: ![图片](https://cdn.jsdelivr.net/gh/user/repo@master/images/diagram.png)

# 写博客时
我: 上传截图
Claude: 已上传，URL: https://...
```

---

## 设计原则

### 做什么

- ✅ 快速上传图片
- ✅ 返回可访问的 URL
- ✅ 支持主流图床
- ✅ 检测文件冲突

### 不做什么

- ❌ 图片编辑（裁剪、压缩、水印）
- ❌ 批量上传
- ❌ 相册管理
- ❌ 历史记录

> 专注做好一件事：把图片上传到图床。

---

## 作者

**咕咚** - [GitHub](https://github.com/maoruibin)

- inBox 笔记作者
- 独立开发者
- AI 编程实践者

---

## 许可证

[MIT](LICENSE)

---

<p align="center">
  <b>如果这个项目对你有帮助，请给个 ⭐️</b>
</p>
