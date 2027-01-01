# 第 2 章｜Colab 依赖与 Phi-3 模型加载排错记录

本次在 **Colab 的 Python 3.13 环境和 NVIDIA T4 GPU** 上，已跑通依赖安装、Phi-3 Mini 下载与加载，以及本章开头的文本生成示例。后续的词元和嵌入实验尚未逐一验证。

## 本次验证结果

| 环节 | 结果 |
|---|---|
| Python 依赖安装 | 成功。保留 Colab 已有的兼容依赖，补装所需的包。 |
| 模型下载 | 成功。模型为 `microsoft/Phi-3-mini-4k-instruct`，权重文件共 7.64 GB。 |
| GPU 权重加载 | 成功。使用 `torch.float16`，加载进度为 195/195。 |
| 文本生成 | 成功。原始示例正常输出，生成单元耗时约 3 秒。 |

这 3 秒是模型加载后的单次生成耗时，不含安装、下载和加载时间。示例要求模型给 Sarah 写一封道歉邮件，解释园艺事故的经过。原代码设置了 `max_new_tokens=20`，因此这里只验证短文本生成。

## 问题一　Python 3.13 无法安装教材指定的 SciPy

```text
No matching distribution found for scipy==1.10.1
```

本章原始安装单元固定了 `scipy==1.10.1`。这个版本与本次 Colab 的 Python 3.13 环境不兼容，pip 找不到可用的发行包。

**处理方式**　保留 Colab 中已有的兼容依赖，按需安装适配当前环境的版本。此次运行记录没有列出最终安装的完整版本号。若要复现，可在跑通的 Colab 副本中记录实际版本。

```python
import sys
print(sys.version)
%pip show scipy numpy transformers accelerate
```

## 问题二　Hugging Face 访问令牌过期

```text
401 Unauthorized
```

本次请求使用了已过期的 Hugging Face 令牌。Phi-3 Mini 是公开模型，加载模型和分词器时传入 `token=False`，即可匿名下载。为适配 T4 GPU，模型权重使用半精度 `torch.float16`。

下面按本次修复说明和原始加载单元整理了关键参数。

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

model_id = "microsoft/Phi-3-mini-4k-instruct"
model = AutoModelForCausalLM.from_pretrained(
    model_id,
    device_map="cuda",
    torch_dtype=torch.float16,
    trust_remote_code=False,
    token=False,
)
tokenizer = AutoTokenizer.from_pretrained(model_id, token=False)
```

## 下一步与保存状态

可以从生成示例之后的 `print(input_ids)` 开始，逐个检查词元 ID、解码结果和嵌入向量。运行到后面的分词器对比和歌曲推荐时，还需要分别确认对应的模型与依赖。

**本次修复已在当前 Colab 页面生效。** [仓库中的第 2 章 Notebook](Chapter%202%20-%20Tokens%20and%20Token%20Embeddings.ipynb) 仍保留原来的安装命令和 `torch_dtype="auto"`。请在 Colab 点击「复制到云端硬盘」保存已验证的副本，再将该副本同步到 GitHub。
