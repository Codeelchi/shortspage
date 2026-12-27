---
title: "Ling 3.3 Flash: Active Parameters Are Not Memory"
slug: "ling-3-3-flash-active-parameters"
youtubeId: "Cz50qVCq1yo"
youtubeUrl: "https://www.youtube.com/shorts/Cz50qVCq1yo"
description: "The model card describes 560B total parameters and 25B active per token. Active compute and total weight storage are different questions, so review the deployment requirements before choosing hardware."
hook: "25B active parameters does not mean a 25B model footprint."
category: "AI News"
publishedAt: "2026-12-27T12:20:07Z"
featured: false
tags: ["Ling","MoE","AI Models"]
duration: "0:57"
thumbnail: "thumbs/ling.jpg"
sources:
  - name: "Model card"
    url: "https://huggingface.co/inclusionAI/Ling-3.3-flash"
  - name: "SGLang deployment guide"
    url: "https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.3-flash"
---

A mixture-of-experts architecture activates a subset of its parameters for each token. That number alone does not determine the memory required to deploy the full model. Check the precise weight format, parallelism and context length for your workload.
