# Sessproc
Deepseek 会话JSON文件转换工具


## 项目简介：
可以将DeepSeek导出的对话JSON转换为问答对的形式，便于阅读和会话承接。

## 处理效果：
**转换前：**
```
{"id":"8aa59ab6-818f-4b8d-b298-5cdab2bae0de","title":"Linux版Harness可用","pinned":false,"current_message_id":2,"inserted_at":"2026-11-28T12:00:15.541Z","updated_at":"2026-11-28T12:00:53.181Z","messages":[{"id":1,"parent_id":null,"role":"USER","status":"FINISHED","thinking_enabled":true,"search_enabled":true,"accumulated_token_usage":68,"inserted_at":"2026-11-28T12:00:45.501Z","fragments":[{"type":"REQUEST","content":"deepseek harness 有Linux版吗？"}]},{"id":2,"parent_id":1,"role":"ASSISTANT","status":"FINISHED","thinking_enabled":true,"search_enabled":true,"accumulated_token_usage":499,"inserted_at":"2026-11-28T12:00:45.489Z","fragments":[{"type":"THINK","content":"用户想知道DeepSeek Harness是否有Linux版本。我需要搜索“DeepSeek Harness Linux版”等相关关键词。为了确保信息全面准确，我将同时进行多项搜索。","elapsed_secs":0.388914558},{"type":"TOOL_SEARCH","queries":["DeepSeek Harness Linux版","site:deepseek.com Harness Linux"],"results":[{"url":"https://gitea.com/Zhou-Yujing114514/deepseek-harness-linux","title":"deepseek-harness-linux","snippet":"Linux 桌面端 桌面应用可在 Ubuntu 24.04（或兼容发行版）上打包，支持两种架构（x64/ARM64），每种架构产出三种安装格式（AppImage、Debian.deb、便携 .tar.gz）...","published_at":"2026-06-09T16:00:00Z","site_icon":"https://cdn.deepseek.com/site-icons/gitea.com","site_name":"Gitea"},{"url":"https://dshbase.com/zh/plugins/deepseek-harness-desktop-7/","title":"deepseek-harness-desktop — 桌面端插件 | dshbase","snippet":"平台: Windows x64; 发行格式: Portable ZIP; 使用方式: 解压后双击 DeepSeek Harness.exe ... 平台: Linux x64; 发行格式: AppImage; 使用方式: 添加执行权限后直接运行 ... 实现: 使用系统 WebView；Windows 是 WebView2，macOS 是 WKWebView，Linux 是 WebKitGTK，不随应用捆绑 Chromium。","published_at":"2026-11-15T16:00:00Z","site_icon":"https://cdn.deepseek.com/site-icons/dshbase.com","site_name":"dsh-lark-bot — Tools plugin for DeepSeek Harness | dshbase"},{"url":"https://deepseek-harness.github.io/deepseek-harness/guide/python-sdk.md","title":"","snippet":"Linux x64、Linux arm64、arm64 上的 macOS 14 或更高版本，或 Windows x64 ... ```sh [Linux/macOS] git clone https://github.com/deepseek-ai/deepseek-harness.git cd deepseek-harness python -m venv .venv","published_at":null,"site_icon":"https://cdn.deepseek.com/site-icons/github.io","site_name":""},{"url":"https://deepseek-harness.github.io/deepseek-harness/en/guide/python-sdk.md","title":"","snippet":"Linux x64, Linux arm64, macOS 14 or newer on arm64, or Windows x64 ... ```sh [Linux/macOS] git clone https://github.com/deepseek-ai/deepseek-harness.git cd deepseek-harness python -m venv .venv","published_at":null,"site_icon":"https://cdn.deepseek.com/site-icons/github.io","site_name":""},{"url":"https://deepseek-harness.github.io/deepseek-harness/guide/python-sdk","title":"Python SDK 入门","snippet":"Python 3.10 或更高版本 - Git - Linux x64、Linux arm64、arm64 上的 macOS 14 或更高版本，或 Windows x64 - DeepSeek 兼容的 API endpoint 与凭据","published_at":null,"site_icon":"https://cdn.deepseek.com/site-icons/github.io","site_name":""},{"url":"https://raw.githubusercontent.com/Zhou-Yujing114514/deepseek-harness-linux/master/README.zh.md#1","title":"","snippet":"本仓库在此基础上新增 Linux（x64 / ARM64）的 AppImage / .deb / .tar.gz 打包与自动构建 ... DeepSeek Harness（`dsh`）是由 [DeepSeek AI](https://deepseek.com) 开发的开源 agent harness（智能体框架 / AI 智能体）。 它既可以通过 `npx @deepseek-ai/dsh web` 在本机一键拉起 Web UI 自托管运行...","published_at":null,"site_icon":"https://cdn.deepseek.com/site-icons/githubusercontent.com","site_name":"GitHub"},{"url":"https://raw.githubusercontent.com/SeanChang/xuanyuan_docker_proxy/refs/heads/main/blog/deepseek-harness-smanx-docker-deploy.md#1","title":"Docker 部署 DeepSeek Harness（smanx）：轻松搭建局域网里的 AI Agent 平台 - Docker 部署 DeepSeek Harness（smanx）：轻松搭建局域网里的 AI Agent 平台","snippet":"> DeepSeek Harness 是带网页的本机 AI Agent，会话和工具都跑在你自己的机器上，模型调用用你自己的 API Key。本文用 ... *本文基于 [smanx/deepseek-harness:0.2.0-rc.2](https ... 以 **0.2.0-rc.2** 版本实测，测试平台 **Ubuntu 24.04** Linux ... | 系统 | Linux，建议 **Ubuntu 24.04**...","published_at":"2026-10-05T16:00:00Z","site_icon":"https://cdn.deepseek.com/site-icons/githubusercontent.com","site_name":"GitHub"},{"url":"https://www.deepseek.com/download/","title":"下载 DeepSeek","snippet":"DeepSeek Harness 全新桌面端 DeepSeek Harness桌面端现已发布 支持后台运行和本地文件读写，更方便地处理长时间、复杂任务。 当前版本仍在持续迭代，部分功能和体验也在持续完善中。 下载 Windows 版Windows 10 或更高版本","published_at":null,"site_icon":"https://cdn.deepseek.com/site-icons/deepseek.com","site_name":"DeepSeek"},{"url":"https://www.deepseek.com/en/download/","title":"Download DeepSeek","snippet":"DeepSeek Harness for desktop DeepSeek Harness now available for desktop. Work in the background, edit local files, and handle long, complex tasks with ease. New features and improvements are shipped regularly. Download for WindowsWindows 10 or later Also available for macOS","published_at":null,"site_icon":"https://cdn.deepseek.com/site-icons/deepseek.com","site_name":"DeepSeek"}],"status":"FINISHED","stage_id":1},{"type":"THINK","content":"搜索结果显示，DeepSeek Harness确实有Linux版本。结果0是“deepseek-harness-linux”，结果1是“Release Release v0.24.2 · dsh-tauri/deepseek-harness-desktop”，结果2是“GitHub - WJZ-P/deepseek-harness-desktop”，结果4是“deepseek......
```

**转换后：**

```
# 会话：Linux版Harness可用
# 会话ID：8aa59ab6-818f-4b8d-b298-5cdab2bae0de
# 导出分支：分支 1/1
# 导出时间：2026-12-04 08:54:00

