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

I am currently a Postdoctoral Research Fellow at National Key Laboratory of IoTSC, Univesity of Macau. Before that, I was a postdoctoral researcher in the School of Computer Science and Technology at Huazhong University of Science and Technology (HUST), Wuhan, China, from 2023 to 2026. I received my B.S. degree from Dalian Maritime University in Jun. 2018 and my Ph.D. degree from HUST in Jun. 2023, under the supervision of Prof. [Hai Jin](https://www.linkedin.com/in/jinhust). My research interests mainly focus on edge inference optimization, including optimizing RAG and KV-cache mechanism for resource-limited edge environments.
<!-- storage and optimization algorithms. Nowadays, I work towards the synergy between artificial intelligence and edge computing, especially large language models.-->

<font color="red">(I am looking for highly motivated undergraduate students with a strong passion for working with me. If interested, please drop me a message by email.)</font>
  
# News
- <font color="red">[NEW!]</font> [26-11-09] One paper have been accepted by IEEE TPDS! Congrats to Xiaohai!
- <font color="red">[NEW!]</font> [26-10-24] One paper have been accepted by IEEE TMC! Congrats to Xinyuan!
- <font color="red">[NEW!]</font> [26-05-16] One paper have been accepted by KDD'2026! Congrats to Changwei!
- <font color="red">[NEW!]</font> [26-04-03] One paper have been accepted by SIGIR'2026! Congrats to Zihan!
-  [26-03-24] One paper have been accepted by IEEE TPDS! Congrats to Zixiao!
-  [26-03-08] One paper have been accepted by IEEE TSC! Congrats to Peng!
-  [26-02-18] One paper have been accepted by IEEE TMC! Congrats to Peng!
-  [26-01-26] Two papers have been accepted by ICLR'2026! Congrats to Changwei and Jiarui!
-  [26-01-14] Two papers have been accepted by WWW'2026! Congrats to Jiadong, and Zixiao!
-  [26-01-04] One paper has been accepted by IEEE TMC! Congrats to Peize!
-  [25-11-15] One paper has been accepted by IEEE TPDS! Congrats to Wang!
-  [25-09-27] One paper has been accepted by IEEE TPDS! Congrats to Jiadong!
-  [25-09-25] One paper has been accepted by IEEE TSC! Congrats to Zhongkai and Anqi!
-  [25-09-19] One paper has been accepted by NeurIPS'2025! Congrats to Changwei!
<!-- - [25-01-20] One paper has been accepted by WWW'2025! Congrats to Jing! -->
-  [25-01-14] One paper has been accepted by IEEE TMC! Congrats to Zujia!
-  [24-11-11] Mengxi has received the highest undergraduate award—the National Scholarship! Congrats to Mengxi!
-  [24-10-30] Two papers have been accepted by IEEE TPDS! Congrats to Mengxi!

<span class='anchor' id='-xl'></span>

# 🎓 Education/Work
- *2026.02 - Now*, <a href="https://www.um.edu.mo/"><img class="svg" src="/images/UM_logo.svg" width="20pt"></a> University of Macau, State Key Laboratory of Internet of Things for Smart City,  Postdoc
<!-- - *2025.06 - 2025.07*, <a href="https://www.swinburne.edu.au//"><img class="svg" src="/images/Swin_logo.svg" width="20pt"></a> Swinburne University of Technology, Computer Science,  Visiting Scholar -->
- *2023.07 - 2026.01*, <a href="https://www.hust.edu.cn/"><img class="svg" src="/images/HUST_logo.svg" width="20pt"></a> Huazhong University of Science and Technology, Computer Architecture,  Postdoc
- *2018.09 - 2023.06*, <a href="https://www.hust.edu.cn/"><img class="svg" src="/images/HUST_logo.svg" width="23pt"></a> Huazhong University of Science and Technology, Computer Architecture,  Ph. D. without entrance examination 
- *2014.09 - 2018.06*, <a href="https://www.dlmu.edu.cn/"><img class="svg" src="/images/DMU_logo.svg" width="20pt"></a> Dalian Maritime University, Computer Scicence and Technology, Bachelor
 
<span class='anchor' id='-lwzl'></span>

# 📝 Selected Publications
(Corresponding authors=*)

## 2026

- Xiaohai Dai, Yingbin Wang, Shaorui Xie, **Ruikun Luo#**, Rui Hao, Longlong Lin, Bin Xiao, Junhong Liu, _Nimbus: Adapting Asynchronous BFT Consensus for Real-World Deployments_, IEEE Transactions on Parallel and Distributed Systems. (**TPDS**, CCF A ).

- **Ruikun Luo**, Xinyuan Cai, Qiang He, Feifei Chen, Hai Jin, Yun Yang, Yuan Wu, _Quantization-Aware Online Scheduling for Edge-Cloud Inference Serving_, IEEE Transactions on Mobile Computing. (**TMC**, CCF A).
  
- **Ruikun Luo**, Changwei Gu, Jing Yang, Hongming Liang, Yuan Gao, Xiaofen Wang, Qiang He, Song Wu, Laurence Tianruo Yang, and Hai Jin, _Structure Is All You Need to Reuse: Accelerating GraphRAG via Meta-Structure-Aware KV Caching_, ACM SIGKDD Conference on Knowledge Discovery and Data Mining. (**SIGKDD**, CCF A)

- **Ruikun Luo**, Zihan Xing, Lin Gu, Song Wu, Hai Jin, and Xiaoyu Xia, _SRAG: A Lightweight and Specialized Retrieval-augmented Generation System at the Edge_, The ACM SIGIR Conference on Research and Development in Information Retrieval. (**SIGIR**, CCF A).

- **Ruikun Luo**, Zixiao Feng, Qiang He, Feifei Chen, Song Wu, Hai Jin, and Xiaoyu Xia, _Popularity Uncertainty-aware Online Edge Data Migration_, IEEE Transactions on Parallel and Distributed Systems. (**TPDS**, CCF A ).

- **Ruikun Luo**, Peng Jin, Qiang He, Feifei Chen, Song Wu, Hai Jin, and Yun Yang, _Latency Uncertainty-aware User Allocation in Mobile Edge Computing_, IEEE Transactions on Services Computing. (**TSC**, CCF A).

- **Ruikun Luo**, Peng Jin, Yipeng Liu, Qiang He, Feifei Chen, Song Wu, Hai Jin, Jing Yang, Yuan Gao, Iqbal Gondal, and Xiaoyu Xia, _Disguiser: A Privacy-Preserving Scheme for Efficient Edge User Allocation_, IEEE Transactions on Mobile Computing. (**TMC**, CCF A).

- **Ruikun Luo**, Changwei Gu, Jing Yang, Yuan Gao, Jieming Yang, Song Wu, Hai Jin, Xiaoyu Xia, _APT: Towards Universal Scene Graph Generation via Plug-in Adaptive Prompt Tuning_, International Conference on Learning Representations. (**ICLR**, CCF A)

- **Ruikun Luo**, Jiarui Wang, Yuan Gao, Jing Yang, Jieming Yang, Song Wu, Hai Jin, Xiaoyu Xia, _RLAP-CLIP: Continual Multimodal Learning with Prototype Adaptation and Difficulty-Aware Routing_, International Conference on Learning Representations. (**ICLR**, CCF A)

- **Ruikun Luo**, Zixiao Feng, Lin Gu and Xiaoyu Xia, _IRAG: Robust Multimodal Retrieval-Augmented Generation via Hazard Separation_, ACM The Web Conference (**WWW**, CCF A).

- **Ruikun Luo**, Jiadong Zhao, Peize Su, Jieming Yang, Jing Yang, Yuan Gao, Minhui Xue, and Xiaoyu Xia, _Octopus: Vehicle-to-Road Collaborative Perception for Autonomous Driving with Closed-Loop Fusion_, ACM The Web Conference (**WWW**, CCF A).

-  Mengsha Kou, Xiaoyu Xia, Ziqi Wang, Ibrahim Khalil, **Ruikun Luo**, Jingwen Zhou and Minhui Xue, _WinFLoRA: Incentivizing Client-Adaptive Aggregation in Federated LoRA under Privacy Heterogeneity_, ACM The Web Conference (**WWW**, CCF A).

- **Ruikun Luo**, Peize Su, Jining Chen, Ningjiang Chen, Qiang He, Feifei Chen, Xia Xie, Yun Yang, _Edge DDoS Attack Mitigation under Uncertainty: A Deep Reinforcement Learning Approach_, IEEE Transactions on Mobile Computing (**TMC**, CCF A).

## 2025

- **Ruikun Luo**, Wang Yang, Qiang He, Feifei Chen, Song Wu, Hai Jin, and Yun Yang, _EdgeDup: Popularity-aware Communication-efficient Decentralized Edge Data Deduplication_, IEEE Transactions on Parallel and Distributed Systems (**TPDS**, CCF A).

- **Ruikun Luo**, Jiadong Zhao, Qiang He, Feifei Chen, Song Wu, Hai Jin, and Yun Yang, _Popularity-aware Data Placement in Erasure Coding-based Edge Storage Systems_, IEEE Transactions on Parallel and Distributed Systems (**TPDS**, CCF A).

- **Ruikun Luo**, Zhongkai Liang, Anqi Nie, Qiang He, Feifei Chen, Wenjing Xiao, Jing Yang, Yuan Gao, and Yun Yang, _Online Caching Replacement in Erasure Coding-based Edge Storage System_, IEEE Transactions on Services Computing (**TSC**, CCF A).

- **Ruikun Luo**, Changwei Gu, Qiang He, Feifei Chen, Song Wu, Hai Jin, Yun Yang, _Sim-LLM: Optimizing LLM Inference at the Edge through Inter-Task KV Reuse_, The Annual Conference on Neural Information Processing Systems (**NeurIPS**, CCF A).

- ShunDong Yang, Jing Yang, Xiaowen Jiang, Yuan Gao, Laurence Tianruo Yang, **Ruikun Luo**, Jieming Yang, _Towards Multimodal Inductive Learning: Adaptively Embedding MMKG via Prototypes_, ACM The Web Conference (**WWW**, CCF A).
  
- **Ruikun Luo**, Zujia Zhang, Qiang He, Mengxi Xu, Feifei Chen, Xiaohai Dai, Song Wu, and Hai Jin, _Cost-Effective Edge Data Caching with Failure Tolerance and Popularity Awareness_, IEEE Transactions on Mobile Computing (**TMC**, CCF A).
  
## 2024

- **Ruikun Luo**, Qiang He, Mengxi Xu, Feifei Chen, Song Wu, Jing Yang, Yuan Gao, and Hai Jin, _Edge Data Deduplication under Uncertainties: A Robust Optimization Approach_, IEEE Transactions on Parallel and Distributed Systems (**TPDS**, CCF A).

- **Ruikun Luo**, Qiang He, Feifei Chen, Song Wu, Hai Jin, and Yun Yang, _Ripple: Enabling Decentralized Data Deduplication at the Edge_, IEEE Transactions on Parallel and Distributed Systems (**TPDS**, CCF A).

- Qiang He, Guobiao Zhang, Jiawei Wang, **Ruikun Luo**, Xiaohai Dai, Yuchong Hu, Feifei Chen, Hai Jin, and Yun Yang, _EdgeHydra: Fault-Tolerant Edge Data Distribution based on Erasure Coding_, IEEE Transactions on Parallel and Distributed Systems (**TPDS**, CCF A).

- Xiaoyu Xia, Feifei Chen, Qiang He, **Ruikun Luo**, Bowen Liu, Caslon Chua, Rajkumar Buyya, and Yun Yang, _EdgeShield: Enabling Collaborative DDoS Mitigation at the Edge_, IEEE Transactions on Mobile Computing (**TMC**, CCF A).

## 2023

- **Ruikun Luo**, Hai Jin, Qiang He, Song Wu, and Xiaoyu Xia, _Enabling Balanced Data Deduplication in Mobile Edge Computing_, IEEE Transactions on Parallel and Distributed Systems (**TPDS**, CCF A), DOI: 10.1109/TPDS.2023.3247061.

## 2022

- **Ruikun Luo**, Hai Jin, Qiang He, Song Wu, and Xiaoyu Xia, _Cost-Effective Edge Server Network Design in Mobile Edge Computing Environment_, IEEE Transactions on Sustainable Computing (**TSUSC**, CCF C), DOI: 10.1109/TSUSC.2022.3178661.

- Hai Jin, **Ruikun Luo**, Qiang He, Song Wu, Zilai Zeng, and Xiaoyu Xia, _Cost-Effective Data Placement in Edge Storage Systems with Erasure Code_, IEEE Transactions on Services Computing (**TSC**, CCF A), DOI: 10.1109/TSC.2022.3152849.

## 2021

- Hai Jin, Cong Liu, Haikun Liu, **Ruikun Luo**, Jiahong Xu, Fubing Mao, and Xiaofei Liao, _ReHy: A ReRAM-based Digital/Analog Hybrid PIM Architecture for Accelerating CNN Training_, IEEE Transactions on Parallel and Distributed Systems (**TPDS**, CCF A), DOI: 10.1109/TPDS.2021.3138087.

- **Ruikun Luo**, Hai Jin, Qiang He, Song Wu, Zilai Zeng, and Xiaoyu Xia, _Graph-based Data Deduplication in Mobile Edge Computing Environment_, 19th International Conference on Service-Oriented Computing (**ICSOC2021**, CCF B), Dubai, UAE, 2021. 

<span class='anchor' id='-ryjx'></span>

# Regular Reviewer

- ACM The Web Conference (WWW) 2025
  
- EAI CollaborateCom 2024

- IEEE Transactions on Mobile Computing

- IEEE Transactions on Services Computing

- IEEE Transactions on Dependable and Secure Computing

- IEEE Transactions on Communications

- IEEE Transactions on Automation Science and Engineering

- IEEE Transactions on Consumer Electronics 

- IEEE Internet of Things Journal

- Concurrency and Computation Practice and Experience

- IEEE Open Journal of the Computer Society

- Computing
 
# Program Committee Member
- The 2024/2025 International Conference on High Performance Computing and Communications (HPCC), CCF C

- The 2024 International Conference on Mobility, Sensing and Networking (MSN), CCF C

- The 2023 International Conference on Green, Pervasive, and Cloud Computing (GPC)

- The 2022 IEEE International Conference on Data, Information, Knowledge and Wisdom (DIKW)

<!--# 🏅 Awards
- *2018.11* 获得 第十四届“挑战杯”全国大学生课外学术科技作品竞赛 `一等奖`  
- *2015.06* 获得 第十三届“挑战杯”四川大学生课外学术科技作品竞赛 `一等奖` [[新闻]](https://www.sc.gov.cn/10462/10778/10876/2015/7/1/10341562.shtml)  
- *2014.12* 获得 第四届全国大学生工程训练综合能力竞赛（四川赛区） `一等奖`  
-->

















