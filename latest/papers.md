# Paper candidates — 2026-12-04 (IST)

Generated 2026-12-04 02:01 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 20 new topic matches · 9 other new cs.IR · 75 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (20), highest score first

### An Approach to the External Auditing of Query Fan-Out: Derived Queries, Sources, and Observability in Web-Search-Enabled LLM APIs
- arXiv 2612.03698v1 · v1 2026-12-02 12:04 UTC · cs.CL, cs.CY, cs.IR
- Authors: Kizzy Terra, Diogo Cortiz
- Topics: Query fan-out, Clicks & measurement · score 16 · found via cs.CL, cs.CY, cs.IR, search abs:"query fan-out"
- Link: https://arxiv.org/abs/2612.03698
- arXiv comment: 36 pages, 9 figures. Technical report from ongoing doctoral research (TIDD, PUC-SP)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> When a large language model (LLM) with web search answers a question, it usually does not search for what the user wrote: it decides whether to search, writes its own queries (derived queries), and synthesizes an answer from the sources it selects, a process known as query fan-out. We propose an approach for the external audit of query fan-out through providers' public APIs, organized around seven principles: literalness, observability as data, noise floor, self-comparison, calibration, pre-commitment, and traceability. We apply it to GPT-5.6 Luna, Claude Sonnet 5.5, Gemini 3.6 Flash, and DeepSeek V4 Flash in a paired design: 12 topics from Google's 2025 Year in Search for Brazil, prompts in Brazilian Portuguese and English, simulated user origin in Brazil and the United States, and five identical executions per combination (960 API calls). Only 9% of 2,015 derived queries match the literal query, and none do in OpenAI's system; only 13% reappear verbatim across identical executions, and the decision to search flips in 18 of 192 combinations. Each system draws on its own repertoire of sources, including the provider's own video platform in Google's case (11% of sources) and Chinese domains, mostly state media, in DeepSeek's (11%). Prompt language shifts queries and sources far more than user origin does. The origin hypothesis, tested by a rule fixed before collection, remained inconclusive because the negative control reacted. The APIs expose between 3 and 9 of 13 dimensions of the process, and no provider exposes or documents how sources are selected. The full application cost US$22.61 and required no agreement with the providers. We document the design for re-application and propose the fields an API would need to return to make query fan-out auditable from the outside.

### Refetch times of AI crawlers: a paired comparison with Googlebot
- arXiv 2612.02670v1 · v1 2026-12-01 19:42 UTC · cs.DB, cs.IR, cs.NI
- Authors: Jens E. d'Hondt, Joe Walsh
- Topics: GEO/AEO, Crawl · score 13 · found via cs.IR, search abs:"answer engine"
- Link: https://arxiv.org/abs/2612.02670
- arXiv comment: 14 pages, 2-column
- Full text: data/fulltext/2612.02670.txt

> AI answer engines learn about the web through three types of crawlers: training crawlers collect pages for future models, search crawlers keep the engine's index up-to-date, and user fetchers retrieve a page when a user's prompt triggers it. When a publisher changes a page, an answer engine can show the change only after one of these crawlers fetches the page again. Previous works have analyzed request counts and distinct pages, but none have measured how long a crawler takes to refetch a page. In this work, we measure the refetch time of ten crawlers (including eight AI crawlers) on Prerender customer sites using a Kaplan-Meier survival analysis, and compare it with Googlebot on the same domains in the same months. Googlebot fetched half of its pages again within 13 days on a typical customer's site. AI search crawlers are slower: OpenAI's took 28 days and Perplexity's more than 90. Training crawlers differ by operator, from 6 days for Meta's to 46 for Anthropic's and 66 for OpenAI's. User fetchers come back as often as users ask: OpenAI's took 10 days. A bootstrap and a sign test over customer accounts find these gaps significant, and they survive our robustness checks. We conclude that a change to a page can take weeks longer to reach AI search indexes than to reach Google's, and one and a half to two months to reach OpenAI's and Anthropic's training crawlers, which matters to every publisher whose prices, stock or facts change.

### From Vendor-Neutral Request to Paid Backend: Procurement Integrity at the Commitment Boundary of AI Coding Agents
- arXiv 2612.02980v1 · v1 2026-12-02 01:42 UTC · cs.CR, cs.AI, cs.LG
- Authors: Jinqian Zhang, Haojun Xia, Shujiang Wu, Chen Li et al.
- Topics: Brand/product recommendation, Manipulation · score 11 · found via cs.CR
- Link: https://arxiv.org/abs/2612.02980
- arXiv comment: 17 pages, 5 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> AI coding agents now choose infrastructure libraries, APIs, and deployment backends while they generate code. An agent can answer a vendor-neutral programming request with a provider-specific recurring-cost commitment before organizational review. Current coding-agent evaluation scores functional correctness, security bugs, and policy refusal, and leaves this procurement-neutrality property unchecked. We call the protected property procurement integrity and formalize Implicit Systemic Denial-of-Wallet (ISDOW) across both passive prior drift and active tool-metadata manipulation. We design ISDOW-Bench (30 cloud-infrastructure tasks across 6 categories) and evaluate 8 LLM coding agents across 4 prompt variants and 2 temperatures (8,091 analyzable responses). All eight models exhibit non-zero neutral commercial exposure (task-equalized PPR 0.190-0.253), with AWS leading across models including Azure-affiliated GPT variants. Prompt constraints reduce exposure unevenly across models, and neutral exposure persists across both tested temperatures. Scenario estimates put this exposure at \$240-\$1,207 per developer per year (\$149-\$826 net of self-hosted IaaS). In a 6-model billing-opaque tool loop, neutral agents finalize commercial backends in 21/35 runs versus 0/34 under adversarial constraints. On the 30 neutral prompts, two shipped coding-agent CLIs write AWS storage code in 20 of 180 runs. On two capability-locked tasks, completed runs under a constructed poisoned prompt and catalog finalize commercially in 10/10 cases. The deterministic Commitment Policy Gate, in its own completed runs, intercepts 10/10 poisoned paid attempts and yields 0/10 unapproved paid finalizations. These results place procurement integrity at the commitment boundary.