------------------------
|   问题：
------------------------
deepseek harness 有Linux版吗？

------------------------
|   回答
------------------------
有的，DeepSeek Harness 在 Linux 上可以使用，但**官方尚未发布原生的 Linux 桌面版安装程序**，主要通过以下两种方式支持 Linux：

### 💻 官方支持方式（Web端或源码运行）

这是官方直接支持的途径，适合在服务器或本地环境中使用。

*   **NPM 快速启动（推荐）**：安装 Node.js 后，一行命令即可在浏览器中使用 Web UI：
    ```bash
    npx @deepseek-ai/dsh web
    ```
    默认会在 `http://127.0.0.1:3080` 启动服务。
*   **从源码运行**：适合开发者，需使用 `pnpm` 构建后启动：
    ```bash
    git clone https://github.com/deepseek-ai/deepseek-harness.git
    cd deepseek-harness
    pnpm install
    pnpm run build
    pnpm dsh web
    ```
*   **Python SDK**：官方也提供了支持 Linux x64/arm64 的 Python SDK，方便集成到自有程序中。

### 🐧 社区维护的 Linux 桌面版

由于官方桌面端仅发布了 Windows 和 macOS 版本，社区开发者提供了**非官方**的 Linux 桌面打包项目，以填补这一空白。

*   **主要项目**：`Zhou-Yujing114514/deepseek-harness-linux` 等项目会跟进官方源码，提供 `AppImage`、`.deb` 和 `.tar.gz` 等开箱即用的安装包，覆盖 x64 和 ARM64 架构。
*   **注意事项**：这些是**社区下游项目，并非官方出品**。它们能保留官方 Agent 的核心功能，但在稳定性、更新时效上可能与官方版本存在差异，使用前需要留意。

