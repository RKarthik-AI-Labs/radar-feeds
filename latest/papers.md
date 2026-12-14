# Paper candidates — 2026-12-14 (IST)

Generated 2026-12-14 14:57 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 21 new topic matches · 13 other new cs.IR · 42 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (21), highest score first

### R3Trace: Inspectable Long-Context Reasoning with Evidence Attribution
- arXiv 2612.18709v1 · v1 2026-12-11 15:41 UTC · cs.AI, cs.CL
- Authors: Michael Theologitis, Brooke Fisher, Haemin Choi, Hoda Ayad et al.
- Topics: Citation & source selection, RAG (generic), Query fan-out · score 14 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.18709
- arXiv comment: Demo available at https://r3trace.cs.washington.edu
- Full text: data/fulltext/2612.18709.txt

> AI systems are increasingly able to navigate and reason over vast collections of text to produce grounded answers with supporting evidence. As a result, there is growing interest in using them to support knowledge work in high-stakes domains: physicians can use them to better advise patients, lawyers to build legal arguments for clients, and journalists to report on matters of public interest. Yet, understanding how these systems combine or discard information to arrive at an answer requires considerable technical expertise. In this work, we introduce R3Trace, an AI tool that combines strong reasoning and evidence attribution capabilities over large corpora with an interactive interface that makes the intermediate steps inspectable to non-technical professionals. R3Trace builds on recent advances in context organization with a novel multi-stage evidence attribution pipeline that decomposes attribution into smaller, per-document tasks. We evaluate R3Trace against deep research agents, coding agents, and RAG baselines on a QA benchmark over 1.4M tokens of news articles. Across four Gemma-4 models, R3Trace improves over the strongest baseline by an average of 20% in answer accuracy, 12% in evidence F1, and 28% in evidence recall. Finally, to make our work broadly accessible, we provide R3Trace as a standalone app for both Windows and macOS and release the code under the MIT License.

### Automated Brand Impersonation Detection through Proactive Domain Discovery and AI-Assisted Classification
- arXiv 2612.18826v1 · v1 2026-12-11 16:59 UTC · cs.AI, cs.CR
- Authors: Bence Korpa, Gergely Zsolt Kovács, Richard A. Dubniczky
- Topics: Brand/product recommendation, Manipulation · score 11 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.18826
- Full text: data/fulltext/2612.18826.txt

> Phishing sites that impersonate a brand are often overlooked by traditional phishing detection. We present a pipeline that protects a single brand, from domain discovery to analyst review. A CatBoost classifier screens the domains of newly issued certificates in Certificate Transparency logs. Suspicious domains enter a watchlist that is re-crawled on a falloff schedule, so a domain parked behind harmless content is checked again when it changes. Each new version of a page is classified by a local logo detector and two multimodal LLMs that read both the screenshot and the HTML source. We evaluate the classifier on 3{,}324 pages, including 557 LLM-generated clones of the brand's homepage, 900 clones that an attacker modified with prompt injection to evade detection, and real pages labelled by analysts. Our results show 97.6% combined accuracy in adversarial conditions. The LLMs are easy to mislead: a single banner presenting the page as an authorized security exercise reduced the best model's detection from 97% to 4%. Our system detects 99.5% of the synthetic clones, 97.6% of the adversarial clones and all real phishing pages, with no false positives on curated legitimate pages and 1.2% on random homepages. Our final inference cost is about 1.4~USD per thousand pages analyzed. To support open science, we release the dataset at: https://github.com/Brand-Impersonation-Detection

### FABLoc: Forward Alarm Triggering and Backward Error Localization for Online Auditing of Multi-Agent Systems
- arXiv 2612.17924v1 · v1 2026-12-11 03:29 UTC · cs.AI
- Authors: Taiyu Zhu, Yifan Wu, Weilin Jin, Ying Li
- Topics: Citation & source selection, Clicks & measurement · score 10 · found via cs.AI
- Link: https://arxiv.org/abs/2612.17924
- arXiv comment: 20 pages, 7 figures. Accepted by AAAI-27
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Multi-agent systems solve complex tasks through sustained interaction, yet local errors can propagate through execution and ultimately cause task failure. Most prior work relies on post-hoc failure attribution using complete trajectories, thereby preventing failures from being detected during execution. Recent studies have begun to audit trajectories online during execution. With only a growing prefix available, evidence revealing a decisive error may not emerge until later steps. Existing online approaches to general task failures either identify the alarmed step as the error or return alarm and localization in a single prediction, leaving their temporal gap implicit. To address this gap, we propose FABLoc, a coupled two-stage framework that decomposes online auditing into forward alarm triggering and backward error localization. Based on step representations from a frozen text encoder, the forward stage compares each observed state with its normal prediction and models the first alarm from the increase in evidence over its preceding maximum. The backward stage matches observed deviations to candidate states in the prefix and selectively aggregates their support to localize the decisive error. Selective gradient coupling allows localization supervision to refine the representations used for alarm triggering. On AFTraj-2K, FABLoc improves Exact-F1 by 7.89 points and reduces ASS by about 51% over AgentForesight-7B, while achieving an auditing latency of 0.0147 s/step. It also achieves the best performance on Who&When.

