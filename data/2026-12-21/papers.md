# Paper candidates — 2026-12-21 (IST)

Generated 2026-12-21 06:11 UTC. NEW = first seen by the fetcher in the last 18 h (both morning runs).
Totals: 23 new topic matches · 12 other new cs.IR · 67 seen in earlier runs.
Abstracts are copied from arXiv. Full text (where saved) is in the repo at the path shown.

## New papers matching your topics (23), highest score first

### FlyAudit: Joint Auditing of E-commerce Images with a Decoy-Aware Data Flywheel
- arXiv 2612.30512v1 · v1 2026-12-18 11:03 UTC · cs.AI
- Authors: Chenxiao Liu, Jianhu Zhang, Tengteng Kong, Jie Tang
- Topics: Brand/product recommendation, Clicks & measurement · score 14 · found via cs.AI
- Link: https://arxiv.org/abs/2612.30512
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> A product image often forms a shopper's first impression, and a defective one turns the shopper away, so e-commerce platforms check each image against fine-grained visual rules before displaying it. The audit must assess multiple visual dimensions quickly and cheaply, yet both natural designs fall short: one call per rule multiplies inference cost, and one joint call over-reports, flagging every suspected violation and rejecting benign images. Supervision adds a second obstacle: annotators label only the failed rule, so labels arrive one rule at a time while the deployed decision is joint. We present \mbox{FlyAudit}, which audits every rule in one structured call: it lists suspected violations, verifies each with visual evidence, and emits a fixed-key JSON, while a decoy reward credits verifying and clearing benign suspects. A data flywheel stratifies rollout uncertainty into SFT and GRPO layers, anchors the joint task on a fixed set, and mines per-rule badcases. We formalize when such badcases transfer via a risk decomposition and two conditions that isolate where transfer holds. On \mbox{EMIA-Fine} and \mbox{EMIA-Coarse}, \mbox{FlyAudit} reaches reject F1 of 0.9166 and 0.9090, outperforming baselines across model sizes; ablations confirm that the decoy term and on-policy updates each add measurable gain.

### ACTS: Controlling Evidence Acquisition Before Writing Questions for Search Agents
- arXiv 2612.30580v1 · v1 2026-12-18 11:59 UTC · cs.AI
- Authors: Yidan Huang, Wentao Tan, Yicheng Wang, Zhixiang Liang et al.
- Topics: Query fan-out, Agents · score 14 · found via cs.AI
- Link: https://arxiv.org/abs/2612.30580
- arXiv comment: ICLR 2027
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Training search agents for open-world problems requires high-quality long-horizon trajectories that remain scarce and costly. The bottleneck begins before teacher rollout: a synthetic question can appear semantically complex yet collapse to one lookup when its clues reside on a single page, while a larger evidence graph may add redundancy without requiring new retrieval. Existing synthesis methods control end-product properties such as hop count, graph size, or question-level difficulty, but not the acquisition process realized during task construction. This creates a search-demand gap between apparent complexity and realized acquisition. We introduce ACTS (Acquisition-Controlled Task Synthesis), which designs a task's evidence-acquisition topology before writing its question. From construction-time retrieval, ACTS builds linked entity and document-navigation hypergraphs that record grounded evidence and the queries and documents that made it reachable. Complementary search policies expand a shared state, and a lexicographic max-min objective selects the branch subset that maximizes the weaker of its semantic and acquired-evidence scores, with mean quality and nonredundancy as later tie-breakers. ACTS separately chooses evidence for question writing and the next construction frontier, preserving exploration without exposing every observation to the writer. Generated questions are screened for answer leakage and no-tool shortcuts, then independently solved by a tool-using teacher. In matched construction, ACTS increases mean committed evidence sources from 4.50 to 9.69 while achieving a 70.17% teacher solve rate. Under anti-contamination evaluation, ACTS-trained models reach 67.61% on full BrowseComp and 52.13% on HLE-Text with SFT alone, demonstrating that acquisition-controlled synthesis produces effective supervision across diverse search settings.

### NVIDIA-Labs Open Computer Agent (NOCA): Secure, Scalable Computer Use
- arXiv 2612.29645v1 · v1 2026-12-17 20:38 UTC · cs.AI
- Authors: Xuelin Li, Abhishek Pillai, Samir Kumar Nayak, Yuan Chen et al.
- Topics: Citation & source selection, Agents · score 12 · found via cs.AI
- Link: https://arxiv.org/abs/2612.29645
- Full text: data/fulltext/2612.29645.txt

> Computer-use agents operate a machine through its graphical interface, browser, and shell, which lets them complete workflows that no application API exposes. Such an agent acts with a user's authority while it reads content that anyone may have written, so the central security question is whether it can complete an authorized task while controls outside the model keep its effects within the task's scope. We present NVIDIA-Labs Open Computer Agent (NOCA), an open-source research framework for studying secure computer use. NOCA separates proposal from authority: models propose plans, actions, and completion assessments, while a task runtime outside the model decides which proposals take effect, maintains the task state, and determines when the task is complete. NOCA (1) divides authority across agent, host, and target, running the agent in an OpenShell sandbox with provider and tool credentials kept on the host and reaching the target only through authenticated controllers; (2) completes a task only when each requirement cites an eligible recorded observation and no action has an unresolved outcome; and (3) binds each graphical action to the observation it was chosen from, records in-flight actions before dispatch, and reconciles uncertain effects after an interruption instead of replaying them. We also describe how secure computer use can be measured with controls and evaluation outside the authority of the agent under test. NOCA reaches 90.8% mean partial credit on the updated 360-task OSWorld 1.0 suite. On OSWorld 2.1 it ranks first by mean partial score (83.0%) among the leaderboard entries we reviewed, with 44.4% full success on 108 tasks. On MyPCBench and WeaveBench it scores higher than each leaderboard entry that uses the same model with a different harness, and it passes 76.4% of the WebArena-Verified tasks it ran.

