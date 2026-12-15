# TE Speed MiniMax H3 OSS

[简体中文](README.md) · English

## About

Cache residuals from later MiniMax H3 blocks across similar denoising steps. Choose the active interval and cap consecutive reuse.

**Features**

- Configurable residual cache depth with `cache_depth`
- Consecutive cache reuse limit with `mcs`
- Adjustable caching interval within the sampling schedule

<a name="catalog"></a>

[View parameters and wiring diagram](#ports)

## Examples

<details>
<summary>Check how caching affects motion detail</summary>

Nodes · [TE-Speed-MiniMaxH3 (OSS)](#node-1)

![Check how caching affects motion detail (Chinese diagram)](docs-cn/art/workflow.svg)

![TE-Speed-MiniMaxH3 (OSS) wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [TE-Speed-MiniMaxH3 (OSS)](#node-1).

1. Connect a model with caching support.
2. Set the denoising cache interval.
3. Limit consecutive reuse.
4. Compare runtime and motion detail.

[Generate a café conversation from two reference images · JSON](Example_Workflow.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install te-speed-minimaxh3-oss-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `TE-Speed-MiniMaxH3 (OSS)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>TE-Speed-MiniMaxH3 (OSS)</summary>

Workflow ID `TESpeedMiniMaxH3` · Menu `sampling/custom_sampling/minimax_h3`

![TE-Speed-MiniMaxH3 (OSS) · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `processing_control_value` | `FLOAT` | 0.0 to 1.0 |
| Required | `processing_percent_1` | `FLOAT` | 0.0 to 0.49 |
| Required | `processing_percent_2` | `FLOAT` | 0.51 to 1.0 |
| Required | `mcs` | `INT` | 0 to 10 |
| Required | `device` | `COMBO` | `auto` / `cpu` / `gpu` |
| Optional | `cache_depth` | `FLOAT` | 0.0 to 0.95 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