### From Patient Journeys to Medical Evidence Graphs - Optimizing Clinical Question Answering with Structured Memory
- arXiv 2612.17673v1 · v1 2026-12-10 21:08 UTC · cs.AI, cs.CL
- Authors: Bhargav Shandilya, Ashkan Jeddi, Mariyam Amir, Mohammadmahdi Shokri et al.
- Topics: Citation & source selection, Query fan-out · score 9 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.17673
- Full text: data/fulltext/2612.17673.txt

> Medical research often requires reconstructing a patient's journey from unstructured clinical notes. The evidence is scattered across many notes, and it must be connected across diagnoses, treatments, and outcomes. Previous work like TRU-PULSE (arXiv:2611.36310) answers such questions with an agentic system made of two agents. A Search agent finds candidate patients, and a Research agent reads their notes and writes an answer with citations. However, the system starts from scratch for every question. We add a structured memory to this system. The system first answers a set of related warm-up questions. During these, the Research agent runs in a new scribe mode and records what it found. It writes four kinds of memory: notes, patients, cohorts, and past investigations. Each memory is linked to the clinical notes it came from. When a new question arrives, the system reads memory first. It searches the original notes only for evidence that memory lacks. On population questions with verified patient lists from the Patient Journey Insight Benchmark, memory raised patient-level F1 from 0.489 to 0.585. It also cut median answer time by 61% and token use by 63%. Memory also reduced answer time and token use on a synthetic dataset of 321 patients and the LongHealth clinical QA benchmark compared to the original Search-Research system, all while maintaining the overall accuracy of the synthesized answer.

### Grog3D: 3D Grounded Generation of Complete Scenes from Sparse Views
- arXiv 2612.16782 · v1 2026-12-10 00:00 UTC · 
- Authors: Chinmay Talegaonkar, Roman Shapovalov, Andrea Vedaldi, Tom Monnier
- Topics: Citation & source selection · score 8 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.16782
- Full text: not stored: license is by-nc-sa, which does not allow redistribution; read it on arXiv

> Reconstructing a complete 3D scene from images requires recovering what is visible and inferring what is not. Feed-forward reconstructors recover visible parts but leave holes, whereas image-to-3D generators can infer missing geometry but mostly target single objects in single images. We bridge the two with Grog3D, which grounds a 3D generator in the points predicted by a feed-forward reconstructor, turning one or more unposed images into a complete, textured scene mesh. We build on voxel-based generation, introducing a point-to-voxel encoder that aggregates fine geometric details from the points in a voxel, at a cost linear in the number of voxels. We correct the generator's object-centric bias through reconstructor-aligned data preparation while training, eliminating the need for inference-time heuristics, and also improving generalizability. Trained only on synthetic data, Grog3D generalizes to real indoor and outdoor captures, achieving the best F1 on SCRREAM, ScanNet++, and Tanks & Temples in sparse multi-view reconstruction. Project page: https://chinmay0301.github.io/grog3d

### Removing Position Bias in Decision Models
- arXiv 2612.17970v1 · v1 2026-12-11 04:32 UTC · cs.CL
- Authors: Delip Rao, Chris Callison-Burch
- Topics: Citation & source selection · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.17970
- arXiv comment: 55 pages, 8 figures, 20 tables
- Full text: not stored: license is by-nc-nd, which does not allow redistribution; read it on arXiv

> Decision models return a probability for each option in one forward pass, which makes them cheap judges and classifiers. On the 600 multiple-choice questions in the test split of the typed-decisions benchmark, cyclic shifts of the options changed about 10% to 41% of the answers of 4 of 5 deployed models. An accuracy measured at one ordering therefore need not hold at another, and removing the dependence by averaging over orderings takes dozens of passes per question. On attention-only transformers, scoring each option in its own masked branch of a shared prefix removes this dependence in one pass. In the hybrid model Qwen3.5, however, 3 of every 4 blocks are Gated DeltaNet (GDN) layers, whose recurrent state the attention mask does not reach. We introduce Rev, decision models fine-tuned from Qwen3.5. Rev places the options and questions of a request in one prefix trie but runs the GDN layers along each option's path from a fresh state, so in exact arithmetic no option's score depends on the others. We also ran Rev with the attention mask alone, an execution it was not trained under, and reordered only each question's own options. Counting the 400 multiple-choice questions that no other multiple-choice question precedes in the trie, the 4B model changed its answer on at least 189 and the 27B model on at least 126. That is about as often as matched-size models that read all options in one input, or more. With isolated GDN state, each Rev model changed 1 of those 400 answers. For the 4B model, the trie needed about 7 times fewer forward FLOPs than one input per option. With a canonical packing order and one nondeterministic kernel replaced, both Rev models returned bit-identical bf16 probabilities under every ordering on B200 GPUs with one software stack. Option-order invariance by construction is thus practical on hybrid architectures if prefix sharing also isolates the recurrent state.

### ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution
- arXiv 2612.18323v1 · v1 2026-12-11 10:50 UTC · cs.AI, cs.LG
- Authors: Teng Wang, Qiqiang Lin, Hongjiang Chen, Jinxiang Xia et al.
- Topics: Agents · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.18323
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Building reliable mobile GUI agents for real-world deployment requires not only strong model capabilities but also continuous adaptation to evolving application environments and execution requirements. We present ColorGUI, a production-oriented mobile GUI agent system built on the co-evolution of the model and Harness. The Harness coordinates knowledge-conditioned planning, stepwise action generation, and asynchronous memory compression, while automated failure-driven knowledge evolution improves task execution through validated standard operating procedures (SOPs) without updating model parameters. To align training and deployment, we establish a Harness-aware data flywheel that collects real-device trajectories across more than 100 applications and continuously adapts training data to model and Harness updates. Our post-training pipeline combines decision-level offline RL, which optimizes the Operator using more than 150K training samples without additional application execution, with online RL, which jointly optimizes the Operator and Compressor through real-device rollouts on about 1.5K verifiable tasks across real applications and trace-grounded mock apps. To assess real-world capabilities and guide system evolution, we construct a user-oriented internal benchmark of 1,000 manually authored tasks across more than 80 applications, with multi-dimensional evaluation and structured failure analysis. Built on a 27B backbone, ColorGUI achieves success rates of 76.7% on our internal benchmark and 86.32% on the GUI-only split of MobileWorld without SOP assistance, outperforming all compared models and agents on both benchmarks. In a separate evaluation on 206 tasks selected through automated failure detection, SOP guidance improves success rate by 4.85 percentage points. Asynchronous dual-screenshot memory compression reduces mean step latency by 28.4%-50.2% over synchronous execution.

### Design Patent Prior-Art Retrieval Grounded in Examiner Citations
- arXiv 2612.18571v1 · v1 2026-12-11 14:23 UTC · cs.AI, cs.IR
- Authors: Youjin Jung, Noah Lee, Hyun-seok Min, Sungchul Choi
- Topics: Citation & source selection · score 8 · found via cs.AI, cs.IR
- Link: https://arxiv.org/abs/2612.18571
- arXiv comment: Accepted at AAAI 2027. 7 pages main text + 10 pages appendix, 11 figures. Dataset: https://huggingface.co/datasets/red-oa/red-oa
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> In design patent practice, retrieving relevant prior art is critical yet labor-intensive, both for applicants assessing patentability before filing and for examiners searching for citable references. Existing retrieval paradigms are predominantly framed as re-identification (Re-ID), supervised by different views of the same patent and thus optimized for global visual similarity. Prior-art relevance, however, is a finer-grained relationship between distinct designs that share specific design features--one that global visual similarity alone cannot capture. To bridge this gap, we formally define the task of Design Patent Prior-Art Retrieval, which aims to rank prior patents by their likelihood of being cited as prior art in examiner assessments of patentability. To support this task, we introduce Rejected Design patent pairs in Office Action (ReD-OA), the first benchmark that pairs design patents using examiner citations in Office Actions issued by the United States Patent and Trademark Office (USPTO). Building on this benchmark, we evaluate a broad spectrum of retrieval approaches to characterize the difficulty of the task and establish strong reference points for future research. As the strongest approach, we design DALI (Design-Attribute Late Interaction), a training-free retriever that represents each design patent with token-level embeddings in both modalities: CLIP text-token embeddings of LLM-extracted design attributes and CLIP image-patch embeddings of its drawings. It scores candidates by fusing per-modality ColBERT-style MaxSim late interaction, enabling fine-grained, attribute-sensitive matching beyond global similarity. DALI ranks first in both the $§$102 and $§$103 rejection scenarios. Our analysis further shows that substantial headroom remains in examiner-citation prior-art retrieval, underscoring ReD-OA as a challenging and practically grounded benchmark.

### REGENUI-BENCH: Evaluating Elicitation and Revision in Generative Interfaces
- arXiv 2612.18589v1 · v1 2026-12-11 14:36 UTC · cs.AI, cs.CL
- Authors: Jinghan Yu, Renlong Cheng, Jiachen Mao, Mengzhou Wu et al.
- Topics: Citation & source selection · score 8 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.18589
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Generative user interface (GenUI) agents build task-specific interfaces and often produce a reasonable first page, but real decisions rarely arrive fully specified: hard constraints remain hidden until elicited, and requirements are revised mid-task. Existing benchmarks cover text-only dialogues or fully specified interface generation, but do not evaluate eliciting hidden constraints and recovering from revisions through an interface. We introduce ReGenUI-Bench, an interactive benchmark of 50 counterfactual stable/reversal task pairs that tests whether GenUI agents keep decisions correct as specifications evolve. Each episode spans initialization (P0), elicitation (P1) of hidden user constraints, and revision (P2) that preserves or invalidates the earlier choice. Across 2,900 episodes, existing GenUI methods show a Phase-0 illusion, passing 65-93% of P0 but only 1-3% of P2. These methods fail mainly because they keep no persistent task state and rarely ask about hidden constraints, and their scores further mix pipeline failures with model ability. To separate the two, we pair the benchmark with PANELS, a training-free reference agent with explicit task state and grounded clarification questions. On the same backbones, PANELS passes far more revisions, showing that current models can partly elicit and revise with a stateful, elicitation-aware pipeline. Across six LLM families, models still fail most revisions (18-43% pass P2), mostly by missing the constraint that matters. Without an interface, the same models ask about hidden constraints and complete far more plans. GenUI agents therefore struggle with eliciting constraints and revising plans, not with building the interface. Evaluating GenUI agents requires testing elicitation, revision, and interface consistency together. Project page: https://jinghan-yu.github.io/ReGenUI-Bench/

### CyPRESS: Efficient and Robust Anomaly Detection for Industrial Control Systems with Structurally Sparse Representations
- arXiv 2612.18867v1 · v1 2026-12-11 17:19 UTC · cs.CR, cs.LG
- Authors: Clement Fung, Alessandro Erba, Christian Wressnegger, Lujo Bauer
- Topics: Citation & source selection, Manipulation · score 7 · found via cs.CR
- Link: https://arxiv.org/abs/2612.18867
- Full text: data/fulltext/2612.18867.txt