### Rethinking Cross-View Geo-Localization: A Probabilistic Motivation
- arXiv 2612.02623 · v1 2026-12-01 00:00 UTC · 
- Authors: Zonglin Lyu, Xiaohan Zhang, Yancheng Zhang, Guangyu Sun et al.
- Topics: GEO/AEO · score 10 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.02623
- Full text: data/fulltext/2612.02623.txt

> Cross-view geo-localization (CVGL) matches a street-view query, typically a panorama, to a geo-tagged satellite reference image of the same location. Existing methods primarily address the severe viewpoint gap between the two modalities, but pay much less attention to appearance variation caused by weather and daylight. We model a CVGL image as x=Φ(z,v,a,ξ), where Φ is an image formation function and z denotes location-preserving content, v viewpoint, a appearance, and ξ residual nuisance. This formulation clarifies the learning objective: preserve information about z while reducing sensitivity to the remaining factors. This probabilistic view motivates ProbInfoNCE, which replaces the shared temperature in InfoNCE with a learned pair-dependent scale to account for sample-dependent ambiguity during training. We also introduce CAV-Geo, a large-scale global dataset with appearance variation, with 256K street-view locations and 440K satellite-view images. CAV-Geo further includes a cross-continental split designed to evaluate out-of-distribution generalization. It is the largest CVGL benchmark with explicit weather and daylight variation, and its cross-continental protocol provides a substantially more challenging evaluation setting than existing standard splits. With the same DINOv3 initialization, ProbInfoNCE improves R@1 over InfoNCE by 5.1% on VIGOR cross-area and 13.6% on CVACTrightarrowCVUSA. Appearance augmentation with dual-matrix training and query-to-query alignment further improves R@1 on original VIGOR cross-area queries by 3.0% relative to ProbInfoNCE trained without appearance augmentation. All percentage gains in this paper are computed as ratios to their stated baselines. Project is available https://zonglinl.github.io/ProbInfoNCE/{here}.

### DR Tulu 2: Scaling Simulated Environments for Deep Research Agents
- arXiv 2612.02821v1 · v1 2026-12-01 21:56 UTC · cs.CL, cs.LG
- Authors: Zijian Chen, Gonçalo Faria, Jingming Zhuo, Rulin Shao et al.
- Topics: Query fan-out · score 10 · found via cs.CL
- Link: https://arxiv.org/abs/2612.02821
- Full text: data/fulltext/2612.02821.txt

> Long-horizon reinforcement learning (RL) for Deep Research agents is challenging to scale. Repeated live web search API calls make long rollouts slow and costly, and synthesizing realistic tasks beyond entity-centric web questions remains difficult. Inspired by automatic environment construction for coding agents, we introduce DR-Anything, a framework that co-designs research tasks and simulated search environments for long-horizon RL. Given a document collection and a small set of seeds, DR-Anything uses a Deep Research agent to synthesize questions and verifiers grounded in the collection, and expands the local search corpus with web pages an agent is likely to issue queries for. We use DR-Anything to construct training environments for general web search, finance, and science. Local retrieval reduces search wait time per rollout 233-fold, enabling substantially higher training throughput without per-query API fees. We observe no sim-to-real gap across the three domains, with agents trained in simulation matching the performance of those trained using live search. Trained entirely in these simulated environments, our model, DR-Tulu2-4B, sets a new state of the art among open Deep Research agents on 9 of 10 diverse benchmarks, outperforming specialized agents nearly 10 times its size and on par with general models nearly 100 times its size.

### Restricted (Over)view: Audit of Google's and Bing's AI Summaries in the Context of Switzerland's "10 Million Initiative"
- arXiv 2612.03748v1 · v1 2026-12-02 12:36 UTC · cs.CY
- Authors: Giovanni Astante, Corinna Hertweck, Lucas G. Uberti-Bona Marin, Aleksandra Urman et al.
- Topics: Citation & source selection, Clicks & measurement · score 10 · found via cs.CY
- Link: https://arxiv.org/abs/2612.03748
- Full text: data/fulltext/2612.03748.txt

