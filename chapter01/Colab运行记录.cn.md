# 第 1 章｜Phi-3 Mini 在 Colab 上的修复与运行记录

根据本次 Colab 实测记录，`microsoft/Phi-3-mini-4k-instruct` 已在 **Python 3.13、NVIDIA T4 GPU** 环境中完成从安装依赖到生成文本的全流程。安装日志、模型下载进度和生成结果都保存在[第 1 章 Notebook](Chapter%201%20-%20Introduction%20to%20Language%20Models.ipynb) 的代码单元输出区。

## 运行结果

| 验收项 | 本次结果 |
|---|---|
| Python 3.13 依赖安装 | 成功。安装了 Transformers 5.24.1、Hugging Face Hub 1.33.0 和 Tokenizers 0.23.3，沿用已有的 Accelerate 1.16.0。 |
| Hugging Face 模型下载 | 成功。匿名下载公开模型，权重文件重建完成，日志显示 7.64 GB。 |
| GPU 权重加载 | 成功。模型加载到 NVIDIA T4，日志显示 `Loading weights: 100%`（195/195）。 |
| 文本生成 Pipeline | 成功。使用 `text-generation` 创建生成器。 |
| 文本推理 | 成功。最后一个生成单元耗时约 2 秒，按本次 Colab 实测记录填写。 |

**提示词**

> Create a funny joke about chickens.

**模型输出**

> Why did the chicken join the band? Because it had the drumsticks!

这里的笑点在于 `drumsticks` 既可以指鼓槌，也可以指鸡小腿。

## 修复一　Python 3.13 与旧版分词器不兼容

教材原来的安装命令如下。

```python
!pip install transformers==4.41.2 accelerate==0.31.0
```

本次安装解析到了 `tokenizers==0.19.1`。pip 找不到适用于当前环境的预编译 wheel，转而尝试从源码构建，最终报错 `Failed building wheel`。

改用以下命令后，pip 成功下载并安装了分词器的预编译包。参数 `--only-binary=tokenizers` 要求 pip 对这个包只使用二进制发行包。

```python
%pip install "transformers==5.24.1" "huggingface-hub==1.33.0" "tokenizers==0.23.3" "accelerate>=1.0,<2" --only-binary=tokenizers
```

**版本核对**　Notebook 文件的 `language_info.version` 仍显示 3.12.9。本次运行的安装日志包含 `/usr/local/lib/python3.13/dist-packages`，与 Colab 实测的 Python 3.13 一致。这里记录的是云端运行环境，本地 Mac 的 `thellmbook` 使用 Python 3.10。

## 修复二　Hugging Face 访问令牌过期

模型下载时返回了以下错误。

```text
401 Unauthorized
User Access Token is expired
```

Phi-3 Mini 是公开模型。在模型和分词器的两次加载调用中都传入 `token=False`，即可避免自动发送已过期的令牌。模型加载参数也从 `torch_dtype="auto"` 改为 `dtype="auto"`。

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model_id = "microsoft/Phi-3-mini-4k-instruct"
model = AutoModelForCausalLM.from_pretrained(
    model_id,
    device_map="cuda",
    dtype="auto",
    trust_remote_code=False,
    token=False,
)
tokenizer = AutoTokenizer.from_pretrained(model_id, token=False)
```

修复后的日志仍有匿名访问提示，提醒用户登录后可获得更高的请求额度。随后模型和分词器均下载成功。

## 连锁错误　Pipeline 找不到 model

```text
NameError: name 'model' is not defined
```

模型加载失败时，赋值语句没有执行完，导致后面的 Pipeline 无法读取 `model`。修复下载问题后，按顺序重新执行模型加载、Pipeline 创建和文本生成三个单元，推理成功。

## 排查顺序

1. 确认当前 Python 版本。
2. 检查依赖版本和预编译包是否匹配。
3. 确认 GPU、CUDA 和 PyTorch 能正常协作。
4. 检查模型仓库的访问权限和令牌是否有效。
5. 确认模型已成功加载，再检查推理代码。

**保存记录**　这次验证在 Colab 页面完成。可通过「复制到云端硬盘」保存运行副本。本地 Notebook 已保留对应代码和输出，原始教材仓库未修改。
