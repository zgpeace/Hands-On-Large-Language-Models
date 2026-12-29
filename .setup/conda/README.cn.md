# 使用 Conda 配置本地环境

我们推荐用 Conda 管理依赖版本，在独立环境中运行本书的代码。

## 1. 安装 Miniconda

要创建一个包含 Python 和所有必要依赖的 Conda 环境，我们建议使用 Conda 的精简发行版 [Miniconda](https://docs.anaconda.com/free/miniconda/miniconda-other-installer-links/)。

根据操作系统，选择预装 Python 3.10 的安装程序。下图展示了 Windows 上的选择。

![Windows 版 Miniconda 安装程序](../images/miniconda_windows.png)

下图展示了 Linux 上的选择。

![Linux 版 Miniconda 安装程序](../images/miniconda_linux.png)

## 2. 创建 Conda 环境

Apple Silicon Mac 用户请在仓库根目录运行 `conda env create -f environment.macos.yml` 创建环境。已有环境需要更新时，使用 `conda env update -n thellmbook -f environment.macos.yml`。配置会自动安装依赖，执行 `conda activate thellmbook` 后可直接跳到第 5 步启动 JupyterLab。详见 [macOS 安装说明](../macos.cn.md)。

安装完成后，打开终端，运行以下命令创建环境。

```bash
conda create -n thellmbook python=3.10
```

使用环境之前，先激活它。

```bash
conda activate thellmbook
```

## 3. 安装依赖

> [!NOTE]
> Apple Silicon Mac 用户请按照 [macOS 依赖与本机适配说明](../macos.cn.md) 安装 `requirements.macos.txt` 中的依赖。

创建环境后，需要安装所有依赖。如果是用 `environment.yml` 创建的环境，可以跳过这一步。

有两种安装方法。

1. 用 `requirements.txt` 安装所有依赖。Windows 上需要 Microsoft Visual C++ 14.0。
2. 用 `requirements_base.txt` 安装基础依赖，再为特定章节单独安装所需的包。

> [!NOTE]
> 译注：原文提到的 `requirements_base.txt` 在当前仓库中缺失。仓库提供了 `requirements.txt` 和 `requirements_min.txt`，后者列出依赖的版本范围。下面保留了原文的可选安装步骤。

第一种方法是在仓库根目录执行以下命令，使用 `requirements.txt` 直接安装除第 11 章以外的**全部依赖**。

```bash
pip install -r requirements.txt
```

这会把所需的依赖安装到刚才创建的环境中。

> [!TIP]
> 如果运行 `pip install -r requirements.txt` 时出错，可以先尝试升级 pip。
> ```bash
> pip install --upgrade pip
> ```

> [!TIP]
> 为便于复现结果，`requirements.txt` 固定了依赖包的版本。这样可能会错过一些包的新功能。也可以改用 `requirements_min.txt`，安装符合版本要求的最新版本。
> 软件包的 API 可能随时间变化，导致部分示例无法运行。

> [!WARNING]
> 如果遇到 `error: Microsoft Visual C++ 14.0 or greater is required.`，需要安装 C++ 编译工具。
> 请先按照 [Visual C++ 安装指南](common_issues.cn.md) 操作，再安装环境依赖。

### 可选步骤：使用 Conda 安装依赖

如果使用 `requirements.txt` 时遇到问题，可以先安装全书通用的基础依赖。

```bash
pip install -r requirements_base.txt
```

其余依赖可以按各章节文件夹中 README 的说明安装，也可以一次性安装。

```bash
# 通过 Conda 安装 BERTopic 和 annoy，避免额外安装 C++ 编译工具
# conda config --add channels conda-forge
conda config --append channels conda-forge
conda install bertopic=0.16.0 python-annoy=1.17.2
```

这样可以更灵活地选择仍受支持的包，以及将来可能停止维护的包。

## 4. 安装 PyTorch

安装完所有必要依赖后，你可能还需要更新 PyTorch。根据系统配置，安装的可能是 CPU 版本，而书中大多数示例需要使用 GPU。

[PyTorch 官网](https://pytorch.org/)首页提供了当前的安装说明。

![PyTorch 安装选项](../images/pytorch.png)

在页面上选择所需的 CUDA 版本，通常建议使用默认选项。复制 pip 安装命令，在终端运行。下面是一个示例。

```bash
pip3 install --upgrade torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

这里加上 `--upgrade` 参数，是为了用 GPU 版本替换已安装的 CPU 版本。

> [!NOTE]
> 译注：上面的 CUDA 命令适用于支持 CUDA 的 NVIDIA GPU。Apple Silicon Mac 请跳过这条命令。原文在这一节重复插入了 Miniconda 截图，中文版使用仓库中的 PyTorch 截图。

## 5. 启动 JupyterLab

安装好所有必要的包后，就可以用 JupyterLab 或其他 Notebook 工具运行各章节的 Notebook。直接在终端启动 JupyterLab。

```bash
jupyter lab
```

开始运行每个 Notebook 前，请确认已选择正确的环境。点击右上角的“ipykernel”。

![选择 Notebook 内核](../images/jupyter1.PNG)

在弹出的列表中选择“thellmbook”环境。

![选择 thellmbook 环境](../images/jupyter2.PNG)

要确认设置是否生效，可以检查当前环境能否访问 CUDA GPU。

```python
import torch

torch.cuda.is_available()
```

也可以查看当前 Conda 环境的名称。

```python
import sys
import os

# 获取当前 Conda 环境的路径
python_path = sys.executable
env_path = os.path.dirname(os.path.dirname(python_path))
env_name = os.environ.get('CONDA_DEFAULT_ENV')
env_name
```