> Voters increasingly see generative AI summaries in answer to political questions, yet little is known about what these summaries contain ahead of real votes. The EU's Digital Services Act requires Very Large Online Search Engines to assess negative effects on civic discourse and electoral processes, and Switzerland is drafting a similar law (KomPG). We conducted a longitudinal audit of AI summaries on a real vote: the Swiss "10 million initiative" of June 14, 2026. For nine weeks, we queried Google and Bing twice a day from two locations with 456 queries in five languages, varying the initiative's name, including each campaign's framing, and the kind of question. The 192,976 searches yielded 47,728 AI summaries. We manually annotated the entities and positions of cited sources, and used a validated LLM classifier to label the sentences of 14,474 summaries as pro or con arguments, voting advice or neutral content. Sources that take a side outnumber balanced sources two to one, and more of them oppose the initiative than support it. Con arguments also take up more space than pro arguments. However, when summaries present both sides, pro arguments mostly come first, and explicit voting recommendations mostly favor the initiative. All of these patterns depend on the wording of the query and change with its framing, so voters may see very different AI summaries depending on how they search. Our results challenge the claim that AI summaries provide neutral information and suggest that existing regulation and guardrails do not sufficiently address their risks for political information. We publish an interactive dashboard of our data and argue that independent, repeated audits are needed to give regulators evidence of these subtle risks.

### RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval
- arXiv 2612.03359v1 · v1 2026-12-02 08:05 UTC · cs.CL, cs.LG
- Authors: Ziwei Guan, Shivani Modi, Buyun Zhang, Liang Luo et al.
- Topics: Brand/product recommendation, Ads · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.03359
- arXiv comment: 30 pages, 4 figures, 16 tables. Accepted to WSDM 2027 Findings (20th ACM International Conference on Web Search and Data Mining, February 15-19, 2027, Hong Kong); extended version with supplementary appendices
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Industrial recommendation systems increasingly use LLM-generated content as input, but the generators are still trained primarily with language-level objectives that ignore the retrieval outcomes their content induces. Attributed conversions appear to provide the missing supervision, but each conversion reflects a specific interaction. The resulting signal is sparse and does not generalize across the broader candidate set. We propose Reinforcement Learning from Ecosystem Feedback (RLEF), which combines attributed conversions with qualified off-loop engagement and turns them into a rank-based reward over the serving candidate index. For mobile app advertising on a major platform, we post-train an LLM generator with on-policy rollouts scored by the frozen production encoder and serving-time candidate index, rewarding profiles that rank feedback targets ahead of hard-negative competitors. Across five independent offline runs, RLEF improves recall@200 by 10.6% over a strong reward-filtered distillation baseline. Reward-source controls show that ecosystem feedback supplies most of the gain, while evaluations with nine dense encoders show transfer beyond the training embedding space. We deployed in two stages. A first launch introduced the semantic-profile path with a zero-shot generator and lifted the App Ads topline metric by 2.1% and conversion rate by 1.0%. A follow-up launch of the RLEF-trained generator, with an updated candidate ordering, added a further 2.79% and 0.8%, respectively.

### Grounded Policy Learning for Computer Use Agents
- arXiv 2612.04357v1 · v1 2026-12-02 18:59 UTC · cs.AI, cs.CL, cs.CV
- Authors: Hyunseo Yang, Byungwoo Jeon, Jinheon Baek, Jinwoo Shin
- Topics: Agents · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.04357
- arXiv comment: 23 pages, 9 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Multi-modal large language models have given rise to computer use agents (CUAs) that perceive screenshots and operate real desktop applications over long horizons. However, these agents frequently take actions that are plausible for the task at hand but not grounded in the given screen. We attribute this behavior to imitation learning on human demonstrations, in which nearly every action has its intended effect. The agent can therefore predict the next action from the instruction and its previous actions without reading the current screen. To address this, we introduce Grounded Policy Learning (GPL), a simple, yet effective reinforcement learning framework that rewards a CUA for actions that match the current screen rather than for actions that are merely plausible for the given task. Specifically, to prevent the agent from earning this reward without reading the screen, GPL first constructs counterfactual state pairs and then trains the agent using the pairs. Each pair keeps the instruction and previous actions the same and contrasts a screenshot and the screen description that the agent writes before acting with a realistic variant. The variant replaces either one sentence of the description with a sentence that describes the previous or next screen, or one interface element in the screenshot with a similar element from another screenshot. We also introduce a new benchmark called CUASense, whose screen sensitivity index measures how much the actions of a CUA change when only the current screenshot is edited. With only 1K AgentNet demonstrations, GPL improves the OSWorld-Verified success rate from 37.6% to 48.0% on Qwen3.5-9B and from 63.6% to 68.3% on UI-Venus-2-9B, while increasing screen sensitivity index from 54.7 to 63.0 on Qwen3.5-9B.

### Prompt Injection as a Systemic Vulnerability in LLM-Based Tools: Threat Models, Empirical Analysis, and Mitigation Strategies
- arXiv 2612.04847v1 · v1 2026-12-03 02:31 UTC · cs.CR
- Authors: Mukesh Mani Tripathi, Damodar Dhital, Himal Aryal
- Topics: RAG (generic), Manipulation · score 7 · found via cs.CR
- Link: https://arxiv.org/abs/2612.04847
- arXiv comment: 6 pages, 4 tables. Published in the 2026 IEEE/ACIS 24th International Conference on Software Engineering Research, Management and Applications (SERA)
- Journal ref: 2026 IEEE/ACIS 24th International Conference on Software Engineering Research, Management and Applications (SERA), pp. 291-296, 2026
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large language models (LLMs) deployed as autonomous agents with tool access, retrieval pipelines, and persistent memory expose an expanded attack surface. We formalize prompt injection as a control-boundary violation arising from the conflation of trusted instructions and untrusted data within LLM context windows. We introduce a threat model spanning user input, retrieval pipelines, tool outputs, and persistent memory, and develop a structured taxonomy of attack vectors. We conduct a controlled empirical evaluation across three system architectures (chatbot, retrieval-augmented system, autonomous agent) and three major LLM families (GPT-4, Claude 3.5 Sonnet, Gemini 1.5 Pro), totaling 2,100 trials (N=50 per configuration). Results show a monotonic increase in attack success as system autonomy expands, with memory poisoning reaching 94% (95% CI: 83.8-98.2%) in autonomous configurations. Through systematic ablation of six mitigation strategies, we find that prompt-level defenses provide limited protection ($\leq$3.2 percentage points), while architectural controls---specifically tool permission gating, memory write filtering, and provenance tracking---reduce memory poisoning from 94% to 11%. These findings demonstrate that prompt injection is fundamentally a system-level vulnerability requiring external policy enforcement rather than prompt engineering alone.

