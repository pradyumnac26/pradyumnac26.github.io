
Before the attention mechanism was introduced, neural machine translation worked on Recurrent Neural Networks (RNNs) using an encoder-decoder setup.

Let's first understand how these earlier models worked, and what limitations and bottlenecks they had that led to the breakthrough of the attention mechanism. 

### The task: sequence to sequence translation

So the task on a high level is to translate say an English sentence to a spanish sentence, and our model that's a black box for now does it.

```mermaid
flowchart LR
    subgraph EN["English in"]
        direction LR
        E1["The"] ~~~ E2["weather"] ~~~ E3["is"] ~~~ E4["nice"] ~~~ E5["today"]
    end
    subgraph ES["Spanish out"]
        direction LR
        S1["Hace"] ~~~ S2["buen"] ~~~ S3["tiempo"] ~~~ S4["hoy"]
    end
    EN --> M["sequence to<br/>sequence model"]
    M --> ES

    classDef input fill:#60a5fa33,stroke:#5b8fd9
    classDef output fill:#34d39933,stroke:#3f9f63
    classDef model fill:#1e3a8a40,stroke:#1e3a8a,stroke-width:2px
    class E1,E2,E3,E4,E5 input
    class S1,S2,S3,S4 output
    class M model
```

### Inside the box: encoder and decoder

Now, lets go one layer deeper, as to what happens inside this box

```mermaid
block-beta
    columns 13
    ENC["ENCODER"]:5 space CV(["context<br/>vector"]):2 space DEC["DECODER"]:4
    space:13
    E1["The"] E2["weather"] E3["is"] E4["nice"] E5["today"] space:4 S1["Hace"] S2["buen"] S3["tiempo"] S4["hoy"]

    E1 --> ENC
    E2 --> ENC
    E3 --> ENC
    E4 --> ENC
    E5 --> ENC
    ENC --> CV
    CV --> DEC
    DEC --> S1
    DEC --> S2
    DEC --> S3
    DEC --> S4

    classDef word fill:transparent,stroke:#888888
    classDef encoder fill:#60a5fa33,stroke:#5b8fd9
    classDef decoder fill:#c084fc33,stroke:#a06cd5
    classDef context fill:#f59e0b40,stroke:#d97706,stroke-width:2px
    class E1,E2,E3,E4,E5,S1,S2,S3,S4 word
    class ENC encoder
    class DEC decoder
    class CV context
```

The sequence to sequence model has a encoder and a decoder. 

The encoder is responsible for taking the english tokens / embedding vectors as inputs, and what encoder does is that it converts this sequence into a single vector called as the context vector. 

Context vector captures the entire meaning present in the entire input. If input is longer, even then the context vector is expected to carry the meaning of the entire input. 

This context vector is then passed into decoder, this decoder then produces outputs / tokens sequentially. This final output is the english to spanish translation. 

Now let's drill down further to understand what is happening inside the encoder and the decoder. 

### How the encoder works

```mermaid
block-beta
    columns 13
    H0["h0"] space R1["RNN"] space R2["RNN"] space R3["RNN"] space R4["RNN"] space R5["RNN"] space CV(["context vector<br/>= h5"])
    space:13
    XL["embeddings"] space X1["x1"] space X2["x2"] space X3["x3"] space X4["x4"] space X5["x5"] space:2
    space:13
    WL["tokens"] space E1["The"] space E2["weather"] space E3["is"] space E4["nice"] space E5["today"] space:2

    H0 --> R1
    R1 -- "h1" --> R2
    R2 -- "h2" --> R3
    R3 -- "h3" --> R4
    R4 -- "h4" --> R5
    R5 -- "h5" --> CV
    E1 --> X1
    E2 --> X2
    E3 --> X3
    E4 --> X4
    E5 --> X5
    X1 --> R1
    X2 --> R2
    X3 --> R3
    X4 --> R4
    X5 --> R5

    classDef word fill:transparent,stroke:#888888
    classDef embedding fill:#34d39933,stroke:#3f9f63
    classDef rnn fill:#60a5fa33,stroke:#5b8fd9
    classDef hidden fill:transparent,stroke:#888888,stroke-dasharray:4 4
    classDef context fill:#f59e0b40,stroke:#d97706,stroke-width:2px
    classDef rowlabel fill:transparent,stroke:transparent
    class E1,E2,E3,E4,E5 word
    class X1,X2,X3,X4,X5 embedding
    class R1,R2,R3,R4,R5 rnn
    class H0 hidden
    class CV context
    class XL,WL rowlabel
```