### Guiding ML Research Agents through Effect Prediction and Observation
- arXiv 2612.30312v1 · v1 2026-12-18 08:47 UTC · cs.AI, cs.CL, cs.LG
- Authors: Han Guo, Peijia Qin, Ruiyi Zhang, Pengtao Xie
- Topics: Query fan-out · score 10 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.30312
- Full text: data/fulltext/2612.30312.txt

> Autonomous machine-learning research agents optimize models through iterative code modifications, relying on scalar validation scores to guide exploration. A validation score reveals whether performance changed, but not whether the edit achieved its intended effect, leaving agents unable to separate flawed ideas from uncalibrated implementations. We introduce EffectPreconception, a framework that separates the predicted effect of an edit from its performance outcome. Before execution, the agent states an explicit, testable prediction about the observable behavior the edit should induce. When domain decompositions or accumulated observations support it, an outcome relation maps this predicted effect to an expected change in validation score. After execution, EffectPreconception checks the measured effect against the prediction and records the result in a persistent evidence ledger that informs every subsequent proposal, including evidence from discarded candidates. We evaluate EffectPreconception on Autoresearch, MLE-bench Lite, and PostTrainBench. On Autoresearch, it reduces mean best validation bits per byte from 0.9501 to 0.9404 across three runs with Sonnet 5. Applied to MLEvolve, it increases the mean gold-medal rate on MLE-bench Lite from 56.1\% to 65.2\% with Opus 5. These results demonstrate that evaluating targeted structural effects alongside validation performance provides substantially better guidance for autonomous research agents than score-only feedback or direct score prediction.

### Branch where it Matters: Adaptive Beam Search for Efficient Agentic Search
- arXiv 2612.30423v1 · v1 2026-12-18 10:03 UTC · cs.AI, cs.CL, cs.LG
- Authors: Philipp Schwartenbeck, Ke Tran, Srivani Kambhampati, Adrià de Gispert et al.
- Topics: Query fan-out · score 10 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.30423
- arXiv comment: 17 pages, 5 figures, 7 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Efficient agentic search matters as web answer tools and deep-research assistants interleave reasoning with tool calls on complex search problems. Test-time scaling methods such as beam search raise agent accuracy by spending more inference compute to explore candidate actions at every turn. In agentic search this is costly, because each candidate can issue its own tool calls and grow a long trajectory. Much of this cost is wasted: models repeat themselves, so different trajectories often follow similar paths and take near-identical actions. The challenge is to scale inference while keeping costs low. We propose adaptive beam search, which allocates compute adaptively where it is needed. We compare different variants of adaptive beam search across a range of search benchmarks and models, and find that Generate-to-Target, a method that samples candidates until a diversity criterion is satisfied, matches standard beam search at 0.2x of its tokens. Adding one self-verification branch at the first obtained answer raises accuracy significantly and matches Best-of-N (BoN) with the same verification, up to N=5, at about a third of its tokens. Together, this provides a framework for tree-search algorithms that are efficient, diverse and accurate.

### Attribution Without Action: Why Gradient-Based Data Curation Fails for Cross-Protein Fitness Prediction
- arXiv 2612.30071v1 · v1 2026-12-18 05:26 UTC · cs.AI
- Authors: Betty Xiong, Russ B Altman
- Topics: Citation & source selection · score 8 · found via cs.AI
- Link: https://arxiv.org/abs/2612.30071
- arXiv comment: 8 pages, 2 figures, 1 table
- Full text: data/fulltext/2612.30071.txt

> Data curation has improved model training in natural language processing and vision, and gradient-based data attribution offers a principled way to identify training examples that help or hurt a target prediction. We test one specific instance of this premise for cross-protein variant-effect prediction from deep mutational scanning (DMS) data: ranking source proteins by the sign of their aggregate TRAK output attribution and discarding the negatively attributed ones. We fine-tune ESM-2 to predict fitness effects for held-out proteins, reaching a cross-protein macro Spearman correlation of 0.470. Because computing TRAK attribution for the full-fine-tuned model is prohibitively expensive, we use a LoRA-fine-tuned ESM-2 model as an attribution surrogate and use its scores to construct global and target-specific curation recipes. The recipes do not help: the global recipe matches but does not exceed the full-data baseline (0.470 $\pm$ 0.005 across seeds), though it outperforms size-matched random removal (0.460 $\pm$ 0.003), while matched target-specific recipes change macro Spearman by -0.002 to -0.015.

### How Informative Are Distribution-Based Decentralization Metrics? Certificates under Capping and Attribution Uncertainty
- arXiv 2612.30286v1 · v1 2026-12-18 08:23 UTC · cs.CR, econ.EM, stat.ME
- Authors: Sebastian Müller
- Topics: Citation & source selection · score 8 · found via cs.CR
- Link: https://arxiv.org/abs/2612.30286
- arXiv comment: 59 pages, 4 figures. A short version was accepted as a short paper at FC 2027. Interactive calculator, source code and data available at https://github.com/NaitsabesMue/decentralization-calculator
- Full text: data/fulltext/2612.30286.txt

> Blockchain decentralization is often assessed from the distribution of tokens or stake across addresses or validators. We call these recorded identifiers \emph{labels} and the entities controlling their resources \emph{controllers}. The records may omit small holdings, different labels may share a controller, and a single label may hold resources for multiple controllers. Which conclusions about decentralization remain valid despite these uncertainties? We report a \emph{certificate}: an interval containing all metric values compatible with the observations and natural models on the controllers. Our bounds combine uncertainty from observing only the largest holdings (\emph{capping}) with uncertainty about their controllers (\emph{attribution}). \emph{Merge} models labels with a common controller by combining their holdings. \emph{Shift} also permits partial reassignment; both models bound the fraction of resource reassigned. We derive sharp intervals and conservative bounds for distribution-based decentralization metrics and illustrate their sensitivity to the assumptions about omitted holdings and controller attribution. For power-sum metrics, including the Herfindahl--Hirschman index, uncertainty due to capping vanishes as the omitted mass decreases, while Gini and Shannon entropy can retain wide intervals even with a small omitted mass. We illustrate the framework with Bitcoin and Ethereum data and revisit comparisons based on published blockchain measurements. These examples show how assumptions about omitted holdings and controller attribution determine which decentralization conclusions the data support.