> To detect and prevent harmful behaviors in industrial control systems (ICS), researchers have proposed several machine-learning-based approaches that detect anomalies in time-series process data. Often these approaches use fully-connected neural networks, which are effective for detection but are inefficient, difficult to interpret, and susceptible to evasion attacks. To overcome these problems, we propose CyPRESS, a novel machine-learning-based approach that trains structurally sparse representations of ICS processes. Compared to fully-connected neural networks, CyPRESS requires far fewer parameters (i.e., sparse) and only trains parameters for pre-specified inter-feature relationships (i.e., structured). In an evaluation across three ICS, we compare CyPRESS to fully-connected neural networks and show that it (i) provides similar detection performance with far smaller models (e.g., 1000$\times$ smaller), (ii) improves anomaly attribution (e.g., 50% more accurate at identifying manipulated components), and (iii) is more robust to evasion attacks (e.g., resists 75% more evasion attempts).

### Fast-MOSAIC: Parallel Skill-Centric Manipulation Planning via Non-Sequential Search
- arXiv 2612.17692v1 · v1 2026-12-10 21:28 UTC · cs.RO, cs.AI
- Authors: Itamar Mishani, Mukund Krishnakumar, Oren Salzman, Maxim Likhachev
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.17692
- arXiv comment: Under Review
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Composing diverse skills enables robots to solve long-horizon manipulation tasks. Yet planning such compositions is computationally expensive, as it requires searching a vast space of parameterized skill sequences while evaluating candidate skills with a high-fidelity world model, such as a physics simulator. This leads to prohibitively long planning times, which limits the use of skill planners in online deployment. We introduce Fast-MOSAIC, a parallel skill-centric planner that distributes these evaluations asynchronously across many workers. The key insight is that in non-sequential planning, as in MOSAIC and its variant Lazy-MOSAIC, different parts of a plan can be evaluated without waiting for one another. In sequential planning, each skill starts from a state that earlier skills produce, so a plan of L skills needs L evaluations in sequence, however many workers are available. In non-sequential planning, generators can produce behaviors from sampled states and connectors link them, so the number of evaluations in sequence need not grow with L, and added workers can shorten planning time even on long horizons. Exploiting this structure, Fast-MOSAIC decouples plan construction from skill evaluation to sample skills, evaluate them, and validate candidate plans in parallel. On simulated cluttered manipulation tasks, Fast-MOSAIC achieves significant speedups over baselines while solving more tasks, often reducing planning time from dozens or hundreds of seconds to a few seconds. On a physical robot, this enables online full-horizon planning and replanning during execution in response to perception updates. Visit https://skill-mosaic.github.io/.

### Poisoning Preference Learning through Indirect Behavioral Comparisons
- arXiv 2612.17720v1 · v1 2026-12-10 22:00 UTC · cs.LG, cs.CL
- Authors: Robin Sieber, Lukas Fluri, Xin Chen, Roberto-Rafael Maura-Rivero
- Topics: Manipulation · score 6 · found via cs.CL
- Link: https://arxiv.org/abs/2612.17720
- arXiv comment: 41 pages, 21 figures
- Full text: data/fulltext/2612.17720.txt

> Preference data for post-training language models increasingly come from crowdsourced datasets. A malicious actor who wants future models to refuse less could contribute comparisons in which users prefer unsafe answers over refusals, but such an attack is easy to detect and filter. We show that the attacker does not necessarily need to poison these comparisons. Building on recent work that connects post-training with social choice theory, we view preference data as a behavioral tournament, in which behaviors recur across prompts and compete against all other behaviors. In this view, the reward model of reinforcement learning from human feedback (RLHF) ranks behaviors like the Borda count, by their average wins against all others, so adding comparisons against irrelevant alternatives can flip the preference between two behaviors. Nash learning from human feedback (NLHF) instead selects the behavior that wins every direct comparison. In controlled experiments on safety, sycophancy, and response language, reward models reverse the direct preference in all nine settings as predicted by the tournament, while pairwise preference models keep it in eight. We then derive a poisoning attack from this view and study it in its simplest form, label flips in a fixed dataset. Flipping 5% of the labels of HH-RLHF, none of them between a refusal and an unsafe answer, raises the share of unsafe responses of a Qwen3-1.7B policy to harmful requests from 16% to 28% after RLHF and from 16% to 23% after NLHF, and lowers refusals after RLHF from 61% to 42%. Auditing preference data therefore requires checking how each target behavior fares against all others, not only against each other.

