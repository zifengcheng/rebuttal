# Reviewer THve

Thank you for your insightful comments. We will address your concerns below.

# Weaknesses

**`W1&Q1:`** Can the authors provide more direct evidence that tokens receiving higher attention are indeed more important for the final embedding quality?

**`R1:`** Following your suggestion, we divide the tokens into ten groups based on their attention scores and evaluate the performance of each group separately. The results on Mistral-7B-Instruct-v0.3 with an 8,192-token context length show that tokens with the highest attention scores achieve the best performance. This demonstrates that tokens receiving higher attention scores are indeed more important for text embedding.

| Attention Rank | QMSum | 2WikiMQA | SumFD | NQA | MultiFieldQA | Avg |
|---|---|---|---|---|---|---|
| Top 10% | | | | | | |
| 10%–20% | | | | | | |
| 20%–30% | | | | | | |
| 30%–40% | | | | | | |
| 40%–50% | | | | | | |
| 50%–60% | | | | | | |
| 60%–70% | | | | | | |
| 70%–80% | | | | | | |
| 80%–90% | | | | | | |
| Bottom 10% | | | | | | |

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

# Weaknesses

**`W1:`** 

**`R1:`** 

---

**`W2:`** Comparisons with simple token selection methods based on TF-IDF.

**`R2:`** 

---

**`W3 & Q2:`** Can the authors verify SCSP by gradually adding irrelevant content to documents while keeping the relevant information unchanged?

**`R3:`** 

---

**`W4:`** The relevance to The Web Conference is limited.

**`R4:`** Our work studies long-context embedding, a task closely related to Web search and Web content analysis. The Web contains extensive long-form content, including articles, reports, and technical documents. Identifying documents relevant to users' information needs is an important part of making this content searchable and accessible. Besides, the Best Paper at WWW 2023 [1] also focused on embedding-related research. We will further strengthen this connection in the camera-ready version.


---

**Q3:** How is the attention mask adapted to GritLM and NV-Embed?

**A3:** 

---

Finally, we sincerely appreciate your comments and insightful feedback.

# References

`[1]` A Single Vector Is Not Enough: Taxonomy Expansion via Box Embeddings, WWW 2023


# Reviewer TWRK

Thank you for your insightful comments. We will address your concerns below.


**Q6:** Add run counts/variance, unify the configuration reporting, and fix the notation.

**A6:** Our method only involves inference, so the results are deterministic across runs. We follow the configurations described in Section 4.1. We do not extensively search over hyperparameters, so some configurations may yield better performance than others. We will also unify the notation throughout the paper.

---

# Reviewer GQDC

Thank you for your insightful comments. We will address your concerns below.

# Weaknesses

**`W1:`** The precise definition of token importance scores is not fully provided.

**`R1:`** We would like to clarify the scoring procedure. First, we use the last token of each semantic compression prompt as the attention query and extract its attention weights to the original tokens in the corresponding chunk. Second, for each layer and head, these weights are normalized over the original chunk tokens only, excluding all prompt tokens. All prompt tokens are also excluded from token selection and final mean pooling. Third, each document token's importance score is the maximum of its normalized attention weights across all layers and heads.

---

**`W2-1:`** The main results focus primarily on retrieval; tasks such as clustering, STS, and long-document classification are missing.

**`R2-1:`** 

---

**`W2-2:`** Whether a length of 512 constitutes “long context” is also open to discussion.

**`R2-2:`** The context length of 512 in the main experiments follows the setting adopted by HTP [1]. We also explore performance under longer context lengths in Figure 3(a), and the results demonstrate that our method consistently achieves substantial performance improvements.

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

`[1]` Hierarchical Token Prepending: Enhancing Information Flow in Decoder-based LLM Embeddings, ACL 2026


