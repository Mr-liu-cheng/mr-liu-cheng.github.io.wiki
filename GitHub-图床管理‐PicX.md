# GitHub 图床管理与PicX使用指南

## GitHub图床管理方式

GitHub作为图床主要有以下几种管理方式：

### 1. 原生GitHub仓库管理
- **直接上传**：通过GitHub网页或Git命令上传图片到仓库
- **优点**：完全控制，免费
- **缺点**：手动操作繁琐，无CDN加速

### 2. 使用GitHub API的工具
- **PicGo**：开源图床工具，支持GitHub
- **uPic**：macOS平台的图床客户端
- **PicX**：基于GitHub的图床管理工具

### 3. 自建服务
- 使用GitHub API开发自己的图床服务
- 结合GitHub Pages提供外链访问

### 4. 第三方服务集成
- 如jsDelivr等CDN服务加速GitHub资源

## PicX使用教程

PicX是一款基于GitHub API的图床管理工具，使用步骤如下：

### 1. 准备工作
- 拥有GitHub账号
- 创建一个新的仓库用于存储图片(建议设为公开)
- 生成GitHub Token(需要repo权限)

### 2. 配置PicX
1. 访问PicX官网(https://picx.xpoet.cn/)
2. 点击"GitHub图床"
3. 填写配置信息：
   - 用户名：GitHub用户名
   - 仓库名：你创建的仓库
   - 分支：通常为main或master
   - Token：你生成的GitHub Token
   - 存储路径：可选，如"images/"
   - 自定义域名：可选，如使用jsDelivr加速

### 3. 上传图片
1. 拖拽图片到上传区域或点击选择文件
2. 上传完成后会自动生成Markdown/HTML链接
3. 复制链接到你的博客或文档中使用

### 4. 管理图片
- 在PicX中可以查看、删除已上传的图片
- 支持批量操作
- 可以设置图片压缩、重命名等

### 注意事项
1. GitHub仓库有容量限制(建议<1GB)
2. 公开仓库中的图片任何人都可访问
3. 频繁操作可能触发GitHub API限制
4. 建议结合CDN使用以提高访问速度

PicX提供了比原生GitHub更友好的图片管理界面，适合不熟悉Git命令的用户使用GitHub作为图床。




# PicGo 使用指南及与PicX的对比

## PicGo 简介

PicGo 是一款开源的图床工具，支持多种图床平台，包括 GitHub、腾讯云 COS、阿里云 OSS 等。它是完全免费的跨平台软件，支持 Windows、macOS 和 Linux。

## PicGo 使用教程

### 1. 安装 PicGo
- **下载地址**：https://github.com/Molunerfinn/PicGo/releases
- 选择适合你操作系统的版本下载安装

### 2. 配置 GitHub 图床

1. **创建 GitHub Token**：
   - 登录 GitHub → Settings → Developer settings → Personal access tokens
   - 生成新 token，勾选 `repo` 权限
   - 复制生成的 token

2. **PicGo 配置**：
   - 打开 PicGo → 图床设置 → GitHub图床
   - 填写配置信息：
     - 仓库名：`用户名/仓库名` (如 `yourname/images`)
     - 分支名：`main` 或 `master`
     - Token：刚才复制的 GitHub token
     - 存储路径：可选，如 `images/`
     - 自定义域名：可选，如使用 jsDelivr：`https://cdn.jsdelivr.net/gh/用户名/仓库名`

### 3. 上传图片
- 拖拽图片到 PicGo 窗口
- 或点击上传按钮选择文件
- 上传成功后自动复制链接到剪贴板

### 4. 高级功能
- **相册管理**：查看历史上传记录
- **插件系统**：支持水印、压缩等插件
- **快捷键上传**：可设置全局快捷键

## PicGo 与 PicX 的区别

| 特性        | PicGo                          | PicX                          |
|------------|-------------------------------|-------------------------------|
| **类型**     | 桌面应用程序                   | 网页应用                      |
| **平台支持** | Win/macOS/Linux               | 任何浏览器                    |
| **安装**     | 需要下载安装                   | 无需安装                      |
| **开源**     | 是                            | 是                            |
| **免费**     | 完全免费                      | 完全免费                      |
| **图床支持** | 多平台(GitHub、腾讯云等)       | 主要针对GitHub                |
| **管理功能** | 有相册管理                    | 有图片管理界面                |
| **插件系统** | 支持丰富插件                  | 无插件系统                    |
| **使用场景** | 适合频繁上传的专业用户         | 适合偶尔使用的轻量用户        |

## 如何选择

- **选择 PicGo** 如果：
  - 你需要多平台图床支持
  - 想要更强大的本地管理功能
  - 需要插件扩展功能
  - 不介意安装桌面应用

- **选择 PicX** 如果：
  - 你只需要GitHub图床
  - 想要即开即用的网页工具
  - 不想安装任何软件
  - 使用频率不高

两者都是优秀的GitHub图床工具，且都完全免费，可以根据自己的使用习惯和需求选择。

