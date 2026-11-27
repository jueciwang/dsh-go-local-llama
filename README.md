# dsh-go-local-llama 0.2.2 · 手机本地模型

在 DSH Go 里跑**完全本地**的 GGUF 模型：权重在手机上，推理在手机上，不出网、不登录、不花 token。

这个版本（0.2.2）负责三件事：

1. 扫描手机里的 `.gguf`（Download、`~/.dsh/models` 等位置，两层目录，带挂载路径折叠与去重）
2. 一键下载官方 llama.cpp 的 arm64 构建（约 19 MB），解压到自己的目录
3. 以子进程启动 `llama-server`，对外提供 OpenAI 兼容端点

**它不注册自己的渠道。** 聊天用你自己新建的 OpenAI 兼容渠道（地址 `http://127.0.0.1:8080/v1`，Key 随便填）。

> ⚠️ 0.2.2 **没有**请求瘦身代理。DSH 每轮会把约 15.7K token 的系统提示（技能清单＋工具定义）原样发给模型，CPU 预填 71～77 tok/s 意味着**一次约 3 分钟**。要缓解这个问题可以把手动把 `ctxSize` 提到 20000 并接受慢。

---

## 安装

```sh
dsh plugin --profile web add /sdcard/Download/Doubao/dsh-go-local-llama-0.2.2.tgz
```

装完**重启引擎**（插件以宿主权限运行，不重启不会加载）。

从目录安装（调试用）：

```sh
dsh plugin --profile web add /sdcard/Download/Doubao/dsh-go-local-llama-0.2.2-src
```

卸载：

```sh
dsh plugin --profile web remove dsh-go-local-llama
rm -rf ~/.dsh/dsh-go/plugins/dsh-go-local-llama
```

覆装新版本（升级）不需要先卸：直接 `add` 同一个包名，然后重启引擎。

---

## 首次使用（四步）

1. 把模型放进 Download。扫不到就先建目录再拷：

   ```sh
   mkdir -p ~/.dsh/models
   cp /sdcard/Download/*.gguf ~/.dsh/models/
   ```

2. 聊天详情 › 插件 › 手机本地模型：

   - **安装 llama.cpp**：只有第一次需要，进度显示百分比说明在下载
   - **扫描模型**：在列表里点选要用的文件（行尾显示体积）
   - **启动**：载入权重，几秒到一分钟
3. 用你自己的 OpenAI 兼容渠道聊天，地址 `http://127.0.0.1:8080/v1`，Key 留空也行。
4. 停止：面板点 **停止**；卸载插件或引擎退出时自动停。

---

## 配置项

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `modelPath` | 空 | 选中的 `.gguf`，由面板写入状态文件 |
| `port` | 8080 | llama-server 端口，被占用就改；改了渠道地址也要跟着改 |
| `ctxSize` | 4096 | 上下文长度。必须 ≥ 实际提示长度，否则报 `CONTEXT_WINDOW_EXCEEDED` |
| `threads` | 6（取核数上限） | 大核数量，超过没意义 |
| `autoTune` | 开 | `threads` 低于 6 时自动提到 6 |
| `gpuLayers` | 0 | `-ngl`。**CPU 构建下无效**，见下面第 4 条 |
| `binDir` | `~/.dsh/llama` | llama.cpp 解压位置 |
| `build` | `ubuntu-arm64` | 可用 `android-arm64`、`android-arm64-snapdragon`（要 GPU 只能选这两个） |
| `releaseTag` | 空 | 指定 llama.cpp release，空＝最新 |
| `extraArgs` | `[]` | 追加参数，会按空白拆词 |
| `modelDirs` | `[]` | 额外扫描目录 |

推荐的手机配置（16G 内存、8B 以内 Q4）：

```
ctxSize 8000   threads 6   gpuLayers 0   autoTune 开   port 8080
```

---

## 常见错误对照表

### 1. 启动失败：`error: invalid argument: --host 0.0.0.0`

**现象**：面板显示启动失败，日志最后一行是 `invalid argument: --host 0.0.0.0`。

**原因**：`extraArgs` 里一条填了 `--host 0.0.0.0`，但一条字符串带空格会被当成**一个** argv（`"--host 0.0.0.0"`），llama-server 认不出来。

**解决**：0.1.6 起会把 `extraArgs` 按空白拆词，正常填 `--host 0.0.0.0` 已经不会再报。仍报错就：

- 主机和端口用面板的 `port` 字段，不要写进 `extraArgs`
- 或者拆成两条：`--host`、`127.0.0.1`

### 2. 聊天报 `CONTEXT_WINDOW_EXCEEDED`（`n_prompt_tokens:15772, n_ctx:8192`）

