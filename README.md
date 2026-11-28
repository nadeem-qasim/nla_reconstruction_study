# How reliable are natural language explanations of LLM activations? 


***Note: An unreviewed 15-hour research sprint; the results are limited by the data distribution and model families tested.***

## Abstract

AI agents can be tasked with monitoring other agents on several levels: behavior, reasoning traces, and internal thoughts of the model. The third category contains Natural Language AutoEncoders (NLAs). They convert a single activation of a large language model (LLM) into natural language output.
NLAs are trained unsupervised with an encoder decoder pair. Recent results found worse reconstruction errors on average from deleting true claims (*for a very particular definition of true).

My experiments on Qwen NLAs (7B and 27B) showed that despite an average gap, only claims in the last sentence of the explanations can be separated, and that at any chosen threshold for the reconstruction score, there's effectively no separation of the claims; the AUC is ~= 0.5.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793502373/lexical_client_uploads/rcyguljicpbpmk3zelpg.png)

> *true here means the claim can be inferred from input text
> **a necessary proxy for "model thoughts"   

## Experiments
- Data: Re-DocRED (Wikipedia introductions); 100 documents with cutoff to hold length constant
- Claims: Classified into true, false or irrelevant with an LLM-as-judge

Explanations were generated for the last token in each document.
They were split into claims, and labeled. I manually annotated 20 randomized text-and-claim pairs.

The scores were measured for each claim's individual deletion from the explanation.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793501250/lexical_client_uploads/vr3pf5hhcghzy0ktutxc.png)

AUROC tells us how well the FVE separate the claims; for a random pair of true and false claim, the probability that the true claim has a larger FVE drop.


| model                 | mean drop, true / false (pp) | AUROC (95% CI)       |
| --------------------- | ---------------------------- | -------------------- |
| Qwen2.5-7B, layer 20  | 1.58 / 0.94                  | 0.581 [0.551, 0.613] |
| Qwen3.6-27B, layer 42 | 4.15 / 2.66                  | 0.490 [0.451, 0.529] |


The average reconstruction score drop by claim-type (theme, entity, or detail) mirrored the original paper. For the 27B Qwen:

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793502323/lexical_client_uploads/ukykfzca7xeikg9cnj5a.png)

The average reconstruction score drop by location of the claim:

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793501657/lexical_client_uploads/goa4lavrondfvjmkzha5.png)

The results are limited by model family and size, dataset distribution, and variety of token-sites the activation is picked from.
