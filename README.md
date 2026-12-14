<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="TE Speed MiniMax H3 OSS · 在相邻去噪步骤间复用模型后段残差"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

在 MiniMax H3 去噪过程中缓存模型后段的残差，并在相邻噪声水平变化较小时复用。可设置缓存窗口和连续复用步数，比较运行耗时与画面稳定性。

## 使用示例

![接入已支持缓存的模型 → 设定去噪缓存区间 → 限制连续复用步数 → 对比耗时与运动细节](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.4**　·　**1** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install te-speed-minimaxh3-oss-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **TE-Speed-MiniMaxH3 (OSS)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [TE-Speed-MiniMaxH3 (OSS)](#node-1) | `TESpeedMiniMaxH3` | 6 / 1 | `MODEL` |

<a name="node-1"></a>

### TE-Speed-MiniMaxH3 (OSS)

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

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