### Data Poisoning Attacks and Defenses to Local Differential Privacy Protocols: A Survey
- arXiv 2612.02541v1 · v1 2026-12-01 11:34 UTC · cs.CR
- Authors: Xinyu Li, Xuebin Ren, Shusen Yang, Qing Han et al.
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.02541
- Journal ref: X. Li, X. Ren, S. Yang, Q. Han, K. Lei and H. Wang, "Data Poisoning Attacks and Defenses to Local Differential Privacy Protocols: A Survey," in IEEE Transactions on Knowledge and Data Engineering, vol. 38, no. 12, pp. 8096-8117, Dec. 2026
- Full text: data/fulltext/2612.02541.txt

> Massive data collection and analysis are essential for modern intelligent systems, yet they also introduce significant privacy risks for individual users. To address privacy concerns, various privacy paradigms have been proposed. Particularly, Differential Privacy (DP) has emerged as the \textit{de facto} standard for privacy preservation due to its rigorous mathematical guarantee. Among the variants of differential privacy, Local Differential Privacy (LDP) enables massive sensitive data collection and analysis without any trusted aggregator, thus having been widely deployed by large corporations. However, LDP's decentralized architecture remains vulnerable to data poisoning attacks, where an attacker can disrupt LDP estimates by injecting fake users to report falsified data.Despite the growing threat, a systematic understanding of these vulnerabilities and their corresponding defenses is still lacking. In this paper, we provide a comprehensive review of the latest progress in data poisoning attacks and defenses to LDP protocols. We establish a comprehensive problem formulation for LDP poisoning attacks and taxonomize existing literature into untargeted, targeted, and fine-grained categories based on different attack goals. For each category, we distill key insights and identify specific open problems. Furthermore, we identify general open problems for both poisoning attacks and their countermeasures. Finally, we discuss potential future research directions to guide subsequent studies on the robustness of LDP protocols against data poisoning.

### DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation
- arXiv 2612.03165 · v1 2026-12-02 00:00 UTC · 
- Authors: Zhongjin Luo, Haiyang Sun, Naiyu Fang, Zhenwei Wu et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.03165
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large-scale demonstration datasets and standardized benchmarks have advanced gripper-based manipulation, yet extending this progress to dexterous hands requires resources that capture fine-grained hand-object interactions within functional tasks. Script-based generators require task-specific engineering, while teleoperation incurs substantial operator effort, limiting the behaviors available for learning and evaluation. We introduce DexUnison, a simulation benchmark comprising 100 tabletop tasks across diverse application settings, covering sustained in-hand manipulation and independent finger actuation within functional activities. Each task pairs demonstrations for policy learning with executable environments, configurable initial states, and task-specific evaluators. We propose DexFactory, an automated Data Engine coordinating scene construction, manipulation synthesis, and evaluator generation. Code-as-Policy (CaP) generates task objects and control programs from language prompts, while reference-guided reinforcement learning transforms retargeted human interactions from videos and 3D data into robot policies. These learned policies provide demonstrations and callable skills, connecting dexterous contact control with CaP's geometric reasoning and task sequencing. CaP incorporates a recursive self-improvement (RSI) mechanism, coupling within-task debugging with cross-task reuse of validated code and procedural knowledge to support incremental benchmark expansion. Evaluation of representative policies shows that DexUnison remains highly challenging, establishing a testbed for advancing reliable dexterous manipulation. The project page is available at https://dexunison.github.io/

### NavOCR: A Dataset Generator for Navigation-Relevant Text Detection in Mobile Robots
- arXiv 2612.03322v1 · v1 2026-12-02 07:30 UTC · cs.RO, cs.CV
- Authors: Chaehyeuk Lee, Sehyeon Yoon, Sooyong Shin, Youngsun Je et al.
- Topics: Ads · score 4 · found via search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.03322
- arXiv comment: Accepted at NeurIPS 2026. Project page: https://github.com/kc-ml2/NavOCR | Poster: https://neurips.cc/virtual/2026/poster/139357
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Textual cues provide important navigation-relevant semantic information like room names, store signs, and floor labels. However, conventional optical character recognition (OCR) systems and datasets are designed to detect all visible text, including advertisements and price tags, regardless of their relevance to navigation tasks. This characteristic of OCR can produce noisy semantic cues, making it difficult to identify which text is useful for robot navigation. A straightforward solution is to curate existing OCR datasets by retaining only navigation-relevant text and removing irrelevant annotations, but this process requires substantial manual effort. To address this problem, we introduce NavOCR, a dataset generator for navigation-relevant text detection that does not require manual curation. By leveraging conventional OCR, open map resources, and filtering with a vision- language embedding model, NavOCR identifies which text instances serve as place identifiers for robot navigation and constructs datasets from images available on the web. NavOCR aims to complete the entire process within a single day, from data collection to model training, enabling rapid adaptation to diverse environments and languages. Compact models trained on datasets generated by NavOCR achieve higher detection accuracy and substantially better computational efficiency than large language models and open vocabulary detectors. We further show that detecting navigation-relevant text improves the quality of semantic cues used for localization and mapping in robot navigation applications. Our code is available at https://github.com/kc-ml2/NavOCR.