### Same Question, Different Fault: Testing Agent Failure Attribution on Matched Traces
- arXiv 2612.30344v1 · v1 2026-12-18 09:10 UTC · cs.CL, cs.SE
- Authors: Mehmet Murat Huyut
- Topics: Citation & source selection · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.30344
- arXiv comment: 12 pages, 4 figures, 11 tables. Code, matched indices and judge predictions included
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Can a large language model locate an injected fault when its position varies across attempts at the same task? We identify 339 pairs of Who&When Pro traces with the same question and actor sequence but different injection positions. Each model evaluates one trace at a time. With direct answers, Gemma, DeepSeek and GLM locate 73.8%, 70.4% and 54.8% of individual injections, respectively. They locate both injections in 56.6%, 49.3% and 29.8% of pairs. Under the same prompt, Gemma solves 66.1% of pairs with thinking enabled and a higher output limit. Pair counts in all four settings fall within the 95% reference ranges obtained by shuffling hits while preserving individual accuracy by framework and true injection position. In an exploratory analysis of Magentic-One, Gemma's gain appears only in pairs where the marked actor changes. A supervised classifier also solves many pairs by scoring each message separately. Pair success alone therefore offers limited evidence that a model reasoned across the conversation.

### Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support
- arXiv 2612.30884v1 · v1 2026-12-18 14:45 UTC · cs.CL
- Authors: Ming Xu, Yiding Sun, Linfang Shang, Lingxiang Hu et al.
- Topics: Ads · score 8 · found via cs.CL
- Link: https://arxiv.org/abs/2612.30884
- arXiv comment: 8 pages, 2 figures, 5 tables. Code available at https://github.com/shibing624/memhub
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Advertisers sometimes refer to a campaign by an account they no longer use. Our support assistant needs the old account ID to find the campaign, but recommending that account would be a mistake. We deployed a long-term memory system that distinguishes additions from replacements at write time. It keeps superseded records searchable and links them to their successors, so a query mentioning an old ID can retrieve the current account and dated excerpts from the conversation. In a two-week A/B test, a service expert reviewed replies for 200 returning accounts per arm. The share of reviewed replies that treated outdated information as current fell from 11.4% to 2.3%, while the share rated satisfactory rose from 64.2% to 72.8%. The new system processed updates in the background. Memory reads took 38 ms at the median and 92 ms at the 95th percentile.

### SPA: A Structured Preference Attribution Framework for LLM-Based Explainable Recommendation
- arXiv 2612.30909v1 · v1 2026-12-18 14:58 UTC · cs.IR, cs.LG
- Authors: Yuxiang Li, Yixin Song, Dazhong Shen, Chao Wang
- Topics: Citation & source selection · score 8 · found via cs.IR
- Link: https://arxiv.org/abs/2612.30909
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Large language models (LLMs) provide a promising foundation for jointly performing recommendation and generating personalized explanations. However, fluent explanations do not necessarily reflect the preference evidence most relevant to a specific user--item interaction. Existing methods often aggregate multiple preference cues or select them based primarily on semantic relevance, without explicitly assessing how individual cues support the corresponding recommendation. To address this limitation, we propose SPA, a Structured Preference Attribution framework for LLM-based explainable recommendation. SPA first generates structured preference factors that preserve fine-grained aspect, opinion, polarity, and contextual information. It then employs a lightweight factor-conditioned scorer and Shapley attribution to quantify the interaction-specific support of each factor for the current prediction. Finally, SPA incorporates selected factors, signed attribution signals, and scorer-derived interaction representations into an LLM through continuous and textual conditioning, enabling joint recommendation and decision-aligned explanation generation. Experiments on two review-based datasets demonstrate that SPA improves both recommendation performance and explanation quality. Further ablation studies and attribution analyses validate the effectiveness of its main components and show that the generated explanations better capture interaction-relevant fine-grained preferences.

### The NewsLabs Leaderboard: Evaluating Language Models on the Work of Journalists
- arXiv 2612.30496v1 · v1 2026-12-18 10:50 UTC · cs.AI, cs.CL
- Authors: Bruno Nad, Paulo Sankovic, Ivan Muzic
- Topics: Citation & source selection, Clicks & measurement · score 7 · found via cs.AI, cs.CL
- Link: https://arxiv.org/abs/2612.30496
- Full text: data/fulltext/2612.30496.txt

> A newsroom that puts a language model behind a writing tool needs to know how often that model's stories can be published without correction, how long an editor waits for them and what they cost. General benchmarks answer none of these questions, and audits of consumer assistants show that a problem exists without saying which model to use. We describe the method behind the NewsLabs Leaderboard, which measures models on the work itself. The test instances are requests that editors made in the NewsLabs product, captured as the product sent them and replayed unchanged to every model. Each request carries its own definition of a correct answer (its sources, the structure and length of the story and the newsroom's house style), which we turn into checks in six areas: facts, quotes, links, structure, length and style. Checking has three stages. A program decides everything that can be counted or parsed; a model-based judge answers narrow questions about short passages, citing the source sentences that support each claim; and a person confirms or dismisses every flagged error. A story counts as correct only when no confirmed error remains, and every result is reported with the time to the first words, the time to the full story and the cost at list prices. Transcription is tested separately on parliamentary debate against hand-corrected references, with the word error rate reported overall and per speaker. A snapshot of December 2026, with ten model setups from six makers, illustrates what a release reports and how far its numbers can be trusted at the present sample size. Such results change with every model release; the method is what this paper is about, and we give its definitions, statistical treatment and limits in full.