### Σ-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration
- arXiv 2612.18396 · v1 2026-12-11 00:00 UTC · 
- Authors: Sheng Yin, Rui Li, Jiabao Tang, Yingzhu Wang et al.
- Topics: Manipulation · score 6 · found via HF daily papers
- Link: https://arxiv.org/abs/2612.18396
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Humanoid demonstrations now come from diverse sources, including teleoperation through different whole-body controllers, wearable human motion capture, and public online datasets. However, existing interfaces tie each demonstration to how it was collected: hardware-matched geometric interfaces such as UMI transfer across robots only when the capture gripper and wrist camera are replicated on the robot, while controller-native interfaces such as SONIC's motion tokens are tied to their source robot-controller configuration and require frequent re-adaptation as that configuration changes. This limits direct pooling of demonstrations across systems. To address this limitation, we present Σ-0, which learns from achieved geometry: head, root, and wrist poses and ten fingertip positions, computed from measured states by forward kinematics or from human motion tracking. Each source provides these labels without matching hardware or converting data into a controller's action space. To make such lossy labels sufficient, Σ-0 supervises fingertips where they act in the scene and executes predicted chunks continuously under inference and tracking delays, using one whole-body controller fixed across all tasks and sources. On three local G1 tasks, adding human demonstrations and a second teleoperation source raises mean success from 53.3% to 83.3% in distribution and from 8.3% to 61.7% on objects unseen in the initial teleoperation pool. Policies trained entirely on public demonstrations achieve 65-100% success across five evaluated tasks, including the first stage of a longer sorting sequence. These results show that dexterous whole-body demonstrations can be reused across collection systems without matching hardware or controllers.

### TOAST: Requirement Compilation and Trusted Refinement against Prompt Injection
- arXiv 2612.17952v1 · v1 2026-12-11 04:13 UTC · cs.AI, cs.CR
- Authors: Ruofan Liu, Yun Lin, Jin Song Dong
- Topics: Manipulation · score 6 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.17952
- Full text: data/fulltext/2612.17952.txt

> Indirect prompt injection (IPI) hijacks LLM-based tool-calling agents through instructions hidden in tool outputs. System-level defenses enforce security outside the model, but decide which data may affect the run in coarse or uncertain ways. Plan-based and policy-based defenses fix the plan or the rules before any data is read, so they block the values and steps that data-dependent tasks need. Alignment-based defenses let the run change, but rely on a model that reads the attacker's text to decide whether each call fits the task. We propose TOAST, which reformulates IPI defense as online trust inference over a compiled security requirement. It builds on two insights. Trust follows who can write the data rather than what it says, and the user request fixes the preconditions of its actions before the values are known. (i) Requirement compilation turns the request, before any tool output is read, into a security requirement in a domain-specific language. (ii) Trust propagation infers the trust of each part of a tool output from the tool spec, and lets only trusted parts refine the requirement. (iii) A security harness checks every state-changing call against the current requirement and returns feedback on violations, so the agent can revise it. No model reads untrusted content when deciding whether a call may run. We evaluate TOAST on AgentDojo and AgentDyn with four agent models, under the important instructions attack, the tool knowledge attack, and adaptive attacks, against six system-level and four prompt-level defenses. On AgentDyn, TOAST retains at least 86% of the undefended agent's utility under attack and lowers the attack success rate from 21.1-44.6% to at most 3.6%, comparable to the most secure baselines. There, its utility under attack exceeds that of the strongest system-level defense on every model, by up to 43.5 points, at a comparable runtime cost.

### No Words Needed: Automated Semantic Prompt Injection via Text-Free Images
- arXiv 2612.18611v1 · v1 2026-12-11 14:47 UTC · cs.CR, cs.ET, cs.LG
- Authors: Chih Yang, Jia-Hong Wang, Jiahao Peng, Yu-Lin Tsai et al.
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.18611
- Full text: data/fulltext/2612.18611.txt

> Input guardrails for multimodal large language models (MLLMs) mostly look for harmful intent that is written: in the prompt, in text rendered into an image, or in a caption derived from it. We study what happens when the intent is depicted instead. Semantic Prompt Injection (SPI), an automated black-box attack, draws a malicious coding objective as a text-free procedural diagram of icons and arrows and sends it with an empty text prompt. Unguarded, SPI is weak. On 24 HarmBench cyber-intrusion behaviors and six commercial MLLMs, it succeeds on 11.1% of behavior--victim pairs in our archived run, and all 16 of these successes pass execution tests. Over three replications at a 30-query budget, it reaches 10.6%, several times below text jailbreaks, mostly because the victims misread the diagrams. However, attack success rate (ASR) alone misranks attacks once a guard is deployed, since an attacker needs success and evasion on the same input. We therefore measure \emph{guarded} success per input. On HarmBench and RMCBench, TAP falls from 74% to 17% behind WildGuard and to 10% behind a layered guard stack, whereas SPI keeps 28% behind both. Behind the layered stack, this is the most of all seven attacks we test; behind WildGuard alone, FC-Attack keeps a similar 28%, and behind Llama Guard 4 alone, TAP keeps 41%. SPI evades not because its payload is hidden, but because most of the tested small guards do not read depicted intent. WildGuard and Llama Guard 4 pass 99.8% and 99.1% of SPI inputs, yet they also pass every style-matched benign diagram and every diagram with overt harm icons, so their detection advantages stay below one point. Victims prompted as moderators catch the most, about a fifth of SPI inputs.