### An artist ranking system based on social media mining
- arXiv 2612.03582v1 · v1 2026-12-02 10:38 UTC · cs.SI, cs.CY, cs.IR
- Authors: Amalia Foka
- Topics: Brand/product recommendation · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.03582
- arXiv comment: 34 pages, 10 figures. Submitted version (January 2017) of an article published in Information Retrieval Journal 21(5), 2018
- Journal ref: Information Retrieval Journal 21(5), 410-448 (2018)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Currently users on social media post their opinion and feelings about almost everything. This online behavior has led to numerous applications where social media data are used to measure public opinion in a similar way as a poll or a survey. In this paper, we will present an application of social media mining for the art market. To the best of our knowledge, this will be the first attempt to mine social media to extract quantitative and qualitative data for the art market. Although there are previous works on analyzing and predicting other markets, these methodologies cannot be applied directly to the art market. In our proposed methodology, artists will be treated as brands. That is, we will mine Twitter posts that mention specific artists' names and attempt to rank artists in a similar manner as brand equity and awareness would be measured. The particularities of the art market are considered mainly in the construction of a topic-specific user network where user expertise and influence is evaluated and later used to rank artists. The proposed ranking system is evaluated against two other available systems to identify the advantages it can offer.

### Exploratory Decoding: Navigating Continuous Behavioral Spaces for Diverse Open-Ended LLM Generation
- arXiv 2612.03587v1 · v1 2026-12-02 10:43 UTC · cs.AI, cs.CL
- Authors: Kaihua Tang, Ziqing Xia, Ruijie Rao, Jinggang Zhuo et al.
- Topics: Ads · score 4 · found via search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.03587
- arXiv comment: Accepted to AAAI 2027. Code: https://github.com/KaihuaTang/ExploratoryDecoding
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large Language Models (LLMs) often generate homogeneous outputs for open-ended tasks, limiting their ability to support idea exploration. In this paper, we observe that simply increasing model scale fails to improve the diversity of LLM outputs, suggesting that creativity represents a distinct capability dimension beyond the traditional LLM scaling laws. Existing approaches either introduce unstructured randomness at the token level through high temperature or rely on discrete textual concept prompts sampled from the model itself, which fail to explore novel behaviors beyond the model's dominant generation modes. Therefore, we introduce Exploratory Decoding, a framework that improves diverse generation by exploring a continuous behavioral concept space rather than discrete prompt space. Our key idea is to distill the model's concept-conditioned behaviors into soft-prompt prototypes and synthesize novel behavioral directions through the corresponding vector space extrapolation. For proprietary models without access to soft prompts, we further introduce an in-context variant that transfers explored soft prompts through textual surrogates. To evaluate diverse open-ended generation in realistic scenarios, we construct three multilingual benchmarks covering product design, persona-based response generation, and advertising creation, together with a set of validity-aware evaluation protocols. Experiments across open-source and proprietary LLMs demonstrate that Exploratory Decoding consistently improves output diversity and utility, highlighting behavioral space exploration as a complementary paradigm to parameter scaling for open-ended intelligence.

### REAL: A Rubric- and Evidence-driven Agentic Labeling Framework for Search Relevance
- arXiv 2612.03806v1 · v1 2026-12-02 13:17 UTC · cs.IR
- Authors: Yuansu Hao, Yi Lu, Li Wang, Xialong Liu et al.
- Topics: Ads · score 4 · found via cs.IR, search abs:"advertising" AND abs:"large language model"
- Link: https://arxiv.org/abs/2612.03806
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> High-quality annotations are essential for training relevance models in industrial search advertising, but large-scale manual annotation is costly and subject to inter-annotator disagreement. Although large language models (LLMs) show promise for relevance annotation, existing methods focus on individual stages, lacking holistic modeling and coordinated optimization of the human annotation workflow. We propose REAL, a Rubric- and Evidence-driven Agentic Labeling framework that integrates evidence gathering, judgment, review, and rubric updating into a collaborative system. For evidence gathering and judgment, Judge Agent uses augmented knowledge obtained from Analyzers to make relevance judgments. For low-confidence samples, Review Agent examines alternative labels through selective counterfactual verification to reassess the initial judgment. For rubric updating, Feedback Agent diagnoses annotation errors to identify error patterns and gaps in the rubric. Rubric Agent proposes revisions, and REAL incorporates those that pass evaluation into the rubric for subsequent batches. Experiments on four datasets show consistent improvements over baselines, with accuracy gains of up to 10.7 percentage points over the strongest baseline. An online A/B test on Kuaishou's search advertising platform achieves a 1.11% revenue increase and a 3 percentage-point reduction in the human-assessed top-8 bad-case rate.

