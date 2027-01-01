---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

# About Me

I’m currently a Ph.D. candidate at <a href="https://www.tsinghua.edu.cn/en/"><em class="entity-mention" style="--entity-color: #7B61C9"><img class="entity-logo" src="/images/logos/thu.png" alt="">Tsinghua University</em></a>. I am fortunate to collaborate with [Zheng Lian](https://zeroqiaoba.github.io/Homepage/), [Haoran Luo](https://haoranluo.net/), [Zhengxi Lu](https://lll6gg.github.io/), [Yuhao Shen](https://sylvan820.github.io/), and [Fan Zhang](https://zfkarl.github.io/).

My research interests focus on **LLM / MLLM reasoning, planning, and agentic reinforcement learning**. From 2024 to early 2025, my work mainly focus on high-quality and efficient reasoning for LLMs. My current research investigates post-training techniques for general agents, including agent skills, on-policy distillation (OPD), and reinforcement learning (RL).

# 🔥 News

<div class="scrollable-area">
  <ul>
    <li class="news-item"><span class="news-date">2026.12</span><span class="news-body">🎉 Two papers accepted to AAAI 2027. See you in Canada 🇨🇦!</span></li>
    <li class="news-item"><span class="news-date">2026.09</span><span class="news-body">🎉 Two papers accepted to NeurIPS 2026. See you in Sydney 🇦🇺!</span></li>
    <li class="news-item"><span class="news-date">2026.08</span><span class="news-body">🎉 Four papers accepted to EMNLP 2026. See you in Budapest 🇭🇺!</span></li>
    <li class="news-item"><span class="news-date">2026.08</span><span class="news-body">🚀 Released <a href="https://arxiv.org/abs/2608.05987">AgentOPSD</a>, <a href="https://arxiv.org/abs/2608.01837">PCSD</a>, <a href="https://arxiv.org/abs/2607.24280">MAPD</a>, and <a href="https://arxiv.org/abs/2608.14718">VideoGAIA</a>. AgentOPSD featured as 🤗 HF Daily Paper #1, introducing recursive credit update for SDAR.</span></li>
    <li class="news-item"><span class="news-date">2026.07</span><span class="news-body">🚀 Released <a href="https://jinyangwu.github.io/seed/">SEED</a>, a self-evolving on-policy distillation framework for agentic RL, featured as 🤗 HF Daily Paper #3!</span></li>
    <li class="news-item"><span class="news-date">2026.07</span><span class="news-body">🏆 <a href="https://aclanthology.org/2026.acl-long.879/">Double</a> received the SAC Highlight Award at <a href="https://2026.aclweb.org/">ACL 2026</a> (~50/12,148), selected as the best outstanding paper in the SAC batch!</span></li>
    <li class="news-item"><span class="news-date">2026.07</span><span class="news-body">🪑 Serving as Virtual Session Chair (Language Model) at <a href="https://2026.aclweb.org/">ACL 2026</a>.</span></li>
    <li class="news-item"><span class="news-date">2026.06</span><span class="news-body">🚀 Released <a href="https://arxiv.org/abs/2606.26790">OPID</a>, <a href="https://arxiv.org/abs/2606.30251">TACO</a>, <a href="https://arxiv.org/abs/2606.13707">Orchestra-o1</a>. OPID featured as 🤗 HF Daily Paper #3!</span></li>
    <li class="news-item"><span class="news-date">2026.05</span><span class="news-body">🚀 Released <a href="https://arxiv.org/abs/2605.06234">RobotEQ</a>, <a href="https://arxiv.org/abs/2605.15155">SDAR</a>. SDAR featured as 🤗 HF Daily Paper #2!</span></li>
    <li class="news-item"><span class="news-date">2026.05</span><span class="news-body">✈️🏛️ Attending VALSE 2026 at Wuhan 🇨🇳</span></li>
    <li class="news-item"><span class="news-date">2026.04</span><span class="news-body">🚀 Released <a href="https://arxiv.org/abs/2604.02268">SKILL0</a> on skill internalization, featured as 🤗 HF Daily Paper #2!</span></li>
    <li class="news-item"><span class="news-date">2026.04</span><span class="news-body">🎉 Six papers accepted to ACL 2026, including one oral and best paper candidate (<a href="https://aclanthology.org/2026.acl-long.879/">Double</a>). See you in San Diego 🇺🇸!</span></li>
    <li class="news-item"><span class="news-date">2026.02</span><span class="news-body">🎉 Two papers accepted to ICLR 2026! </span></li>
    <li class="news-item"><span class="news-date">2026.01</span><span class="news-body">✈️ Attended AAAI 2026 in Singapore 🇸🇬</span></li>
    <li class="news-item"><span class="news-date">2025.11</span><span class="news-body">🎉 Two papers accepted to AAAI 2026 (one oral presentation)!</span></li>
    <li class="news-item"><span class="news-date">2025.11</span><span class="news-body">✈️📍 Attending EMNLP 2025 in Suzhou 🇨🇳</span></li>
  </ul>
</div>

# 📝 Selected Publication

<small>* Equal contribution. † Corresponding author.</small>

## 🤖 Agentic Post Training

<div class='paper-box'><div class='paper-box-image'><div><div class="badge badge-acl">ACL 2026</div><img src='pub_images/spark.png' alt="SPARK" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SPARK: Strategic Policy-Aware Exploration via Dynamic Branching for Long-Horizon Agentic Learning](https://arxiv.org/abs/2601.20209)

**<u>Jinyang Wu</u>**, Shuo Yang, Changpeng Yang, Yuhao Shen, Shuai Zhang, Zhengqi Wen, Jianhua Tao

[Paper](https://arxiv.org/abs/2601.20209){:.btn-link .btn-paper} [<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/collections/Jinyang23/spark){:.btn-link .btn-hf} [Code](https://github.com/jinyangwu/SPARK){:.btn-link .btn-code} <a href="#" class="btn-link btn-bib" data-bib-key="wu2026spark">BIB</a>
<span class="paper-note">ACL 2026 Oral</span>
- We propose a policy-aware branching framework that allocates exploration budget to critical decision states, improving sample efficiency for long-horizon agentic RL.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge badge-acl">ACL 2026</div><img src='pub_images/atlas.png' alt="Atlas" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Atlas: Orchestrating Heterogeneous Models and Tools for Multi-Domain Complex Reasoning](https://arxiv.org/abs/2601.03872)

**<u>Jinyang Wu</u>**, Guocheng Zhai, Ruihan Jin, Jiahao Yuan, Yuhao Shen, Shuai Zhang, Zhengqi Wen, Jianhua Tao

[Paper](https://arxiv.org/abs/2601.03872){:.btn-link .btn-paper} [<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/papers/2601.03872){:.btn-link .btn-hf} <a href="#" class="btn-link btn-bib" data-bib-key="wu2026atlas">BIB</a>
- We introduce a dual-path framework for dynamic tool usage, combining cluster-based routing with RL-based multi-step routing for cross-domain reasoning.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge badge-preprint">Preprint</div><img src='pub_images/seed.png' alt="SEED" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SEED: Self-Evolving On-Policy Distillation for Agentic Reinforcement Learning](https://jinyangwu.github.io/seed/)

**<u>Jinyang Wu</u>**, Shuo Yang, Zhengxi Lu, Fan Zhang, Yuhao Shen, Lang Feng, Haoran Luo, Zheng Lian, Shuai Zhang, Zhengqi Wen, Jianhua Tao

[Paper](https://arxiv.org/pdf/2607.14777){:.btn-link .btn-paper} [<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/papers/2607.14777){:.btn-link .btn-hf} [Code](https://github.com/jinyangwu/SEED){:.btn-link .btn-code} <a href="#" class="btn-link btn-bib" data-bib-key="wu2026seed">BIB</a>
- We turn completed on-policy trajectories into evolving hindsight skills and dense token-level supervision for long-horizon agentic reinforcement learning.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge badge-preprint">Preprint</div><img src='pub_images/opid.png' alt="OPID" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[OPID: On-Policy Skill Distillation for Agentic Reinforcement Learning](https://arxiv.org/abs/2606.26790)

Shuo Yang*, **<u>Jinyang Wu*,†</u>**, Zhengxi Lu, Yuhao Shen, Fan Zhang, Lang Feng, Shuai Zhang, Haoran Luo, Zheng Lian, Zhengqi Wen, Jianhua Tao

[Paper](https://arxiv.org/abs/2606.26790){:.btn-link .btn-paper} [<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/collections/Jinyang23/opid){:.btn-link .btn-hf} [Code](https://github.com/jinyangwu/OPID){:.btn-link .btn-code} <a href="#" class="btn-link btn-bib" data-bib-key="yang2026opid">BIB</a>
- We extract hierarchical skill supervision from completed on-policy trajectories and convert hindsight skill signals into dense token-level advantages for agent training.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge badge-acl">EMNLP 2026</div><img src='pub_images/skill0.png' alt="SKILL0" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SKILL0: In-Context Agentic Reinforcement Learning for Skill Internalization](https://arxiv.org/abs/2604.02268)

Zhengxi Lu, Zhiyuan Yao, **<u>Jinyang Wu</u>**, Chengcheng Han, Qi Gu, Xunliang Cai, Weiming Lu, Jun Xiao, Yueting Zhuang, Yongliang Shen

[Paper](https://arxiv.org/abs/2604.02268){:.btn-link .btn-paper} [<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/papers/2604.02268){:.btn-link .btn-hf} [Code](https://github.com/ZJU-REAL/SkillZero){:.btn-link .btn-code} <a href="#" class="btn-link btn-bib" data-bib-key="lu2026skill0">BIB</a>
- We study skill internalization for agents, gradually withdrawing runtime skill context so the policy can acquire reusable behaviors into its parameters.
</div>
</div>

- <span class="pub-label pub-label-acl">NeurIPS 2026</span> [HyperSkill: Training-Free Omnimodal GRPO via Hypergraph-Indexed Skill-Library Evolution](https://openreview.net/forum?id=vk6Ou7cymq), Haoran Luo, Shangkai Lin, **<u>Jinyang Wu</u>**, Xinliang Zhou, Anh Tuan Luu&nbsp;&nbsp;<a href="#" class="btn-link btn-bib" data-bib-key="luo2026hyperskill">BIB</a>
- <span class="pub-label pub-label-preprint">Preprint</span> [TACO: Tool-Augmented Credit Optimization for Agentic Tool Use](https://arxiv.org/abs/2606.30251), Mingkuan Feng*, **<u>Jinyang Wu*,†</u>**, Hao Gu, Fangrui Lv, Ruihan Jin, Chuyuan Zhang, Zhengqi Wen, Jianhua Tao&nbsp;&nbsp;[<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/papers/2606.30251){:.btn-link .btn-hf} <a href="#" class="btn-link btn-bib" data-bib-key="feng2026taco">BIB</a>
- <span class="pub-label pub-label-preprint">Preprint</span> [SDAR: Self-Distilled Agentic Reinforcement Learning](https://arxiv.org/abs/2605.15155), Zhengxi Lu, Zhiyuan Yao, Zhuowen Han, Zi-Han Wang, **<u>Jinyang Wu</u>**, Qi Gu, Xunliang Cai, Weiming Lu, Jun Xiao, Yueting Zhuang, Yongliang Shen&nbsp;&nbsp;[<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/papers/2605.15155){:.btn-link .btn-hf} [Code](https://github.com/ZJU-REAL/SDAR){:.btn-link .btn-code} <a href="#" class="btn-link btn-bib" data-bib-key="lu2026sdar">BIB</a>
- <span class="pub-label pub-label-preprint">Preprint</span> [AgentOPSD: Recursive Self-Distillation for Agentic Reinforcement Learning](https://arxiv.org/abs/2608.05987), Zi-Han Wang, Zhengxi Lu, Zhiyuan Yao, **<u>Jinyang Wu</u>**, Jie Wu, Zhengzhou Cai, Yueqing Sun, Ziang Ye, Linji Hao, Qi Gu, Xunliang Cai, Yongliang Shen, Yujiu Yang&nbsp;&nbsp;[<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/papers/2608.05987){:.btn-link .btn-hf} [Code](https://github.com/ZethWang/AgentOPSD){:.btn-link .btn-code} <a href="#" class="btn-link btn-bib" data-bib-key="wang2026agentopsd">BIB</a>
- <span class="pub-label pub-label-preprint">Preprint</span> [VideoGAIA: A Benchmark for General AI Assistants on Agentic Video Understanding](https://arxiv.org/abs/2608.14718), Fan Zhang, Guangming Yao, **<u>Jinyang Wu</u>**, Hao Wu, Zheng Lian, Xinyu Geng, Jingdong Chen, Yi Yuan, Pheng-Ann Heng&nbsp;&nbsp;[<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/papers/2608.14718){:.btn-link .btn-hf} [Code](https://github.com/zfkarl/VideoGAIA){:.btn-link .btn-code} <a href="#" class="btn-link btn-bib" data-bib-key="zhang2026videogaia">BIB</a>
- <span class="pub-label pub-label-preprint">Preprint</span> [Orchestra-o1: Omnimodal Agent Orchestration](https://arxiv.org/abs/2606.13707), Fan Zhang, Vireo Zhang, Shengju Qian, Haoxuan Li, Hao Wu, **<u>Jinyang Wu</u>**, Donghao Zhou, Zhihong Zhu, Zheng Lian, Xin Wang, Pheng-Ann Heng&nbsp;&nbsp;[<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/papers/2606.13707){:.btn-link .btn-hf} [Code](https://github.com/zfkarl/Orchestra-o1){:.btn-link .btn-code} <a href="#" class="btn-link btn-bib" data-bib-key="zhang2026orchestra">BIB</a>
- <span class="pub-label pub-label-preprint">Preprint</span> [OdysseyArena: Benchmarking Large Language Models For Long-Horizon, Active and Inductive Interactions](https://arxiv.org/abs/2602.05843), Fangzhi Xu, Hang Yan, Qiushi Sun, **<u>Jinyang Wu</u>**, Zixian Huang, Muye Huang, Jingyang Gong, Zichen Ding, Kanzhi Cheng, Yian Wang, Xinyu Che, Zeyi Sun, Jian Zhang, Zhangyue Yin, Haoran Luo, Xuanjing Huang, Ben Kao, Jun Liu, Qika Lin&nbsp;&nbsp;[<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/datasets/xufangzhi/OdysseyArena){:.btn-link .btn-hf} [Code](https://github.com/xufangzhi/Odyssey-Arena){:.btn-link .btn-code} <a href="#" class="btn-link btn-bib" data-bib-key="xu2026odysseyarena">BIB</a>
- <span class="pub-label pub-label-preprint">Preprint</span> [RobotEQ: Transitioning from Passive Intelligence to Active Intelligence in Embodied AI](https://arxiv.org/abs/2605.06234), Kuofei Fang, Xinyi Che, Haomin Ouyang, Shufan Zhang, Xuehao Wang, Qi Liu, Liyi Liu, Chenqi Zhang, Wenxi Cai, Wenyu Dai, **<u>Jinyang Wu</u>**, Fan Zhang, Haoyu Chen, Bin He, Zheng Lian&nbsp;&nbsp;[<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/datasets/Tongji-Emotion/Robot-EQ){:.btn-link .btn-hf} <a href="#" class="btn-link btn-bib" data-bib-key="fang2026roboteq">BIB</a>

## 🧠 LLM Reasoning

<div class='paper-box'><div class='paper-box-image'><div><div class="badge badge-acl">ACL 2026</div><img src='pub_images/thoughticr.png' alt="ThoughtICR" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Beyond Examples: Towards Automated Thought-level In-Context Reasoning for Large Language Models](https://arxiv.org/abs/2411.18478)

**<u>Jinyang Wu</u>**, Mingkuan Feng, Shuai Zhang, Feihu Che, Zhengqi Wen, Chonghua Liao, Ling Yang, Haoran Luo, Zheng Lian, Jianhua Tao

[Paper](https://arxiv.org/abs/2411.18478){:.btn-link .btn-paper} [<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/papers/2411.18478){:.btn-link .btn-hf} [Code](https://github.com/jinyangwu/ThoughtICR){:.btn-link .btn-code} <a href="#" class="btn-link btn-bib" data-bib-key="wu2026thoughticr">BIB</a>
- We shift in-context reasoning from example-level imitation to reusable thought patterns, enabling automated and efficient reasoning guidance.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge badge-acl">ACL 2026</div><img src='pub_images/templaterl.png' alt="TemplateRL" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[TemplateRL: Structured Template-Guided Reinforcement Learning for LLM Reasoning](https://arxiv.org/abs/2505.15692)

**<u>Jinyang Wu</u>**, Chonghua Liao, Mingkuan Feng, Shuai Zhang, Zhengqi Wen, Haoran Luo, Ling Yang, Huazhe Xu, Jianhua Tao

[Paper](https://arxiv.org/abs/2505.15692){:.btn-link .btn-paper} [<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/papers/2505.15692){:.btn-link .btn-hf} <a href="#" class="btn-link btn-bib" data-bib-key="wu2026templaterl">BIB</a>
- We augment policy optimization with structured templates, improving high-quality rollout generation and stabilizing RL training for reasoning.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge badge-acl">ACL 2026</div><img src='pub_images/double.png' alt="Double" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Double: Breaking the Acceleration Limit via Double Retrieval Speculative Parallelism](https://arxiv.org/abs/2601.05524)

Yuhao Shen, Tianyu Liu, Junyi Shen, **<u>Jinyang Wu</u>**, Quan Kong, Li Huan, Cong Wang

[Paper](https://arxiv.org/abs/2601.05524){:.btn-link .btn-paper} [<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/papers/2601.05524){:.btn-link .btn-hf} [Code](https://github.com/Sylvan820/Double1){:.btn-link .btn-code} <a href="#" class="btn-link btn-bib" data-bib-key="shen2026double">BIB</a>
<span class="paper-note">ACL 2026 Best Paper Candidate (SAC Highlight/Oral)</span>
- We bridge speculative decoding and retrieval-based guidance to push inference acceleration beyond conventional parallel speculative decoding limits.
</div>
</div>

- <span class="pub-label pub-label-acl">ACL 2026</span> [Two-Stage Regularization-Based Structured Pruning for LLMs](https://arxiv.org/abs/2505.18232), Mingkuan Feng*, **<u>Jinyang Wu*</u>**, Siyuan Liu, Shuai Zhang, Ruihan Jin, Feihu Che, Pengpeng Shao, Zhengqi Wen, Jianhua Tao&nbsp;&nbsp;[Code](https://github.com/fmk345/TRSP){:.btn-link .btn-code} <a href="#" class="btn-link btn-bib" data-bib-key="feng2026trsp">BIB</a>
- <span class="pub-label pub-label-acl">AAAI 2026</span> From Imitation to Discrimination: Toward A Generalized Curriculum Advantage Mechanism Enhancing Cross-Domain Reasoning Tasks, Changpeng Yang*, **<u>Jinyang Wu*</u>**, Yuchen Liu, Shuai Zhang, Yang Li, Qiliang Liang, Hongzhen Wang, Shuai Nie, Jiaming Xu, Runyu Shi, Ying Huang, Guoquan Zhang&nbsp;&nbsp;[<img src='./images/svgs/huggingface_logo.svg' alt="">HF](https://huggingface.co/papers/2512.02580){:.btn-link .btn-hf} <a href="#" class="btn-link btn-bib" data-bib-key="yang2026imitation">BIB</a>
- <span class="pub-label pub-label-acl">ICLR 2026</span> [Exploring Knowledge Purification in Multi-Teacher Knowledge Distillation for LLMs](https://arxiv.org/abs/2602.01064), Ruihan Jin, Pengpeng Shao, Zhengqi Wen, **<u>Jinyang Wu†</u>**, Mingkuan Feng, Shuo Yang, Chu Yuan Zhang, Jianhua Tao&nbsp;&nbsp;<a href="#" class="btn-link btn-bib" data-bib-key="jin2026knowledgepurification">BIB</a>
- <span class="pub-label pub-label-acl">ICLR 2026</span> [Attend to the Active: Structure-Aware Dynamic Attention in LLMs for Compositional Instruction Following](https://iclr.cc/virtual/2026/poster/10006691), Fangrui Lv, Yulei Qin, Ruixin Hong, Liang Jian, **<u>Jinyang Wu</u>**, Ke Li, Xing Sun, Changshui Zhang&nbsp;&nbsp;<a href="#" class="btn-link btn-bib" data-bib-key="lv2026attendactive">BIB</a>

## 🧬 Biomedical AI
- <span class="pub-label pub-label-journal">Briefings in Bioinformatics 2023</span> [KGETCDA: An Efficient Representation Learning Framework Based on Knowledge Graph Encoder from Transformer for Predicting circRNA-Disease Associations](https://academic.oup.com/bib/article/24/5/bbad292/7242591?__cf_chl_f_tk=bHtbjkBuag5EGQzPvQ5Wv_3uDGaoVZx96QhBiYaevHY-1782837345-1.0.1.1-5uwCl9MlVGSzJTYCeael6d08JUcFHCzAXeAGkBvTzBA), **<u>Jinyang Wu</u>**, Zhiwei Ning, Yidong Ding, Ying Wang, Qinke Peng, Laiyi Fu
- <span class="pub-label pub-label-journal">IEEE JBHI 2023</span> [BertNDA: A Model Based on Graph-BERT and Multi-Scale Information Fusion for ncRNA-Disease Association Prediction](https://ieeexplore.ieee.org/document/10239308/), Zhiwei Ning, **<u>Jinyang Wu</u>**, Yidong Ding, Ying Wang, Qinke Peng, Laiyi Fu

# 🧑‍⚖️ Academic Services

### Journal Reviewer
- Expert Systems With Applications (ESWA).
- ACM Transactions on Multimedia Computing, Communications, and Applications (TOMM).

### Conference Reviewer
- **Top-tier ML/AI Conferences**: NeurIPS (2025–2026), ICML (2026-2027), ICLR (2026-2027), AAAI (2026–2027).
- **Top-tier CV Conferences**: CVPR (2026-2027), ECCV (2026).
- **Top-tier NLP Conferences**: ACL ARR (2026).
