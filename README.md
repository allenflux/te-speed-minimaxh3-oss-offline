# TE Speed MiniMax H3 OSS

简体中文 · [English](README.en.md)

## 简介

在 MiniMax H3 去噪过程中缓存模型后段的残差，并在相邻噪声水平变化较小时复用。

**主要功能**

- 用 `cache_depth` 设置残差缓存深度
- 通过 `mcs` 限制连续复用缓存的步数
- 按采样进度指定缓存生效区间

<a name="catalog"></a>

[查看参数与接线图](#ports)

## 示例

<details>
<summary>测试缓存对运动细节的影响</summary>

相关节点　[TE-Speed-MiniMaxH3 (OSS)](#node-1)

![测试缓存对运动细节的影响](docs-cn/art/workflow.svg)

![TE-Speed-MiniMaxH3 (OSS) 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [TE-Speed-MiniMaxH3 (OSS)](#node-1)。

在去噪过程中缓存模型后段的残差，供变化较小的相邻步骤复用。选择一段动作明显的镜头，调整缓存区间与连续复用次数，对照耗时和运动细节。

[用双参考图生成咖啡馆对话 · JSON](Example_Workflow.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install te-speed-minimaxh3-oss-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `TE-Speed-MiniMaxH3 (OSS)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>TE-Speed-MiniMaxH3 (OSS)</summary>

工作流标识 `TESpeedMiniMaxH3`　·　菜单 `sampling/custom_sampling/minimax_h3`

![TE-Speed-MiniMaxH3 (OSS) · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `processing_control_value` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `processing_percent_1` | `FLOAT` | 0.0 ～ 0.49 |
| 必填 | `processing_percent_2` | `FLOAT` | 0.51 ～ 1.0 |
| 必填 | `mcs` | `INT` | 0 ～ 10 |
| 必填 | `device` | `COMBO` | `auto` / `cpu` / `gpu` |
| 可选 | `cache_depth` | `FLOAT` | 0.0 ～ 0.95 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# te-speed-minimaxh3-oss-offline

Offline-ready, memory-guarded repackaging of [TE-Speed-MiniMaxH3-OSS](https://github.com/HELPMEEADICE/TE-Speed-MiniMaxH3-OSS.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
