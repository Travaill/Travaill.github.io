{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

{% if page.lang == "en" %}I am Shen Lin, a lecturer and master’s supervisor. I received my Ph.D. in Cyberspace Security from Xidian University in June 2025, supervised by Prof. Xiaofeng Chen. In August 2025, I joined Prof. Li Xu’s team at the College of Computer and Cyberspace Security, Fujian Normal University.{% else %}林燊，硕士生导师，于2025年6月获得西安电子科技大学网络空间安全专业博士学位（导师：陈晓峰教授），2025年8月加入福建师范大学计算机与网络空间安全学院许力教授团队。{% endif %} <a class="scholar-badge" id="scholar-badge" href="https://scholar.google.com/citations?user=ORwuKSYAAAAJ" title="{% if page.lang == 'en' %}Citation snapshot{% else %}引用数快照{% endif %}: {{ site.data.scholar_snapshot.updated | escape }}"><span class="scholar-badge__label"><span aria-hidden="true">🎓</span> Google Scholar citations</span><span class="scholar-badge__count" id="total_cit">{{ site.data.scholar_snapshot.citedby | default: '—' }}</span></a>

{% if page.lang == "en" %}Email: {% else %}邮箱：{% endif %}linshen@fjnu.edu.cn

{% if page.lang == "en" %}Research interests:{% else %}主要研究方向：{% endif %}
- Machine Unlearning
- Model Watermarking
- Adversarial Examples
- Vision Language Models
- Multi-modal Large Language Models


<span class='anchor' id='news'></span>
{% if page.lang == "en" %}# 🔥 News{% else %}# 🔥 近期新闻{% endif %}

{% if page.lang == "en" %}
- 2026.12.24, our paper "CATA: Continual Machine Unlearning via Conflict-Averse Task Arithmetic" was accepted by [AAAI 2027 MultiRobust Workshop](https://robust-ai-2027.github.io/aaai27_workshop/).
- 2026.12.17, I accepted an invitation to serve as an Area Chair for [ACM Multimedia 2027](https://2027.acmmm.org/).
- 2026/11/27, our Chinese invention patent, “Gradient Correction-Based Method and System for Unlearning in Multimodal Medical Diagnosis Models,” was granted.
- 2026/10/28, the paper "CMRG: Cross-modal Machine Unlearning via Rectified Gradients" was accepted by IEEE TDSC **(CCF A)**.
{% else %}
- 招收27级网络空间安全学硕（083900）和人工智能专硕（085410），欢迎感兴趣的同学发邮件咨询，详情请见**招生信息**
- 2026.12.24，论文"CATA: Continual Machine Unlearning via Conflict-Averse Task Arithmetic" 被 [AAAI 2027 MultiRobust Workshop](https://robust-ai-2027.github.io/aaai27_workshop/) 录用。
- 2026.12.17，受邀担任 [ACM Multimedia 2027](https://2027.acmmm.org/) 领域主席（Area Chair）。
- 2026/11/27，发明专利《一种基于梯度校正的多模态医疗诊断模型遗忘方法及系统》获授权。
- 2026/10/28，论文"CMRG: Cross-modal Machine Unlearning via Rectified Gradients" 被IEEE TDSC录用 **(CCF A)**
{% endif %}

<span class='anchor' id='publications'></span>
{% if page.lang == "en" %}# 📝 Publications{% else %}# 📝 主要成果{% endif %}

{% if page.lang == "en" %}## Representative Papers{% else %}## 代表作{% endif %}

- **(TDSC)** **Shen Lin**, Rongjie Chen, Junhao Dong, Xiaoyu Zhang, Limei Lin, Xiaofeng Chen, and Li Xu. [CMRG: Cross-modal Machine Unlearning via Rectified Gradients](https://doi.org/10.1109/TDSC.2026.3749467). **IEEE Transactions on Dependable and Secure Computing (TDSC)**. 2026. **({% if page.lang == "en" %}Early Access{% else %}在线发表（Early Access）{% endif %})** **(CCF-A)**
- **(CVPR)** **Shen Lin**, Xiaoyu Zhang, Chenyang Chen, Xiaofeng Chen, and Willy Susilo. ERM-KTP: Knowledge-Level Machine Unlearning via Knowledge Transfer. **Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)**. 2023: 20147-20155. **(CCF-A)** <a class="show_paper_citations" data="ORwuKSYAAAAJ:Y0pCki6q_DkC" href="https://scholar.google.com/scholar?oi=bibs&amp;hl=en&amp;cites=3652803470060293238">{% if page.lang == "en" %}Citations: {% else %}引用：{% endif %}89</a>
- **(ACM MM)** **Shen Lin**, Xiaoyu Zhang, Willy Susilo, Xiaofeng Chen, and Jun Liu. GDR-GMA: Machine Unlearning via Direction-Rectified and Magnitude-Adjusted Gradients. **Proceedings of the 32nd ACM International Conference on Multimedia (ACM MM)**. 2024: 9087-9095. **(CCF-A)** <a class="show_paper_citations" data="ORwuKSYAAAAJ:0EnyYjriUFMC" href="https://scholar.google.com/scholar?oi=bibs&amp;hl=en&amp;cites=4482309221604486400">{% if page.lang == "en" %}Citations: {% else %}引用：{% endif %}29</a>
- **(TNSE)** **Shen Lin**, Xiaoyu Zhang, Xu Ma, Xiaofeng Chen, Willy Susilo. DeepAW: A Customized DNN Watermarking Scheme Against Unreliable Participants. **IEEE Transactions on Network Science and Engineering (TNSE)**, 2025, 12(4): 2758 - 2769. **(Q1, IF=7.3)** <a class="show_paper_citations" data="ORwuKSYAAAAJ:8k81kl-MbHgC" href="https://scholar.google.com/scholar?oi=bibs&amp;hl=en&amp;cites=9933703466799372154">{% if page.lang == "en" %}Citations: {% else %}引用：{% endif %}3</a>

{% if page.lang == "en" %}## All Papers{% else %}## 全部论文{% endif %}

### 2027

- **(AAAI Workshop)** **Shen Lin**, Jing Lin, Wenjie Li, and Kunpeng Xu. CATA: Continual Machine Unlearning via Conflict-Averse Task Arithmetic. **[AAAI 2027 Workshop on Multi-Objective and Multi-Task Optimization for Robust AI (MultiRobust)](https://robust-ai-2027.github.io/aaai27_workshop/)**. 2027. **({% if page.lang == "en" %}Accepted{% else %}已录用{% endif %})**

### 2026

- **(TDSC)** **Shen Lin**, Rongjie Chen, Junhao Dong, Xiaoyu Zhang, Limei Lin, Xiaofeng Chen, and Li Xu. [CMRG: Cross-modal Machine Unlearning via Rectified Gradients](https://doi.org/10.1109/TDSC.2026.3749467). **IEEE Transactions on Dependable and Secure Computing (TDSC)**. 2026. **({% if page.lang == "en" %}Early Access{% else %}在线发表（Early Access）{% endif %})** **(CCF-A)**
- **(arXiv)** **({% if page.lang == "en" %}Preprint{% else %}预印本{% endif %})** **Shen Lin**, Junhao Dong, Rongjie Chen, Xiaoyu Zhang, Li Xu, Xiaofeng Chen. [CATA: Continual Machine Unlearning via Conflict-Averse Task Arithmetic](https://arxiv.org/abs/2605.18610)
- **(arXiv)** **({% if page.lang == "en" %}Preprint{% else %}预印本{% endif %})** **Shen Lin**, Jing Lin, Junhao Dong, Piotr Koniusz, Li Xu. [ICED: Concept-level Machine Unlearning via Interpretable Concept Decomposition](https://arxiv.org/abs/2605.14309)
- **(TCE)** Liang Chen, Chengwen Xue, Zhaobin Zhou, Limei Lin, Xiaoding Wang, **Shen Lin**, Jianxi Fan. [Secure Transmissions for 6G SDN-Based Healthcare Digital Twin Networks](https://ieeexplore.ieee.org/abstract/document/11477774/). **IEEE Transactions on Consumer Electronics**. 2026. **(Q1, IF=9.9)**
- **(arXiv)** **({% if page.lang == "en" %}Preprint{% else %}预印本{% endif %})** Jinman Wu, Yi Xie, **Shen Lin**, Shiqian Zhao, Xiaofeng Chen. [Knowing without acting: The disentangled geometry of safety mechanisms in large language models](https://arxiv.org/abs/2603.05773)

### 2025

- **(TNSE)** **Shen Lin**, Xiaoyu Zhang, Xu Ma, Xiaofeng Chen, Willy Susilo. DeepAW: A Customized DNN Watermarking Scheme Against Unreliable Participants. **IEEE Transactions on Network Science and Engineering (TNSE)**, 2025, 12(4): 2758 - 2769. **(Q1, IF=7.3)**
- **(TDSC)** Chenyang Chen, Xiaoyu Zhang, **Shen Lin**, Xiaofeng Chen. MPGStack: Membership Privacy Protection on Graph Data via Model Stacking. **IEEE Transactions on Dependable and Secure Computing (TDSC)**, 2025, 22(4): 3723-3736. **(CCF-A)** **(Q1, IF=6.8)**

### 2024

- **(ACM MM)** **Shen Lin**, Xiaoyu Zhang, Willy Susilo, Xiaofeng Chen, and Jun Liu. GDR-GMA: Machine Unlearning via Direction-Rectified and Magnitude-Adjusted Gradients. **Proceedings of the 32nd ACM International Conference on Multimedia (ACM MM)**. 2024: 9087-9095. **(CCF-A)**
- **(TDSC)** Xiaoyu Zhang, **Shen Lin**, Chao Chen, and Xiaofeng Chen. MODA: Model Ownership Deprivation Attack in Asynchronous Federated Learning. **IEEE Transactions on Dependable and Secure Computing (TDSC)**, 2024, 21(4): 4220-4235. **(CCF-A)** **(Q1, IF=6.8)**
- **(ECCV)** Qihao Zhao, Yalun Dai, **Shen Lin**, Wei Hu, Fan Zhang, Jun Liu. LTRL: Boosting Long-tail Recognition via Reflective Learning. **European Conference on Computer Vision (ECCV)**, 2024: 1-18. **(CCF-B)** **(Oral)**

### 2023

- **(CVPR)** **Shen Lin**, Xiaoyu Zhang, Chenyang Chen, Xiaofeng Chen, and Willy Susilo. ERM-KTP: Knowledge-Level Machine Unlearning via Knowledge Transfer. **Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)**. 2023: 20147-20155. **(CCF-A)**

{% if page.lang == "en" %}## Invention Patents{% else %}## 发明专利{% endif %}

{% if page.lang == "en" %}
- First inventor, Gradient Correction-Based Method and System for Unlearning in Multimodal Medical Diagnosis Models. Chinese invention patent, patent no. ZL202611252714.0. Granted November 27, 2026.
{% else %}
- 第一发明人，一种基于梯度校正的多模态医疗诊断模型遗忘方法及系统。中国发明专利，专利号：ZL202611252714.0，授权日期：2026.11.27
{% endif %}

<!--
## 发明专利
- 张肖瑜，金育霖，吴凯，陈晨洋，**林燊**. 即插即用预训练模型后门去除系统、方法、设备及介质, CN202210216214.7
- 许力，李雁姿，陈兰香，李家印，章静，**林燊**. 一种基于Transformer的Fiedler蛛网隐私保护噪声机制构建方法, CN202511409420.X
- 林丽美，陈伟鑫，吴际轩，黄艳泽，陈志德，**林燊**，方定邦，陈小薇，楼炜. 一种因果驱动的动态图神经网络解释生成方法, 202610216102X
- 林丽美，赵常宇，陈亮，陈志德，**林燊**，方定邦，陈小薇，黄艳泽，汪晓丁. 基于核空间映射与语义对齐的多模态大模型表征学习方法及系统, 2026100056870
-->

<span class='anchor' id='projects'></span>
{% if page.lang == "en" %}# 🔬 Research Projects{% else %}# 🔬 科研项目{% endif %}

<div lang="zh-CN" markdown="1">

- 福建省青年科技人员育成项目：面向多模态大模型的有害知识删除技术研究，项目负责人，2026.05-2028.04
- 福建省产业技术开发和应用计划项目：基于安全增强型人工智能模型的网络数据安全关键技术研发及示范应用，核心成员，2025.08-2027.01
- 福州市人工智能“揭榜挂帅”科技重大项目：面向人机协同的城市基层精细化治理多模态感知与决策大模型技术研发，核心成员，2025.09-2028.09

</div>

<span class='anchor' id='educations'></span>
{% if page.lang == "en" %}# 📖 Experience{% else %}# 📖 个人经历{% endif %}

- *2025.08 - Present*, Lecturer, College of Computer and Cyberspace Security, Fujian Normal University, China.

- *2023.10 - 2024.10*, Visiting Scholar, Singapore University of Technology and Design, Singapore.

- *2021.09 - 2025.06*, Ph.D. in Cyberspace Security, Xidian University, China, supervised by [Prof. Xiaofeng Chen](https://web.xidian.edu.cn/xfchen/index.html).


<span class='anchor' id='academic-services'></span>
{% if page.lang == "en" %}# 💻 Academic Service{% else %}# 💻 学术服务{% endif %}

- **Area Chair:** [ACM Multimedia 2027](https://2027.acmmm.org/).
- **Conference Reviewer:** ACM MM 2025–2026, CVPR 2025–2026, ICCV 2025, NeurIPS 2025–2026, BMVC 2026, AAAI 2027, ICLR 2027, WWW 2027.
- **Journal Reviewer:** IEEE TDSC, IEEE TKDE.
{% if page.lang == "en" %}
- **Young Council Member:** Fujian Cyberspace Security Association.
{% else %}
- 福建省网络空间安全学会青年理事。
{% endif %}


<span class='anchor' id='students'></span>
{% if page.lang == "en" %}# 👥 Students{% else %}# 👥 指导学生{% endif %}

{% if page.lang == "en" %}### Ph.D. Students{% else %}### 博士研究生{% endif %}

- 李雁姿 {% if page.lang == "en" %}(co-supervised){% else %}(协助指导){% endif %}
- 王志友 {% if page.lang == "en" %}(co-supervised){% else %}(协助指导){% endif %}

{% if page.lang == "en" %}### Master Students{% else %}### 硕士研究生{% endif %}

{% if page.lang == "en" %}**Class of 2025**{% else %}**2025级**{% endif %}
- 陈蓉杰 {% if page.lang == "en" %}(co-supervised){% else %}(协助指导){% endif %} 
- 陈伟琛 {% if page.lang == "en" %}(co-supervised){% else %}(协助指导){% endif %}

{% if page.lang == "en" %}**Class of 2026**{% else %}**2026级**{% endif %}
- 陈睿 {% if page.lang == "en" %}(co-supervised){% else %}(协助指导){% endif %}
- 林骁 {% if page.lang == "en" %}(co-supervised){% else %}(协助指导){% endif %}

{% if page.lang == "en" %}**Class of 2027**{% else %}**2027级**{% endif %}
- 王天烁 

{% if page.lang != 'en' %}
<span class='anchor' id='prospective-students'></span>
# 📢 招生信息

<div lang="zh-CN" markdown="1">

本人立志“长期处于科研一线，促进学生全面发展”，请先了解我的研究方向，欢迎感兴趣的同学附上个人简历发邮件咨询。

**对学生的期望：**

- 对学术有一定的追求，能够和我一起做一些有趣的工作
- 具备良好的英文阅读和写作能力，并养成高质量文献阅读习惯
- 具备一定的编程基础，能够较快上手科研代码的实现、复现、调试与分析


**FAQ**

1. **入组后的培养节奏大致是怎样的？**  我会根据每位同学的基础和兴趣，安排参与组内已有一定积累、相对成熟的课题，让大家先在真实任务中熟悉科研是怎么推进的：如何读论文、如何复现代码、如何设计实验、如何分析结果，以及如何把工作整理成论文。等大家逐渐熟悉科研节奏后，我会鼓励同学们结合自己的兴趣提出新想法，逐步走向独立的研究。

2. **本科没有科研经历可以联系吗？** 科研能力不是一开始就具备的，而是在持续阅读、讨论、实验和写作中逐渐训练出来的。相比已有成果，我更看重同学是否愿意主动学习、持续投入、认真反馈。如果你目前基础还不够扎实，也不用过度焦虑，但需要愿意补基础、写代码、读论文，并保持稳定的学习节奏。

3. **课题组需要打卡考勤吗？** 不强制打卡考勤。每个人高效学习和工作的时间不完全一样，我更希望大家能够在相对自由的氛围中找到适合自己的节奏。课题组更看重阶段性进展和实际成果，希望同学们能够自主安排时间，在完成阶段目标后主动和我交流讨论。

4. **平时怎么和导师交流？** 正常情况下，课题组每周会开一次组会。组会不会只是简单“汇报进度”，而是一个大家一起交流想法的地方。每位同学每周轮流分享近期看到的有趣论文、技术进展或实验发现，然后大家一起讨论。之后再交流近期进展、遇到的问题以及下一步计划。如果有额外问题，也欢迎单独约我讨论。

5. **硕士毕业有什么要求？** 首先需要满足学校和学院的毕业要求。在此基础上，我希望每位同学尽量完成一篇小论文，作为毕业论文的重要支撑，也降低盲审和毕业过程中的不确定性。

6. **是否支持实习？** 在不影响毕业和课题进展的前提下，支持同学们出去实习。

7. **课题组是否有补助或奖励？** 课题组会尽量为大家提供公平、透明的支持。对于承担额外工作、帮助课题组建设，或者取得高水平科研成果的同学，我会给予相应奖励。

8. **实验室氛围怎么样？** 我希望课题组是一个相互支持、彼此成就的地方。同学之间可以互相帮助、共同进步，而不是各做各的、彼此封闭。

9. **是否有国际交流机会？** 鼓励大家积极参加高水平学术会议，也鼓励有条件的同学争取国内外交流机会。对于有出国深造计划的同学，我会尽量提供硕士阶段出国交流、合作研究或提前联系海外导师的机会，帮助大家更早了解国外科研环境，提高后续申请成功率。

10. **是否支持继续深造？** 对于有继续读博或出国深造想法的同学，我会根据大家的研究方向、能力基础和个人规划，帮助推荐合适的导师和学校。海外方向包括新加坡 NTU、SUTD 等高校；国内方向包括西电、东南、港理工等高校。

</div>
{% endif %}
