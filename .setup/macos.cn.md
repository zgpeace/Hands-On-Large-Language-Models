# macOS 依赖与本机适配说明

本项目的 Python 依赖按 Apple Silicon Mac 配置。以下版本和硬件信息来自本机的 `thellmbook` 环境。

## 本机配置

| 项目 | 实际配置 |
|---|---|
| 操作系统 | macOS 26.3.1 (a) |
| 芯片和架构 | Apple M4 Pro，ARM64（Conda 平台为 `osx-arm64`） |
| 统一内存 | 48 GB |
| Conda 环境 | `thellmbook` |
| Python | 3.10.22，原生 ARM64 |
| Python 包安装目录 | `/opt/anaconda3/envs/thellmbook/lib/python3.10/site-packages` |
| PyTorch | 2.3.1，MPS 可用，CUDA 不可用 |

## 依赖库如何适配这台 Mac

Conda 根据 [environment.macos.yml](../environment.macos.yml) 创建 Python 3.10 环境，再调用 pip 安装 [requirements.macos.txt](../requirements.macos.txt) 中的库。仓库原始的 [environment.yml](../environment.yml) 包含 `ucrt`、`vc` 和 `pywin32` 等 Windows 专用依赖。

| 依赖库 | 本机版本与用途 |
|---|---|
| PyTorch、Transformers | `torch 2.3.1`、`transformers 4.41.2`。运行支持 MPS 的模型时，可通过 Apple 的 Metal 后端使用 GPU。 |
| Sentence Transformers、FAISS | `sentence-transformers 3.0.1` 用于生成文本向量，`faiss-cpu 1.8.0` 在 CPU 上执行向量检索。 |
| Gensim、SciPy | `gensim 4.3.2` 依赖 `scipy.linalg.triu`，因此固定使用 `scipy 1.12.0`。 |
| llama.cpp | `llama_cpp_python 0.2.78` 已在本机编译安装，用于运行 GGUF 模型。 |
| PEFT、TRL | `peft 0.11.1`、`trl 0.9.4` 已安装。第 12 章的量化微调还需要额外的库。 |
| bitsandbytes | 项目指定的 `0.43.1` 没有适用于本机的安装包，macOS 专用清单已省略该库。 |

## 安装 macOS 依赖

在仓库根目录执行命令。首次创建环境时，Conda 会自动安装 macOS 专用清单中的依赖。

```bash
conda env create -f environment.macos.yml
conda activate thellmbook
```

先用 `conda env list` 查看已有环境。如果已有 `thellmbook`，可以直接激活。需要根据配置更新环境时，在仓库根目录执行以下命令。

```bash
conda env update -n thellmbook -f environment.macos.yml
conda activate thellmbook
```

如果只需补装 Python 包，激活环境后使用 pip。

```bash
conda activate thellmbook
python -m pip install -r requirements.macos.txt
```

## 在本机运行 Notebook

已有环境可以直接激活。请在项目根目录启动 JupyterLab，并在 Notebook 中选择对应的 Python 内核。

```bash
conda activate thellmbook
python -m pip check
python -m jupyterlab
```

第 1、2、3、6 章的部分代码写死了 `cuda`。在本机运行时，可以先按以下方式选择设备，再让模型和输入张量使用同一设备。

```python
import torch

device = "mps" if torch.backends.mps.is_available() else "cpu"
print(device)
```

将模型加载参数 `device_map="cuda"` 改为 `device_map=device`，将输入张量的 `.to("cuda")` 改为 `.to(device)`。如果模型或算子不支持 MPS，可以尝试 `device = "cpu"`。

第 12 章的 4 位 QLoRA 示例使用 `bitsandbytes` 和低精度优化器。按原代码运行时，请使用带 NVIDIA GPU 的 CUDA 环境。

本机已通过 `pip check`，并确认 PyTorch 可以访问 MPS。各章的模型推理和训练需要按具体示例确认兼容性。
