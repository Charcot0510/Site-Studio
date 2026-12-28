# Site Studio for Mac

用 Site Studio 打开本地静态网站，修改页面内容，再把结果导出到新文件夹。比如，更新个人作品集时，你可以先在 Mac 上改好页面，检查作品链接和图片，再决定何时替换线上版本。

**[下载 Site Studio 1.3 · macOS · 3.09 MB](https://github.com/Charcot0510/Site-Studio/releases/download/v1.3/Site-Studio-1.3-Mac.zip)**　｜　[查看全部版本](https://github.com/Charcot0510/Site-Studio/releases)

适用于 macOS 12 Monterey 及以上版本。Intel 和 Apple 芯片的 Mac 使用同一个安装包。

## 从网站文件夹到可发布的副本

1. **准备网站**。找到包含 HTML 页面的文件夹。保留其中的样式表、脚本、图片和字体，建议先备份原件。
2. **打开项目**。将整个网站文件夹拖入 Site Studio，或在应用中选择该文件夹。只拖入一个 HTML 文件可能会遗漏它引用的资源。
3. **修改页面**。先选一个页面做小范围修改，例如更新作品介绍。检查修改后的内容，再继续处理其他页面。
4. **导出并检查**。选择导出位置，应用会新建 `Site-export` 文件夹。打开其中的入口页，逐项检查图片、导航和链接。
5. **更新线上网站**。确认无误后，按原来的部署方式上传导出的站点内容。导出本身不会更新线上网站。

## 安装与首次打开

下载上方的 ZIP，双击解压，将 **Site Studio.app** 拖到「应用程序」文件夹，再双击打开。

此版本使用临时签名，macOS 可能提示无法验证开发者。请先核对下载来源和文件校验值。如果系统阻止打开，请参阅 [Apple 的 Mac 应用安全说明](https://support.apple.com/zh-cn/102445)。

### 核对下载文件（可选）

如果文件保存在默认的「下载」文件夹，在终端执行以下命令。

~~~sh
shasum -a 256 ~/Downloads/Site-Studio-1.3-Mac.zip
~~~

v1.3 原始压缩包的 SHA-256 应与下方一致。如果不同，请勿打开该文件。

~~~text
8057effc06cdc311d9c4350df380cf9a14623219b10cbceffe03d010e5d430b4
~~~

## 常见问题

**只有网站网址，能直接编辑吗？**  
请先取得你有权修改的静态网站文件。对于需要构建的项目，请先生成包含 HTML 页面的静态输出目录。仅有后端代码或数据库时，无法按上述方式导入。

**提示「未找到 HTML 页面」或「页面过大」怎么办？**  
确认文件夹已解压，并检查目录中是否有 HTML 文件。尽量只选择网站目录，避免把整个工作区、依赖目录或备份一起导入。

**解压后找不到应用？**  
请在 [v1.3 发布页](https://github.com/Charcot0510/Site-Studio/releases/tag/v1.3) 的 Assets 下选择 **Site-Studio-1.3-Mac.zip**。GitHub 自动生成的 Source code 压缩包仅包含仓库文件。此仓库提供应用下载和使用说明，未包含应用源码。

## 反馈问题

欢迎在 [Issues](https://github.com/Charcot0510/Site-Studio/issues) 提交问题或建议。请附上 macOS 版本、Mac 芯片型号、应用版本、复现步骤和实际结果。公开截图前，请遮挡个人路径、密钥和未发布的网站内容。