*The same RNN cell, unrolled over five time steps. Each token is first looked up in an embedding table and turned into a vector (x1 to x5). At each step the RNN reads that embedding vector, along with the previous hidden state, and passes an updated hidden state forward. The last hidden state, h5, is the context vector.*

Hidden state is represented as h here, u can consider it as a vector. 

#### The encoder in math

The encoder reads the input words $x_1, x_2, \ldots, x_T$ one at a time and updates its hidden state at each step:

$$h_t = \tanh(W_{xh}\, x_t + W_{hh}\, h_{t-1} + b_h)$$

- $x_t$: the current input word (as a vector)
- $h_{t-1}$: the memory from the previous step
- $h_t$: the updated memory after reading word $t$
- $W_{xh}, W_{hh}$: learned weight matrices
- $b_h$: a learned bias
- $\tanh$: squashes values into the range −1 to 1 (see [[Tanh activation function]])

After reading the last word, the final hidden state becomes the context vector, a summary of the whole sentence:

$$c = h_T$$

### How the decoder works

```mermaid
block-beta
    columns 11
    OL["predicted<br/>word"] space O1["Hace"] space O2["buen"] space O3["tiempo"] space O4["hoy"] space O5["[END]"]
    space:11
    CV(["context vector<br/>= s0"]) space D1["RNN"] space D2["RNN"] space D3["RNN"] space D4["RNN"] space D5["RNN"]
    space:11
    YL["embeddings"] space Y1["y1"] space Y2["y2"] space Y3["y3"] space Y4["y4"] space Y5["y5"]
    space:11
    IL["input<br/>token"] space I1["[START]"] space I2["Hace"] space I3["buen"] space I4["tiempo"] space I5["hoy"]

    CV --> D1
    D1 -- "s1" --> D2
    D2 -- "s2" --> D3
    D3 -- "s3" --> D4
    D4 -- "s4" --> D5
    I1 --> Y1
    I2 --> Y2
    I3 --> Y3
    I4 --> Y4
    I5 --> Y5
    Y1 --> D1
    Y2 --> D2
    Y3 --> D3
    Y4 --> D4
    Y5 --> D5
    D1 --> O1
    D2 --> O2
    D3 --> O3
    D4 --> O4
    D5 --> O5

    classDef word fill:transparent,stroke:#888888
    classDef embedding fill:#34d39933,stroke:#3f9f63
    classDef rnn fill:#c084fc33,stroke:#a06cd5
    classDef output fill:#34d39933,stroke:#3f9f63,stroke-width:2px
    classDef context fill:#f59e0b40,stroke:#d97706,stroke-width:2px
    classDef rowlabel fill:transparent,stroke:transparent
    class I1,I2,I3,I4,I5 word
    class Y1,Y2,Y3,Y4,Y5 embedding
    class D1,D2,D3,D4,D5 rnn
    class O1,O2,O3,O4,O5 word
    class CV context
    class OL,YL,IL rowlabel
```

*The decoder is another RNN, unrolled one step per output word. Its starting hidden state is the context vector from the encoder. At each step it reads the embedding of the previous word (starting with a special [START] token), updates its hidden state, and predicts the next Spanish word. That predicted word is fed back in as the next step's input, and this repeats until it predicts [END].*