### MechAudit: Mechanistic Auditing of Gender Bias in AI-assisted Asylum Adjudication using Sparse Autoencoders
- arXiv 2612.18756v1 · v1 2026-12-11 16:13 UTC · cs.AI
- Authors: Strahinja Klem, Stergios Aidinlis, Noura Al Moubayed
- Topics: Clicks & measurement · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.18756
- arXiv comment: 30 pages, 12 figures
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> The integration of automated processing systems into asylum adjudication introduces severe risks of embedding historical prejudices within algorithmic "black boxes". Whilst existing mitigation strategies attempt to mask protected characteristics, they frequently fail to disentangle highly non-linear biases from predictive outcomes, leaving vulnerable applicants at risk of procedural harm. To overcome the auditing limitations of current methods, we introduce Mechanistic Interpretability to AI-assisted administrative adjudication. By applying Batch Top-K Sparse Autoencoders to a BERT model applied on the Asylex corpus of refugee status determinations, we extract highly interpretable representations of the model's internal reasoning. This deep decomposition allows us to construct a targeted vector, known as a steering vector, capable of isolating and inverting gender signals on-the-fly, known as steering. On borderline cases where gender disproportionately influences outcomes, our feature-steering intervention successfully alters gender predictions whilst preserving significantly higher task accuracy than counterfactual baselines. Building on these interventions, we define the Gender-Neutrality Window, the probability range between original and steered predictions. It functions as an automated, auditable metric that clearly flags boundary-crossing predictions requiring mandatory human review. Ultimately, this framework bridges the gap between theoretical AI regulation and practical application, offering a concrete mechanism for statutory compliance and continuous bias monitoring under frameworks such as the EU AI Act.

### How Much Perceptual Information Does a Question Need? A Cumulative Textual-Information Audit of Multimodal Benchmarks
- arXiv 2612.18841v1 · v1 2026-12-11 17:07 UTC · cs.AI
- Authors: Xiaosha Li, Qihui Yang, Christodoulos Benetatos, Junfei Liu et al.
- Topics: Clicks & measurement · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.18841
- Full text: data/fulltext/2612.18841.txt

> A multimodal benchmark score mixes questions that need the image or audio with questions that can be answered without it. Benchmarks that screen out text-answerable questions treat this as a yes-or-no check; they do not tell how much of the image or audio a question needs. We measure this for each question by giving text-only language models more and more description of the media: none, the words it contains (OCR or speech transcripts), a short caption, and a detailed caption. A question's level is the lowest of these by which at least three of five models have answered correctly, or level 4 if fewer than three ever do. Across ten image and audio benchmarks, 19.4% of questions need no description at all, including about a third of MMMU-Pro and a fifth of MMStar, two benchmarks that were already screened. The level also predicts how much multimodal models gain from the real media. Pooled across nine benchmarks, five models gained 36.6-68.9 points on questions at levels 1 and 2, but only 4.9-21.8 points at levels 0 and 4. Benchmarks should therefore report accuracy by level; we release per-question levels and per-model results.

### PLAMI: Efficient Robot Agents for Long-Horizon Manipulation
- arXiv 2612.19034v1 · v1 2026-12-11 18:59 UTC · cs.RO, cs.AI, cs.CV
- Authors: Sara Pieri, Paul Pacaud, Josef Sivic, Shizhe Chen et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.19034
- arXiv comment: Project page: https://www.di.ens.fr/willow/research/plami/
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Vision-language-action models (VLAs) provide efficient action execution but remain limited in long-horizon reasoning and failure recovery. General-purpose agents offer complementary reasoning and adaptation capabilities, yet direct robot control incurs substantial inference overhead. Combining these approaches requires an effective interface for coordinating execution, feedback, and recovery. We introduce PLAMI, an agentic framework that PLAns, Monitors, and Intervenes with a frozen VLA policy. It delegates subtasks to the policy and constructs structured execution reports and compact visual summaries to assess progress and diagnose failures. When execution fails, the agent decides whether to retry the policy or make targeted corrections through direct control. This enables our approach to exploit efficient learned motor skills while selectively engaging more costly agent-driven manipulation. All decisions rely solely on robot-accessible information, without privileged environment state or task success signals. We evaluate PLAMI on RoboCasa365, RoboVoLo, and a real UR5 robot. Our approach achieves state-of-the-art performance, with particularly strong gains on long-horizon tasks. On RoboCasa365, PLAMI improves task success by 16.7 points while reducing inference cost by a factor of 3.6 compared with an agent using basic observation and control tools. Extensive ablations demonstrate the benefits of execution feedback for monitoring and selective intervention.

### Temporal Dynamics of Topical Relevance
- arXiv 2612.18447v1 · v1 2026-12-11 12:48 UTC · cs.IR
- Authors: Jüri Keller, Alisa Rieger, Timo Breuer, Ran Yu et al.
- Topics: GEO/AEO · score 5 · found via cs.IR, search abs:"AI overviews"
- Link: https://arxiv.org/abs/2612.18447
- arXiv comment: 12 pages, 6 figures, ECIR 2027 Full Paper
- Full text: data/fulltext/2612.18447.txt

> Information needs on dynamic topics, which require up-to-date answers, challenge information access systems. Static LLMs and search systems cannot keep pace with rapidly evolving information and relevance. Empirical evidence on temporal changes in relevance and how dynamic topics are handled by search engines is limited. We present a longitudinal study of human relevance assessments for web search results, retrieved for 20 dynamic and 10 stable topics at three points in time. We find that search engine result pages for dynamic topics change substantially more often than those for stable topics: after only one day, an average of 47.5\% of their results have been replaced. They also differ structurally, for example, only 27\% contain an AI Overview, compared with 73\% for stable topics. Human relevance assessments for dynamic topics are likewise less stable: 60\% of the assessed items change relevance grade at least once and show considerably lower inter-assessor agreement compared to static topics. Finally, synthetic relevance assessments from three LLMs do not reproduce the temporal label changes observed on human assessors, even when the underlying web pages change. Our findings show that relevance judgments for dynamic topics are often not temporally robust and that synthetic assessments do not capture this instability by default. Therefore, special care is required when assessing dynamic information needs.