你是准备在 Linux 服务器上通过命令行使用，还是想在 Linux 桌面上获得类似 Windows 的客户端体验呢？告诉我你的具体场景，我可以帮你看看哪种方式更合适。
```


## 使用方法：

**依赖：**

**jq**：复责JSON解析、裁剪。

**bash**：Linux通常自带，负责脚本执行

若jq未安装，脚本在执行时会报错，请使用` sudo apt install jq -y `安装jq。


**详细用法：**

` ./sessproc.sh [参数]`  

` 无参数 `    打开帮助菜单

` -h `        打开帮助菜单

` -p <input> <output> ` 处理单个JSON文件，有分支时交互选择

` -s `                   打开设置菜单

` -dp <dir> `            批量处理指定目录下的JSON文件，每个会话默认导出最长的分支。

**示例：**

` ./sessproc.sh -p input.json output.txt ` 将input.json导出为问答对，保存在output.txt中。

` ./sessproc.sh -s ` 打开设置菜单

` ./sessproc.sh -dp ~/fmdx ` 将~/fmdx下的所有.json文件输出为问答对。

**设置页面：**

使用` ./sessproc.sh -s `可以打开设置菜单。在这里，可以调整如下的设置项：

`保留思考内容`：默认关闭。如果开启，将会在输出的问答对的回答中保留DeepSeek的思考内容。

`保留工具调用`：默认关闭。如果开启，将会在输出的问答对的回答中保留搜索以及打开网页的内容。

`输出元数据头`：默认开启。如果关闭，将不会在导出文件开头输出会话名、分支、导出时间等信息。

`无文本回答时附带思考`：默认开启。如果关闭并且“保留思考内容”关闭时，将不会在无文本回答的对话中显示思考内容。

`批量输出目录`：./sessproc.sh -dp 批量输出的文件将保存在这个目录下。

`批量文件名规则`：批量处理时为输出文件命名的规则。**title_id**表示文件名中包含会话名和会话ID，比如“热带雨林气候在南极洲大陆的分布_23333333-2333-2333-2333-23333333333.txt”； **title**表示仅包含会话名，比如“热带雨林气候在南极洲大陆的分布.txt”; **id**表示仅包含会话ID，如“23333333-2333-2333-2333-23333333333.txt”


配置保存在与脚本同目录的**sessproc.conf**中。

**分支导出**：有时，因为重新生成或者修改输入，一个会话会存在多个分支。若解析到处理的文件中包含有多个分支，脚本会给出一个交互选择界面，用户可以预览、导出想要的会话分支（仅限处理单个文件，批量处理时默认输出每个会话最长的分支。）