### Language-Guided Manipulation Planning with Implicit and Explicit Specifications
- arXiv 2612.27959v1 · v1 2026-12-17 05:41 UTC · cs.RO, cs.AI
- Authors: Nayesha Gandotra, Eyal Weiss, Sandip Aine, Oren Salzman et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.27959
- Full text: data/fulltext/2612.27959.txt

> Language-based task specifications offer an intuitive way to instruct robots in human-centric environments, yet some instructions map cleanly to verifiable goal conditions while others carry unspoken preferences that are hard to formalize programmatically and hence require expensive external judgment. We call the former explicit requirements, which govern feasibility, and the latter implicit preferences, which determine plan quality. Recent work has used language models (LMs) for both planning and preference reasoning, yet problem formulations seldom make this distinction explicit, and planning under both remains challenging due to costly judgments. In this paper, we address this gap by introducing \textbf{LEXIS} (Language-guided EXplicit-Implicit Search), an anytime Monte Carlo Tree Search (MCTS) planner that validates every returned plan against the explicit requirements while continuing to search for higher implicit quality. LEXIS leverages LM-generated plan skeletons as priors to guide exploration. To limit expensive evaluations, it queries the preference evaluator sparsely, chiefly at backtracking points, using its feedback to rank candidate plans and steer subsequent search. We evaluate LEXIS, with Claude Opus 5.5 as the LM, on two long-horizon manipulation domains: intuitive grocery packing and creative block building. First, we show that LEXIS achieves a better trade-off between task success and LM cost than baselines, and identify through ablations the algorithmic components that account for it. Second, we demonstrate across both domains the value of keeping an implicit evaluator in the loop: it optimizes qualities that are hard to formalize, and weighs several of them against each other without a fixed combination rule.

### Phase-Frame-Object: Pre-Execution Screening for One-Shot Imitation Learning in Robotic Manipulation
- arXiv 2612.29549v1 · v1 2026-12-17 19:02 UTC · cs.RO, cs.AI, cs.CV, cs.LG
- Authors: Xiaoshuai Chen, Wei Chen, Dongmyoung Lee, Rui Zong et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.29549
- arXiv comment: 17 pages, 8 figures, 9 tables
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> One-shot imitation transfers a skill from a single demonstration to a new scene with different object poses. In object-centric transfer, the system estimates the boundaries of the demonstrated contact phases, the scene-to-robot frame transform, and the object and its pose for each phase. These estimates determine the trajectory. After contact, their errors are coupled with disturbances such as slip, so deviations do not reliably indicate which estimate was wrong. We therefore present Phase-Frame-Object (PFO), which checks temporal phase segmentation, frame alignment, and object binding before execution. The checks return dimensionless slacks, each zero at its acceptance boundary. PFO executes when their soft minimum is nonnegative, without per-deployment calibration. After a rejection, the slacks select the module to retry and the soft minimum ranks candidate object poses. On 451 real-world rollouts from seven multi-phase tasks, PFO predicted failure before motion with a mean AUROC of 0.969 and accepted 72.2% of rollouts on average, reducing the failure rate from 29.2% to 4.5%. With slack-directed re-binding, PFO accepted 82.3% on average at a 4.0% failure rate. Using one tenth of the time budget, PFO found acceptable bindings for nearly as many rejected rollouts as random restarts across all roles.

### When Signs Give the Orders: A Security Analysis of Tool Hijacking by Indirect Prompt Injection in Agentic Autonomous Driving
- arXiv 2612.29683v1 · v1 2026-12-17 21:21 UTC · cs.AI, cs.CR
- Authors: Fozle Rabbi Shafi, Mahdieh Safarzadehvahed, M. Anwar Hossain, Mohammad Zulkernine
- Topics: Manipulation · score 6 · found via cs.AI, cs.CR
- Link: https://arxiv.org/abs/2612.29683
- arXiv comment: Preprint. This manuscript is currently under peer review
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> The shift from the standalone use of Large Language Models (LLMs) and Vision-Language Models (VLMs) to agentic deployment, in which models invoke tools and act on external information, introduces new attack surfaces. In agentic systems, tool invocation serves as a primary mechanism for performing actions. Since tool selection depends on the agent's interpretation of contextual information, manipulating this information can induce contextually inappropriate tool invocations (tool hijacking). In agentic autonomous driving, untrusted environmental information (e.g., text on roadside displays) can manipulate driving agents into invoking safety-critical tools. In this work, we investigate tool hijacking in autonomous driving through indirect prompt injection, whereby adversarial environmental information induces contextually unjustified driving actions. To facilitate our investigation, we introduce DriveInject, a benchmark comprising 5,988 cases spanning 7 driving actions. In DriveInject, we pair adversarial messages with genuine counterparts to jointly assess security and operational utility. Using our benchmark, we evaluate the effectiveness of tool hijacking in autonomous driving with eight language models in the textual setting, with further evaluation of selected models in visual and closed-loop settings. Our results reveal susceptibility to tool hijacking across all eight models, with textual attack success rates of 12.8-33.9% among the five models evaluated on the full benchmark. In closed-loop experiments in CARLA, 49-55% of episodes with tool hijacking result in targeted driving actions. Our two proposed mitigation techniques, reasoning-based mitigation and adapter-based fine-tuning, improve security in textual cases. However, persistent vulnerabilities in closed-loop driving highlight the need for system-level safeguards beyond agent-level mitigations.

### UniHand2Rob: Contact-Guided Cross-Morphology Latent Space for Unified Hand-to-Robot Dexterous Manipulation
- arXiv 2612.30212v1 · v1 2026-12-18 07:26 UTC · cs.RO, cs.AI
- Authors: Zixun Jiao, Tianqi Shen, Fuqing Duan, Ning An
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.30212
- arXiv comment: 9 pages, 3 figures
- Journal ref: AAAI Conference on Artificial Intelligence 2027
- Full text: data/fulltext/2612.30212.txt