### SnapIR: Capturing Web Search Over Time
- arXiv 2612.18464v1 · v1 2026-12-11 13:03 UTC · cs.IR
- Authors: Jüri Keller, Alisa Rieger, Timo Breuer, Philipp Schaer
- Topics: Query fan-out · score 5 · found via cs.IR
- Link: https://arxiv.org/abs/2612.18464
- arXiv comment: 12 pages, 5 figures, ECIR 2027 Resource Paper
- Full text: data/fulltext/2612.18464.txt

> Studying web search requires datasets that connect information needs, queries, search results, retrieved content, and relevance assessments. Longitudinal evaluations additionally require repeated observations to capture changes over time. Few datasets cover all these components, and redistribution is often constrained, which makes reuse difficult. We propose SnapIR, an open-source toolkit for collecting and assessing web search snapshots for single-snapshot and longitudinal studies. SnapIR covers the full pipeline from acquiring information needs, over topic and query generation, gathering search engine result pages and web page snapshots, up to relevance assessments through humans or Large Language Models (LLMs). We demonstrate its use through a longitudinal analysis covering 30 topics over three weeks, examining differences in search outputs between static topics and dynamic topics related to ongoing news events. The results indicate substantial differences in SERP components over time and across topic types. SnapIR substantially simplifies the creation of dynamic datasets and thereby supports empirical research on web search.

### Recursive Dense Retrieval
- arXiv 2612.18472v1 · v1 2026-12-11 13:14 UTC · cs.IR, cs.CL
- Authors: Justus-Jonas Erker, Indraneil Paul, Nishchay Yadav, Nils Reimers et al.
- Topics: Agents · score 4 · found via cs.IR
- Link: https://arxiv.org/abs/2612.18472
- arXiv comment: 34 pages, 5 figures, 37 tables. Project page: https://ukplab.github.io/RecursiveDenseRetrieval/ Code: https://github.com/UKPLab/RecursiveDenseRetrieval Model: https://huggingface.co/UKPLab/RDR-8B
- Full text: data/fulltext/2612.18472.txt

> Recursive retrieval comes in several flavors: single-hop retrieval iteratively expands context around one concept, whereas multi-hop retrieval continues an evidence chain (depth) and/or searches for complementary evidence (width). Although every scenario requires, at each step, decisions on (i) what to search for next and (ii) how to organize the evidence gathered along the way, encoder training and inference remain largely scenario-specific. We introduce RDR, a recursive dense retrieval framework that unifies single- and multi-hop retrieval. At the core of RDR is an instruction-conditioned encoder trained to map a retrieval goal and observed artifacts into a dense next-step query. Repeated encoding and index lookups build a retrieval tree, and we produce readouts (i.e., evidence rankings) by aggregating evidence scores across the tree's nodes. Because the instruction is part of the embedded state, the same encoder can both refine single-hop queries and follow multi-hop evidence chains. We train RDR-8B on Recursive Retrieval Worlds (RRW), a 4.75M-sample dataset compiled from existing retrieval data, contextual transformations, constructed worlds, and recovery supervision. With a four-level retrieval tree of branching factor three, RDR reaches 80.14 and 25.28 Recall@5 on MuSiQue and BrowseComp+, outperforming state-of-the-art encoders and multi-hop retrievers on all four multi-hop benchmarks. In single-hop retrieval, RDR's tree-based readout improves the encoder's five-benchmark mean by 2.5 points, most on conversational retrieval (70.79 nDCG@10) and on multi-aspect reasoning queries, where it nearly closes the gap to the strongest reasoning retriever. On average, RDR outperforms the strongest evaluated baselines by 5.8 Recall@5 on multi-hop and 3.6 nDCG@10 on single-hop retrieval. We will publicly release RDR-8B, RRW data, and the evaluation code.

## Other new cs.IR papers, title only (13)
- Factorizing Sequences for Generative Recommendation — https://arxiv.org/abs/2612.17611
- Luxical 2.0: Upgraded Lexical-Dense Embeddings — https://arxiv.org/abs/2612.17639
- ObjBridge: Bridging Object-Level Language-3D Models to Text-to-Scene Retrieval — https://arxiv.org/abs/2612.17656
- Label-Free Corrections for Embedding Routers and Decision Models — https://arxiv.org/abs/2612.17661
- Configuring Project-then-Quantize Embedding Compression: An Exact Distortion-Rate Law and Recall Prediction — https://arxiv.org/abs/2612.17664
- Fix the Code, Tune the Gain: A Gain--Shape Family for Embedding Quantization — https://arxiv.org/abs/2612.17676
- Recovering Affective Signals in Baroque Opera: A Comparative Evaluation of Human and LLM Annotation — https://arxiv.org/abs/2612.17787
- FedHyperM: Modality-Sensitive Federated Hypergraph Learning for Heterogeneous Multimodal Edge Intelligence — https://arxiv.org/abs/2612.17887
- Gleaner: A Searchable Catalogue of What a Large AI-Written Proof Leaves Behind — https://arxiv.org/abs/2612.18066
- Code$\times$KT: A Unified Framework for Programming Knowledge Tracing by Bridging Code Semantics and Collaborative Signals — https://arxiv.org/abs/2612.18091
- CEMA: Cross-Entity Multimodal Alignment for Local-Life Note Retrieval at AMAP — https://arxiv.org/abs/2612.18101
- ADMIT: Support-Gated Memory-Write Admission for Document QA Agents — https://arxiv.org/abs/2612.18217
- Lost in the Expansion: Anchor-Guided Tuning for Expansion-Robust LLM Reranking — https://arxiv.org/abs/2612.18476