The RNNs take in the context vector which is s0, and and take in some random start input token, and produces the translation, and then for the next time step it takes in that first translated word along with the state s1 that was produced  to produce the next translated word, so it is sequential. This is the same autoregressive loop that LLMs still use today in the [[Decode|decode]] phase. 

#### The decoder in math

The decoder starts from the context vector and generates output words $y_1, y_2, \ldots$ one at a time.

Its hidden state updates using the previous output word, its own previous state, and the context:

$$s_t = \tanh(W_{ys}\, y_{t-1} + W_{ss}\, s_{t-1} + W_{cs}\, c + b_s)$$

Then it turns that state into a probability for every word in the vocabulary:

$$P(y_t) = \text{softmax}(W_o\, s_t + b_o)$$

- $y_{t-1}$: the word the decoder just produced
- $s_{t-1}$: the decoder's previous memory
- $c$: the context vector from the encoder
- softmax: converts scores into probabilities that add up to 1

The word with the highest probability is chosen, and it becomes the input for the next step. This repeats until the decoder outputs an end-of-sentence token.

### Problems with the RNN encoder-decoder

The Challenges or Flaws in this one are : 

1. **The context vector is a bottleneck.** The entire input sentence, no matter how long, has to be squeezed into one fixed-size vector. For "The weather is nice today" that is fine, but for a 50-word paragraph the same small vector has to hold everything, and information gets lost. In practice, translation quality dropped sharply as sentences got longer.

```mermaid
xychart-beta
    title "Translation quality vs sentence length (RNN encoder-decoder)"
    x-axis "Sentence length (words)" [10, 20, 30, 40, 50, 60]
    y-axis "BLEU score" 0 --> 30
    line [21, 20, 17, 14, 11, 8]
```

*BLEU measures how close a machine translation is to a human one (higher is better). The values are approximate, read off Figure 2 of [Bahdanau et al., 2014](https://arxiv.org/abs/1409.0473), which showed that the encoder-decoder's score keeps falling once sentences go past about 20 words.*

2. **Long-range dependencies.** In general english, words depend on other words far away in the sentence. For example :  "The teacher who was teaching a difficult topic to the students smiled". Who smiled? The teacher, not the students or the topic. But "smiled" comes 10 words after "teacher", and the words closest to it are "the students". To get this right, the model has to carry the information "the subject is the teacher" all the way through "who was teaching a difficult topic to the students" without letting those words overwrite it. The encoder reads one word at a time and keeps overwriting its hidden state, so by the time it reaches a later word, the information about an early word has been diluted through every step in between. The further apart two related words are, the harder it is for the RNN to connect them.

3. **[[Vanishing Gradient|Vanishing gradients]].** During training, the gradient travels backwards through every time step and gets multiplied by small numbers (like the [[Tanh activation function|tanh]] derivative) at each one, so it shrinks towards zero. Early words in a long sentence end up barely influencing learning. LSTMs and GRUs reduce this but don't fully fix it.

4. **Everything is sequential, so it is slow.** Step 2 cannot start until step 1 is done, in both the encoder and the decoder. This means the work can't be spread across a GPU in parallel, which makes training on large datasets slow. (Transformers removed this bottleneck: during training and during [[Prefill|prefill]], all input tokens are processed in parallel. Only generating the output stays sequential.)

5. **Mistakes snowball.** Each predicted word is fed back in as the next input. If the decoder gets one word wrong early on, every later step builds on that wrong word, and the rest of the translation can go off track.

### Where attention comes in

Attention was introduced to fix challenges 1 and 4, and it helps with long-range dependencies as well: instead of relying on one summary vector, the decoder gets to look at all of the encoder's hidden states (h1 to h5) at every step and decide which input words matter most for the word it is producing right now. Challenge 5 was only solved later by the Transformer, which drops the RNN entirely.

