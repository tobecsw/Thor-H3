# 外置补丁功能、适配与回归清单 / External patch and regression manifest

**极简维护 · 能力解锁 · 性能调优 / Minimal Maintenance · Capability Unlocking · Performance Tuning**

保持 [Thor-Foundation](https://github.com/tobecsw/Thor-Foundation)、[Thor-Tela](https://github.com/tobecsw/Thor-Tela)、[Thor-Studio](https://github.com/tobecsw/Thor-Studio) 原三个项目及 tobecsw 适配归属。原引擎 [sfumato-ai/tela](https://github.com/sfumato-ai/tela)、原 Studio [panxxpan/Tela-H3-Studio](https://github.com/panxxpan/Tela-H3-Studio) 的作者、许可、官方免费声明与原生完整性不变。独立编写部分仍遵守各仓库 NOTICE；不分发厂商库、权重、凭据、私有路径或用户产物。

| 组件 | 原/当前实际版本 | 来源与范围 |
|---|---|---|
| Foundation | v0.1.0 最新稳定，main af482e8；CUDA13.5.1不变 | 5bef0304；CUDA/cuBLAS/cuDNN与便携预检，非驱动升级 |
| Tela | 0.5.24→0.6.1 R3本机生产 | sfumato-ai f606750be9eb8a3dc5a6f14f314ebca2c767b374；外置17文件补丁 |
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

Explicit paired releases: [Thor-Tela 0.6.1 R3](https://github.com/tobecsw/Thor-Tela/releases/tag/v0.6.1-r3) and [Thor-Studio 0.5.9 R3](https://github.com/tobecsw/Thor-Studio/releases/tag/v0.5.9-r3). Existing users must manually update the external adapter and paired launcher before manually checking the signed engine channel. New users should follow the Foundation setup guide and the exact signed release pair; first-run cache/spill space is required. The public adapter should fail closed for an incompatible R3 launcher. A second bare-device acceptance or cross-request GPU-resident media server has not been demonstrated.
