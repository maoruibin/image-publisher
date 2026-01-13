# V2EX 推广文案

---

## 标题
写了一个 Claude Code 技能：Image Publisher，一键上传图片到 GitHub/S3 图床

---

## 正文

最近 Claude Code 火起来了，技能系统特别实用。我自己写了一个小技能：**Image Publisher**，分享给大家。

### 它是干什么的？

写技术博客时，插入图片总是很麻烦：
- 打开图床网站 / GitHub
- 选择文件、上传
- 复制链接
- 粘贴到文章

用这个技能，只需要一句话：

```
上传图片 ~/Desktop/screenshot.png
```

Claude 就会自动上传，返回可访问的 URL。

### 支持的图床

| 图床 | 说明 |
|------|------|
| GitHub | 免费、稳定，自带 jsDelivr CDN 加速 |
| S3 兼容存储 | 七牛云、阿里云 OSS、腾讯云 COS、缤纷云等 |

### 快速上手

```bash
# 1. 安装
git clone https://github.com/maoruibin/image-publisher.git
cp -r image-publisher ~/.claude/skills/

# 2. 配置
cd ~/.claude/skills/image-publisher
cp .env.example .env
# 编辑 .env 填入你的 GitHub Token 或 S3 凭证

# 3. 使用（在 Claude Code 中）
上传图片 /path/to/image.png
```

### 项目地址

https://github.com/maoruibin/image-publisher

MIT 开源，欢迎提 PR / Issue。

### 关于 Claude Code

Claude Code 是 Anthropic 官方的 CLI 工具，可以在终端里直接和 Claude 对话来编程。它的技能系统允许用户自定义功能，我这个小技能就是基于这个系统开发的。

欢迎大家试用，有问题欢迎反馈！

---

## 标签
#ClaudeCode #开源 #开发者工具 #AI编程
