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

## Parameter caluculation example
# GPT-3 Parameter Calculation

GPT-3 is a Transformer-based language model with the following architecture and parameters:

- **Model Type:** Transformer-based Language Model
- **Architecture:** Decoder-only Transformer
- **Layers:** Typically 96 layers, depending on the variant
- **Heads:** Typically 96 attention heads
- **Hidden Size:** Around 12,288 dimensions
- **Total Parameters:** 175 billion (175,000,000,000)

## Components of Parameter Calculation

### Embedding Parameters

1. **Token Embeddings:**
   - Size: \( V \times D \)
   - Where \( V \) is the vocabulary size (e.g., 50,000) and \( D \) is the hidden size (e.g., 12,288).

2. **Positional Embeddings:**
   - Size: \( L \times D \)
   - Where \( L \) is the maximum sequence length (e.g., 1,024) and \( D \) is the hidden size.

### Transformer Block Parameters

For each of the 96 layers:

1. **Attention Parameters:**
   - **Query, Key, Value Matrices:** Each of these has a size of \( D \times D \).
   - **Output Projection Matrix:** Size \( D \times D \).
   - Total per layer: \( 3 \times (D \times D) + (D \times D) = 4D^2 \)

2. **Feedforward Network Parameters:**
   - **First Linear Layer:** Size \( D \times 4D \) (expands the dimensions by a factor of 4).
   - **Second Linear Layer:** Size \( 4D \times D \) (reduces back to original dimensions).
   - Total per layer: \( (D \times 4D) + (4D \times D) = 8D^2 \)

3. **Layer Normalization and Biases:**
   - Typically, there are two layer normalization layers per transformer block, each with \( 2D \) parameters (weights and biases).
   - Total per layer: \( 4D \)

Combining all parameters for each layer:
- Total per layer: \( 4D^2 + 8D^2 + 4D = 12D^2 + 4D \)

### Total Parameters Calculation

1. **Embedding Parameters:**
   - Token Embeddings: \( V \times D \)
   - Positional Embeddings: \( L \times D \)

2. **Transformer Block Parameters:**
   - For 96 layers: \( 96 \times (12D^2 + 4D) \)

### Putting it all together:

\[ \text{Total Parameters} = (V \times D) + (L \times D) + 96 \times (12D^2 + 4D) \]

Plugging in the values (example values for illustration):

- Vocabulary size \( V \approx 50{,}000 \)
- Hidden size \( D = 12{,}288 \)
- Sequence length \( L = 1{,}024 \)
- Number of layers \( n = 96 \)

\[ \text{Total Parameters} = (50{,}000 \times 12{,}288) + (1{,}024 \times 12{,}288) + 96 \times (12 \times 12{,}288^2 + 4 \times 12{,}288) \]

Calculating the major components:

1. **Token Embeddings:** \( 50{,}000 \times 12{,}288 = 614{,}400{,}000 \)
2. **Positional Embeddings:** \( 1{,}024 \times 12{,}288 = 12{,}582{,}912 \)
3. **Transformer Block Parameters:**
   \[
   96 \times (12 \times 12{,}288^2 + 4 \times 12{,}288) \approx 96 \times (1{,}809{,}326{,}080 + 49{,}152) \approx 96 \times 1{,}809{,}375{,}232 = 173{,}700{,}822{,}272
   \]

Summing these:

\[ \text{Total Parameters} \approx 614{,}400{,}000 + 12{,}582{,}912 + 173{,}700{,}822{,}272 \approx 174{,}327{,}805{,}184 \]

This aligns closely with the total parameter count of 175 billion for GPT-3. The minor discrepancies are due to rounding and approximation.