**现象**：聊天页红字 `HTTP 400 CONTEXT_WINDOW_EXCEEDED`。

**原因**：DSH 每轮发的系统提示约 15.7K token，`ctxSize` 只有 8192，装不下。

**解决**：`ctxSize` 提到 20000（约多吃 0.5～1G KV 内存）。但注意代价：CPU 预填 71～77 tok/s，15.7K ≈ 3 分钟一次，期间界面一直"思考中"。

真正省时间的做法是 0.3.0 的代理（请求被裁到 4.6K 左右），或干脆用更小的 `ctxSize` 配 0.3.x。

### 3. 一直"思考中"，一分钟以上没字

**现象**：`还在排队 1:03`，然后变成 `15 分 35 秒·1 步`，中间还夹着"请求失败，正在重试 1/5"。

**原因**：纯预填充耗时。每次重试、每一"步"都要把整段提示重新算一遍，10 步就是 10 次。

**解决**：

- 先估时间：提示 4.6K ≈ 65 秒，12K ≈ 160 秒，15.7K ≈ 200 秒（70 tok/s 口径）
- 步数压下去：在 DSH 里给这个渠道关掉工具/技能，别让它多步循环
- 重试反而更慢：不要把超时设得很短，DSH 重试是重算不是续算

### 4. `gpuLayers` 填 130 完全没变化

**现象**：面板填 130，启动日志里没有 `-ngl`，或者出现 `-ngl 0`；速度没提升。

**原因**：`ubuntu-arm64` 是**纯 CPU 构建**，`-ngl` 会被静默忽略，`-fa` 也没有实际作用。0.1.6 起检测到 CPU 构建就干脆不传 `-ngl`。

**解决**：要用手机 GPU 就把 `build` 改成 `android-arm64`（或 `android-arm64-snapdragon`）重装 llama.cpp，`-ngl` 才有效。CPU 构建下这个值填 0 就行。

### 5. 同一个模型在列表里出现 4 次

**现象**：面板显示"找到的 .gguf · 4"，实际只有 2 个文件（本体 529MB＋`mmproj` 1.11GB）。

**原因**：`/sdcard` 和 `/storage/emulated/0` 是同一块存储的两个入口，realpath 不折叠；再叠加本体与 `mmproj` 两个文件。

**解决**：0.1.5 起已把 `/sdcard` 折叠成 `/storage/emulated/0`，再按 realpath → `dev:ino` → `文件名+大小` 三级去重。还重复就：

- 面板里点 **重新扫描**
- 检查 `modelDirs` 是否把同一目录加了两次
- 选条目时看行尾体积，认准 529MB 那个本体

`mmproj-*.gguf` 是多模态投影文件，**不能单独当模型启动**，面板会直接拦下并提示。

### 6. 回答是空白的，或者只有一句 `hello.`

**现象**：`content` 为空、全部内容在 `reasoning_content`；或者回一句英文 `hello.` / `what can I do?`。

**原因**：带思考的模型把 `max_tokens` 全花在思考上，正文一个字都没剩（`finish_reason=length`）；小模型对中文提示的语种跟随也不稳。

**解决**：

- 0.1.7 起默认关思考：优先 `--reasoning off`，不支持就退到 `--chat-template-kwargs {"enable_thinking":false}`，再退 `--reasoning-budget 0`，并始终带 `--reasoning-format none`
- 确认生效：面板「启动参数」那行应出现 `--reasoning off`（或 kwargs 形式）
- 还是英文回答就说明模型本身中文弱，换 Qwen3-1.7B 这类中文语料多的模型；插件侧没有别的办法

### 7. 日志里两个请求同时预填，各占 2048 token

**现象**：`prompt processing, n_tokens=2018 ... 76.91 tok/s` 和 `n_tokens=2048 ... 71.04 tok/s` 同时出现，速度只有单条的一半。

**原因**：llama-server 默认多槽，两个请求平分 6 个线程。

**解决**：0.2.1 起默认加 `--parallel 1`。确认面板「启动参数」里有它；没有就手动加到 `extraArgs`。

### 8. 命令行里永远只有 `-ngl 0 -fa auto`，新加的开关一个都不出现

**现象**：`grep '^\$' ~/.dsh/llama-server.log | tail -1` 看到的启动命令里没有 `--reasoning`、`--cache-reuse`、`--parallel`。

**原因**：插件启动前会读 `llama-server --help` 探测支持哪些参数，早期版本只保留 help 的**前 20000 字符**；后半段的这些开关全被判定为"不支持"而丢弃。

**解决**：0.2.2 已把上限放宽到 400000 字符，并新增面板「启动参数」行直接显示本次实际使用的参数。升级后请确认这一行；若仍旧缺少，说明你的构建确实不支持该参数，换更新的 llama.cpp release。

