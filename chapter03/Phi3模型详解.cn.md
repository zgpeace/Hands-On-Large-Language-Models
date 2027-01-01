# Phi-3 Mini 如何预测下一个词元？

[第 3 章 Notebook](Chapter%203%20-%20Looking%20Inside%20LLMs.ipynb) · [图 3-4 至图 3-6](博客素材.cn.md#transformer-components) · [章节索引](../章节索引.cn.md)

输入 `The capital of France is`，为什么模型能续写 `Paris`？第 3 章 Notebook 保存了三个关键结果。

| 观察位置 | 保存的结果 | 这个结果说明什么 |
|---|---|---|
| `model.model(input_ids)[0]` | `[1, 6, 3072]` | 一条输入有 6 个词元，模型为每个位置计算了一个 3,072 维向量。 |
| `model.lm_head(model_output[0])` | `[1, 6, 32064]` | 每个位置都有 32,064 个候选分数。 |
| `tokenizer.decode(lm_head_output[0, -1].argmax())` | `'Paris'` | 在最后一个位置取最高分，再解码，得到这个词元。 |

**模型要解决的问题是，在已经读到的词元序列之后，哪个词元最适合接在后面？** 它先把前文的信息汇入最后一个位置的向量，再用这个向量给每个候选词元打分。这里的 `Paris` 是一次具体的选择。换输入、分词方式或解码策略，结果都可能改变。

理解这份 `print(model)` 需要三种证据。模块列表给出维度和可用组件，模型配置给出头数、位置编码和窗口等参数，`forward()` 决定实际运算顺序。下面以微软的 Phi-3 Mini 4K Instruct 配置和本地 `thellmbook` 环境的 Transformers 4.41.2 为准。Notebook 保存了输出，但没有锁定当时的权重修订号和实际运行版本。 [模型配置](https://huggingface.co/microsoft/Phi-3-mini-4k-instruct/blob/main/config.json) · [Transformers 4.41.2 实现](https://github.com/huggingface/transformers/blob/v4.41.2/src/transformers/models/phi3/modeling_phi3.py)

## 1　从一句话到一个新词元

`Phi3ForCausalLM` 是最外层。里面的 `model` 是 `Phi3Model`，负责把词元 ID 变成带上下文的向量。外层的 `lm_head` 负责打分。分词器独立于这两个模块，所以打印模型时看不到它。

下面以单条、无填充的输入为例。**B** 是批次大小，**T** 是输入词元数，**D** 是隐藏维度，**V** 是输出词表的大小。此处 B = 1，T = 6，D = 3,072，V = 32,064。

```mermaid
flowchart TD
    A["原文 · The capital of France is"] --> B["tokenizer 编码 · 1 × 6 个 ID"]
    B --> Z["当前 ID 序列 · 初始长度为 6"]
    Z --> C["embed_tokens 查表 · 初始为 1 × 6 × 3072"]
    C --> D["32 个 Phi3DecoderLayer 依次更新向量"]
    D --> E["最终 RMSNorm · 1 × 6 × 3072"]
    E --> F["lm_head 打分 · 1 × 6 × 32064"]
    F --> G["取最后一个位置 · 32064 个分数"]
    G --> H["贪心解码 argmax · 选出一个 ID"]
    H --> I["tokenizer 解码 · Paris"]
    H --> J["继续生成时追加这个 ID"]
    J --> Z
```

图中尺寸对应第一次前向传播。回到 ID 序列表示逻辑上的追加。实际生成可以复用前文的计算结果。模型无需把 `Paris` 转回字符串再分词。解码这一支只负责把内部编号展示给人。

**为什么最后一个位置能预测下一个词元？** 训练时，每个位置的预测目标向后错开一位。假设输入是 `A B C D`，位置 A 学着预测 B，位置 B 学着预测 C，位置 C 学着预测 D。训练样本里没有后续标签时，最后一个位置没有对应的训练目标。训练会提高正确续写的概率，例如用交叉熵损失 $-\log p(\text{目标词元})$ 衡量预测，目标概率越小，损失越大。推理时，最后一个位置恰好已经读完现有前文，可以用它预测尚未出现的下一个词元。 [训练标签与输出实现](https://github.com/huggingface/transformers/blob/v4.41.2/src/transformers/models/phi3/modeling_phi3.py#L1249-L1290)

## 2　输入层怎样把编号变成向量？

`Embedding(32064, 3072, padding_idx=32000)` 可以看成一张 32,064 行、3,072 列的参数表。输入 ID 是行号。如果一条输入包含 6 个 ID，查表得到 6 行，合起来就是 `[1, 6, 3072]`。

同一个 ID 在两个位置查到的初始向量相同。后面每层会结合各自可见的前文更新向量。**如果两个位置的词元相同，前文不同，最终向量就可能不同。** 一个反例是把同一个前缀放在两条不同的句子开头。因果模型在前缀处看不到后文，所以后面换词不会改变这个前缀的表示。第 8 节给出了验证代码。

`padding_idx=32000` 指定了嵌入层的填充行。它与注意力掩码各有分工。尤其要留意这份配置里 `pad_token_id` 和 `eos_token_id` 都是 32000。单凭 ID 分不清它是填充还是结束标记。批量输入时应保留分词器产生的 `attention_mask`。 [微软模型配置](https://huggingface.co/microsoft/Phi-3-mini-4k-instruct/blob/main/config.json) · [PyTorch Embedding](https://docs.pytorch.org/docs/stable/generated/torch.nn.Embedding.html)

## 3　一个解码器块实际执行了什么？

`ModuleList` 中的 0 至 31 是 32 层。每层有自己的参数，输入和输出都保持 `[B, T, 3072]`，因此上一层的输出可以直接交给下一层。

**打印次序和执行次序有差别。** 例如 `input_layernorm` 显示在 `self_attn` 后面，但实际先归一化再做注意力。两次加法保留了各分支的输入，这叫残差连接。 [Phi3DecoderLayer.forward](https://github.com/huggingface/transformers/blob/v4.41.2/src/transformers/models/phi3/modeling_phi3.py#L847-L866)

```mermaid
flowchart TD
    X["输入 x · B × T × 3072"] --> N1["input_layernorm · RMSNorm"]
    N1 --> A["self_attn · 读取可见的前文"]
    A --> D1["resid_attn_dropout · p = 0"]
    D1 --> S1["相加得到 h"]
    X -->|残差| S1
    S1 --> N2["post_attention_layernorm · RMSNorm"]
    N2 --> M["mlp · 逐位置变换特征"]
    M --> D2["resid_mlp_dropout · p = 0"]
    D2 --> S2["相加得到 y"]
    S1 -->|残差| S2
    S2 --> Y["交给下一层 · B × T × 3072"]
```

把概率为 0 的 Dropout 省略后，一层就可以写成两行。

```text
h = x + Attention(RMSNorm₁(x))
y = h + MLP(RMSNorm₂(h))
```

这两行里有一个容易漏掉的细节。**第二次相加用的是 h**，它已经包含注意力计算的结果。假如注意力分支和 MLP 分支的输出恰好全为零，这层就原样传递 x。这是检查残差路径的一种方法。

### RMSNorm 改变什么？

对每个位置的 3,072 个数分别计算均方根，再用学到的逐维权重调整尺度。公式里的 $g$ 是可训练向量，$\epsilon$ 在这个模型里是 $10^{-5}$。

$$
\operatorname{RMSNorm}(x)_i = g_i \frac{x_i}{\sqrt{\frac{1}{D}\sum_{j=1}^{D}x_j^2+\epsilon}}
$$

例如输入 `[3, 4]`，令权重都是 1，忽略很小的 $\epsilon$，输出约为 `[0.849, 1.131]`。这两个数的均值仍然大于零。**RMSNorm 不减均值**，也不会把不同词元混在一起。每层执行两次，32 层结束后还有一次最终的 `model.norm`。 [RMSNorm 实现](https://github.com/huggingface/transformers/blob/v4.41.2/src/transformers/models/phi3/modeling_phi3.py#L57-L70)

这份打印里三个 Dropout 的概率均为 0，配置中的注意力 Dropout 也为 0。它们不会随机丢弃特征。尤其是 `embed_dropout`，4.41.2 的 `Phi3Model.forward` 直接使用嵌入结果。仅凭模块名无法确定它是否执行。 [模型前向实现](https://github.com/huggingface/transformers/blob/v4.41.2/src/transformers/models/phi3/modeling_phi3.py#L1080-L1149)

## 4　自注意力怎样让最后一个位置读到 France？

先看一个具体问题。最后一个位置要续写法国首都，哪些前文信息值得读取？注意力为每个位置计算一组权重，再用这些权重组合前面的向量。它可以从 `France` 所在位置读取信息，也可以从其他位置读取已经整合过的上下文。**仅凭最终输出无法确定哪一层、哪一个头主要依赖了 France。** 这需要检查实际权重和干预实验。

### 4.1　为什么 3,072 变成 9,216？

`qkv_proj` 一次矩阵乘法产生三组向量。Q（查询）用于提出当前需要的信息，K（键）用于与查询匹配，V（值）提供按权重汇总的内容。它们是从同一个输入通过不同权重计算出来的。

这份配置有 32 个查询头和 32 个键值头。这里的 32 是每一层内部并行计算的头数。前面提到的 32 层则是依次执行的 32 个解码器块。这两个数恰好相同。每个头的维度是 3,072 ÷ 32 = 96。三组各占 3,072 维，合计 9,216。**单看 9,216 不能推出 32 个头**。例如 24 个头、每头 128 维，也能得到相同的总宽度。 [头数配置](https://huggingface.co/microsoft/Phi-3-mini-4k-instruct/blob/main/config.json) · [QKV 投影与拆分](https://github.com/huggingface/transformers/blob/v4.41.2/src/transformers/models/phi3/modeling_phi3.py#L263-L306)

```mermaid
flowchart TD
    X["归一化后的输入 · 1 × 6 × 3072"] --> P["qkv_proj · 1 × 6 × 9216"]
    P --> Q["Q · 1 × 32 × 6 × 96"]
    P --> K["K · 1 × 32 × 6 × 96"]
    P --> V["V · 1 × 32 × 6 × 96"]
    Q --> RQ["对 Q 应用 RoPE"]
    K --> RK["对 K 应用 RoPE"]
    RQ --> S["点积除以 √96 · 1 × 32 × 6 × 6"]
    RK --> S
    S --> M["因果掩码与 softmax"]
    M --> W["按权重汇总 V"]
    V --> W
    W --> C["拼接 32 个头 · 1 × 6 × 3072"]
    C --> O["o_proj 混合各头输出 · 1 × 6 × 3072"]
```

### 4.2　RoPE 怎样表示位置？

`rotary_emb` 根据位置生成正弦和余弦系数。每个头的 96 维组成 48 对，按不同频率旋转 Q 和 K。这个实现将前半和后半的对应维度配对，例如第 0 维和第 48 维。V 不参与旋转。

设位置 $i$ 的旋转为 $R_i$。两次旋转后的点积满足 $(R_i q)^\top(R_j k)=q^\top R_{j-i}k$。因此，固定原始 Q 和 K 时，比较结果能体现两个位置的相对距离。旋转本身不负责屏蔽未来。 [RoPE 实现](https://github.com/huggingface/transformers/blob/v4.41.2/src/transformers/models/phi3/modeling_phi3.py#L82-L107) · [维度配对与旋转](https://github.com/huggingface/transformers/blob/v4.41.2/src/transformers/models/phi3/modeling_phi3.py#L206-L238)

### 4.3　为什么模型不能偷看答案？

对一个头，位置 $i$ 和位置 $j$ 的匹配分数为 $q_i^\top k_j / \sqrt{96}$。缩放可以控制点积随维度增大而变大的趋势。加入掩码后，再沿可见的键位置做 softmax。

$$
A = \operatorname{softmax}\left(\frac{QK^\top}{\sqrt{96}}+M\right),\qquad H=AV
$$

下表是 6 个位置的因果可见性。行代表目标位置，列代表信息来源。✓ 表示允许参与计算，× 表示屏蔽。它描述计算规则，不能据此判断哪些词实际拿到了高权重。

| 查询位置 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 1 | ✓ | × | × | × | × | × |
| 2 | ✓ | ✓ | × | × | × | × |
| 3 | ✓ | ✓ | ✓ | × | × | × |
| 4 | ✓ | ✓ | ✓ | ✓ | × | × |
| 5 | ✓ | ✓ | ✓ | ✓ | ✓ | × |
| 6 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

假设某一行对三个可见位置的权重为 0.1、0.2、0.7，那么这一头的输出就是 $0.1v_1+0.2v_2+0.7v_3$。每个头各自计算，最后拼成 3,072 维，再由 `o_proj` 混合。这里的 softmax 在**位置**之间分配权重。生成时还有另一个 softmax，在**候选词元**之间分配概率。 [注意力计算](https://github.com/huggingface/transformers/blob/v4.41.2/src/transformers/models/phi3/modeling_phi3.py#L316-L352)

**长文本的边界条件**　这份配置的 `max_position_embeddings` 为 4,096，`sliding_window` 为 2,047。4.41.2 的普通注意力路径把窗口参数传给掩码函数。因此不能从“4K”推断每一层都直接访问全部 4,096 个位置。长序列的实际可见范围还要检查版本、注意力后端和掩码。上面的 6 个位置远小于窗口。 [配置](https://huggingface.co/microsoft/Phi-3-mini-4k-instruct/blob/main/config.json) · [掩码构造](https://github.com/huggingface/transformers/blob/v4.41.2/src/transformers/models/phi3/modeling_phi3.py#L1089-L1109)

## 5　MLP 为什么先扩到 16,384 再压回 3,072？

注意力让各位置交换信息。接下来，`Phi3MLP` 独立处理每个位置的向量。各位置使用同一组权重。这里有两路并行的线性变换，代码把它们合并成一次 `gate_up_proj`。

```mermaid
flowchart TD
    X["归一化后的 h · 3072 维"] --> P["gate_up_proj · 16384 维"]
    P --> G["前 8192 维 · gate"]
    P --> U["后 8192 维 · up"]
    G --> A["SiLU 激活"]
    A --> M["逐元素相乘 · 8192 维"]
    U --> M
    M --> D["down_proj · 3072 维"]
    D --> Y["与 h 相加"]
```

把其中一个位置的向量记为 $z$，那么这段计算可以写成

$
\operatorname{MLP}(z)=W_{\mathrm{down}}\big(\operatorname{SiLU}(W_{\mathrm{gate}}z)\odot W_{\mathrm{up}}z\big)
$

其中 $\odot$ 是逐元素相乘，$\operatorname{SiLU}(t)=t\cdot\operatorname{sigmoid}(t)$。这种门控结构叫 **SwiGLU**。当某个门控分量为 0 时，它对应的输出也为 0。若门控输入是 2，SiLU 约为 1.76，对应特征可以被放大。门控值也可能为负，因此把它解释成 0 到 1 之间的概率会出错。

**为什么只剩 8,192 维？** 前半与后半按相同下标相乘，两个数得到一个数。再由 `down_proj` 把这 8,192 个中间特征组合成 3,072 个数，便于和残差相加。这里的非线性和乘法让模型能根据输入改变特征之间的组合方式。 [Phi3MLP 实现](https://github.com/huggingface/transformers/blob/v4.41.2/src/transformers/models/phi3/modeling_phi3.py#L241-L256)

## 6　语言建模头怎样决定输出 Paris？

32 层计算结束后，`model.norm` 对最后的隐藏状态做一次 RMSNorm。设最后一个位置的向量为 $h$。输出层每一行权重 $w_i$ 对应一个候选词元。因为 `bias=False`，候选 $i$ 的原始分数就是 $s_i=w_i^\top h$。

- **分数**　32,064 个 logits 可以为负，也没有总和为 1 的要求。
- **概率**　对所有候选做 softmax，得到 $p_i=\exp(s_i)/\sum_j\exp(s_j)$。
- **选择**　贪心解码取最高分。softmax 保持分数排序，所以可以直接对 logits 做 `argmax`。采样则根据分布抽取，温度和候选筛选会改变实际分布。

举一个反例。若三个候选的分数是 `[2, 1.9, 1.8]`，最高分对应的概率也只有约 36.7%。贪心解码仍会选它。**Notebook 里的 `Paris` 只证明它在这次计算中被选中，无法推出它的概率很高，也无法证明模型在内部做了事实核验。**

输入嵌入表和输出头的权重形状都是 `[32064, 3072]`。这份配置的 `tie_word_embeddings=false`，两张表独立学习。相同的 ID 在输入侧选出一行向量，在输出侧标识一个候选分数。 [模型配置](https://huggingface.co/microsoft/Phi-3-mini-4k-instruct/blob/main/config.json) · [输出头实现](https://github.com/huggingface/transformers/blob/v4.41.2/src/transformers/models/phi3/modeling_phi3.py#L1260-L1275)

### 3.8B 参数从哪里来？

按照本章打印的结构计算。线性层没有偏置，每个 RMSNorm 有 3,072 个可训练的缩放系数。下面计算模型的参数总量，RoPE 的频率缓存和 Dropout 不计入。

| 部分 | 计算 | 参数量 |
|---|---:|---:|
| 输入嵌入 | 32,064 × 3,072 | 98,500,608 |
| 单层注意力 | 3,072 × (9,216 + 3,072) | 37,748,736 |
| 单层 MLP | 3,072 × (16,384 + 8,192) | 75,497,472 |
| 单层两次 RMSNorm | 2 × 3,072 | 6,144 |
| 32 个完整解码器块 | 32 × (37,748,736 + 75,497,472 + 6,144) | 3,624,075,264 |
| 最终 RMSNorm | 3,072 | 3,072 |
| 输出头 | 3,072 × 32,064 | 98,500,608 |
| **合计** | **输入嵌入 + 32 个块 + 最终归一化 + 输出头** | **3,821,079,552** |

按每个参数 2 字节估算，权重约 7.64 GB，即 7.12 GiB。这里使用十进制 GB 和二进制 GiB。实际运行还需要缓存、临时张量和框架开销，不能只用权重大小推算机器能否跑通。

## 7　为什么生成第二个词元时可以复用前文？

假设先输入 6 个词元，选出了 `Paris`。下一步要预测第 8 个词元。由于因果掩码，前 6 个位置看不到新增的第 7 个词元，所以它们在每一层的 K、V 都可以复用。

```mermaid
flowchart TD
    A["预填充 · 处理 6 个输入词元"] --> B["每层保存前 6 个位置的 K 和 V"]
    A --> C["选出第 7 个词元 Paris"]
    C --> D["解码 · 只计算新位置的 Q、K、V"]
    B --> E["新 Q 读取可见的旧 K、V 和当前 K、V"]
    D --> E
    E --> F["输出第 8 个词元的分数"]
    D --> G["更新各层缓存"]
    G -->|下一轮复用| B
```

**为什么通常缓存 K 和 V？** 新位置的查询需要和过去的键比较，并读取相应的值。历史查询已经完成了自己的计算。新位置需要自己的 Q。这里的缓存保存的是各层中间结果，模型权重没有变化。

按批次为 1、半精度、完整保留历史的情况估算，每多缓存一个位置，K 和 V 合计占用 $2\times32\times32\times96\times2=393216$ 字节，即 384 KiB。保留 4,096 个位置约 1.5 GiB。实际分配取决于缓存实现、数据类型、窗口和批次大小。

第 3 章 Notebook 保存的计时是开启缓存平均 6.66 秒，关闭缓存平均 21.9 秒，平均耗时之比约 3.29。两次都设置了 `max_new_tokens=100`，但上限不保证生成长度相同。记录也没有给出两次的实际词元数和完整硬件条件。**这组数据支持该次运行中缓存更快，不能直接当作通用加速倍数。** [本章计时单元](Chapter%203%20-%20Looking%20Inside%20LLMs.ipynb)

## 8　怎样自己验证这些判断？

### 验证一　直接调用模型与手动拆开是否等价？

在本章 Notebook 加载 `model` 和 `tokenizer` 后运行。这里刻意沿用原始字符串，便于比较教材结果。使用聊天模板会加入额外词元，输入长度也会变化。

```python
import torch
import transformers

model.eval()
cfg = model.config
print(transformers.__version__, type(model).__module__)
print(cfg.num_attention_heads, cfg.num_key_value_heads, cfg.sliding_window)
print("参数量", sum(p.numel() for p in model.parameters()))

ids = tokenizer("The capital of France is", return_tensors="pt").input_ids
ids = ids.to(model.get_input_embeddings().weight.device)
print("词元", tokenizer.convert_ids_to_tokens(ids[0].tolist()))

with torch.inference_mode():
    hidden = model.model(ids, use_cache=False).last_hidden_state
    scores = model.lm_head(hidden)
    direct = model(ids, use_cache=False).logits
    torch.testing.assert_close(scores.float(), direct.float())

    last = scores[0, -1].float()
    probs = last.softmax(dim=-1)
    print("形状", hidden.shape, scores.shape)
    print("概率和", probs.sum().item())
    for i in probs.topk(5).indices.tolist():
        print(i, repr(tokenizer.decode([i])), f"{probs[i].item():.2%}")
```

这里接受的检验是两条计算路径的 logits 在数值容差内一致。若形状或结果和教材不同，先检查实际打印的模块来源、分词结果、版本及精度。较新的 Transformers 版本可能只计算部分位置的 logits，需核对该版本的 `forward` 参数。 [新版 Phi-3 实现](https://github.com/huggingface/transformers/blob/main/src/transformers/models/phi3/modeling_phi3.py)

### 验证二　换掉最后一个词元，前面的分数会改变吗？

用相同长度的两条 ID 序列，只改变最后一个位置。再对原序列比较完整前向和缓存续算。这里使用单条、无填充的输入，排除了不同分词长度和填充位置的影响。

```python
def check_prefix_and_cache(model, ids, replacement_id):
    model.eval()
    changed = ids.clone()
    changed[0, -1] = replacement_id
    with torch.inference_mode():
        full = model(ids, use_cache=False).logits.float()
        other = model(changed, use_cache=False).logits.float()
        prefix = model(ids[:, :-1], use_cache=True)
        cached = model(
            ids[:, -1:], past_key_values=prefix.past_key_values, use_cache=True
        ).logits.float()

    print("前缀最大差值", (full[:, :-1] - other[:, :-1]).abs().max().item())
    print("末位最大差值", (full[:, -1] - other[:, -1]).abs().max().item())
    print("缓存最大差值", (full[:, -1] - cached[:, -1]).abs().max().item())

replacement = (ids[0, -1].item() + 1) % model.config.vocab_size
check_prefix_and_cache(model, ids, replacement)
```

**本地实测**　使用 PyTorch 2.3.1、Transformers 4.41.2，在 CPU 上构造了一个随机初始化的两层 Phi-3，隐藏维度 32，4 个头，词表大小 64。把最后一个 ID 从 20 改为 21，结果如下。

| 检查 | 最大绝对差值 | 解释 |
|---|---:|---|
| 前 5 个位置的 logits | 0 | 与因果掩码的预期一致。 |
| 第 6 个位置的 logits | 约 0.29249 | 改动确实影响了当前位置，排除了两次输入完全相同的情况。 |
| 整段重算与缓存续算的末位 logits | 约 2.98 × 10⁻⁸ | 浮点运算次序不同可以产生微小差异。 |

还检查了第一个注意力头，未来位置的权重最大值为 0。手动拆分的 MLP 和模型自带的 MLP 也通过了数值一致性检查。**这些实验验证的是运算结构。** 本地未加载完整预训练权重，`Paris` 和两组计时来自教材保存的输出。半精度、不同设备和不同注意力实现可能改变误差大小。即使分数很接近，前两名相差极小时，最终选择也可能不同。

要重现这个小实验，先运行上面代码中的 `check_prefix_and_cache` 函数定义，再运行下面的单元。这里使用独立变量，避免覆盖 Notebook 中的预训练模型。

```python
import torch
from transformers import Phi3Config, Phi3ForCausalLM

torch.manual_seed(7)
small_config = Phi3Config(
    vocab_size=64, hidden_size=32, intermediate_size=64,
    num_hidden_layers=2, num_attention_heads=4, num_key_value_heads=4,
    pad_token_id=0, bos_token_id=1, eos_token_id=2,
    rms_norm_eps=1e-5, sliding_window=2047, tie_word_embeddings=False,
)
small_model = Phi3ForCausalLM(small_config).eval()
small_ids = torch.tensor([[1, 4, 8, 12, 16, 20]])
check_prefix_and_cache(small_model, small_ids, 21)
```

回到最初的问题。对 `The capital of France is`，最后一个位置的向量包含模型从前文提取的信息。这个向量与 `Paris` 对应的输出权重做点积，得到本次最高分。如果要进一步判断 `France` 对这个选择有多重要，可以换成 `Italy`，同时检查分词长度、`Paris` 和 `Rome` 的分数变化。这个对照能观察模型对国名变化的敏感性，单次对照仍不足以定位具体负责的注意力头。