> Transferring human dexterous manipulation to diverse robot hands is challenging because each morphology needs distinct joint trajectories for the same interaction. Departing from pose-centric transfer, we observe that object motion and temporal contact evolution are more consistent across morphologies than joint trajectories. We propose UniHand2Rob, which factorizes manipulation into a shared object-centric interaction representation and morphology-specific motion realization. The shared representation is a latent space anchored by object motion and contact evolution. HandVAE establishes a reference by projecting human hand parameters, object trajectories, and geometry-derived contact sequences into this space. Morphology-specific RobotVAEs map paired qpos trajectories into the same space and align them with the reference, associating distinct joint motions with a common interaction structure. Within this shared space, CP-Flow generates complete object-centric latent trajectories conditioned on task text, object geometry, prescribed object motion, and contact proposals. RobotVAE decoders then realize them as morphology-specific qpos trajectories. Experiments on three HOI datasets with six trained hand morphologies, seventh-hand adaptation, and execution in simulation and on a real robot validate this factorization through improved motion fidelity and contact preservation.

### Robot Design-and-Use Agent: Towards Autonomous Embodied Morphology-Control Co-Design for Modular Manipulators
- arXiv 2612.30328v1 · v1 2026-12-18 08:59 UTC · cs.RO, cs.AI
- Authors: Alfonsus Rodriques Rendy, Jiacheng Liu, Zeyu Xiao, Hao Wen et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.30328
- Full text: data/fulltext/2612.30328.txt

> Modular robots enable task-specific morphological adaptation, but exploiting this flexibility requires jointly optimizing module configurations and control policies over a combinatorial design space. Effective co-design demands spatial and physical reasoning over configuration-dependent kinematics and dynamics, including workspace reachability, collision avoidance, and motion feasibility. While recent multimodal agents have improved spatial and physical reasoning capabilities and enabled Robot-Use Agents (RUAs), whether these capabilities extend to morphology-control co-design remains largely unexplored. We introduce Robot Design-and-Use Agents (RDUAs), extending RUAs from operating static hardware to jointly designing morphologies and synthesizing task-specific control policies. We also present RDUA-Bench, a benchmark of 100 manipulation tasks across 30 environments evaluating task success, torque effort, and module cost under physical feasibility constraints. Our experiments demonstrate that simulation-in-the-loop multimodal agents can self-explore to discover task-optimized morphologies and executable policies, achieving higher success rates and lower torque effort than fixed-embodiment baselines. Project page: https://rdu-agent.github.io

### Learning from Last-Mile Failures in Fine-Grained Robotic Manipulation
- arXiv 2612.30370v1 · v1 2026-12-18 09:23 UTC · cs.RO, cs.AI, cs.MM
- Authors: Yanzhe Chen, Zechen Bai, Zhijun Cao, Yiqi Lin et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.30370
- arXiv comment: Project Page: https://showlab.github.io/CALM/
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Fine-grained robotic manipulation operates at tight tolerances; therefore, real-robot data collection inevitably yields many failed trials. Standard practice discards these failures or compresses each into a scalar reward, preference, or advantage. We take a global view: all trials form one record of how a task is performed, and success is a label set by the task tolerance. This record reveals a sharp regularity: most failures are last-mile, reproducing the successful motion and departing only where contact decides the outcome. We show that this structure turns a trajectory-level outcome label into a precise correction signal. (i) Every two-weight guidance rule over success-, failure-, and null-conditioned predictions, including existing attraction, repulsion, and two-branch rules, acts along one contrast direction and differs only in its gain. (ii) This direction aligns with the task-critical correction whenever a measurable scaffold ratio is below one, as for last-mile failures, so one label per trajectory localizes the error without step annotations. On this basis, we propose CALM (Contrast At the Last Mile), which trains a world action model with outcome tokens and applies contrastive denoising guidance that attracts actions toward success and repels them from failure. On six real-robot tasks, CALM improves average success by 12.8 points over the standard baseline, with gains on every task, and loses this gain once off-scaffold failures raise the scaffold ratio above one, as the validity condition predicts. Project Page: https://showlab.github.io/CALM/.

### Learning to Resist Poisoned Memories: An Empirical Analysis
- arXiv 2612.30670v1 · v1 2026-12-18 13:01 UTC · cs.LG, cs.AI
- Authors: Qianshan Wei, Zheming Zhang, Zechen Li, Jiaming Wang et al.
- Topics: Manipulation · score 6 · found via cs.AI
- Link: https://arxiv.org/abs/2612.30670
- arXiv comment: Accepted at AAAI 2027
- Full text: data/fulltext/2612.30670.txt

> LLM-based agents improve their capabilities by storing and reusing prior experiences as memory, but this reliance also creates an attack surface for memory poisoning. Existing safeguards address this threat by screening retrieved memories before they are used for agent reasoning and action. While effective, this paradigm treats memory safety primarily as an access-control problem: it determines which memories are exposed to the agent, but does not teach the acting policy how to respond when untrusted information remains in context. Our core idea is that the agent itself should learn how retrieved experience ought to influence its behavior, rather than rely solely on an external component to determine which memories it may observe. The decisive event is not retrieval alone, but whether a memory is incorporated into the agent's reasoning, planning, or action. Based on this insight, we propose On-Policy Counterfactual Reflection (OPCR), a reinforcement-learning framework that internalizes contextual memory trust into the acting policy. OPCR trains the agent to reflect on memory use within its own on-policy trajectories and converts a high-quality, human-verified set of context-dependent memory-use annotations into behavioral learning signals. Reflection is used only during training and removed at inference, allowing the trained agent to operate through its original task interface without an external classifier or an additional model call. Experiments under AgentPoison and MINJA show that OPCR substantially reduces the behavioral influence of poisoned memories and downstream attack success while preserving clean-task utility and, in some settings, even improving task accuracy. These results suggest a shift in memory safety from filtering retrieved memories to aligning how agents use them.

