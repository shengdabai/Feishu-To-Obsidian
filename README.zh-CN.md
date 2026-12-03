# Feishu/Lark to Obsidian

把飞书/Lark 文档一键导出为适合 Obsidian 使用的 Markdown。

这个仓库包含两种使用方式：

- 本地批量导出脚本，适合处理很多分享链接
- 浏览器插件，适合打开页面后点一下直接下载

[English README](./README.md)

## 功能

- 打开你有查看权限且获准导出的飞书/Lark 页面
- 自动尝试展开常见折叠内容
- 自动处理飞书内部滚动容器和动态加载内容
- 导出适合 Obsidian 的 Markdown
- 同时保留一份原始纯文本备份，尽量减少漏字风险

## 为什么要做这个

飞书/Lark 页面通常不是普通静态网页，而是动态渲染、内部滚动、按块加载。通用网页剪藏工具经常只能抓到一部分正文，或者只抓到当前可见区域。这个项目专门针对飞书/Lark 的页面结构做了提取策略优化。

## 仓库结构

- [浏览器扩展](browser-extension/)适用于 Chrome 和 Edge。
- [批量脚本](src/index.mjs)和[示例链接列表](links.example.txt)用于本地批量导出。运行前要创建本地的 `links.txt`。
- [项目命令](package.json)定义依赖安装后的运行、语法检查和测试入口。

## 方式一：浏览器插件

适合快速导出单篇文档。

### 安装

1. 打开 `chrome://extensions` 或 `edge://extensions`
2. 开启“开发者模式”
3. 点击“加载已解压的扩展程序”
4. 选择 `browser-extension/`

### 使用

1. 打开受支持的 HTTPS 飞书/Lark 子域名中获准导出的文档或知识库页面
2. 等页面正文基本加载出来
3. 点击一次插件图标
4. 插件会自动下载：
   - `文档标题.md`
   - `文档标题.raw.txt`

在浏览器下载目录的 `Feishu Exports/` 子目录检查两个文件。角标显示 **ERR** 时，悬停查看错误。即使显示 **OK**，也要和原文对照。

[Manifest V3 扩展](browser-extension/manifest.json)使用 `activeTab`、`scripting` 和 `downloads` 权限读取当前页并发起下载，不依赖 Node.js 命令行工具。

## 方式二：本地批量导出

适合一次处理很多分享链接。

### 安装

```bash
npm ci
```

### 准备链接

把[示例列表](links.example.txt)复制为仓库根目录的 `links.txt`。以下占位链接只用于预检。实际导出时，每行填一条已获复制授权的文档链接。

```text
https://example.feishu.cn/wiki/xxxx
https://example.larksuite.com/docx/xxxx
```

### 预检，不启动浏览器

```bash
npm run export -- --check
```

预检只接受飞书/Lark 子域名的 HTTPS 链接，不接受内嵌账号密码或自定义端口。它忽略空行和注释，并去重。列表有效时会创建本地目录，但不会启动 Chromium，也不会验证文档权限、提取结果或下载。

### 正式导出

```bash
npm run install:browser
npm run export
```

脚本会打开独立的 Chromium 窗口。如需登录，请在该窗口登录，再回终端按回车。CLI 会复用本地 `browser-profile/`，不要分享目录或保存的会话。

macOS 下可双击 [Check Environment.command](<Check Environment.command>) 做预检，或双击 [Run Export.command](<Run Export.command>) 正式导出。

### 输出结果

- `output/markdown/*.md`
- `output/raw-text/*.raw.txt`
- `output/meta/*.json`
- `output/manifest.json`

清单记录每条链接的结果。即使只有一条失败，写完清单后也会非零退出。需要保留多个批次时，请分别另存输出。后续运行会替换清单，也可能覆盖同名的文档文件。

## 注意事项

- 这个项目不能绕过飞书/Lark 权限限制
- 某些复杂卡片、嵌入块、多维表格不一定能完美转成 Markdown
- `.raw.txt` 是采集到的可见文本，可能有遗漏，也可能去掉重复行。它不是嵌入内容或附件的完整备份。
- Markdown 和元数据可能包含标题、来源链接和正文。放入同步的 Obsidian 库或对外分享前，先检查这些内容。

## 离线验证

运行 `npm ci` 后，可用 `npm run lint` 检查 JavaScript 语法，并用 `npm test` 运行仓库的 Node 测试。两项都不需要真实飞书账号或 Chromium。再配合上面的占位列表预检。这些检查不代表真实文档导出通过。

## 验证思路

这个项目先用真实飞书分享页做过本地验证。最初使用通用抓取方法时只能导出一小段正文；改成针对飞书内部滚动容器的累计提取后，导出文本长度已经明显接近整篇文档。