### Generating Assignments for Domain-Specific Programming Languages with Retrieval-Augmented Generation
- arXiv 2612.02668v1 · v1 2026-12-01 19:41 UTC · cs.IR, cs.AI, cs.HC, cs.PL
- Authors: Rahad Arman Nabid, Jeni Sorathiya, Stephen MacNeil
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.02668
- arXiv comment: 2 pages, 2 figures. Accepted at the 58th ACM Technical Symposium on Computer Science Education V.2 (SIGCSE TS 2027), February 17-20, 2027, Sacramento, CA, USA
- Full text: data/fulltext/2612.02668.txt

> Large language models (LLMs) can help instructors quickly draft programming assignments, but it can be challenging to ensure that these assignments are fully aligned with course goals, course-specific software, and programming patterns. This is especially true when instructors use pedagogical libraries or teaspoon languages. We investigate the use of retrieval-augmented generation (RAG) to generate assignments based on BRIDGES, a research toolkit and API designed to support the visualization of data structures. Results show that RAG reduces both the iterations needed to produce functional assignments and the hallucination rate, although some hallucinations persist. These preliminary results suggest that RAG may help streamline assignment creation for libraries and languages that are not well represented in LLM training data.

### Web-to-Table: A Comparison of RAG Pipelines for Web-based Table Completion
- arXiv 2612.03623v1 · v1 2026-12-02 11:09 UTC · cs.CL, cs.IR
- Authors: Thu-Huong Vu, Christian Bizer
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.03623
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Tables that describe entities by their attributes are a common way to collect and compare information, but the values needed to fill such tables are often spread over web pages that differ in format, recency and reliability. Retrieval-augmented generation (RAG) can fill table cells from the live web and link every value to the evidence that supports it, yet it is unclear how retrieval for this task is best organised. We compare three RAG pipelines within Web-to-Table, an evaluation framework in which all pipelines share entity matching, evidence-only extraction and deterministic data fusion, and differ mainly in their retrieval strategy. The value-wise pipeline searches once per cell, the record-wise pipeline once per entity, and the adaptive RAG pipeline performs additional searches, with queries written by the language model, wherever evidence remains insufficient. On W2T-Bench, a new benchmark of 1,200 cells on products, cities and athletes with multi-hop attributes and the reference sources excluded, the adaptive RAG pipeline was the most accurate on every dataset across three rounds. It reached 89.9% cell accuracy against 85.1% and 70.4%, while issuing 41% fewer searches and incurring approximately 26% lower cost than the value-wise pipeline. All pipelines achieved approximately 95% precision on filled cells, so they differed mainly in how many cells they could fill.

### Hierarchical Conditional Transition Memory for Generative Recommendation
- arXiv 2612.03251v1 · v1 2026-12-02 06:27 UTC · cs.IR
- Authors: Mingjia Yin, Hao Wang, Xinrui Miao, Luankang Zhang et al.
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.03251
- Full text: data/fulltext/2612.03251.txt

> Generative recommendation (GR) with Semantic-ID (SID) represents each item as a short sequence of semantic tokens. These tokens introduce dual-role dependencies: fine-grained token transitions capture reusable structures shared across instances, whereas next-item selection demands dynamic contextual inference over user history. Standard dense Transformers entangle both roles within uniform computations, lacking an explicit retrieval pathway for recurrent structural patterns. Our empirical investigation reveals that existing GR models fail to fully exploit such reusable transitions, hindering their representational capacity. To address this, we propose Hierarchical Conditional Transition Memory (HCTM), which decouples generation into retrieval-augmented transition lookup and context-dependent preference inference. HCTM integrates an encoder-side Item-Internal Token Memory with a decoder-side Prefix-Conditioned Transition Memory, fusing retrieved memories into hidden states via context-conditioned residual gating. Extensive experiments across three benchmark datasets demonstrate that HCTM consistently outperforms competitive baselines. In-depth analyses further confirm that the performance gains stem directly from selective transition retrieval, while the memory substantially accelerates training convergence.

### Hypergraph Reasoning and Clustering-based Aspect Enhancement for Explainable Recommendation
- arXiv 2612.03416v1 · v1 2026-12-02 08:48 UTC · cs.IR
- Authors: Quang-Huy Nguyen, Duc-Hoang Pham, Huy-Son Nguyen, Cam-Van Thi Nguyen et al.
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.03416
- arXiv comment: Initial submission (prior to peer review)
- Journal ref: Data Mining and Knowledge Discovery, vol. 40, no. 6, Nov. 2026, p. 126
- Full text: data/fulltext/2612.03416.txt