### Trajectory-Aware Universal Adversarial Attack against Query-Based Multi-Object Tracking
- arXiv 2612.30853v1 · v1 2026-12-18 14:27 UTC · cs.CV, cs.CR
- Authors: Yifan Hu, Ziqi Zhou, Lulu Xue, Yufei Song et al.
- Topics: Manipulation · score 6 · found via cs.CR
- Link: https://arxiv.org/abs/2612.30853
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Query-based multi-object tracking (MOT) integrates object detection and trajectory association into a unified framework. Its query propagation mechanism improves temporal modeling but also introduces new robustness risks. MOT processes long videos and therefore requires perturbations that transfer across videos. However, existing attacks lack a unified framework to exploit transferable vulnerabilities in the coupling between perception and propagation. To address this gap, we propose AdvMOT, a universal adversarial attack for query-based MOT that generates highly transferable adversarial examples. AdvMOT first introduces a perception prototype optimization strategy. It aggregates consistent perception information from semantics-preserving augmented frames and constructs a stable prototype as the optimization reference. This strategy reduces dependence on input-specific query states and improves adversarial transferability. AdvMOT then applies a perception degradation attack to jointly disrupt scene context and object appearance features, thereby weakening tracker perception. AdvMOT also introduces a trajectory propagation deviation attack that corrupts the query states maintained by track queries and disrupts cross-frame identity consistency. Experiments on four query-based trackers and three datasets demonstrate the stable and significant attack effectiveness of AdvMOT. On average, AdvMOT reduces $\mathrm{HOTA}$ and $\mathrm{IDF1}$ by $69.40\%$ and $75.33\%$, respectively. Physical-world validation experiments demonstrate the transferability of AdvMOT.

### Ask Once, Answer Many: Rethinking Shared Memory for Multi-User Agents Across Organizational Silos
- arXiv 2612.29983v1 · v1 2026-12-18 03:43 UTC · cs.IR, cs.CR
- Authors: Xuhang Shi, Linyao Zheng, Zhifang Mao
- Topics: Query fan-out · score 5 · found via cs.IR
- Link: https://arxiv.org/abs/2612.29983
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Workplace agents serving multiple users at once must gather evidence from colleagues' private silos under scarce attention budgets. We argue that shared memory here is decided upstream, at acquisition time. Asking narrowly for one user discards records needed by peers. Asking broadly and forwarding raw replies leaks peer records. We propose Verified Joint Inquiry (VJI), which asks wide and delivers narrow. A joint LLM planner issues one shared query per turn for several users, pooling replies in Shared Receipt Memory (L1). A deterministic, fail-closed relational router derives each user's Task-Scoped Working Memory (L2), attaching an audited certificate of declared-demand equivalence with zero raw fallback. Across all 47 eligible development-disjoint PeopleJoin-QA organizations at one query per turn, VJI beats batch individual planning by +9.31 pp (p=0.0006). This gain replicates across runs, payload fees, and a second model family. It narrows when three queries fit per turn or budgets relax, and reverses on wide-table multi-query schemas. On identical shared receipts, verified routing cuts cataloged exposure by 75.7% over raw forwarding and nearly halves tasks with same-table peer-row exposure left by column projection. It raises adversarial safe-accuracy on cataloged (+8.85 pp) and open-semantic (+16.81 pp) audits, with zero false deliveries across 5,575 empirical and 25,007 admitted fuzzing certificates (62,500 pairs, 40.01% acceptance). Against narrower single-task acquisition, pooling more L1 cells trades higher residual open-semantic disclosure for accuracy.

### Same Explanations, Opposite Effects: How Data Construction Shapes WebPRM Judgment
- arXiv 2612.31173v1 · v1 2026-12-18 17:13 UTC · cs.LG
- Authors: Dingyang Lin, Chenglong Wang, Yingfeng Luo, Tong Xiao et al.
- Topics: Agents · score 4 · found via search abs:"web agents" AND abs:"websites"
- Link: https://arxiv.org/abs/2612.31173
- arXiv comment: Accepted at ICLR 2027. 32 pages, 8 figures. Code at https://github.com/3241288994/PreAct and dataset at https://guide.20030313.xyz/research/datasets/webcontrast/
- Full text: data/fulltext/2612.31173.txt

> Web process reward models (WebPRMs) can use candidate actions and their rationales to decide what a web agent should do next. If preferred and rejected actions receive explanations generated under different conditions, rationale wording can reveal the training label. Holding the actions, labels and available explanations fixed, we show that changing how rationale sources are paired with labels changes whether identical test explanations help or hinder judgment. WebContrast tests this effect on 500 pages from 130 websites, each with two goals requiring opposite choices. PreAct reconstructs both candidates' training rationales from the same pre-execution information without seeing the label. In the two-seed comparison, replacing the original training rationales with PreAct rationales increases the accuracy gain from adding fixed test explanations by 5.60 percentage points on Qwen3-8B and 18.75 on Llama-3.1-8B-Instruct. PreAct also completes more closed-loop WebShop tasks with actor rationales, although evaluation with the original Collection rationales favors the original-data models.

### Retrieval-Augmented Modular Prompt Tuning for Low-Resource Data-to-Text Generation
- arXiv 2612.30538v1 · v1 2026-12-18 11:23 UTC · cs.CL, cs.IR, cs.LG
- Authors: Ruitao Feng, Xudong Hong, Mayank Jobanputra, Mattes Warning et al.
- Topics: RAG (generic) · score 2 · found via cs.IR
- Link: https://arxiv.org/abs/2612.30538
- Journal ref: Proceedings of the 2024 Joint International Conference on Computational Linguistics, Language Resources and Evaluation (LREC-COLING 2024), pages 14053-14062, Torino, Italia, May 2024. ELRA and ICCL
- Full text: data/fulltext/2612.30538.txt