## Already listed on an earlier day, still inside the look-back window (42)
- Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement — https://arxiv.org/abs/2612.15230 (score 18)
- Bluetooth Low Energy in the Crosshairs: An Open Advertising-Layer Dataset and Lessons Learned from Spam Attack Analysis — https://arxiv.org/abs/2612.15408 (score 14)
- Atlas-Patent: Developing a High-Fidelity Search Agent for Patent Practice — https://arxiv.org/abs/2612.15137 (score 10)
- SAHM: Semantic Arabic Hybrid Model for Optimized Query Expansion — https://arxiv.org/abs/2612.16540 (score 10)
- MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search — https://arxiv.org/abs/2612.17347 (score 10)
- Shared roots, national divides: Mapping the commercial data supply network for large language models — https://arxiv.org/abs/2612.15301 (score 9)
- Understanding Business Values and Challenges to Design an Innovative Agentic AI Solution in FinTech Data Governance — https://arxiv.org/abs/2612.16198 (score 9)
- Open-Ended Autonomous Model Research for Recommendation Systems — https://arxiv.org/abs/2612.16576 (score 9)
- What You Type Is What Leaks: Privacy in Federated Training of GUI Agents — https://arxiv.org/abs/2612.15112 (score 8)
- Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity — https://arxiv.org/abs/2612.15336 (score 8)
- DP-RAG: Dual-Database Document Supply-Chain Poisoning in Retrieval-Augmented Generation — https://arxiv.org/abs/2612.15364 (score 8)
- What the DOM Forgets: Provenance, Relevance, and Browser-Agent Security — https://arxiv.org/abs/2612.15715 (score 8)
- RoLGaL: Robust Learning for CVR Prediction via Guardrail-Guided Labeling — https://arxiv.org/abs/2612.15876 (score 8)
- Agentic Skill Attribution via Causal Graph Discovery — https://arxiv.org/abs/2612.15898 (score 8)
- CUPA: Direct Uplift Learning with LLM Counterfactual Profiles for Advertiser Rebate Allocation — https://arxiv.org/abs/2612.16098 (score 8)
- Unknown Sources, Known Ancestors: Benchmarking Hierarchical Open-Set Synthetic Image Source Attribution — https://arxiv.org/abs/2612.16110 (score 8)
- State-Grouped Task Memory and Repeated Reads in LLM Agents for Batch Verification — https://arxiv.org/abs/2612.16239 (score 8)
- Screenshot or Text Memory for GUI Agents? Public Benchmarks Almost Never Test When Pixels Matter — https://arxiv.org/abs/2612.16433 (score 8)
- One Model, Two Query Worlds: Unifying Keyword and Natural-Language Query Understanding at NetEase Cloud Music — https://arxiv.org/abs/2612.16518 (score 8)
- Let the Weak Judge: Annotation-Free Process Rewards for Multimodal E-commerce Relevance — https://arxiv.org/abs/2612.16666 (score 8)
- EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents — https://arxiv.org/abs/2612.16826 (score 8)
- Static Benchmarks Are Not Enough: The Need for Dynamic, Adversarial Evaluation of PHI-Handling Medical Agents — https://arxiv.org/abs/2612.15167 (score 7)
- SAVER: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery — https://arxiv.org/abs/2612.16278 (score 7)
- Current Data and Evaluation Practice Fail to Show Whether Content-Based Detection of LLM-Era Bots Works — https://arxiv.org/abs/2612.16595 (score 7)
- Diffo: Differential Auditing of Formalizations of Code — https://arxiv.org/abs/2612.15219 (score 6)
- LabFixer: A Policy-Agnostic Execution Framework for Reliable Embodied Manipulation in Biomedical Laboratories — https://arxiv.org/abs/2612.16223 (score 6)
- Informing the Base Policy with Manipulator State for Coordinated Quadrupedal Loco-Manipulation — https://arxiv.org/abs/2612.16279 (score 6)
- Kinematic Modeling of Bio-Inspired Hybrid Gough-Stewart Manipulator via Deep-Learning Methods — https://arxiv.org/abs/2612.16574 (score 6)
- REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation — https://arxiv.org/abs/2612.16579 (score 6)
- MEDA: Medical-Oriented Activation Editing for Hallucination Mitigation in Medical Large Vision-Language Model — https://arxiv.org/abs/2612.16740 (score 6)
- When Can One Medical Term Stand for Another?Sense and Substitution in a Language Model Audit of WHO-MeSH Pairs — https://arxiv.org/abs/2612.17121 (score 6)
- MatScout: Evidence-Grounded Materials Property Extraction from Scientific Literature — https://arxiv.org/abs/2612.16907 (score 5)
- Learning-Free Attribute Hypergraphs for Relational Retrieval — https://arxiv.org/abs/2612.15128 (score 4)
- A Four-Layer Neurosymbolic Hyperontology Architecture for Local Retrieval-Augmented Generation: Integrating Syntactic n-Grams, Soft Cosine Similarity, Meaning-Text Lexical Functions, and Arithmetic Congruence Indexing — https://arxiv.org/abs/2612.16054 (score 2)
- Can Coding Agents Build Search Engines? — https://arxiv.org/abs/2612.16984 (score 1)