### 9. `curl: command not found`

**现象**：想在终端手测接口，提示没有 curl。

**原因**：这个 rootfs 不带 curl。

**解决**：用 node 自带的 fetch：

```sh
node -e 'fetch("http://127.0.0.1:8080/v1/chat/completions",{method:"POST",headers:{"content-type":"application/json"},body:JSON.stringify({model:"MiniCPM-V-4_6-Q4_K_M",messages:[{role:"user",content:"你好"}],max_tokens:64})}).then(r=>r.json()).then(j=>console.log(JSON.stringify(j.choices?.[0]?.message))).catch(e=>console.error(e.message))'
```

### 10. `pnpm: command not found`，或说 tgz 不存在

**现象**：安装命令报找不到 pnpm，或者 `/sdcard/Download` 下没有包。

**原因**：包被下到了别的目录，或者用了相对路径。

**解决**：安装命令里的路径写**绝对路径**，并且先确认文件在：

```sh
ls -l /sdcard/Download/Doubao/
```

### 11. 原生界面提示「/runtime/llama 的插件已停用或找不到」

**原因**：插件被禁用、装完没重启引擎，或者装的版本与面板对不上。

**解决**：在插件列表里确认 `dsh-go-local-llama` 处于启用状态，重启引擎，再打开面板。

### 12. 面板里那个「复制到应用内」按钮是干什么的

把 Download 里的 `.gguf` 复制到 `~/.dsh/models`，因为通过 FUSE 直接读权重会明显拖慢载入。点了会先弹一张确认卡，原因写在卡片上：多占一份空间、原文件不会自动删。确认后才复制（先写 `.part` 再 rename，同体积同名直接跳过）。

### 13. 端口被占用

**现象**：启动报 `端口 8080 被占用`。

**解决**：面板把 `port` 改成 8081 等，同时把渠道的 baseURL 改成 `http://127.0.0.1:8081/v1`。只改一边会连不上。

### 14. 模型载入很慢，或者刚启动就被杀

**原因**：Q4 的 8B 约 5GB，加 KV 缓存，16G 机器上余量不多；`ctxSize` 越大 KV 越吃内存。

**解决**：`ctxSize` 控制在 8000 以内，模型不超过 8B Q4；同时别让别的 App 占大内存。

---

## 性能基线（天玑 9400，6 线程，纯 CPU）

| 指标 | 实测 |
| --- | --- |
| 预填充 | 71～77 tok/s |
| 生成 | 28.5 tok/s（1.3B Q4） |
| 11 token 提示直连 | 1.438 秒 |
| 4.6K 提示 | 约 65 秒 |
| 15.7K 提示 | 约 200 秒 |

对照：8B Q4 生成约 5～6 tok/s（每字都要把 5GB 权重过一遍内存，带宽上限决定）。

---

## 自测与日志

启动命令（看实际参数）：

```sh
grep '^\$' ~/.dsh/llama-server.log | tail -1
```

预填充速度：

```sh
grep 'prompt processing' ~/.dsh/llama-server.log | tail -3
```

日志文件：`~/.dsh/llama-server.log`
状态文件：`$DSH_HOME/dsh-go-local-llama.json`（记录 `modelPath`、`port`、`binDir`、`build`）

---

## 版本记录（到 0.2.2）

| 版本 | 内容 |
| --- | --- |
| 0.1.5 | 不再注册自有渠道；扫描加挂载折叠与三级去重；选中项按文件名兜底匹配 |
| 0.1.6 | `extraArgs` 按空白拆词；按 `--help` 探测只传支持的参数；CPU 构建不传 `-ngl`；手机存储上禁用 mmap |
| 0.1.7 | 默认关思考（kwargs → `reasoning-format none`） |
| 0.1.8 | 「复制到应用内」：写 `.part` 再 rename，同体积跳过 |
| 0.1.9 | 复制前弹确认卡，写明原因 |
| 0.2.0 | 关思考改成 `--reasoning off` 优先，三级退化；`autoTune` 线程自动提到 6 |
| 0.2.1 | 加 `--parallel 1`，避免两个请求平分线程 |
| 0.2.2 | `readHelp` 上限 20000 → 400000；面板新增「启动参数」行；补回归测试 |

---

## 已知限制

- 0.2.2 **没有**请求裁剪，系统提示原样转发，CPU 上一次约 3 分钟
- CPU 构建（`ubuntu-arm64`）没有 GPU 加速，`-ngl`、`-fa` 都无实际效果
- 1.3B 级模型的中文对话能力有限，会出现英文回复、答非所问
- 本地模型没有工具调用能力，DSH 若启用技能会进入多步重试，步数成倍放大
</content>
