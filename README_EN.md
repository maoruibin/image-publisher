# Image Publisher

> A Claude Code skill that uploads local images to image hosting services and returns accessible URLs.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Code-black)](https://claude.com/claude-code)

---

## Overview

Image Publisher is a skill designed for Claude Code, allowing you to upload images with simple natural language commands.

**One-line upload:**

```bash
Upload image ~/Desktop/screenshot.png
```

**Get URL instantly:**

```
https://cdn.jsdelivr.net/gh/username/repo@master/images/screenshot.png
```

---

## Supported Image Hosting Services

| Provider | Status | Description |
|----------|--------|-------------|
| GitHub | ✅ | Free, stable, with built-in jsDelivr CDN |
| S3-Compatible Storage | ✅ | Supports Qiniu, Aliyun OSS, Tencent COS, Bitiful, etc. |

---

## Quick Start

### 1. Install the Skill

```bash
git clone https://github.com/maoruibin/image-publisher.git
cp -r image-publisher ~/.claude/skills/
```

### 2. Configure

```bash
cd ~/.claude/skills/image-publisher
cp .env.example .env
```

Edit `.env` file and choose your preferred image hosting service:

**GitHub:**

```bash
PROVIDER_TYPE=github

GITHUB_TOKEN=your_github_token
GITHUB_USER=your_username
GITHUB_REPO=your_repo
GITHUB_BRANCH=master
GITHUB_IMAGES_DIR=images
GITHUB_PATH_MODE=flat
```

**S3 Storage (Qiniu / Aliyun OSS / Tencent COS / Bitiful / etc.):**

```bash
PROVIDER_TYPE=s3

S3_ACCESS_KEY_ID=your_access_key_id
S3_SECRET_ACCESS_KEY=your_secret_access_key
S3_BUCKET=your_bucket
S3_ENDPOINT=s3.bitiful.net
S3_REGION=cn-east-1
S3_IMAGES_DIR=images
S3_PATH_MODE=flat

# Optional: Custom CDN domain
S3_DOMAIN=https://cdn.example.com
```

> **Note:** The `.env` file is included in `.gitignore` to prevent accidental credential leaks.

### 3. Get GitHub Token

1. Visit https://github.com/settings/tokens
2. Click "Generate new token" → "Generate new token (classic)"
3. Check the `repo` scope
4. Copy the generated token to `.env` file

### 4. Install S3 Dependencies (if using S3 storage)

```bash
pip install boto3
```

---

## Usage

### In Claude Code

```
You: Upload image ~/Desktop/screenshot.png
Claude: Upload successful! URL: https://...
```

### Direct Script Usage

```bash
python3 scripts/upload.py /path/to/image.png
```

---

## Configuration

### Common Configuration

| Variable | Required | Description |
|----------|----------|-------------|
| `PROVIDER_TYPE` | Yes | Image host type: `github` or `s3` |

### GitHub Configuration

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `GITHUB_TOKEN` | Yes | - | GitHub Personal Access Token |
| `GITHUB_USER` | Yes | - | GitHub username |
| `GITHUB_REPO` | Yes | - | Repository name |
| `GITHUB_BRANCH` | No | `master` | Branch name |
| `GITHUB_IMAGES_DIR` | No | `images` | Image directory |
| `GITHUB_PATH_MODE` | No | `flat` | Path mode |

### S3 Configuration

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `S3_ACCESS_KEY_ID` | Yes | - | Access Key ID |
| `S3_SECRET_ACCESS_KEY` | Yes | - | Secret Access Key |
| `S3_BUCKET` | Yes | - | Bucket name |
| `S3_ENDPOINT` | Yes | - | S3 Endpoint |
| `S3_REGION` | No | `us-east-1` | Region |
| `S3_IMAGES_DIR` | No | `images` | Image directory |
| `S3_PATH_MODE` | No | `flat` | Path mode |
| `S3_DOMAIN` | No | - | Custom domain (CDN) |

### Path Modes

| Mode | Description | Example Path |
|------|-------------|--------------|
| `flat` | Flat structure | `images/screenshot.png` |
| `date` | Date-based | `images/2026/01/14/screenshot.png` |

---

## Common S3 Endpoints

| Provider | Endpoint | Region |
|----------|----------|--------|
| Qiniu | `s3.cn-south-1.qiniucs.com` | `cn-south-1` |
| Aliyun OSS | `oss-cn-hangzhou.aliyuncs.com` | `cn-hangzhou` |
| Tencent COS | `cos.ap-guangzhou.myqcloud.com` | `ap-guangzhou` |
| Bitiful | `s3.bitiful.net` | `cn-east-1` |

---

## Supported Image Formats

`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`, `.bmp`, `.ico`

---

## Output Format

Upload returns the following information:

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

## Project Structure

```
image-publisher/
├── .env.example          # Configuration template
├── .gitignore
├── LICENSE               # MIT License
├── README.md             # This file (Chinese version)
├── README_EN.md          # English version
├── SKILL.md              # Claude Code skill definition
├── scripts/
│   └── upload.py         # Upload script
└── references/
    └── config.md         # Configuration reference
```

---

## Why Image Publisher?

| Feature | Image Publisher | Other Tools |
|---------|-----------------|-------------|
| Claude Code Integration | ✅ Native | ❌ Manual operation |
| Multi-Provider Support | ✅ GitHub + S3 | Usually single |
| Simple Configuration | ✅ Single file | Complex |
| Open Source | ✅ MIT License | Some are closed-source |
| Focused | ✅ Upload only | Feature bloat |

---

## Use Cases

```
# When writing Markdown articles
You: Upload image ~/Desktop/diagram.png
Claude: ![Image](https://cdn.jsdelivr.net/gh/user/repo@master/images/diagram.png)

# When blogging
You: Upload screenshot
Claude: Uploaded! URL: https://...
```

---

## Design Principles

### What We Do

- ✅ Fast image upload
- ✅ Return accessible URLs
- ✅ Support mainstream image hosts
- ✅ Detect file conflicts

### What We Don't Do

- ❌ Image editing (crop, compress, watermark)
- ❌ Batch upload
- ❌ Gallery management
- ❌ History tracking

> Focus on doing one thing well: uploading images to image hosts.

---

## Author

**Gudong** - [GitHub](https://github.com/maoruibin)

- Author of inBox Notes
- Independent Developer
- AI Programming Practitioner

---

## License

[MIT](LICENSE)

---

<p align="center">
  <b>If this project helps you, please give it a ⭐️</b>
</p>
