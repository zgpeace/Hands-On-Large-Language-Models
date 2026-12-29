# 安装指南

本指南介绍运行书中代码的几种方法。我们推荐以下两种方式。

* **本地运行**：使用 [Conda 环境](conda/README.cn.md)。
* **Apple Silicon Mac**：[macOS 依赖与本机适配说明](macos.cn.md)。
* **云端运行**：使用 [Google Colab Notebook](../README.cn.md#目录)。

## 快速入门

### macOS（Apple Silicon）

在仓库根目录运行 `conda env list`，查看是否已有 `thellmbook` 环境。

首次使用时，创建并激活环境。Conda 会自动安装 `requirements.macos.txt` 中的依赖。

```bash
conda env create -f environment.macos.yml
conda activate thellmbook
```

已有环境时，直接运行 `conda activate thellmbook` 即可。如果需要更新依赖，先执行下面的更新命令。

```bash
conda env update -n thellmbook -f environment.macos.yml
conda activate thellmbook
```

检查依赖并启动 JupyterLab。

```bash
python -m pip check
python -m jupyterlab
```

[查看 macOS 依赖与本机适配说明](macos.cn.md)

### Windows

如果本地已经安装了 Python 3.10.x，Windows 上也已安装 [Microsoft Visual C++ 14.0](https://visualstudio.microsoft.com/visual-cpp-build-tools/) 或更高版本，可以在仓库根目录运行以下命令，安装完整环境。

```bash
pip install -r requirements.txt
```

> [!WARNING]
> 如果遇到错误 `error: Microsoft Visual C++ 14.0 or greater is required.`，需要先安装 C++ 编译工具。请参阅[安装指南](conda/common_issues.cn.md)，然后再安装项目依赖。

如果已安装 Conda，也可以用以下命令创建完整环境。这种方式无需另外安装 C++ 编译工具。

```bash
conda env create -f environment.yml
```

> [!TIP]
> 由于多数示例需要 GPU，配置好环境后，建议按照 [PyTorch 官网](https://pytorch.org/)的说明安装支持 GPU 的版本。

完整的环境配置教程见 [Conda 环境指南](conda/README.cn.md)。
