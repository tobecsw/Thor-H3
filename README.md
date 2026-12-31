# Thor-H3

**[下载正式发行 / Download Tela 0.6.3 R6](https://github.com/tobecsw/Thor-Tela/releases/tag/v0.6.3-r6)** ? [ARM64 SM110a package](https://github.com/tobecsw/Thor-Tela/releases/download/v0.6.3-r6/Thor-Tela-v0.6.3-linux-aarch64-sm110a.tar.gz) ? [安装指南 / Setup](https://github.com/tobecsw/Thor-Foundation/blob/main/GETTING-STARTED.md) ? [源码构建 / Source build](https://github.com/tobecsw/Thor-Tela/blob/main/ELASTIC-RESIDENCY.md).


**NVIDIA THOR-U · 完整本地AI创作平台 / Complete local AI creation platform.** 从原生基础环境、H3引擎到可视化Studio，把模型部署、快速成片、生图、视觉交互、资源管理和维护连成一条工作流。

**2026-12-31 最新源码与实机 / Latest source and hardware validation:** Tela 0.6.3 官方 NVFP4 AWQ + cuDNN 9.29，768×448/124f/8步/立体声热成片 **53.589 s**；历史弹性双常驻基线热成片 **54.247 s**、连续1024²/2步生图 **13.548 s**。 [唯一性能基线 / Benchmark](https://github.com/tobecsw/Thor-Tela/blob/main/BENCHMARK.md) · [安装 / Setup](https://github.com/tobecsw/Thor-Foundation/blob/main/GETTING-STARTED.md).

- **原生加速 / Native performance:** 上游 Tela、SM110a、INT8 DiT、cuDNN/cuBLASLt 快路径和受控跨任务常驻。
- **创作 / Create:** 静图、视频、立体声音轨与参考图，日常单次采样，超分/二采按需使用。
- **运维 / Operate:** GPU大页池与普通RAM独立监控，温度/资源保护，Pico/Media受控切换。
- **接入 / Connect:** Studio视觉帮写与本地模型入口。
- **维护 / Maintain:** 上游源码＋独立补丁、签名版本、手动更新、单版回退。

公开历史配对保留：[Tela R4](https://github.com/tobecsw/Thor-Tela/releases/tag/v0.6.2-r4) · [Studio R5](https://github.com/tobecsw/Thor-Studio/releases/tag/v0.5.9-r5).


**运行库新实测 / Optional cuDNN 9.29 runtime (2026-12-31):** 在同一正式签名0.6.3引擎和45GiB池/40GiB逻辑预算下，768×448 / 124f / 8步 / 立体声新提示词热成片 **53.600 s**，本机正式loader已验；保留9.20兼容安装与回退。 / Qualified on the tested board, with the original 9.20 reference and rollback retained. [性能与兼容选择 / Measurements and runtime option](https://github.com/tobecsw/Thor-Tela/blob/main/BENCHMARK.md#optional-cudnn-929-runtime--可选-cudnn-929-运行库).

**官方 AWQ 新里程碑 / Official NVFP4 AWQ verified (2026-12-31):** 原生55.270秒热成片（768×448/124f/8步/立体声），主DiT与文本各50层常驻。/ 55.270 s warm video, full dual 50-layer residency. [性能基线 / Benchmark](https://github.com/tobecsw/Thor-Tela/blob/main/BENCHMARK.md#official-nvfp4-awq--%E5%AE%98%E6%96%B9-awq-%E5%AE%9E%E6%9C%BA%E9%AA%8C%E6%94%B6) · [官方下载 / Model sources](https://github.com/tobecsw/Thor-Foundation/blob/main/GETTING-STARTED.md#%E6%8E%A8%E8%8D%90%E6%9D%83%E9%87%8D--recommended-model-assets).

**官方 AWQ + cuDNN 9.29 最新实测 / Official AWQ + cuDNN 9.29 (2026-12-31):** 同规格新提示词热成片 **53.589 s**，主DiT与官方AWQ文本各50层常驻（768×448/124f/8步/立体声）。/ Verified warm generation with dual 50-layer residency. [实测与冷却口径 / Benchmark and cooling protocol](https://github.com/tobecsw/Thor-Tela/blob/main/BENCHMARK.md#official-awq-cudnn-929).

## 版本演进 / Version evolution

| 日期 / Date | 版本 / Version or source | 主要进展 / Highlights |
|---|---|---|
| 2026-12-31 | [Official AWQ + cuDNN 9.29](https://github.com/tobecsw/Thor-Tela/blob/main/BENCHMARK.md#official-awq-cudnn-929) | 双常驻直连验收 / Dual-resident model qualification · **53.589 s warm** |
| 2026-12-31 | [cuDNN 9.29 runtime qualification](https://github.com/tobecsw/Thor-Tela/blob/main/BENCHMARK.md#optional-cudnn-929-runtime--可选-cudnn-929-运行库) | 可逆运行库实机验收 / Reversible runtime qualification · 53.600 s warm |
| 2026-12-31 | [Tela 0.6.3 R6 signed release](https://github.com/tobecsw/Thor-Tela/releases/tag/v0.6.3-r6) | 正式签名发行、预编译 SM110a、配套更新与回退 / Signed prebuilt engine and paired update/rollback |
| 2026-12-31 | [官方AWQ验收 / Official AWQ](https://github.com/tobecsw/Thor-Tela/blob/main/BENCHMARK.md#official-nvfp4-awq--%E5%AE%98%E6%96%B9-awq-%E5%AE%9E%E6%9C%BA%E9%AA%8C%E6%94%B6) | 官方权重真实生成 / Official weight generation · 55.270 s warm |
| 2026-12-31 | [Latest source / 最新源码](https://github.com/tobecsw/Thor-Tela/blob/main/ELASTIC-RESIDENCY.md) | 双常驻与跨层性能基线 / Elastic residency and integrated benchmark · [实测 / Measured](https://github.com/tobecsw/Thor-Tela/blob/main/BENCHMARK.md) |
| 2026-12-31 | [Native Serve](https://github.com/tobecsw/Thor-H3/commit/fefe76037db6bc8125eeba093b2873c4c6e37ea8) | 原生常驻体系 / integrated validation |
| 2026-12-30 | [R5 external stack](https://github.com/tobecsw/Thor-H3/commit/6bfef86fb9756d62a98e8b43db8381a4382ae407) | R3–R5配套演进 / coordinated evolution |
| 2026-12-18 | [0.5.24 + 0.5.3](https://github.com/tobecsw/Thor-H3/commit/d5b95831d04bcca73b39485c07031af2d5f8a537) | 原生视频创作预览 / Native preview |
| 2026-12-13 | [Project hub](https://github.com/tobecsw/Thor-H3/commit/63757f7597698496d99ed3c9850b629279101854) | 统一项目入口 / Unified three-layer hub |


维护记录格式 / Update-record format: 日期 · 版本或提交链接 · 修改内容 · 实测性能（仅有实测时，链接唯一基线）。 / Date · version/commit · changes · measured performance when available (link the single benchmark).

**极简维护 · 能力解锁 · 性能调优**
**Minimal Maintenance · Capability Unlocking · Performance Tuning**

[中文](#中文) · [English](#english) · **[完整部署教程 / Full setup guide](https://github.com/tobecsw/Thor-Foundation/blob/main/GETTING-STARTED.md)**

## 中文

Thor-H3 是面向 NVIDIA Thor-U（Blackwell SM110a）的 H3 视频生成软件栈的统一入口。我们最大化复用 NVIDIA 官方计算库、Tela 原生引擎和 Studio 原生应用，只做必要适配和经实测验证的性能调优。这里不是第四套运行代码，也不是整机刷机包。

### 三件套：从算力到成片

```mermaid
flowchart TD
    U["用户 / Browser"] --> S["Thor-Studio · 导演台 / Web UI"]
    S --> T["Thor-Tela · H3 推理 / Inference"]
    T --> F["Thor-Foundation · 算力 / Compute"]
    F --> H["NVIDIA Thor-U · SM110a"]
```

| 项目 | 作用 | 适用场景 |
|---|---|---|
| [Thor-Foundation](https://github.com/tobecsw/Thor-Foundation) | 共享算力底座：官方库预检、大页资源管理、算法实测择优 | 只复用底座 |
| [Thor-Tela](https://github.com/tobecsw/Thor-Tela) | Tela 原生 H3 引擎的 SM110a 适配、构建与性能优化 | 底座＋命令行推理 |
| [Thor-Studio](https://github.com/tobecsw/Thor-Studio) | 原生导演台、工作流、模型及产物管理、外置更新桥接 | 完整三件套网页生成 |

### 历史验收（v0.1.0）

- 三仓库独立测试 24/24 通过。
- Tela 全量构建及链接通过，耗时 780.66 秒。
- 768×448、56帧、带音频生成：既有引擎 46.11 秒，重建候选 46.08 秒，成片 SHA256 完全一致，峰值 GPU 分配均为 23302 MiB。
- Studio 原生升级 0.4.11 → 0.4.12、主动回退和故障自动回退已验证。
- 历史20个实际矩阵规格中2个找到更优算法，其他保留官方推荐。尚未证明全链路最优，也不是相对未适配上游原版的加速数据。

### 想完整抄作业，从这里开始

**[完整部署教程（中文＋English）](https://github.com/tobecsw/Thor-Foundation/blob/main/GETTING-STARTED.md)** 是唯一完整维护的部署指南。按以下顺序操作：

1. 准备已有兼容 Linux、GPU 驱动、大页池及官方运行库，按指南取得 H3 模型资产和编译依赖。
2. 克隆下方三仓库，按下方版本配对使用。
3. 运行 Foundation 环境预检；优先使用 [Tela 0.6.3 R6 正式签名 ARM64/SM110a 预编译包](https://github.com/tobecsw/Thor-Tela/releases/tag/v0.6.3-r6)，按部署指南校验签名、SHA256 和 doctor；也可选固定外置补丁隔离源码编译。
4. Studio 接入 Tela，启动本地网页导演台，生成短视频进行验收。
5. 三层分别跟踪上游更新，只有受影响的路径需要重新验收。

```bash
mkdir -p "$HOME/thor-stack"
cd "$HOME/thor-stack"
git clone --branch main https://github.com/tobecsw/Thor-Foundation.git
git clone --branch main https://github.com/tobecsw/Thor-Tela.git
git clone --branch main https://github.com/tobecsw/Thor-Studio.git
```

这些命令只获取适配源码，之后仍须按完整指南配置实际路径、合法取得 NVIDIA 运行库、上游 Tela/Studio、权重及依赖。本地已有生产环境不要直接覆盖。最新版0.6.3按 [固定外置源码补丁](https://github.com/tobecsw/Thor-Tela/blob/main/ELASTIC-RESIDENCY.md) 和 [配套原生Studio](https://github.com/tobecsw/Thor-Studio/tree/main/studio/native-residency) 构建及资格验证。历史已发行R4/R5配对见完整部署指南，不是长期版本锁。

## English

Thor-H3 is the unified landing page for an H3 video generation stack on NVIDIA Thor-U (Blackwell SM110a). We maximize reuse of NVIDIA's official compute libraries, native Tela inference and native Studio features, adding only necessary integration and measured tuning. This is a documentation hub, not a fourth runtime or a firmware image.

| Component | Purpose | Use case |
|---|---|---|
| [Thor-Foundation](https://github.com/tobecsw/Thor-Foundation) | Shared compute preflight, huge-page resource policy and measured algorithm selection | Foundation only |
| [Thor-Tela](https://github.com/tobecsw/Thor-Tela) | Native Tela H3 inference adapted to SM110a, isolated build and tuning | Foundation + CLI inference |
| [Thor-Studio](https://github.com/tobecsw/Thor-Studio) | Native director UI, workflows, models, outputs and update bridge | Complete web generation stack |

### Verified v0.1.0 results

- 24/24 independent tests passed across the three repositories.
- Full Tela build and linkage passed in 780.66 seconds.
- 768×448, 56-frame render with audio: existing 46.11 s, rebuilt candidate 46.08 s, identical output SHA256, peak GPU allocation 23302 MiB in both runs.
- Studio native update 0.4.11 to 0.4.12, explicit rollback and automatic failure rollback verified.
- Historical tuning improved two of 20 actual matrix shapes, retaining vendor choices for the others. This is neither proof of a global optimum nor a speedup against unadapted upstream.

### Start here

Follow the **[complete bilingual setup guide](https://github.com/tobecsw/Thor-Foundation/blob/main/GETTING-STARTED.md)** as the single maintained installation guide.

1. Prepare compatible existing Linux, GPU driver, huge-page pool, authorized vendor libraries, build tools and H3 assets.
2. Clone the current version pair using the commands above.
3. Run Foundation preflight, install the [signed Tela 0.6.3 R6 prebuilt ARM64/SM110a package](https://github.com/tobecsw/Thor-Tela/releases/tag/v0.6.3-r6), and verify the signature, SHA256 and doctor as described in the setup guide; a pinned isolated source build is also available.
4. Connect native Studio, launch the local web UI and validate a short render.
5. Maintain each layer independently, validating affected paths when upstream changes.

The clone commands fetch adapter source, not the complete runtime, upstream applications or model weights. Use actual local paths from the guide. Do not overwrite a working production environment. Use the current pinned 0.6.3 external patches and the matching Studio guide for source builds. The signed 0.6.3 R6 package is the current prebuilt path; R4/R5 remain historical rollback references.

## 致谢 / Acknowledgments

感谢 Sfumato AI（Tela）、Shawll / @panxxpan（Tela-H3-Studio）、@tu95（Pico Thor）、@promisezackr（Thor-U 研究参考）、NVIDIA、MiniMaxAI、Qwen、Comfy-Org，以及零亂提供的 AWQ 选型与实测经验。上游权利与许可不变。

## Upstream / 来源与许可

[NVIDIA CUDA](https://developer.nvidia.com/cuda-downloads) · [NVIDIA cuDNN](https://developer.nvidia.com/cudnn) · [Tela](https://github.com/sfumato-ai/tela) · [Tela-H3-Studio](https://github.com/panxxpan/Tela-H3-Studio)

本仓库及三件套公开可见；不分发模型权重。上游许可与署名独立保留，自主代码公开许可待定。验收基于一台实际 Thor-U；尚未在第二台空白设备完成完整复现，未验证全部工作流或能耗。
The hub and all three repositories are publicly visible. No model weights are distributed; upstream licenses and attribution remain applicable and independent-code public licensing is undecided. Results are from one existing Thor-U. Fresh installation on a second board, every workflow and energy use have not been validated.


## 2026-12-30 本机验收 / Local acceptance

Foundation v0.1.0 latest stable unchanged, Tela 0.6.2 R4 and official Studio 0.5.9 live validated; [外置补丁功能与回归清单 / Patch and regression manifest](PATCH-MANIFEST.md). Existing users update the paired external launcher first and then manually upgrade. Use exact R4 paired release tags; R3 and earlier updaters intentionally cannot discover R4 until the paired adapter/launcher is manually updated.