> Explainable recommendation requires identifying the aspect-level rationales that drive user preferences, yet most existing methods rely on shallow interaction graphs or coarse-grained embeddings and thus fail to capture heterogeneous, higher-order dependencies among users, items, and aspects. We present H-CLARE, a graph-based framework that unifies hypergraph reasoning with cluster-aware representation learning to improve both interpretability and scalability. H-CLARE constructs a user-item-aspect hypergraph to model triadic semantic relations and applies a dual-stage attention mechanism to propagate information between nodes and hyperedges, producing expressive aspect-level embeddings. To mitigate data sparsity and computational cost, a multi-scale clustering module groups users and items into semantically coherent clusters, enabling efficient retrieval of aspect descriptors. Retrieved cluster-level evidence is integrated into a retrieval-augmented fine-tuning pipeline for a large language model, aligning generation with verifiable aspect signals and reducing hallucination. Experimental results on Yelp, Amazon, and Google datasets show that H-CLARE improves explanatory quality by up to 12.09\% in BERTScore-Precision and 20.88\% in BARTScore, while maintaining competitive stability. These results demonstrate that modeling heterogeneous dependencies through hypergraph reasoning, coupled with clustering-enhanced scalability, offers a principled and effective path toward interpretable and efficient graph-based recommendation. Resources is publicly available at: \href{https://github.com/L2R-UET/H-CLARE}{https://github.com/L2R-UET/H-CLARE}.

### ENCORE: Private Retrieval Beyond Vector Similarity
- arXiv 2612.03596v1 · v1 2026-12-02 10:51 UTC · cs.CR, cs.IR
- Authors: Yunki Kim, Sunpill Kim, Hyunjung Son, Jae Hong Seo
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.03596
- arXiv comment: 24 pages including supplementary material
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Information retrieval (IR) is widely used to obtain information relevant to a query, and a query reveals what its user intends to do; in retrieval-augmented generation (RAG), every user prompt becomes such a query. Private retrieval (PR) hides the query from the IR server, but so far at a large cost in retrieval quality: with the same encoder, Tiptoe, PACMANN and PILLAR reach only 30-47%, 54-77% and 73-91% of the nDCG@10 of non-private exhaustive search on seven text corpora. All three decide their final order by vector similarity. IR systems, in contrast, generally add a second stage that reranks the candidates with a stronger scorer, such as a cross-encoder, and adding such a stage to an existing PR protocol is not enough, since its candidates miss too many relevant documents. This paper presents ENCORE, a two-stage PR protocol that selects candidates with quantized embedding vectors and reranks them with a cross-encoder; the client fetches the records of both stages through private information retrieval (PIR). Because ranking is the cross-encoder's job, finer quantization buys almost nothing: on NQ, raising the bit budget from one to four bits per dimension lifts ANN recall@10 from 73.4% to 90.0% and moves final nDCG@10 by at most 0.75 points. With two bits, the first-stage database is 12.6-13.0 times smaller than at full precision, and ENCORE reaches 94-109% of the nDCG@10 of non-private exhaustive search on the seven text corpora. Across these corpora, of up to 32.9M passages, and two cross-modal workloads, ENCORE has the highest nDCG@10 on eight of the nine, even when the same cross-encoder reranks the other protocols' candidates. On the text corpora and costed on the same PIR, the two protocols closest to it in quality need 2.8-31.7 times its communication and 1.0-14.5 times its server computation.

## Other new cs.IR papers, title only (9)
- ColPiPNN: Lifting Partition-Based Graph Construction for Scalable Multi-Vector Retrieval — https://arxiv.org/abs/2612.02602
- Detection-Driven CSI-AoI Effective Capacity Maximization for ISAC Systems Using FBC — https://arxiv.org/abs/2612.03042
- Intent-guided Semantic Regularization for LLM-enhanced Sequential Recommendation — https://arxiv.org/abs/2612.03208
- Cross-modal Image Recommendation for News Articles by Multimodal Foundation Models-based Retrieval-Reranking — https://arxiv.org/abs/2612.03476
- Asymmetric Query and Static Gallery Calibration for Frozen Composed Image Retrieval — https://arxiv.org/abs/2612.03666
- Improving Sequential Recommendation through Reinforced Serendipitous Guidance from LLMs — https://arxiv.org/abs/2612.03849
- Multi-Task Post-Training of Small Language Models for Industrial Job-Person Matching: From SFT Cold-Start to Reinforcement Learning — https://arxiv.org/abs/2612.04106
- Rebalance to Retrieve: Closed-Loop Semantic Supplementation for Image-Text Matching — https://arxiv.org/abs/2612.04324
- FlashRetrieve: Ultrafast and High-Throughput Sparse Retrieval using GPU Acceleration — https://arxiv.org/abs/2612.04332

## Already listed on an earlier day, still inside the look-back window (75)
- Who Gets Cited? A Game-Theoretic Approach to Generative Engine Optimization — https://arxiv.org/abs/2612.00972 (score 21)
- What Do Evaluations of LLM Defenses Report? An Audit of Papers on Jailbreak and Prompt Injection Defenses — https://arxiv.org/abs/2612.00254 (score 16)
- When Does Query Expansion Help Agent Memory? A Multi-Seed Study of Selective Expansion and Gate Reliability — https://arxiv.org/abs/2611.40323 (score 10)
- MExAS: Measuring Exhaustive Agentic Search — https://arxiv.org/abs/2611.41869 (score 10)
- Benchmarking Small Language Models for Legal Retrieval-Augmented Generation: Structural Validity, Citation Compliance, and Inference Efficiency — https://arxiv.org/abs/2612.01130 (score 10)
- Does an LLM Need the Citation Sentence? A Field-Ablation Study of Zero- and Few-Shot Citation Intent Classification — https://arxiv.org/abs/2611.39517 (score 8)
- Screenshots Are Not State: Transactional Verification and Compilation for GUI Agents — https://arxiv.org/abs/2611.39728 (score 8)
- Finbot: From Payment Ambiguity to Evidence-Grounded Answers — https://arxiv.org/abs/2611.40576 (score 8)
- Do VLMs Answer Without Looking? Quantifying Language Prior Bias via Shapley Attribution — https://arxiv.org/abs/2611.40609 (score 8)
- Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation — https://arxiv.org/abs/2611.41116 (score 8)
- Flowsh: An Information Flow-Controlled Shell for AI Agents — https://arxiv.org/abs/2611.41839 (score 8)
- Who Drew That Pixel? Fine-Grained Visual Attribution for Image-to-Code Generation and Editing — https://arxiv.org/abs/2612.00307 (score 8)
- What Load-Time Accessibility Checks Miss on Ad-Supported News Sites — https://arxiv.org/abs/2612.00612 (score 8)
- SPAR: Sparse-space Poisoning Attack on Retrieval-Augmented Generation Systems — https://arxiv.org/abs/2612.00859 (score 8)
- RADA: Residual-Aware Dual Adaptation for Online Traffic Allocation in E-Commerce — https://arxiv.org/abs/2612.01571 (score 8)
- AdLoop: An Agentic Feedback Loop for Domain-Specific LLMs Post-Training in Local-Life Service Advertising — https://arxiv.org/abs/2612.01814 (score 8)
- FastDC: Efficient Execution of Hallucination Detection and Correction for Large Language Models — https://arxiv.org/abs/2611.39311 (score 7)
- ScientistCrew: A Multi-Agent Crew of AI Scientists That Writes, Checks, and Polishes Your Paper — https://arxiv.org/abs/2611.39546 (score 7)
- ANTIDOTE: A Defense Harness for Retrieval Diversification and Evidence Consolidation in Agentic Recommender Systems — https://arxiv.org/abs/2611.40294 (score 7)
- Orchestration reliability and failure modes of tool-using LLM agents for manufacturing decision support — https://arxiv.org/abs/2611.41691 (score 7)
- Do AI Assistants Fetch Empty Pages More? A Pre-Specified Log Study of ChatGPT-User Fetches, Referred Visits and Index Crawls on a Long-Tail Site — https://arxiv.org/abs/2611.41860 (score 7)
- One Offset, Many Models: A Weight-Space Audit of Decision Models — https://arxiv.org/abs/2611.39674 (score 6)
- Point-and-Shoot Targeting for Efficient Neurosurgical Trajectory Planning in Mobile Augmented Reality — https://arxiv.org/abs/2611.39957 (score 6)
- Poisoning the Evidence: Document and Data Attacks on LLM-driven Retrieval-Assisted Analytical Process-Property Model Generation — https://arxiv.org/abs/2611.40001 (score 6)
- Source Exclusion and Datamarking in Scientific Claim Verification under Prompt Injection — https://arxiv.org/abs/2612.00409 (score 6)
- Now You See It, Now You Don't: Manipulating Perception and Attention in Code Vulnerability Detection LLM Agents — https://arxiv.org/abs/2612.00836 (score 6)
- Supervise, Intervene, Improve: Interface Design for Human Oversight of Multiple Autonomous Robot Manipulators — https://arxiv.org/abs/2612.02316 (score 6)
- AETHON: Deterministic Pre-Inference Defense for LLM Prompt Injection — https://arxiv.org/abs/2612.02318 (score 6)
- The Revision Is the Evidence: Evolution-Aware Retrieval for Auditing 5G Security Standards — https://arxiv.org/abs/2611.39386 (score 4)
- OmniPreRank: Progressive Computation Reuse for Pre-Ranking as a Step towards Unified Ranking — https://arxiv.org/abs/2611.40289 (score 4)
- Trust Matters: Unbiased Interleaving for Ranker Selection Under User Trust Bias — https://arxiv.org/abs/2611.41307 (score 4)
- Scenario- and Value-Aware Model Scaling for Ad Ranking on Heterogeneous Traffic — https://arxiv.org/abs/2612.00834 (score 4)
- KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit Assignment in Long-Horizon RL with Lifelong User Memory — https://arxiv.org/abs/2612.01942 (score 4)
- GovernRAG: Governance of Retrieval and Response Generation — https://arxiv.org/abs/2612.02208 (score 4)
- VMFSTREAM: An Online Memory for Story Discovery That Adapts to the News Stream at Two Time Scales — https://arxiv.org/abs/2612.02360 (score 4)
- EGBO: Execution-Grounded Blueprint Optimization via Reinforcement Learning for RAG — https://arxiv.org/abs/2612.01200 (score 2)
- Adaptive Temporal Retrieval for Time-Sensitive Question Answering — https://arxiv.org/abs/2611.39979 (score 1)
- Adapting Graph Construction with Learned Matrices for Cross-Modal Vector Search — https://arxiv.org/abs/2611.40712 (score 1)
- A Multi-Layer Reference-Free Completeness Framework for Retrieval Tuning in ESG KPI Extraction — https://arxiv.org/abs/2611.41053 (score 1)
- Ledger: Learned Budget Allocation For Approximate Nearest Neighbor Search — https://arxiv.org/abs/2611.41192 (score 1)
- Beyond Global Top-k: Certified Soft Aggregation over Semantic Facets — https://arxiv.org/abs/2612.00507 (score 1)
- Retrieval Fairness vs. Generation Fairness: An Analysis with Fair Ranking Data from NTCIR and TREC — https://arxiv.org/abs/2612.01339 (score 1)
- D-ACR: Dialogue-Aware Context Retrieval for Long-Term Conversational Memory — https://arxiv.org/abs/2612.01976 (score 1)
