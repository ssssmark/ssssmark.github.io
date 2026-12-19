---
permalink: /
title: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

I’m currently a second year master student at Fudan University at the School of Computer Science of Fudan University. I am a member of [Fudan NLP Lab](https://nlp.fudan.edu.cn/), advised by Prof. [Xuanjing Huang (黄萱菁)](https://xuanjing-huang.github.io/) and Associate Prof. [Tao Gui(桂 韬)](https://guitaowufeng.github.io/). I got my bachelor's degree from Tongji University, advised by Associate Prof. [Dawei Cheng](http://cs1.tongji.edu.cn/~dawei/).

I study **LLM agents**, especially **working agents**, with a focus on **reinforcement learning**, **agent memory**, and **data-centric AI**.

# 🔥 News
- *2026.12*: &nbsp;🎉 Three papers accepted at **ICLR 2027** — [CAFE](#cafe), [WorkForge](https://arxiv.org/abs/2610.04906), and [RAR²](https://arxiv.org/abs/2611.39795)! <span style="display: inline-block;">See you in San Francisco! 🇺🇸</span>
- *2026.8*: &nbsp;🎉🎉 Our paper **Entropy Is Not Enough: Unlocking Effective Reinforcement Learning for Visual Reasoning via Vision-Anchored Token Selection** is accepted by EMNLP 2026 Findings!
- *2026.1*: &nbsp;🎉🎉 Our paper **Unlocking the Essence of Beauty: Advanced Aesthetic Reasoning with Relative-Absolute Policy Optimization**  is accepted by ICLR 2026! See you in Brazil🇧🇷!
- *2025.12*: &nbsp;🎉🎉 Our Agent memory survey  **Memory in the Age of AI Agents** is released on [arXiv](https://arxiv.org/abs/2512.13564)!
- *2025.5*: &nbsp;🎉🎉 Our paper  **Masrouter: Learning to route llms for multi-agent systems** is accepted by ACL 2025 Main!



# 💻 Internships
- <span style="display: inline-flex; align-items: center; justify-content: center; width: 160px; height: 75px; vertical-align: middle; margin-right: 10px;"><img src="/images/tencent_logo.png" alt="Tencent" style="max-width: 160px; max-height: 50px;"></span><span style="display: inline-block; vertical-align: middle;">**2026.5 - now**<br>Tencent Hunyuan, LLM Department <br>Shanghai, China</span>
- <span style="display: inline-flex; align-items: center; justify-content: center; width: 160px; height: 75px; vertical-align: middle; margin-right: 10px;"><img src="/images/ByteDance_logo_English.png" alt="Bytedance" style="max-width: 160px; max-height: 50px;"></span><span style="display: inline-block; vertical-align: middle;">**2025.4 - 2026.4**<br>Bytedance, Data-Capcut AIGC research <br>Shanghai, China</span>

# 📝 Selected Publications
<small>† Equal contribution</small>

<div class="paper-box" id="cafe">
  <div class="paper-box-image">
    <a href="/images/cafe.png"><img src="/images/cafe.png" alt="CAFE alternates between training a search agent and training its critic." width="3300" height="1286"></a>
  </div>
  <div class="paper-box-text" markdown="1">
<div class="paper-venues">
  <span class="badge">ICLR 2027</span>
  <a class="badge" href="https://openreview.net/forum?id=hQh2nxC0p3">NeurIPS 2026 Meta-Agents Workshop</a>
</div>

### CAFE: Self-Improving Search Agents Need Co-Evolving Feedback

**Boyang Liu**<sup>†</sup>, Senjie Jin<sup>†</sup>, Peixin Wang<sup>†</sup>, Zhangyue Yin, Yibo Wang, Yuhao Zhou, et al.

**CAFE** trains a single model as both a search agent and a critic. The agent learns when to ask for feedback. The critic learns how to correct a search by comparing successful and failed attempts that share the same initial steps.

[Paper](https://arxiv.org/abs/2608.24794) · [PDF](https://arxiv.org/pdf/2608.24794)

  </div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2026 Findings</div><img src='../images/vepo.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

### Entropy Is Not Enough: Unlocking Effective Reinforcement Learning for Visual Reasoning via Vision-Anchored Token Selection

Senjie Jin<small>†</small>, Peixin Wang<small>†</small>, **Boyang Liu**<small>†</small>, Xiaoran Fan<small>†</small>, Shuo Li, Zhiheng Xi, Jiazheng Zhang, Yuhao Zhou, Tao Gui, Qi Zhang, Xuanjing Huang
<br>

- Entropy-based token selection, though effective for text-only RLVR, **collapses on visual reasoning**, as vision-sensitive tokens often carry naturally low entropy. We propose **VEPO**, which multiplicatively couples token-level visual dependency with token entropy, redirecting gradient credit to tokens that are both visually grounded and informative. It outperforms the entropy-only baseline by 2.28 / 3.15 points at 7B / 3B scale.
- [![](https://img.shields.io/badge/Paper-fff?logo=readthedocs&logoColor=000)](https://arxiv.org/abs/2606.03937) \| [![](https://img.shields.io/badge/Code-fff?logo=github&logoColor=000)](https://github.com/Leonnnnnn929/VEPO) ![GitHub Repo stars](https://img.shields.io/github/stars/Leonnnnnn929/VEPO)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv 2025</div><img src='../images/memory_survey.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

### Memory in the Age of AI Agents: A Survey

Yuyang Hu<small>†</small>, Shichun Liu<small>†</small>, Yanwei Yue<small>†</small>, Guibin Zhang<small>†</small>, **Boyang Liu**,etc.
<br>

- Memory serves as the cornerstone of foundation model-based agents, underpinning their ability to perform long-horizon reasoning, adapt continually, and interact effectively with complex environments. We provide a comprehensive overview through three unified lenses: Forms, Functions, and Dynamics.
- [![](https://img.shields.io/badge/Paper-fff?logo=readthedocs&logoColor=000)](https://arxiv.org/abs/2512.13564) \| [![](https://img.shields.io/badge/Code-fff?logo=github&logoColor=000)](https://github.com/Shichun-Liu/Agent-Memory-Paper-List) ![GitHub Repo stars](https://img.shields.io/github/stars/Shichun-Liu/Agent-Memory-Paper-List)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><img src='../images/aesr1.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

### Unlocking the Essence of Beauty: Advanced Aesthetic Reasoning with Relative-Absolute Policy Optimization

**Boyang Liu**<small>†</small>, Yifan Hu<small>†</small>, Senjie Jin<small>†</small>, Shihan Dou, Gonglei Shi, Jie Shao, Tao Gui, Xuanjing Huang
<br>

- We propose **Aes-R1**, a comprehensive aesthetic reasoning framework with reinforcement learning (RL). Concretely, Aes-R1 integrates a pipeline, AesCoT, to construct and filter high-quality chain-of-thought aesthetic reasoning data used for cold-start. After teaching the model to generate structured explanations prior to scoring, we then employ the **Relative-Absolute Policy Optimization (RAPO)**, a novel RL algorithm that jointly optimizes absolute score regression and relative ranking order, improving both per-image accuracy and cross-image preference judgments. Aes-R1 enables MLLMs to generate grounded explanations alongside faithful scores, thereby enhancing aesthetic scoring and reasoning in a unified framework. 
- [![](https://img.shields.io/badge/Paper-fff?logo=readthedocs&logoColor=000)](https://arxiv.org/abs/2509.21871) \| [![](https://img.shields.io/badge/Code-fff?logo=github&logoColor=000)](https://github.com/ssssmark/AesR1) ![GitHub Repo stars](https://img.shields.io/github/stars/ssssmark/AesR1)

</div>
</div>
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL 2025 Main</div><img src='../images/masrouter.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

### Masrouter: Learning to route llms for multi-agent systems

Yanwei Yue<small>†</small>, Guibin Zhang<small>†</small>, **Boyang Liu**<small>†</small>, Guancheng Wan, Kun Wang, Dawei Cheng, Yiyan Qi
<br>

- We first introduce the problem of **Multi-Agent System Routing(MASR)**, which integrates all components ofMAS into a unified routing framework. Toward this goal, we propose **MasRouter**, the first high-performing, cost-effective, and inductive MASR solution. MasRouter employs collaboration mode determination, role allocation, and LLM routing through a cascaded controller network, progressively constructing a MAS that balances effectiveness and efficiency. 
- [![](https://img.shields.io/badge/Paper-fff?logo=readthedocs&logoColor=000)](https://arxiv.org/pdf/2502.11133) \| [![](https://img.shields.io/badge/Code-fff?logo=github&logoColor=000)](https://github.com/yanweiyue/masrouter) ![GitHub Repo stars](https://img.shields.io/github/stars/yanweiyue/masrouter)

</div>
</div>




📖 Experience
- 2021.9 - 2025.6, B.E. at Tongji University with a major in Data Science and Big Data Technology.