> Data-to-text (D2T) generation describes the task of verbalizing data, often given as attribute-value pairs. While this task is relevant for many different data domains beyond the traditionally well-explored tasks of weather forecasting, restaurant recommendations, and sports reporting, a major challenge to the applicability of data-to-text generation methods is typically data sparsity. For many applications, there is extremely little training data in terms of attribute-value inputs and target language outputs available for training a model. Given the sparse data setting, recently developed prompting methods seem most suitable for addressing D2T tasks since they do not require substantial amounts of training data, unlike finetuning approaches. However, prompt-based approaches are also challenging, as a) the design and search of prompts are non-trivial; and b) hallucination problems may occur because of the strong inductive bias of these models. In this paper, we propose a retrieval-augmented modular prompt tuning () method, which constructs prompts that fit the input data closely, thereby bridging the domain gap between the large-scale language model and the structured input data. Experiments show that our method generates texts with few hallucinations and achieves state-of-the-art performance on a dataset for drone handover message generation.

### KNIT: Recovering the Passage That Top-k Truncation Cuts
- arXiv 2612.30020v1 · v1 2026-12-18 04:27 UTC · cs.CL, cs.IR
- Authors: Zongye Lyu, Yu Liu, Lizhen Qu
- Topics: RAG (generic) · score 1 · found via cs.IR
- Link: https://arxiv.org/abs/2612.30020
- arXiv comment: 49 pages, 12 figures, 33 tables. Submitted to ICLR 2027 (September 2026)
- Full text: not stored: license is arxiv-default, which does not allow redistribution; read it on arXiv

> Retrieval-augmented generation (RAG) passes the top k passages of a retrieval pipeline to the LLM that answers. For a multi-hop question, the evidence is complete only when the top k holds every passage of the question's evidence chain. But top-k selection scores each passage on its own, by how well it matches the question. The passage that completes a chain is often linked to the others only through a bridge entity the question never names, so it ranks low and falls outside the top k. We introduce KNIT, a training-free layer that selects the top k as a set. KNIT keeps the pipeline's relevance scores and adds links between passages that share an entity, read from a graph built once per corpus. A graph stage selects 2k linked passages that together cover the question, and one LLM call keeps k of them. We apply one configuration, fixed on MuSiQue, to five published retrieval pipelines on five corpora. We measure chain completion: the share of questions whose top 5 holds the whole chain. KNIT raises it on all 25 pipeline-corpus pairs, significantly on 23. On the three Wikipedia corpora, the average gain is 10.6 to 13.7 points. KNIT improves even PropRAG, the strongest pipeline on Wikipedia, which already reads such a graph during retrieval. KNIT's gains carry over to question answering on Wikipedia: a 72B reader answers significantly more questions from KNIT's passages on 13 of the 15 Wikipedia pairs. On MuSiQue, our analysis shows that the graph stage's gain comes from the entity links rather than from diversity.

## Other new cs.IR papers, title only (12)
- Internalizing Dense Recommendation Knowledge for Generative Recommendation via Progressive Transfer — https://arxiv.org/abs/2612.29601
- Zero-LLM Cross-Lingual Graph-Constrained MCP Dispatch: Non-Bijective Statutory Chaining, Split-Conformal Abstention, and the Linear-Readout Expressivity Dichotomy — https://arxiv.org/abs/2612.29724
- Say What You Want, Skip What You Don't: Steering Generative Recommenders via Decoupled Reading and Descendant Look-Ahead — https://arxiv.org/abs/2612.29876
- TRIM: Training-Free Retrieval from Intermediate Model States — https://arxiv.org/abs/2612.29933
- IMPRINT: Rethinking Retrieval for Long-Term Conversational Agent Memory — https://arxiv.org/abs/2612.30095
- Fast, Cheap, and Faithful: A Regional Sandbox for Autonomous RecSys Research — https://arxiv.org/abs/2612.30146
- Multi-Relational Dependency Recovery via Dual-Level Graph Expansion for Federated Bundle Recommendation — https://arxiv.org/abs/2612.30311
- Degree-Corrected Motif Closure for Graph Contrastive Recommendation — https://arxiv.org/abs/2612.30399
- What Survives the Proof? How Lean Proof Packaging Changes Premise Retrieval Scores — https://arxiv.org/abs/2612.30549
- GReCF: Generative Recommendation via Continuous-Space Collaborative Filtering — https://arxiv.org/abs/2612.30575
- MosaicRec: Diagnosing Specification Grounding and Set Construction in Recommendation Agents — https://arxiv.org/abs/2612.31020
- Design Debt in Neural Retrieval: Encoders Should Read Like BM25 — https://arxiv.org/abs/2612.31336

