# erikwang2013/aetherupload-rust

[![Test](https://github.com/erikwang2013/aetherupload-rust/actions/workflows/test.yml/badge.svg)](https://github.com/erikwang2013/aetherupload-rust/actions/workflows/test.yml)
[![Release](https://img.shields.io/github/v/release/erikwang2013/aetherupload-rust)](https://github.com/erikwang2013/aetherupload-rust/releases)
[![crates.io](https://img.shields.io/crates/v/aetherupload-rust)](https://crates.io/crates/aetherupload-rust)
[![docs.rs](https://docs.rs/aetherupload-rust/badge.svg)](https://docs.rs/aetherupload-rust)
![MSRV](https://img.shields.io/badge/MSRV-1.89-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<p align="center">
  <img src="https://raw.githubusercontent.com/erikwang2013/aetherupload-rust/main/docs/pet.svg" alt="以太兽 — AetherUpload 项目宠物" width="160" />
</p>

<p align="center"><strong>以太兽 · Aether Beast</strong> — 项目宠物：头顶向上的箭头是整份文件，腹部的进度条是正在追加的分块，右边飞来的方块是下一个分块</p>

**语言：** **中文** · [English](docs/i18n/README.en.md)

浏览器里把文件切片，逐块追加到服务端的一个临时文件，落盘时用文件内容的 md5 命名 —— 于是**上传、断线续传、秒传、去重、完整性校验共用同一套机制**，同一份代码跑在原生 Rust（`Guard`）与 Axum、Actix Web、Rocket、Poem、Salvo、Warp、bee-rust、e-cat 上，默认 feature 下**零第三方依赖**。

## 项目说明

本项目是一个**纯 Rust 的大文件分片上传库**（当前协议 2.0）：浏览器把文件切片，逐块追加到服务端的临时文件，落盘时以内容 md5 命名 —— 上传、断线续传、秒传、去重、完整性校验共用同一套机制。内核与宿主框架解耦：同一份代码在原生 Rust（`Guard`）与 Axum、Actix Web、Rocket、Poem、Salvo、Warp、bee-rust、e-cat 下可用，默认 feature 零第三方依赖。自有前端脚本与示例页随库分发，协议细节见[协议（2.0）](#协议20)。

**它解决什么**

浏览器直接上传大文件，绕不开三个难题：超过服务端请求体上限就传不上去；网络一断就得从头再来；同样的文件被反复传输。AetherUpload 的做法是 —— 在浏览器里把文件切片，逐块追加到服务端的一个临时文件，落盘时用文件内容的 md5 命名。于是**上传、断线续传、秒传、去重、完整性校验**共用同一套机制，全程不把整个文件读进内存，也不需要为「文件在哪」维护一张数据库表。

**它的形状**

一个 Rust crate，**内核与宿主框架解耦**：同一份代码在原生 Rust（`Guard` 请求守卫）与 Axum、Actix Web、Rocket、Poem、Salvo、Warp、bee-rust、e-cat 下可用。八条适配只做接线 —— 注册四条路由、把表单（urlencoded / multipart）翻译成入参、把内核响应翻译成框架响应；业务逻辑一行都不重复。不依赖数据库；Redis 只在开启秒传时才需要，且以 trait 注入，属可选依赖；S3 兼容存储同样是可选的 feature。

**注意事项**

- 分组名**不能包含下划线** —— 它参与 `saved_path` 的三段式编码，含下划线会让解码错位、该分组下的资源永久 404。配置与上传两个阶段都会被拒。
- 分组目录**必须先建好**（`aetherupload groups` 或库 API）：内核建子目录用的是非递归 `mkdir`，父目录缺失时会报笼统的上传错误，排查起来很难看出是目录问题。
- 秒传索引与实际文件是两份数据。删除资源请走 `Runtime::delete_resource()`（联动清理秒传记录），否则会留下死链；建议每天跑一次 `build` 重建。
- `x_accel_redirect` 是前置服务器（nginx）概念，只对 local 驱动生效；s3 驱动下读路径是 302 预签名 URL。

## 项目功能

**协议与能力**

- [x] 百分比进度条
- [x] 文件类型限制（白名单 + 黑名单 + 按真实内容复核 MIME）
- [x] 文件大小限制（声明大小、增量、末块三次校验）
- [x] 多语言支持（中 / 英）
- [x] 资源分组配置（目录、上限、扩展名各自独立）
- [x] 上传完成事件（前置 / 后置）
- [x] 同步上传 *①*
- [x] 断线续传 *②*
- [x] 文件秒传 *③*
- [x] 自定义中间件 *④*
- [x] 自定义路由
- [x] 宽松模式
- [x] 可选对象存储（S3 兼容）
- [x] 运维命令（`groups` / `build` / `clean`）

*①：同步上传相比异步上传，在上传带宽足够大的情况下速度稍慢，但同步可在上传同时进行文件的拼合，而异步因文件块上传完成的先后顺序不确定，需要在所有文件块都完成时才能拼合，将会导致异步上传在接近完成时需等待较长时间。同步上传每次只有一个文件块在上传，在单位时间内占用服务器的内存较少，相比异步方式可支持更多人同时上传。*

*②：断线续传和断点续传不同，断线续传是指遇到断网或无线网络不稳定时，在不关闭页面的情况下，上传组件会定时自动重试，一旦网络恢复，文件会从未上传成功的那个文件块开始继续上传。断线续传在刷新页面或关闭后重开是无法续传的，之前上传的部分已成为无效文件。*

*③：文件秒传需服务端 Redis 和客户端浏览器支持（FileReader、File.slice()），两者缺一则秒传功能无法生效。默认关闭，需在配置中开启。*

*④：Rust 版不做中间件注册表 —— 宿主直接用自己的中间件机制（Axum 的 `layer`、Actix 的 `wrap`…），路由路径由配置的 `route_*` 给出。*

**工程特性**

- **默认 feature 零第三方依赖**：MD5（RFC 1321 向量锚定）、JSON 输出、769 条 MIME 表与魔数探测、目录寻址全部内置；Redis 客户端与 S3 传输都以 trait 注入。
- **同步内核**：`cargo test` 不需要运行时。大文件末块要算整份 md5，在意 worker 占用的宿主把调用放进 `tokio::task::spawn_blocking` 即可。
- **没有全局状态**：分组快照作为参数逐请求传下去，常驻进程下也不会串组，不需要锁。
- **内存不装整个文件**：分块逐块追加；末块按 64KB 缓冲流式算 md5；本地下发是流式响应。

**支持的框架**

内核（分块、续传、秒传、校验、寻址）与宿主框架解耦，同一份包在下列宿主下可用，**每个都有真跑完整上传链路的端到端测试**兜底：

| 宿主 | crate | 接入方式 | 端到端测试 |
|---|---|---|---|
| **原生 Rust（无框架）** | — | `Guard` 请求守卫：四个入口 + 一张路由判定表 | `tests/guard.rs` |
| Axum | axum 0.8 | `integrations::axum::routes(runtime)` 返回 `Router` | `tests/integrations/axum.rs` |
| Actix Web | actix-web 4 | `integrations::actix::routes(runtime)` 返回 `web::Scope`，挂进 `App` | `tests/integrations/actix.rs` |
| Rocket | rocket 0.5 | `integrations::rocket::mount(rocket, runtime)` 返回挂了四条路由的 `Rocket` | `tests/integrations/rocket.rs` |
| Poem | poem 3 | `integrations::poem::routes(runtime)` 返回 `Route` | `tests/integrations/poem.rs` |
| Salvo | salvo 1 | `integrations::salvo::routes(runtime)` 返回 `Router` | `tests/integrations/salvo.rs` |
| Warp | warp 0.4 | `integrations::warp::routes(runtime)` 返回 `Filter` | `tests/integrations/warp.rs` |
| bee-rust | bee_router 1 | `integrations::bee_rust::routes(runtime)`（HTTP 层即 axum） | `tests/integrations/bee_rust.rs` |
| e-cat | ecat 4 | `integrations::ecat::routes(runtime)`（HTTP 层即 axum） | `tests/integrations/ecat.rs` |

## 项目目录

```text
aetherupload-rust/
├── src/
│   ├── lib.rs                    crate 文档与再导出
│   ├── runtime.rs                运行时绑定：配置 + 存储 / 秒传 / 事件 / MIME 探测器的注入点
│   ├── config.rs                 配置结构 + 分组快照
│   ├── controller/
│   │   ├── upload.rs             preprocess / save_chunk：上传用例（协议与安全语义）
│   │   └── resource.rs           display / download：三条读路径 + 内联黑名单 + 问题响应
│   ├── guard.rs                  原生 Rust 入口：Guard 请求守卫 + 路由判定表
│   ├── form.rs                   表单载体（multipart 解析的产物 → 内核入参）
│   ├── partial.rs                分块文件本体：路径、追加、改名、大小与类型校验
│   ├── header.rs                 断点状态文件：只存一个 chunkIndex
│   ├── resource.rs               成品文件对象（上传完成事件的参数）
│   ├── saved_path.rs             saved_path 三段式无状态寻址
│   ├── instant.rs                秒传索引：InstantStore trait + 键格式 + 内存实现
│   ├── storage/                  存储驱动：Storage trait + local（成品落地与读取）+ s3 + sigv4
│   ├── mime.rs                   MIME 表（769 条）+ 魔数内容探测器
│   ├── md5.rs                    手写 MD5（RFC 1321 测试向量锚定）
│   ├── json.rs                   上传结果（snake_case）与问题响应的 JSON 输出
│   ├── i18n.rs                   消息目录（中 / 英）：上传结果与问题的本地化文案
│   ├── error.rs                  错误类型（对外只暴露「已知错误」）
│   ├── events.rs                 上传完成事件（EventSink trait）
│   ├── util.rs                   路径安全、临时名、下载名消毒、链接
│   ├── console.rs                运维命令：groups / build / clean
│   ├── assets.rs                 前端脚本与示例页（include_str! 内嵌）
│   ├── pet.rs                    项目宠物「以太兽」的 ASCII 与 SVG
│   ├── integrations/             八个框架适配（feature 门控，只做接线）
│   └── bin/aetherupload/         运维 CLI（内含一个零依赖 RESP 客户端）
├── assets/                       前端脚本：aetherupload-all.js（含 zepto + spark-md5）+ 示例页
├── examples/                     快速开始（Axum + 示例页）
├── tests/                        内核单测 + 协议用例 + 随机回环 + 并发竞态 + 原生 Guard + 八框架端到端 + S3
└── docs/
    ├── pet.svg                   项目宠物形象
    ├── architecture.svg          架构设计图
    ├── design.svg                功能设计图
    ├── request-cycle.svg         请求周期图
    ├── upload-lifecycle.svg      上传生命周期图
    └── i18n/                     英文 README 与英文图
```

## 架构设计

<img src="https://raw.githubusercontent.com/erikwang2013/aetherupload-rust/main/docs/architecture.svg" alt="AetherUpload-Rust 架构图">

**四层单向依赖**，上层依赖下层，反向不成立：

| 层 | 职责 | 位置 |
|----|------|------|
| 框架适配层 | 只做接线：注册路由、解析表单（urlencoded / multipart）、映射响应 | `src/integrations/` + `src/guard.rs` |
| 用例层 | 两个入口：上传（预处理 + 分块）与读取（展示 + 下载） | `src/controller/` |
| 领域层 | 分块文件、断点、成品、寻址、MIME、配置快照 | `src/{partial,header,resource,saved_path,mime,config}.rs` |
| 端口层 | 存储 / 秒传 / 事件 / MIME 探测器四个 trait 与默认实现 | `src/{storage,instant,events,mime}.rs` |

内核**不认识任何框架**：适配层的每个文件都只有「取参数 → 调内核 → 拼响应」三件事。

## 功能设计

<img src="https://raw.githubusercontent.com/erikwang2013/aetherupload-rust/main/docs/design.svg" alt="AetherUpload-Rust 功能设计">

- **磁盘上永远只有三类文件**：`*.part`（分块）、`_header/<临时名>`（断点，只存一个 chunkIndex）、`<md5>.<ext>`（成品）。没有数据库表，没有元数据文件。
- **无状态寻址**：客户端拿到 `saved_path`（`分组_子目录_文件名`）原样回传，服务端拆三段即可定位，不需要记「谁传了什么」。
- **秒传索引可选 + 每条记录独立 TTL**：不接 Redis 的站点照样能上传（只是秒传失效）；接了 Redis 的站点，每条记录 `SETEX` 各自过期，既不共享过期时间，也不会因为持续上传而无限膨胀。
- **一致性交给运维命令**：`build`（按磁盘现状重建秒传索引）与 `clean`（按 mtime 回收临时文件）各跑一条 cron，比在请求路径上加锁便宜得多。
- **写路径同步、内存可控**：追加是 `append` 语义的顺序写，末块校验后改名落盘；整个过程不把整份文件读进内存。

## 请求周期

<img src="https://raw.githubusercontent.com/erikwang2013/aetherupload-rust/main/docs/request-cycle.svg" alt="AetherUpload-Rust 请求周期">

四条路由，两种响应形态：

| 路由 | 方法 | 入口 | 响应 |
|---|---|---|---|
| `route_preprocess`（默认 `/aetherupload/preprocess`） | POST | `UploadController::preprocess` | 上传结果：`chunk_size` / `resource_temp_base_name` / `group_sub_dir` / `resource_ext` / `saved_path` |
| `route_uploading`（默认 `/aetherupload/uploading`） | POST | `UploadController::save_chunk` | 上传结果：`saved_path`（末块或秒传命中时非空） |
| `route_display`（默认 `/aetherupload/display/{saved_path}`） | GET | `ResourceController::display` | 文件本体 / 302 预签名 / X-Accel-Redirect |
| `route_download`（默认 `/aetherupload/download/{saved_path}/{new_name}`） | GET | `ResourceController::download` | 同上，且强制附件 |

上传接口成功时返回 snake_case 的**上传结果**（HTTP 200），失败时返回 RFC 9457 **问题响应**（真实状态码 + 稳定 `code`）—— 完整字段与状态码 × code 映射见下节[协议（2.0）](#协议20)。读路径的失败（404 / 400）同样是问题响应。

`route_preprocess` 的表单编码两种都收：**multipart**（库里自带的 `aetherupload-all.js` 发它，与 `uploadChunk` 同一种形态）与 **urlencoded**（第三方客户端也常见）—— 解出来的字段名一样，重名取最后一个。`route_uploading` 一定带文件字段，只收 multipart。

## 协议（2.0）

完整规范（含全部 code 与边界语义）见 [docs/protocol.md](docs/protocol.md)（英文版：[docs/i18n/protocol.en.md](docs/i18n/protocol.en.md)）。

**端点**：路径与配置项不变，请求字段名本就是 snake_case，保持不变。

| # | 方法 + 路径 | 请求 |
|---|---|---|
| 1 | `POST {route_preprocess}` | 表单（urlencoded 或 multipart 都收）：`resource_name`、`resource_size`、`resource_hash?`、`group`、`locale?` |
| 2 | `POST {route_uploading}` | multipart：`resource_chunk`（文件）、`chunk_total`、`chunk_index`、`resource_temp_basename`、`resource_ext`、`group_subdir`、`group`、`resource_hash?`、`locale?` |
| 3 | `GET {route_display}/{saved_path}` | 无体 |
| 4 | `GET {route_download}/{saved_path}/{new_name}` | 无体 |

**上传结果**：HTTP 200 + `application/json`，字段 snake_case，没有 `error` 字段。

```text
preprocess → {"chunk_size":1000000,"resource_temp_base_name":"34c0fbcc4b7b1258",
              "group_sub_dir":"202610","resource_ext":"txt","saved_path":""}
save_chunk → {"saved_path":""}                          // 中间块：还没完成
             {"saved_path":"file_202610_<md5>.txt"}     // 末块落盘 / 秒传命中
```

**问题响应**：失败一律 RFC 9457 `application/problem+json`，HTTP 状态码就是真实结果，不再兜底成 200。

```json
{"type":"about:blank","title":"分块序号不连续，期望第 5 块","status":409,"code":"chunk_out_of_order","expected_index":5}
```

`title` 按请求里的 `locale`（缺省 `en`）本地化；`code` 稳定、snake_case、可被程序判断，新增失败场景就新增 code。

| 场景 | HTTP | code |
|---|---|---|
| 参数缺失 / 非法（name、size、group、chunk_total、chunk_index、temp_basename、ext、subdir…） | 400 | `invalid_parameter` |
| 请求体无法解析 / 缺 `Content-Type`（**适配层判定**） | 400 | `invalid_request_body` |
| 路径在、方法不对（**适配层兜底**，warp 无路由表时） | 405 | `method_not_allowed` |
| 分组未配置，或名字含下划线（**上传端点**） | 400 | `invalid_group` |
| 未预处理 / 临时资源已不存在（`.part` 与断点都没了） | 409 | `upload_not_prepared` |
| 分块序号不连续（既不是 `last+1`，也不是合法末块） | 409 | `chunk_out_of_order`＋扩成员 `expected_index` |
| 累计写入超过分组上限 `resource_maxsize`（0 不限），或单块超过 `chunk_size` | 413 | `payload_too_large` |
| 末块整份 md5 与声明不符（`lax_mode=false`） | 422 | `hash_mismatch` |
| 扩展名 / MIME 不在允许集 | 415 | `unsupported_media_type` |
| 磁盘 / IO / 索引等内部失败 | 500 | `internal_error` |
| display / download 找不到文件，或 `saved_path` 指向未配置的分组 | 404 | `resource_not_found` |
| display / download 的 `saved_path` / `new_name` 非法 | 400 | `invalid_parameter` |
| 秒传索引不可用 / 未命中 | —— 不算失败：按未命中继续，绝不报错 | —— |

检查顺序：参数与分组（分组相关参数 —— 扩展名安全、大小上限、hash 格式 —— 在分组落地后校验）→ 临时资源 → 序号 → 大小 → 末块（MIME → md5）。重发**服务端尚未收到的那一块**（`index == last+1`）幂等接受；重发**已落盘**的块返回 409 `chunk_out_of_order`。display / download 的失败也是问题响应，成功路径（文件本体 / 302 / X-Accel-Redirect）不变。

**前端脚本与示例页**

- `assets/aetherupload-all.js` 的 `preprocess` 与 `uploadChunk` 都发 **multipart**（`FormData` + `processData` / `contentType: false`）；
- 成功读 snake_case：`rst.saved_path` / `rst.chunk_size` / `rst.resource_temp_base_name` / `rst.group_sub_dir` / `rst.resource_ext`；
- 失败解析 problem+json，把 `title` 显示给用户：`4xx` 是硬失败（不再重试），`5xx` / 网络错误沿用现有重试语义；
- `chunk_out_of_order` 特判：`expected_index > 本块序号` → 该块其实已落，静默推进；`expected_index == 本块` → 重发本块；`expected_index < 本块` → 服务端状态已丢，从最近可续处失败退出（显示 `title`）；
- 示例页的 `#aetherupload-wrapper` 容器契约不变。

## 上传生命周期

<img src="https://raw.githubusercontent.com/erikwang2013/aetherupload-rust/main/docs/upload-lifecycle.svg" alt="AetherUpload-Rust 上传生命周期">

主路径只有四步：**预处理 → 分块（循环）→ 最后一块校验 → 落盘**。

1. **预处理**（`preprocess`）：校验参数与分组 → 生成临时名与子目录 → 秒传判定（命中直接返回 `saved_path`，一个分块都不用传）→ 建空的 `.part`，把 `chunkIndex=0` 写进 `_header`。
2. **分块**（`save_chunk`，循环）：每块的顺序固定为「校验 → 追加 → 回写 chunkIndex」。重发服务端尚未收到的那一块（`index == last+1`）幂等接受；重发已落盘的块或序号跳变返回 409 `chunk_out_of_order`，都不会清理 `.part` 与 header，所以弱网下客户端可以持续重试直到补上缺的那一块。
3. **最后一块**：校验整份大小 → 按真实内容复核 MIME → 触发「上传完成前」事件 → 流式重算整份 md5 → 与客户端声明的 hash 比对（`lax_mode` 关闭时），不一致整份丢弃（422 `hash_mismatch`）。
4. **落盘**：改名成 `<md5>.<ext>`（同 hash 已存在则去重丢弃本次临时文件）→ 写秒传索引 → 删断点文件 → 触发「上传完成」事件。

真正会清理已拼好进度的只有两种情况：末块校验不通过（整份丢弃），以及页面关闭后由 `clean` 按 mtime 回收。

## 安装

```bash
cargo add aetherupload-rust                  # 默认 feature：零第三方依赖的内核
cargo add aetherupload-rust --features axum  # 需要哪个宿主就开哪个 feature
```

feature 一览：`axum` / `actix` / `rocket` / `poem` / `salvo` / `warp` / `bee-rust` / `ecat`（框架接线）、`s3`（S3 兼容存储）。

**MSRV**：默认 feature（零依赖内核）为 Rust 1.89；全部 feature（框架适配层）为 Rust 1.94。

**通用两步**（无论哪个宿主）：

1. **建存储目录**：`aetherupload groups`（或库 API `console::list_groups`）创建根目录、`_header` 与各分组目录。**不建就一定失败**。
2. **挂路由**：把四条路由挂进宿主应用（见下）。

## 配置结构

配置是 Rust 结构体（字段名与 1.x 一致，配置不属于协议 2.0 的改动面）：

```rust
use std::collections::BTreeMap;
use aetherupload::config::{Config, GroupConfig, SubdirRule};

let mut config = Config::default();          // 默认配置

config.root_dir = "storage/app/aetherupload".into();  // 上传根目录（相对项目根）
config.chunk_size = 1_000_000;               // 分块大小（字节），建议 1MB～4MB
config.resource_subdir_rule = SubdirRule::Month;      // year / month / date / const
config.instant_completion = false;           // 秒传开关（需要 Redis 与浏览器支持）
config.lax_mode = false;                     // 宽松模式：跳过 hash 计算与完整性校验
config.x_accel_redirect = false;             // 交给 nginx 直发文件

// 分组：group_dir 是磁盘目录名，resource_maxsize 为 0 表示不限（声明大小为 0 仍会被拒）
config.groups.insert("video".into(), GroupConfig {
    group_dir: "video".into(),
    resource_maxsize: 0,
    resource_extensions: vec!["mp4".into(), "mov".into()],
    event_before_upload_complete: false,
    event_upload_complete: false,
});
```

四条路由路径（前端要同步用 `setXxxRoute()` 改）：`route_preprocess`、`route_uploading`、`route_display`、`route_download`，默认分别是 `/aetherupload/{preprocess,uploading,display,download}`。

## 原生用法（Guard）

不依赖任何框架：手写服务器（hyper / tiny-http / 自研 TCP 服务，或尚未适配的框架）用 `Guard` 接线即可 —— 八个框架适配器内部做的也是这四件事，区别只在于参数从哪个框架的请求对象里取出来。

```rust
use std::sync::Arc;

use aetherupload::{Config, FormData, Guard, GuardRoute, Runtime};

let runtime = Arc::new(Runtime::new(Config::default(), ".")?);

// 接线期构造一次，之后每请求克隆（两次原子计数）
let guard = Guard::new(runtime);

// 手写服务器拿到「方法 + 路径 + 表单」后：
match guard.routes().classify(method, path) {
    Some(GuardRoute::Preprocess) => {
        let json = guard.preprocess(&form);        // JsonBody：200 + JSON，body 直接回给前端
        respond(json.status, json.content_type, json.body)
    }
    Some(GuardRoute::Uploading) => {
        let json = guard.save_chunk(&form);        // 分块本体放在表单字段 resource_chunk
        respond(json.status, json.content_type, json.body)
    }
    Some(GuardRoute::Display { saved_path }) => {
        serve(guard.display(&saved_path))          // ResourceResponse：状态码 + headers() + 文件路径
    }
    Some(GuardRoute::Download { saved_path, new_name }) => {
        serve(guard.download(&saved_path, &new_name))
    }
    None => respond(404, "text/plain", "not found"),
}
```

表单字段用 `FormData::from_pairs(...)`（文本字段）+ `push_file("resource_chunk", ChunkBody::Bytes(..))` 组装 —— 重名取最后一个。若自己的服务器只拿到 `application/x-www-form-urlencoded` 的原始串（`preprocess` 两种编码都收），直接喂 `FormData::from_urlencoded(...)`，不必自己解 percent 编码。

`ResourceResponse` 的三种形态（`Redirect` / `AccelRedirect` / `ServeFile`）各自带好 `status()` 与 `headers()`；`ServeFile` 的附件名在 `download_name` 里，附件头用 `aetherupload::controller::attachment_disposition(name)` 生成（八个适配器也是这么做的）—— 完整示例见 `tests/guard.rs` 里的 `resource_response_to_http()`。

## Axum

```rust
use std::sync::Arc;
use aetherupload::{Config, Runtime};

let runtime = Arc::new(Runtime::new(Config::default(), ".")?);

// 四条路由（预处理 / 分块 / 展示 / 下载）一次挂好
let app = aetherupload::integrations::axum::routes(runtime.clone());

// 需要给上传路由加权限控制时，直接用自己的 layer
// let app = app.layer(middleware::from_fn(auth));
let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await?;
axum::serve(listener, app).await?;
```

其余七个宿主同理，接入点见上面的[支持的框架](#支持的框架)表：Actix Web 用 `routes()` 拿 `web::Scope`、Rocket 用 `mount(rocket, runtime)`、Poem 拿 `Route`、Salvo 拿 `Router`（`hoop` 注入 Runtime）、Warp 拿 `Filter`、bee-rust 与 e-cat 复用 axum 的 `Router`。仓库里 `examples/quickstart.rs` 是可直接跑起来的 Axum 示例（含示例页与前端脚本）。

## 运维命令

```bash
cargo run --bin aetherupload -- groups                  # 建根目录、_header 与各分组目录
cargo run --bin aetherupload -- build --redis redis://127.0.0.1:6379/0   # 按磁盘重建秒传索引
cargo run --bin aetherupload -- clean 2                 # 清理 2 天前的临时文件（_header 与 *.part）
cargo run --bin aetherupload -- pet                     # 打印项目宠物
```

自定义配置的宿主请直接调用库 API（把自家 `Config` 传进去）：

```rust
use aetherupload::console;

let mut say = |line: &str| println!("{line}");
let code = console::list_groups(&runtime, &mut say);           // 0 = 成功
let code = console::build_redis_hashes(&runtime, &mut say);    // 需要接了 InstantStore
let code = console::clean_up_directory(&runtime, &mut say, 2); // 2 天前
```

建议的 cron：

```cron
0 0 * * * /路径/aetherupload clean 1
0 0 * * * /路径/aetherupload build --redis redis://127.0.0.1:6379/0
```

## 秒传（可选）

秒传索引以 trait 注入 —— 本 crate **不依赖任何 Redis 客户端**：

```rust
use std::sync::Arc;
use aetherupload::instant::InstantStore;

struct MyRedis(/* 你的客户端 */);

impl InstantStore for MyRedis {
    fn get(&self, key: &str) -> aetherupload::Result<Option<String>> { /* GET */ Ok(None) }
    fn set_ex(&self, key: &str, value: &str, ttl_seconds: u64) -> aetherupload::Result<()> { /* SETEX */ Ok(()) }
    fn del(&self, key: &str) -> aetherupload::Result<()> { /* DEL，幂等 */ Ok(()) }
}

let runtime = runtime.with_instant(Arc::new(MyRedis(/* ... */)));
```

- 键格式：`aetherupload:resource:<分组>_<hash>`，每条独立 TTL（默认 7 天，`resource_redis_expire` 可改）。
- 更早部署写入的单 hash 旧键 `aetherupload_resource`：Redis 里仍有它时，声明了 `supports_legacy_fallback` 的 store 会回退读取。
- 该能力位默认 `false`：没声明就不发那次注定为空的往返，未命中只花一次 `GET`；声明了的实现（仓库 CLI 里的 RESP 客户端）行为与不带能力位时一字不差。
- 没接 Redis 却开了 `instant_completion` 时**会报错**，而不是让秒传静默失效。
- 测试与示例可以用内置的 `MemoryInstantStore`。

## 可选对象存储（S3 兼容）

成品默认落本地磁盘；把 `storage.driver` 改成 `s3` 即可切换：

```rust
use aetherupload::config::{PayloadSigning, S3Config, StorageConfig, StorageDriver};

config.storage = StorageConfig {
    driver: StorageDriver::S3,
    s3: S3Config {
        endpoint: "".into(),            // 留空 = AWS 默认（按 region 推导）；自托管填自家端点
        region: "us-east-1".into(),
        bucket: "my-bucket".into(),
        access_key: "".into(),
        secret_key: "".into(),
        path_style: true,               // MinIO / Ceph 等自托管必须 true
        prefix: "uploads".into(),       // 对象键前缀（可空）
        multipart_threshold: 104_857_600,
        payload_signing: PayloadSigning::Hash,  // 华为云 OBS 等只接受 unsigned 的填 Unsigned
    },
};
```

- **读路径**：`display` / `download` 返回 302 到预签名 URL，`Content-Disposition` 与内联黑名单（svg 强制转附件）语义照常保留。
- **保持本地语义**：分块暂存、`groups` / `build` / `clean` 仍作用于本地文件；`x_accel_redirect` 只对 local 驱动生效。
- **HTTP 传输以 trait 注入**：与秒传同一取向，本 crate 不捆绑 HTTP 客户端，宿主用 `reqwest` / `ureq` / `curl` 包一层即可（`HttpBody::{Empty, Bytes, File}`，`File` 用于大文件的流式上传）：

```rust
use std::sync::Arc;
use aetherupload::{HttpRequest, HttpResponse, HttpTransport, S3Config, S3Storage};

struct MyTransport(/* 你的 HTTP 客户端 */);

impl HttpTransport for MyTransport {
    fn send(&self, request: HttpRequest) -> aetherupload::Result<HttpResponse> {
        // 网络异常返回 Err（会触发重试）；非 2xx 按状态码原样返回，不算 Err
        todo!("把你的客户端接进来")
    }
}

let storage = S3Storage::new(S3Config { /* … */ , ..Default::default() }, ".")?
    .with_transport(Arc::new(MyTransport(/* … */)));

let runtime = runtime.with_storage(Arc::new(storage));
```

## 安全性

上传前用白名单 + 黑名单过滤扩展名，上传后按**真实内容**（魔数探测器）复核 MIME —— 白名单直接限制保存扩展名，黑名单默认屏蔽常见的可执行文件扩展名；白名单为空时另有可执行扩展名的硬拒列表兜底。客户端提交的路径分量（`group_subdir` / `resource_temp_basename` / `resource_ext`）一律过安全字符集校验，`saved_path` 解码后逐段校验 —— 目录穿越进不来。可内联渲染的扩展名（svg / html / js / …）在下发时强制转附件并带 `X-Content-Type-Options: nosniff`。

虽然做了诸多安全工作，但恶意文件上传是防不胜防的，建议正确设置上传目录权限，确保相关程序对资源文件没有执行权限。

依赖安全：`cargo audit` 无已知漏洞；仅启用 `bee-rust` feature 时，其间接依赖链 `bee_router → bee_template → tera → chrono / chrono-tz / chrono-tz-build` 会报 3 条「停止维护」告警（RUSTSEC-2026-0543 / -0555 / -0559，上游无修复版）。不启用 `bee-rust` 时没有告警。

## 行为约束

- **不实现 HTTP Range** —— 断点下载 / 视频拖动请开 `x_accel_redirect` 交给前置服务器，或由宿主自行处理；
- **同一临时名的分块写入以排他锁串行化** —— 同一份上传的并发写不会交错；
- **末块按真实内容的魔数复核类型**，不只信扩展名（`MimeDetector` trait 可替换）；
- **子目录按 UTC 月份命名**；临时名用系统 CSPRNG 生成。

## 从 1.x 迁移

- **请求不变**：四条路由、路径配置项、请求字段名与表单编码（urlencoded / multipart 都收）都不动。
- **响应字段重命名**（camelCase → snake_case）：见下表。

| 1.x | 2.0 |
|---|---|
| `chunkSize` | `chunk_size` |
| `resourceTempBaseName` | `resource_temp_base_name` |
| `groupSubDir` | `group_sub_dir` |
| `resourceExt` | `resource_ext` |
| `savedPath` | `saved_path` |

- **失败形态**：1.x 上传接口一律 HTTP 200 + `error` 字段；2.0 改为真实 HTTP 状态码 + RFC 9457 问题响应（`application/problem+json`，带稳定 `code`），`error` 字段不再存在；读路径的 404 纯文本（`display fail` / `download fail`）同样变成问题响应。
- **行为变更（唯一一处）**：`chunk_out_of_order`。1.x 对分块序号不连续静默接受（返回 200 空 `saved_path`）；2.0 返回 `409` + `code` + `expected_index`。
- **自带前端脚本已同步**：`assets/aetherupload-all.js` 与示例页已按 2.0 更新（读 snake_case、解析 problem+json、特判 409），升级后直接可用；第三方客户端按本节的表与失败形态调整即可。
- **升级不用迁数据**：磁盘布局（`<root>/storage/app/aetherupload/{file/<子目录>/<md5>.<ext>, _header/<临时名>, *.part}`）与 `saved_path` 形态（`分组_子目录_文件名`）不变，替换版本即可，存量成品与断点继续可用。

### Rust API 变更

| 1.x | 2.0 |
|---|---|
| `UploadController::preprocess` / `save_chunk` 返回「恒 200 的响应结构」（含 `error` 字段） | 返回 `Result<PreprocessOk, Problem>` / `Result<SaveChunkOk, Problem>` |
| `ResourceResponse::NotFound(String)`（纯文本） | `ResourceResponse::Problem(Problem)`（400 / 404 / 500 问题响应） |
| `Guard::preprocess` / `save_chunk` 返回恒 200 的 `JsonBody` | `JsonBody` 带真实 `status` 与 `content_type` |
| `Problem` 无处可取 | `aetherupload::json::Problem` 与 crate 根 `aetherupload::Problem` 均可用；带 `status()` / `content_type()` / `to_json()` |
| warp：`routes()` 的 `Error = Rejection` | `Error = Infallible`（宿主不再需要处理拒绝） |

## 项目宠物

以太兽住在每一次上传里 —— 箭头朝上，进度条还没满，飞来的分块还差一块。断在半路也没关系：`.part` 与 `chunkIndex` 还在，接上就是。

```text
            ▲
            │              以太兽 · Aether Beast
        .-~~~-.
      .'  ● ●  '.          头顶箭头 = 整份文件（向上）
     /    ‿‿‿    \         腹部进度条 = 已追加的分块
    (  ▓▓▓▓░░░░░  )        浅色段 = 还没到的那几块
     '.__.___.__.'    ▣    右侧方块 = 正飞来的下一个分块
```

形象文件在 `docs/pet.svg`，ASCII 版与 SVG 都以常量形式打进库里（`aetherupload::pet`）—— 示例页的 favicon 与标题图标、四张架构图里的吉祥物、CLI 的 `aetherupload pet` 用的都是同一份形象。


<!-- pet-expressions:start -->
## 项目宠物表情形态 · 以太兽

<table align="center">
<tr><td align="center"><img src="docs/pet-expressions/smile.svg" width="88" alt="笑"><br><b>笑</b><br><code>:emoji-smile:</code></td><td align="center"><img src="docs/pet-expressions/joy.svg" width="88" alt="欢乐"><br><b>欢乐</b><br><code>:emoji-joy:</code></td><td align="center"><img src="docs/pet-expressions/cry.svg" width="88" alt="哭"><br><b>哭</b><br><code>:emoji-cry:</code></td><td align="center"><img src="docs/pet-expressions/depressed.svg" width="88" alt="沮丧"><br><b>沮丧</b><br><code>:emoji-depressed:</code></td><td align="center"><img src="docs/pet-expressions/terrified.svg" width="88" alt="惊恐"><br><b>惊恐</b><br><code>:emoji-terrified:</code></td><td align="center"><img src="docs/pet-expressions/angry.svg" width="88" alt="愤怒"><br><b>愤怒</b><br><code>:emoji-angry:</code></td></tr>
<tr><td align="center"><img src="docs/pet-expressions/coquettish.svg" width="88" alt="撒娇"><br><b>撒娇</b><br><code>:emoji-coquettish:</code></td><td align="center"><img src="docs/pet-expressions/cute.svg" width="88" alt="卖萌"><br><b>卖萌</b><br><code>:emoji-cute:</code></td><td align="center"><img src="docs/pet-expressions/pleasing.svg" width="88" alt="讨好"><br><b>讨好</b><br><code>:emoji-pleasing:</code></td><td align="center"><img src="docs/pet-expressions/knocking.svg" width="88" alt="敲打"><br><b>敲打</b><br><code>:emoji-knocking:</code></td><td align="center"><img src="docs/pet-expressions/facepalm.svg" width="88" alt="捂脸"><br><b>捂脸</b><br><code>:emoji-facepalm:</code></td><td align="center"><img src="docs/pet-expressions/tongue.svg" width="88" alt="吐舌头"><br><b>吐舌头</b><br><code>:emoji-tongue:</code></td></tr>
</table>

> 12 种彩色动态形态：笑 / 欢乐 / 哭 / 沮丧 / 惊恐 / 愤怒 / 撒娇 / 卖萌 / 讨好 / 敲打 / 捂脸 / 吐舌头。每个 SVG 自带表情、情绪特效与整体动效，并遵循 `prefers-reduced-motion`。
<!-- pet-expressions:end -->

<!-- assets-license:start -->
## 视觉资产授权 / Visual Assets License

本项目的项目宠物、图片、图标、表情（包括 `docs/pet-expressions/` 等目录下的
SVG / PNG）**不是开源资产**，版权归作者所有。未经书面许可不得复制、修改、再分发或
用于商业用途；商业使用需取得商业授权，联系 **erik@erik.xyz**。详见
[ASSETS-LICENSE.md](ASSETS-LICENSE.md)。

> 代码部分仍遵循仓库原有 `LICENSE`；第三方素材（如明确标注的 Go Gopher 等）仍遵循其原许可证。
<!-- assets-license:end -->


## 开源不易，欢迎支持 / Open Source is Not Easy, Your Support is Welcome

<p>
  <img src="https://raw.githubusercontent.com/erikwang2013/aetherupload-rust/main/docs/weixinpay.png" alt="微信赞赏" width="200" />
  <img src="https://raw.githubusercontent.com/erikwang2013/aetherupload-rust/main/docs/alipay.png" alt="支付宝赞赏" width="200" />
</p>

## 版权

© 2026 erik · <https://erik.xyz>

## License

[MIT](./LICENSE)
