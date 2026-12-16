# Reviewer THve

Thank you for your insightful comments. We will address your concerns below.

# Weaknesses

**`W1&Q1:`** Can the authors provide more direct evidence that tokens receiving higher attention are indeed more important for the final embedding quality?

**`R1:`** 

---

**`W2&Q2:`** It is unclear how well the method works with fixed settings across different backbones and tasks.

**`R2:`** 

---

**`W3&:`** The paper could better clarify what makes this approach fundamentally different from existing prompt-based embedding and attention-based pooling methods.

**`R3:`** We would like to clarify the novelty of our method. First, the semantic compression prompt serves a different role in SCSP. PromptEOL uses them to extract text embeddings from the final prompt position, whereas SCSP uses them to estimate token importance within local chunks and guide the selection of original document-token representations. Furthermore, introducing these prompts requires additional modifications to positional encoding and attention masks to ensure that document tokens are encoded properly. Second, compared with attention-based pooling methods, our approach is specifically designed for long-text scenarios and additionally *leverages semantic compression prompts to select tokens within each chunk*. Our ablation studies validate the effectiveness of both semantic compression prompts and chunking. 

---

Finally, we sincerely appreciate your comments and insightful feedback.





# Reviewer 4Q2T

Thank you for your insightful comments. We will address your concerns below.

---

# Reviewer TWRK

Thank you for your insightful comments. We will address your concerns below.

---

# Reviewer GQDC

Thank you for your insightful comments. We will address your concerns below.

# Weaknesses

**`W1:`** The precise definition of token importance scores is not fully provided.

**`R1:`** We would like to clarify the scoring procedure. First, we use the last token of each semantic compression prompt as the attention query and extract its attention weights to the original tokens in the corresponding chunk. Second, for each layer and head, these weights are normalized over the original chunk tokens only, excluding all prompt tokens. All prompt tokens are also excluded from token selection and final mean pooling. Third, each document token's importance score is the maximum of its normalized attention weights across all layers and heads.

---

**`W2:`** The experiment results show that base model generally out-performs instruction-tuned model.

**`R2:`** As shown in Table 4, the instruction-tuned model outperforms the base model, and our method achieves a larger improvement on the base model than on the instruction-tuned model. This is because the instruction-tuned model has stronger instruction-following capabilities, whereas the base model is less aligned with instructions and therefore relies more on our method to remove condition-irrelevant information.

| Method                        | Backbone          | I.STSB        | TweetEmo | Amazon-R | Mean |
|--------------------------------|-----------------|---------------|----------|----------|------|
| PonTE                          | LLaMA3-8B       | 10.2/9.5      | 26.5     | 23.4     | 17.4 |
| **PonTE + SCS-DE (Ours)**      | LLaMA3-8B       | **25.9/24.2 (+15.7/14.7)** | **34.8 (+8.3)** | **26.9 (+3.5)** | **28.0 (+10.6)** |
| PonTE                          | LLaMA3-8B-Inst  | 33.9/29.5     | 39.9     | 34.8     | 34.5 |
| **PonTE + SCS-DE (Ours)**      | LLaMA3-8B-Inst  | **39.9/37.7 (+6.0/8.2)** | **45.5 (+5.6)** | **37.0 (+2.2)** | **40.0 (+5.5)** |
| PonTE                          | LLaMA3.1-8B     | 11.3/11.0     | 26.2     | 23.1     | 17.9 |
| **PonTE + SCS-DE (Ours)**      | LLaMA3.1-8B     | **25.5/23.1 (+14.2/12.1)** | **38.7 (+12.5)** | **25.9 (+2.8)** | **28.3 (+10.4)** |
| PonTE                          | LLaMA3.1-8B-Inst| 29.1/24.2     | 40.9     | 34.0     | 32.1 |
| **PonTE + SCS-DE (Ours)**      | LLaMA3.1-8B-Inst| **35.9/32.7 (+6.8/8.5)** | **44.8 (+3.9)** | **36.0 (+2.0)** | **37.4 (+5.3)** |
| PonTE                          | Qwen2.5-7B      | 9.3/9.1       | 35.2     | 25.9     | 19.9 |
| **PonTE + SCS-DE (Ours)**     | Qwen2.5-7B      | **14.5/11.8 (+5.2/2.7)** | **37.7 (+2.5)**| **28.2 (+2.3)**| **23.1 (+3.2)** |
| PonTE                          | Qwen2.5-7B-Instruct | 27.0/26.3 | 37.2     | 31.6     | 30.5 |
|**PonTE + SCS-DE (Ours)**     | Qwen2.5-7B-Instruct | **32.1/31.0 (+5.1/4.7)** | **42.1 (+4.9)** | **32.7 (+1.1)** | **34.5 (+4.0)**|



---

**`W3:`** Whether SCSP is applied only to the document side?

**`R3:`** Yes. Since queries are typically short, SCSP is applied only to documents.

---

**`W4:`** Variance and significance across multiple runs were not reported.

**`R4:`** Since our method operates only at the inference stage and does not involve any training, the results are deterministic across runs. The substantial improvements in the main experiments demonstrate the effectiveness of our method. Nevertheless, we acknowledge that some individual components may indeed make only marginal contributions.

---

**`W5:`** Qualitative analysis of selected tokens is lacking.

**`R5:`** 

---

Finally, we sincerely appreciate your comments and insightful feedback.



# References

`[1]` Out-of-the-Box Conditional Text Embeddings from Large Language Models, arXiv:2504.16411