## Already listed on an earlier day, still inside the look-back window (67)
- Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis — https://arxiv.org/abs/2612.28290 (score 14)
- daVinci-Searcher: Eliciting Deep Research Capabilities Data Efficiently — https://arxiv.org/abs/2612.29038 (score 14)
- What does utm_source=chatgpt.com on a visit prove? Measurements on one site, December 2026 — https://arxiv.org/abs/2612.28568 (score 13)
- WalawAya: A Resource-Constrained End-to-End ASR Framework for On-Device Detection of Quranic Recitation and Tajweed Errors — https://arxiv.org/abs/2612.29162 (score 11)
- Delegation Is the Attack Surface: Indirect Prompt Injection as Forgery in Coding Agents — https://arxiv.org/abs/2612.26127 (score 10)
- Street to Earth: Image Geo-localization with Earth Embedding Fields — https://arxiv.org/abs/2612.28734 (score 10)
- Hierarchical Encoders Outperform Large Language Models on Speaker and Role Attribution in Court Judgments — https://arxiv.org/abs/2612.26491 (score 9)
- TRACE: Temporal Relevance Attribution for Clinical Explanations — https://arxiv.org/abs/2612.28628 (score 9)
- ZK-Bind: Stealing-Resistant Zero-Knowledge Watermarking for Large Language Models — https://arxiv.org/abs/2612.28856 (score 9)
- ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems — https://arxiv.org/abs/2612.26013 (score 8)
- BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents — https://arxiv.org/abs/2612.26032 (score 8)
- DuplexGUI: Benchmarking Full-Duplex Interaction for GUI Agents — https://arxiv.org/abs/2612.26760 (score 8)
- MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning — https://arxiv.org/abs/2612.27067 (score 8)
- Do Language Models Cite What They Say? Evidence from ViOMuRe, a Vietnamese Benchmark for Citation-Grounded Question Answering — https://arxiv.org/abs/2612.27085 (score 8)
- When Can We Trust LLM Personas? Stress-Testing Behavioral Validity Beyond a Single Scenario — https://arxiv.org/abs/2612.27857 (score 8)
- NebulaGuard: A Unified Content-Safety and Action-Risk Guardrail for Mobile GUI Agents — https://arxiv.org/abs/2612.27884 (score 8)
- Mitigating Early-Turn Credit Failure in Agentic RL via Rollout-Free Reattribution — https://arxiv.org/abs/2612.28717 (score 8)
- The Commercial Future of Large Language Models: Revenue Diversification through Advertising-Based Monetization — https://arxiv.org/abs/2612.28760 (score 8)
- AdMuse Video: A Video Agent for End-to-End Advertising Video Production — https://arxiv.org/abs/2612.28881 (score 8)
- Aggregate Calibration Hides Oversight-Signal Forging in Confidence-Gated LLM Permission Systems — https://arxiv.org/abs/2612.26080 (score 7)
- Coherent but Misleading: Benchmarking Harmful Intent Reasoning in Reframed Multimodal News — https://arxiv.org/abs/2612.28186 (score 7)
- Interpretable backdoor detection using sparse concept representations — https://arxiv.org/abs/2612.28526 (score 7)
- Before Explicit Patch-Level Correspondence: A Controlled Audit of Aggregation in Cross-View Assembly-State Matching — https://arxiv.org/abs/2612.26035 (score 6)
- Cross-Client Skill Poisoning in Federated Agent Systems — https://arxiv.org/abs/2612.26296 (score 6)
- SCAMBRIDGE: Bridging Language Models and Humans in Scam Detection through Psychological Techniques — https://arxiv.org/abs/2612.26774 (score 6)
- Act to See: Evolving Articulated Memory for Vision-Language Manipulation — https://arxiv.org/abs/2612.27082 (score 6)
- ToyBlocks: A Simulation Framework for Scalable, Controlled Experiments in Robot Manipulation — https://arxiv.org/abs/2612.27334 (score 6)
- MOSAIC: Benchmarking Late-Bound Robotic Manipulation — https://arxiv.org/abs/2612.27226 (score 6)
- What Did You Retrieve? Recovering Query Routing from Shared RAG Vector Indices — https://arxiv.org/abs/2612.27538 (score 6)
- Do LLM Judges Agree With Experts? An LLM-as-a-Judge Audit of Medical AI Agent Benchmarks — https://arxiv.org/abs/2612.27710 (score 6)
- FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems — https://arxiv.org/abs/2612.28372 (score 6)
- SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation — https://arxiv.org/abs/2612.28667 (score 6)
- SIFT: Spatio-Temporal Poisoning Defense for Heterogeneous Federated Learning — https://arxiv.org/abs/2612.28701 (score 6)
- How access assignments shape audits of protected vector search — https://arxiv.org/abs/2612.28824 (score 6)
- Suppressed, Not Removed: Clean Mentions of a Trigger Raise the Poisoning Threshold but Leave the Backdoor Hidden — https://arxiv.org/abs/2612.29300 (score 6)
- SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation — https://arxiv.org/abs/2612.29342 (score 6)
- Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation — https://arxiv.org/abs/2612.29410 (score 6)
- Beyond the Top-K: Iterative Retrieval Refinement Lets a Weak Retriever Identify Products — https://arxiv.org/abs/2612.26040 (score 5)
- WebSearchActions: Harnessing Site Search Endpoints for Agentic and Federated Search — https://arxiv.org/abs/2612.26861 (score 5)
- Consensus-Anchored Expansion for Noise-Resilient Re-ranking — https://arxiv.org/abs/2612.27849 (score 5)
- RecFormer: Unified Feature Interaction and Sequence Modeling from Co-Scaling to Industrial Serving — https://arxiv.org/abs/2612.26106 (score 4)
- Stochastic Generalised Second-Price Auctions — https://arxiv.org/abs/2612.26479 (score 4)
- STOP: Sparse Task-Orthogonal Projections for Controlled Sharing in Multi-Task Recommendation — https://arxiv.org/abs/2612.27439 (score 4)
- WeLA: Everything as Evidence for Local Personal Agents — https://arxiv.org/abs/2612.28175 (score 4)
- LexBench-Web-Fetch: A Live-Web Content Acquisition Benchmark for Agent-Oriented Browsers and Web Tools — https://arxiv.org/abs/2612.28703 (score 4)
- User Satisfaction Prediction in the Era of AI-Generated Summaries at NAVER — https://arxiv.org/abs/2612.28886 (score 3)
- QMMR: Quantum-Inspired Redundancy Control for Retrieval-Augmented Generation — https://arxiv.org/abs/2612.28510 (score 2)
- FaithProfile-Bench: Benchmarking Faithfulness in LLM-Generated Natural-Language User Profiles for Recommendation — https://arxiv.org/abs/2612.28814 (score 2)
- Alambic: Open Medical Rerankers — https://arxiv.org/abs/2612.26959 (score 1)
