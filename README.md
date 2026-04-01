# Overleaf Sync (Enhanced Version)

这是一个用于将本地项目与 [中国科技云论文协同编辑服务](https://latex.cstcloud.cn) 实例进行无缝双向同步的命令行工具。本项目在大量底层网络通信修复与改进的基础上，适配了目前最新版本的现代（自建或者官版） Overleaf 系统架构及其 API。

项目基于 [https://github.com/moritzgloeckl/overleaf-sync](https://github.com/moritzgloeckl/overleaf-sync) 修改实现

## 🚀 更新主要内容

由于 [中国科技云论文协同编辑服务](https://latex.cstcloud.cn) 服务端的内部 API 架构及长连接机制的演进，原有的接口和长轮询逻辑已经失效或容易中断，通过今天的修改，我们恢复并增强了它的核心同步和编译功能：

1. **修复双向同步与 Socket.IO 连接**
   - 适配了[中国科技云论文协同编辑服务](https://latex.cstcloud.cn)的 Socket.IO 初始化连接参数（使用 `projectId` 并监听 `joinProjectResponse`），顺利拉取到最新的项目树（Project Tree）结构。
   
2. **修复从本地到远端的同步功能 (`-l` 本地优先覆盖)**
   - 针对 [中国科技云论文协同编辑服务](https://latex.cstcloud.cn) API 文件上传格式进行热修复。老旧 API 通过 Query String (`qqfilename`) 传递文件名的方式已经废弃；修改代码后改为通过标准的 Form Data 载荷发送 `name` 字段，彻底修复了本地变更无法推送并最终应用到远端服务器的问题。
   
3. **彻底解决长时间编译并下载 PDF 时遭遇的 `HTTP 102 Processing` 假死阻断问题**
   - **问题现象：**在执行包含复杂宏包或内容（导致长耗时编译）的项目 (`download` 指令) 且向 `/compile` 接口发送请求时，当前 Overleaf 会连续返回 `HTTP 102 Processing` 信息状态码以防止反向代理超时。这导致标准的 Python `requests` 库等阻塞乃至最终出现 `ReadTimeout` 或解析异常。
   - **解决方案：**在完全**不修改服务端逻辑配置**且保障原生状态回传的提前下，我们在客户端巧妙引入了一套备用的底层原生重试机制。当 `requests` 捕捉到中断或 1XX 响应假死时，自动无缝切换到 `curl` 子进程接管会话请求。原生 cURL 具备极其优秀的缓冲区跳过和处理 102 临时报文的能力，并在最后能够毫无丢失地接收到 `HTTP 200 OK` 及 JSON 编译状态字段。该变更已确认可在真实环境中稳定拉取最新编译的 PDF (`output.pdf`) 等产物。

## 📦 安装方法

推荐在 Python 虚拟环境中运行：

```bash
# 1. 克隆仓库
# git clone https://github.com/ahbbcc/latex-sync-cstcloud.git
# cd latex-sync-cstcloud

# 2. 安装项目依赖库
pip install -r requirements.txt
```

*(如果项目配置了打包脚本或想要配置系统指令可使用 `pip install -e .` 或直接调用模块化脚本）。*

## 📚 使用方法及核心指令

你可以通过 `python -m olsync.olsync` (或通过配置短命令 alias / 项目命令 `olsync`) 运行本程序。

### 1. 登录 (Login)
首先需要通过你的凭据进行登录，登录成功后 Cookie 等鉴权文件（默认 `.olauth`）会保存在本地。
```bash
python -m olsync.olsync login
```
*在弹出网页填写信息进行认证。*

### 2. 双向同步 / 单向推送 (Sync)
直接在项目目录内执行命令会自动开始执行同步逻辑。默认情况下会试图进行文件的 Diff 差异检查并保持远程与本地一致。

```bash
python -m olsync.olsync [OPTIONS]
```

**通用参数详解：**
- `-n, --name TEXT`：显式指定你要同步的 Overleaf 上的项目名称。(默认采用当前本地运行所在的文件夹名字作为远端工程名)
- `-l, --local-only`：**仅将本地文件的更改推送到 Overleaf。** (适用于在本地进行修改后单向覆盖远程)。
- `-r, --remote-only`：**仅从 Overleaf 拉取远端文件覆盖到本地。** (单向拉取变更内容至本地)。
- `--store-path PATH`：自定义加载或存放 Overleaf Cookie 及凭据文件的地方（默认寻找当前目录下的 `.olauth`）。
- `-p, --path PATH`：配置同步工作区，即指定要将该路径下的本地内容作为同步对象（默认是当前运行命令的路径 `.`）。
- `-i, --olignore PATH`：指定 `.olignore` 文件路径以忽略部分不需要同步的依赖及临时文件（语法遵循 unix fnmatch 模式）。
- `-v, --verbose`：开启详细日志模式，在遇到错误或异常网络时打印完整的调试 Traceback 输出。
- `--base-url TEXT`：覆盖默认请求的 Overleaf 域名。（如果在 `.olauth` 中已存储则必须对应）

**📖 进阶用法：在项目以外目录进行同步**
如果你没有处于需要同步的项目文件夹中，可以通过组合指定 `-p`（本地路径）、`-n`（远端项目名）和 `--store-path`（登录凭据）来实现跨目录同步：

```bash
# 假设登录凭据 .olauth 保存在全局目录 ~/.olauth
# 本地项目存放在 ~/Documents/my_paper
# 远端 Overleaf 上的项目名为 "My Thesis"

ols -p ~/Documents/my_paper -n "My Thesis" --store-path ~/.olauth
```

### 3. 下载项目最新编译的 PDF (Download)
主动向平台发送重新编译项目的请求，并捕获最终成功后生成的 `output.pdf` 下载到本地。如上文所述，对于超长耗时编译亦能非常稳定地处理。

```bash
python -m olsync.olsync download [OPTIONS]
```

**专用与继承参数详解：**
- `-n, --name TEXT`：指定要编译和下载相关文档的远端项目名称。
- `--download-path PATH`：PDF 文件自动保存后的存放目录和文件名称。若不指定，将默认在当前执行目录中生成对应的产物。
- `--store-path PATH` / `-v, --verbose` / `--base-url TEXT`：含义与直接进行 Sync 调用时的通用参数完全互相兼容并相同。

### 4. 列出远端的所有项目 (List)
列出所登录账号下存在于该 Overleaf 实例中（拥有查阅权限）的所有项目名称及其唯一标识属性。

```bash
python -m olsync.olsync list
```

