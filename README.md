# Thor-H3


**R5 外置修订 / R5 external revision:** [Tela launcher R5](https://github.com/tobecsw/Thor-Tela/releases/tag/adapter-v0.6.2-r5) · [Studio R5](https://github.com/tobecsw/Thor-Studio/releases/tag/v0.5.9-r5) · [existing signed engine R4](https://github.com/tobecsw/Thor-Tela/releases/tag/v0.6.2-r4). Engine/Studio upstream version and Foundation unchanged. Manual paired upgrade, not a new binary.
**当前本机正式生产：Studio 0.5.9 R4外置适配 + Thor-Tela 0.6.2 R4。** Foundation最新稳定v0.1.0兼容底座不变；R4隔离真实56帧与R3音视频一致、原生生产手动升级及R3回退指针、无GPU同签名包全新目录启动均验收；R3历史回退实际测试保留。原公共0.5.24/0.5.25为历史签名版本。

[Thor-Tela 0.6.2 R4](https://github.com/tobecsw/Thor-Tela/releases/tag/v0.6.2-r4) · [Thor-Studio 0.5.9 R4](https://github.com/tobecsw/Thor-Studio/releases/tag/v0.5.9-r4) · [安装 / Setup](https://github.com/tobecsw/Thor-Foundation/blob/main/GETTING-STARTED.md)

**NVIDIA Thor 专版 · tobecsw · 专版适配与优化**

历史 v0.2.0 NAS 源码候选 · Studio 0.5.2 / Tela 0.5.22 / Comfy-Org NVFP4 AWQ。按层加载须单独应用 Thor-Tela 的 experiments/awq-stream 补丁并显式开启。下方 v0.1.0 记录保留用于复现。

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

### 目前效果（v0.1.0）

- 三仓库独立测试 24/24 通过。
- Tela 全量构建及链接通过，耗时 780.66 秒。
- 768×448、56帧、带音频生成：既有引擎 46.11 秒，重建候选 46.08 秒，成片 SHA256 完全一致，峰值 GPU 分配均为 23302 MiB。
- Studio 原生升级 0.4.11 → 0.4.12、主动回退和故障自动回退已验证。
- 历史20个实际矩阵规格中2个找到更优算法，其他保留官方推荐。尚未证明全链路最优，也不是相对未适配上游原版的加速数据。

### 想完整抄作业，从这里开始

**[完整部署教程（中文＋English）](https://github.com/tobecsw/Thor-Foundation/blob/main/GETTING-STARTED.md)** 是唯一完整维护的部署指南。按以下顺序操作：

1. 准备已有兼容 Linux、GPU 驱动、大页池及官方运行库，按指南取得 H3 模型资产和编译依赖。
2. 克隆下方三仓库，按下方版本配对使用。
3. Foundation 环境预检；签名 R4 成品或隔离编译候选，以及 doctor 检查。
4. Studio 接入 Tela，启动本地网页导演台，生成短视频进行验收。
5. 三层分别跟踪上游更新，只有受影响的路径需要重新验收。

```bash
mkdir -p "$HOME/thor-stack"
cd "$HOME/thor-stack"
git clone --branch main https://github.com/tobecsw/Thor-Foundation.git
git clone --branch adapter-v0.6.2-r5 https://github.com/tobecsw/Thor-Tela.git
git clone --branch v0.5.9-r5 https://github.com/tobecsw/Thor-Studio.git
```

这些命令只获取适配源码，之后仍须按完整指南配置实际路径、合法取得 NVIDIA 运行库、上游 Tela/Studio、权重及依赖。本地已有生产环境不要直接覆盖。三个标签用于复现，不是长期版本锁。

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
3. Run Foundation preflight, build Tela in isolation, and check doctor.
4. Connect native Studio, launch the local web UI and validate a short render.
5. Maintain each layer independently, validating affected paths when upstream changes.

The clone commands fetch adapter source, not the complete runtime, upstream applications or model weights. Use actual local paths from the guide. Do not overwrite a working production environment. Release tags are reproducibility references, not permanent upgrade locks.

## 致谢 / Acknowledgments

感谢 Sfumato AI（Tela）、Shawll / @panxxpan（Tela-H3-Studio）、@tu95（Pico Thor）、@promisezackr（Thor-U 研究参考）、NVIDIA、MiniMaxAI、Qwen、Comfy-Org，以及零亂提供的 AWQ 选型与实测经验。上游权利与许可不变。

## Upstream / 来源与许可

[NVIDIA CUDA](https://developer.nvidia.com/cuda-downloads) · [NVIDIA cuDNN](https://developer.nvidia.com/cudnn) · [Tela](https://github.com/sfumato-ai/tela) · [Tela-H3-Studio](https://github.com/panxxpan/Tela-H3-Studio)

本仓库及三件套公开可见；不分发模型权重。上游许可与署名独立保留，自主代码公开许可待定。验收基于一台实际 Thor-U；尚未在第二台空白设备完成完整复现，未验证全部工作流或能耗。
The hub and all three repositories are publicly visible. No model weights are distributed; upstream licenses and attribution remain applicable and independent-code public licensing is undecided. Results are from one existing Thor-U. Fresh installation on a second board, every workflow and energy use have not been validated.


## 2026-12-30 本机验收 / Local acceptance

Foundation v0.1.0 latest stable unchanged, Tela 0.6.2 R4 and official Studio 0.5.9 live validated; [外置补丁功能与回归清单 / Patch and regression manifest](PATCH-MANIFEST.md). Existing users update the paired external launcher first and then manually upgrade. Use exact R4 paired release tags; R3 and earlier updaters intentionally cannot discover R4 until the paired adapter/launcher is manually updated.
