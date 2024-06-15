https://medium.com/@georgeanil/visualizing-size-of-large-language-models-ec576caa5557




| Model         | Parameters         |
|---------------|--------------------|
| GPT-1         | 117 million        |
| GPT-2         | 1.5 billion        |
| GPT-3.5       | 175 billion        |
| GPT-4         | Unknown (not disclosed <=1.5 Trillion) |
| Bard          | Unknown (not disclosed <=1.6 Trillion) |
| LLaMA 2       | 70 billion         |
| LLaMA 3       | 120 billion        |
| Flan-UL2      | 20 billion         |
| BLOOM         | 176 billion        |
| Gemini Ultra  | 96 billion         |
| Gemini Latest | 280 billion        |
| Claude        | Unknown (not disclosed) |
| PaLM 2        | 540 billion (largest publicly known) |
| Mistral       | 7 billion          |
| Grok          | Unknown (not disclosed) |
| T5-XXL        | 11 billion         |
| Codex-12B     | 28.8 billion       |

# GPT-3 Parameter Calculation

GPT-3 Parameter Calculation
Model Overview
Model Type: Transformer-based Language Model
Architecture: Decoder-only Transformer
Layers: Typically 96 layers
Heads: Typically 96 attention heads
Hidden Size: Around 12,288 dimensions
Total Parameters: 175 billion (175,000,000,000)
Components of Parameter Calculation
Embedding Parameters
Token Embeddings:

Size: 
𝑉
×
𝐷
V×D where 
𝑉
V is the vocabulary size and 
𝐷
D is the hidden size.
Positional Embeddings:

Size: 
𝐿
×
𝐷
L×D where 
𝐿
L is the maximum sequence length and 
𝐷
D is the hidden size.
Transformer Block Parameters
For each of the 96 layers:

Attention Parameters:

Query, Key, Value Matrices: Size 
𝐷
×
𝐷
D×D
Output Projection Matrix: Size 
𝐷
×
𝐷
D×D
Total per layer: 
4
×
𝐷
2
4×D 
2
 
Feedforward Network Parameters:

First Linear Layer: Size 
𝐷
×
4
𝐷
D×4D
Second Linear Layer: Size 
4
𝐷
×
𝐷
4D×D
Total per layer: 
8
𝐷
2
8D 
2
 
Layer Normalization and Biases:

Total per layer: 
4
𝐷
4D
Total Parameters Calculation
Embedding Parameters:

Token Embeddings: 
𝑉
×
𝐷
V×D
Positional Embeddings: 
𝐿
×
𝐷
L×D
Transformer Block Parameters:

For 96 layers: 
96
×
(
12
𝐷
2
+
4
𝐷
)
96×(12D 
2
 +4D)
Total Parameters
Total Parameters
=
(
𝑉
×
𝐷
)
+
(
𝐿
×
𝐷
)
+
96
×
(
12
𝐷
2
+
4
𝐷
)
Total Parameters=(V×D)+(L×D)+96×(12D 
2
 +4D)
Substituting example values:

Vocabulary size 
𝑉
≈
50
,
000
V≈50,000
Hidden size 
𝐷
=
12
,
288
D=12,288
Sequence length 
𝐿
=
1
,
024
L=1,024
Number of layers 
𝑛
=
96
n=96
Total Parameters
≈
174
,
327
,
805
,
184
Total Parameters≈174,327,805,184
This calculation closely aligns with the total parameter count of 175 billion for GPT-3.





markdown format

ChatGPT
Here's the information in markdown format:

GPT-3 Parameter Calculation
Model Overview
Model Type: Transformer-based Language Model
Architecture: Decoder-only Transformer
Layers: Typically 96 layers
Heads: Typically 96 attention heads
Hidden Size: Around 12,288 dimensions
Total Parameters: 175 billion (175,000,000,000)
Components of Parameter Calculation
Embedding Parameters
Token Embeddings:

Size: 
𝑉
×
𝐷
V×D, where 
𝑉
V is the vocabulary size and 
𝐷
D is the hidden size.
Positional Embeddings:

Size: 
𝐿
×
𝐷
L×D, where 
𝐿
L is the maximum sequence length and 
𝐷
D is the hidden size.
Transformer Block Parameters
For each of the 96 layers:

Attention Parameters:

Query, Key, Value Matrices: Size 
𝐷
×
𝐷
D×D
Output Projection Matrix: Size 
𝐷
×
𝐷
D×D
Total per layer: 
4
×
𝐷
2
4×D 
2
 
Feedforward Network Parameters:

First Linear Layer: Size 
𝐷
×
4
𝐷
D×4D
Second Linear Layer: Size 
4
𝐷
×
𝐷
4D×D
Total per layer: 
8
𝐷
2
8D 
2
 
Layer Normalization and Biases:

Total per layer: 
4
𝐷
4D
Total Parameters Calculation
Embedding Parameters:

Token Embeddings: 
𝑉
×
𝐷
V×D
Positional Embeddings: 
𝐿
×
𝐷
L×D
Transformer Block Parameters:

For 96 layers: 
96
×
(
12
𝐷
2
+
4
𝐷
)
96×(12D 
2
 +4D)
Total Parameters
Total Parameters
=
(
𝑉
×
𝐷
)
+
(
𝐿
×
𝐷
)
+
96
×
(
12
𝐷
2
+
4
𝐷
)
Total Parameters=(V×D)+(L×D)+96×(12D 
2
 +4D)
Substituting example values:

Vocabulary size 
𝑉
≈
50
,
000
V≈50,000
Hidden size 
𝐷
=
12
,
288
D=12,288
Sequence length 
𝐿
=
1
,
024
L=1,024
Number of layers 
𝑛
=
96
n=96
Total Parameters
≈
174
,
327
,
805
,
184
Total Parameters≈174,327,805,184
This calculation closely aligns with the total parameter count of 175 billion for GPT-3.