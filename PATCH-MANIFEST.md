# 外置补丁功能、适配与回归清单 / External patch and regression manifest

**极简维护 · 能力解锁 · 性能调优 / Minimal Maintenance · Capability Unlocking · Performance Tuning**

保持 [Thor-Foundation](https://github.com/tobecsw/Thor-Foundation)、[Thor-Tela](https://github.com/tobecsw/Thor-Tela)、[Thor-Studio](https://github.com/tobecsw/Thor-Studio) 原三个项目及 tobecsw 适配归属。原引擎 [sfumato-ai/tela](https://github.com/sfumato-ai/tela)、原 Studio [panxxpan/Tela-H3-Studio](https://github.com/panxxpan/Tela-H3-Studio) 的作者、许可、官方免费声明与原生完整性不变。独立编写部分仍遵守各仓库 NOTICE；不分发厂商库、权重、凭据、私有路径或用户产物。

| 组件 | 原/当前实际版本 | 来源与范围 |
|---|---|---|
| Foundation | v0.1.0 最新稳定，CUDA13.5.1不变 | 5bef0304；CUDA/cuBLAS/cuDNN与便携预检，非驱动升级 |
| Tela | 0.5.24→0.6.1 R3→0.6.2 R4本机生产 | sfumato-ai b714e2419016fe2b7475c354fcfda447cc5d67bd；外置18文件补丁，R3旧17文件 |
| Studio | 0.5.3→0.5.9本机生产 | panxxpan a3651505c37ac86157089c3cf2c24eb6938e0e4b；官方发布ZIP完整性95/95 |

## 功能→补丁→验收→回退（2026-12-30）

| 功能 | 外置补丁/接口 | 适配范围 | 下一次验收与本次实际证据 | 回退/状态 |
|---|---|---|---|---|
| SM110a 与公共库 | Thor-Tela `tela/thor.patch`, Foundation preflight | Tela 0.6.1, CUDA13.5.1 | doctor ABI5/CC110/kernel image true；Foundation编译链接检查通过 | 旧签名引擎；不替换OEM驱动/共享底座 |
| DRIVE独立GPU账本、内存保护 | capacity/heap外置补丁、配套launcher精确引擎SHA门禁；Foundation资源策略 | R3特定已验二进制 | 45GiB物理、36/38/40/45逻辑短测，40/45长测；2500MiB普通RAM/无swap/双锁；生产56帧最低2620MiB | 40日常；45可选已实测，不扩大物理池；未验任意高清 |
| DiT 全驻留/INT8/Graph | 原H3外置算法适配与原生调度 | 0.6.1 R3 | 真生产日志 resident=50/50、streamed_blocks=0/50、CUDA Graph ON；解码音视频SHA与旧版完全一致，56帧44.27s | 同样配方旧0.5.24对照；不宣传未测加速 |
| 跨任务缓存、正确释放 | 原生 NVFP4 packed cache；oneshot audio decoder释放 | 0.6.1 R3 | 真实同模型/mtime/header/同卷缓存零复制；生产任务结束GPU全部释放；不等于跨任务GPU常驻serve | 冷缓存预检空间；不覆盖权重、不禁OOM保护，不把cache分发为模型 |
| Pico/媒体互斥 | 外置GPU和pipeline锁，原手动切换，Pico是独立消费者 | 当前本机原Pico，非三个项目之一 | 实际临停、23040页归还、任务后原Pico健康恢复，THOR四槽保留 | 禁止自动切LLM、跨任务抢载；不把本地私有Pico控制归为公开repo新功能 |
| 手动引擎升级和回退 | Studio外置signed engine channel + 配套 launcher | 0.5.24→0.6.1 R3 | 本机真实签名按钮、SHA、doctor、旧版本回退再升级均通过 | 旧客户端先更新配套外置launcher；未验证旧客户端直接升级；R3专用tag，旧数字客户端不识别；新版真实签名/包/launcher离线回归通过 |
| Studio升级和回退 | 原生ZIP白名单/依赖门禁/外置supervisor，临时预检继承可信launcher | 0.5.3→0.5.9 | 本机实际手动更新；真实旧ZIP隔离原生rollback按钮78项及supervised restart回0.5.3完整性通过 | 不在生产反复降级；原官方备份保留 |
| 标识、原功能、输出 | 外置 extension/features/runtime_hooks，原生UI完整性/产物管理与独立设备Dashboard | 0.5.9 | 实际官方作者/免费声明、tobecsw脚本服务200、原配置和输出目录链接一致；本机私有Dashboard/背景/透明度文件不变 | 原外置适配及原用户数据；不声称公开repo包含私有Dashboard |
| 新安装和既有用户 | 三repo原部署/外置bridge、独立Tela runtime、明确版本和签名 | Foundation稳定、Tela R3、Studio0.5.9 | 本机实装升级已验；无GPU隔离全新目录从真实新版ZIP/paired portable启动验收通过，旧launcher拒绝且40GiB默认/完整性/品牌通过。第二裸机实渲染未测 | 禁止后台自动发布/自动升级，签名/发布需明确批准 |

Historical paired releases: [Thor-Tela 0.6.1 R3](https://github.com/tobecsw/Thor-Tela/releases/tag/v0.6.1-r3) and [Thor-Studio 0.5.9 R3](https://github.com/tobecsw/Thor-Studio/releases/tag/v0.5.9-r3). Existing users must manually update the external adapter and paired launcher before manually checking the signed engine channel. New users should follow the Foundation setup guide and the exact signed release pair; first-run cache/spill space is required. The public adapter should fail closed for an incompatible R3 launcher. A second bare-device acceptance or cross-request GPU-resident media server has not been demonstrated.

## 历次外置适配沿革 / Revisions and retained evidence

| 修订 | 真实功能与范围 | 验收和状态 | 后续回归 / 回退 |
|---|---|---|---|
| 原始适配与 0.5.24 基线 | SM110a 架构/硬件门禁；外置 CMake 工具链、cuBLASLt INT8、cuDNN SDPA、DiT gate/epilogue、条件启用 NVFP4 文本；合成媒体任务双锁和安全目录；原生 Studio 的外置桥 | 已有正式 0.5.24 签名与 Studio 0.5.3 生产基线；保留旧标签、补丁和真实实现，未把各项实验标为生产 | 后续发行做完整原版树重放、ABI5/CC110、匹配 recipe/音视频与手动切换/回退 |
| 0.6.1 R1 | 初次上游 0.6.1 适配与 DRIVE 物理/逻辑 GPU 分账候选（capacity/heap） | 隔离构建 SHA 8319b9c7…，29 项模拟 admission 核对；真实 56 帧出现物理 GPU 分配 OOM；未签名、未上线 | 保留失败样本与普通 RAM/物理 CUDA 保护，不启用无界绕过 |
| 0.6.1 R2 | 修正分账与普通 RAM headroom，继续用实际 CUDA/堆约束 | 隔离 SHA 06fc1bcb…，40 GiB/56 帧完成 45.59s，但最低普通 RAM 2470 MiB（低于 2500）；36 GiB 一次 45.61s、2504 MiB；未作为稳定发布 | 与 R3 改善对照；继续验证 audio decoder 一次生命周期及时释放，不把边缘数值当余量 |
| 0.6.1 R3 | 保留 R1/R2 分账、增加 one-shot audio decoder 释放；配套严格引擎/launcher SHA，外置官方 Studio v0.5.9 更新和 rollback launcher 预检 | SHA 4937d5f4…；36/38/40/45GiB 逻辑档位真实验证，40/45 的 56+124 帧同解码 A/V；45 不快，保守日用 40。真实生产 56 帧 44.27s、普通 RAM 2620 MiB、峰值22.902 GiB；新版签名、回退后再次升级均通过。任务内 50/50 DiT 常驻并退出正确释放，跨任务只主张缓存复用 | 保留公开签名 v0.6.1-r3、Studio v0.5.9-r3；原配套适配器为回退，旧 numeric 客户端不误发现专用 tag |
| 0.6.2 R4 已验生产 | 原版官方 v0.6.2 b714e241…，完整 1335 项树；重新适配 18 文件（原 GPU profile 支持判断迁移到 profile_host.cpp），保留 14 个原差异及三处新上游冲突的合并，不退掉上游内存/step-cache/serve v2 功能；保留外置原 CMake/CUDA 13.5.1 与 R3 保护 | 真实源码重放与反向还原、SM110 host capability 纯 CPU 测试通过；完整实际SM110a编译、便携无RPATH ABI5、56帧实际渲染与原生手动生产上线通过；50/50任务内驻留、0流式、Graph ON、峰22.902GiB、普通RAM最低2507MiB，A/V解码SHA与R3一致；新装门禁真实通过。不把原R3矩阵视作0.6.2实测 | R3 完整签名包和旧配套保留；R4 签名与新旧适配门禁已真实验证，旧R3回退指针保留；不开自动升级。新 serve v2 不等同已验跨任务 GPU 常驻 |
| Studio 0.5.9 R4 X99 外置适配 | 显式配置 THOR_X99_LLM_BASE 才允许单一可信 RFC1918 IPv4:8080/v1 无Key；local-resident hidden 别名不附切模控制头，显式模型必须 resident-only；剥离凭据、禁代理/重定向；文本不能处理图像 | 管理设备真实 GUI 拉取 3 个模型（含隐藏 resident 别名、Qwen、Nano）HTTP200；其它无Key公网 provider 实际400，官方 source integrity95/95不变。公开版本默认未启用；实际依赖下7个不安全 endpoint 全拒、mock GET/POST、外部原鉴权、文本拒图、零真实POST验证 | 禁止把公开包配置为私人地址、默认不开功能、不切用户模型、不自启Pico；取消该环境项即还原原生 API key 行为；保留既有签名/外置回退包 |

## R4 本次优化与边界 / R4 current release

[Thor-Tela 0.6.2 R4](https://github.com/tobecsw/Thor-Tela/releases/tag/v0.6.2-r4) · [Thor-Studio 0.5.9 R4](https://github.com/tobecsw/Thor-Studio/releases/tag/v0.5.9-r4). 0.6.2 upstream contributes step-cache/window budgeting, unified host budgeting and serve v2; downstream replays the external 18-file adaptation, not a giant fork. Actual downstream synthetic 768×448/56f/seed42/INT8 audio run: native core44.02s, final completion sample46.48s (not faster than R3 on this single check), A/V decode exact against R3, 50/50 DiT resident with zero streamed blocks, CUDA Graph on; peak22.902GiB, minimum ordinary RAM2507MiB (only 7MiB above guard), max60.5°C, zero swap/spill, hugepages all returned. The exact pool-related compile macro and paired launcher gate are verified, but the dedicated-ledger printf sentinel was not present in that completed run; do not infer that internal branch solely from output. R4 45GiB/124f, arbitrary resolutions, second physical board, serve-v2 cross-request residency and power were not retested. Real native manual upgrade preserves R3 signed rollback pointer, Studio 0.5.9 source integrity, X99 resident-only opt-in and old configuration. New signed package/old pair rejection/fresh new paired no-GPU installation and UI passed. User-operated model switching remains manual.


## R5 external control-layer revision / 外置补丁清单与优化（不换引擎）
 
| 功能 / feature | 外置实现 / boundary | evidence / limits |
|---|---|---|
| 大视频保护 | R5 launcher, unchanged signed R4 engine, native host-budget and disk-spill policy | Local prior same geometry 928×544, 124f, 8 steps, A/V 104.4s, core 103.41s. 50/50 task resident, zero DiT streaming, reported GPU peak 23.15GiB; thermal ceiling did not pass (75.718°C partial monitor, wrong cancel endpoint, no full-run extrema). Not controlled speed gain or public R5 GPU revalidation. |
| 原生模型预检及来源 | precise legacy recipe/filename, native doctor/header, backward compatible local non-AWQ ID and separate official AWQ | 15 local parser/identity checks incl alias/broken link/actual missing. Fresh official INT4/INT8 candidates; official independent render not validated; AWQ not qualified on current SM110a. No model redistribution. |
| 轻预览 | original native thumbnail cache wrapped at HTTP boundary, lightweight stage extension | prior local bounded cache/browser checks, full output/explicit playback retained; no silent heavy fallback, fresh in-progress preview off; representative scenario only. |
| 环境识别 | actual native healthy SM110a doctor overrides desktop-only nvidia-smi false negative | 13 local positive/negative tests; real failures preserved; no driver/library replacement. |
| 安装、回退 | paired actual signed R4 engine + R5 source launcher/Studio exact checksum, Foundation unchanged | Keep R4 engine channel and older known signed R3/R4 paths; explicit existing/manual install and restore, not automatic change or full second-board verification. Public R5 static/isolated checks, production local customized configuration stays independent. |
 
Public default disk guard 8 GiB; explicit operator configuration at least 6 GiB and optional narrowing of dynamic host cap. Local test-specific limits are not public defaults. External source adaptation only, original author/license/Studio files unchanged; actual models and user assets not redistributed. Previous R1–R4 entries retained.

## 2026-12-31 — Studio resident-vision AI prompt-writing fix (external source only)

[Thor-Studio source commit 416046f](https://github.com/tobecsw/Thor-Studio/commit/416046fc79304abb0bf2b8efe42973776657090a): native Studio sends reference images for I2VA prompt-writing; the previous text-only external gateway guard refused them even when vision was verified. The updated opt-in adapter accepts only bounded inline JPEG/PNG/WebP references and verifies matching current resident model identity/capability against health, status and registry; the existing resident-only header pins the canonical request and rejects a switch or unavailable model. No auto-loading, cross-device image fallback, external URL, credential, proxy or redirect. Text routing and other providers remain unchanged. 17 isolation checks plus one actual synthetic I2VA AI-writing workflow, HTTP 200, H3 format validation true, 11.606s, one local invocation, no video generation. Same maintained board, one actual vision-capable model; other model checks isolated. Keep existing Studio release tags and signed engine packages; this is a source-only adapter maintenance update, not a new public engine. Restore the previous matched adapter/manifest rather than replacing one file alone.

## Studio 0.5.9 R6 source-only release: THOR unified-memory hardware strip

[Thor-Studio v0.5.9-r6](https://github.com/tobecsw/Thor-Studio/releases/tag/v0.5.9-r6), exact [source commit 5f84251](https://github.com/tobecsw/Thor-Studio/commit/5f842514844eac8fa6bc42a2d39801d833b7d31e). External adapter only: actual GR3D activation, GPU thermal zone, CPU /proc/stat interval, allocated hugepage pool versus ordinary host RAM excluding pool; missing sensors remain unknown, no fake zeros or frequency-as-utilization, no unsupported power claims. THOR device-tree and exact official 0.5.9 static-module gates; native Studio bytes/engine budget/temperature protections and prior resident-vision AI-writing hook unchanged. 21 Python + 19 JS isolated checks, actual API + static response and 3 same-window procfs/sysfs comparisons passed; cache freshness and full JS syntax verified. At idle: 58.7 GiB shared DRAM, GPU pool 0/45 GiB, host 8.153/13.7 GiB, GPU 0%/37.56°C, CPU 1.0%. Not a claim of live render load or discrete VRAM. No extra render or model call. Source-only release, no assets; published previous R4 engine/R5 adapter tags preserved; local signed 0.6.3 engine remains local. Update matched external adapter and manifest together; rollback previous exact source pair.

## All-size native host budget and current guard diagnostic source maintenance

[Thor-Tela portable policy source](https://github.com/tobecsw/Thor-Tela/commit/4bb48bb84f7f46fc6753347824f32f4fdfea6fe5) · [Thor-Studio external diagnostic source](https://github.com/tobecsw/Thor-Studio/commit/ca80bbe0731b355cb82e6bb2c34722e6e8f4b481). On the separately qualified local Tela 0.6.3 SM110a engine, the old area-specific 124-frame budget missed a legitimate 832×480 render; actual ordinary RAM guard exit3 occurred after task-local 50/50 layer residency. Positive native frames and 32-aligned legal geometry now qualify the existing dynamic native host cap for all sizes on that local engine; protected RAM floor 2500 MiB, margin 512 MiB, example ceiling 2917 MiB, dual volume reserves and temperature/zero-swap/locks preserved. 1,235 predicate and 11 additional safety policy checks reproduced; three actual isolated local runs (832×480/124f A/V, 480×832/56f A/V, 1024×1024/1f PNG) completed, and a natural subsequent production 832×480/124-frame render completed, with native 50/50 layer residency, zero streaming, output verified and pages returned. No claim that arbitrary jobs fit hardware or that weights remain resident between renders. The matching external Studio hook prioritizes a same-invocation terminal guard exit3 over an older warning and separates actual current render dimensions from previous success or requested history. 26 isolated assertions and natural live/current/final API observation verified, no additional assistant-driven generation. Public source is a portable reference policy and external diagnostics, not an engine release or a complete private wrapper; public R3/R4 launcher/qualification and prior release tags are unchanged, no model, credential, private path or binary bundled. Restore the previous exact local paired set; do not individually downgrade a component.
