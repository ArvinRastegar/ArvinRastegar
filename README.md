# Arvin Rastegar

Technical lead and main developer of the
[I-ADOPT Variable Description Service](https://github.com/ArvinRastegar/iadopt-variable-description-service), built by the GO FAIR
Foundation and the Karlsruhe Institute of Technology (KIT).

**[iadopt-variable-description-service](https://github.com/ArvinRastegar/iadopt-variable-description-service)**, the service. A sentence about a
measured variable becomes a structured description: a language model proposes the parts, a person reviews them. FastAPI and React. A release gate
sends 102 reference variables through it, 25 of them the prompt's own examples; it is run by hand.
[What was measured, and what went wrong](https://github.com/ArvinRastegar/iadopt-variable-description-service/blob/dev/docs/evaluation.md).

**[i-adopt-llm-based-service](https://github.com/ArvinRastegar/i-adopt-llm-based-service)**, the measurements behind it: 298 of 396 planned model
configurations on 97 variables, a study on choosing prompt examples, and entity linking with the raw answers kept.

Three results, with the files:

- The best model reached Close F1 0.4206 on 97 variables, and half of its configurations were lost to a token ceiling
  ([campaign log](https://github.com/ArvinRastegar/i-adopt-llm-based-service/blob/7405fb047e541a7c0e79670cf5f8196fe2ab5e9e/iadopt-lab/docs/campaign-log.md)).
- Ten repetitions each with 20, 25 and 30 prompt examples gave 0.456, 0.451 and 0.468; no difference is significant
  ([results](https://github.com/ArvinRastegar/i-adopt-llm-based-service/blob/7405fb047e541a7c0e79670cf5f8196fe2ab5e9e/iadopt-lab/few-shot-selection/shot-pool-30-results.md)).
- A chat model got 41 links right that a small reranker got wrong, and lost 29. The net gain cannot be told from zero
  ([report](https://github.com/ArvinRastegar/i-adopt-llm-based-service/blob/a077ebe0877afa3b1d5530321a0a02651f15664e/iadopt-linking/results/psnc-qwen3.8-27b-20261015/report.md)).
