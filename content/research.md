<!-- RESEARCH — two areas, each with its own page (pillar.html?id=...):
       ai        Formal Methods for AI (incl. verifying AI-generated software)
       critical  Formal Methods for Safety-Critical Software (OS kernels, industrial control software)
     'id'      names the page and is what 'pillar = {...}' refers to in content/publications.bib.
               Lower-case letters, digits and '-' only.
     'figure'  (optional) a figure for the area, one per language (en/zh), shown on the Research page
               and the area's own page.
     'topics'  short labels shown under the description.
     'image'   (optional) a picture shown in the icon, e.g. images/research/ai.jpg
     'colour'  track-1 (blue), track-2 (teal) or track-3 (violet).
     Each highlight can have: link, project, code, award — omit any you don't need. -->

---
pillars:
- id: ai
  colour: track-3
  tag:
    en: Formal Methods for AI
    zh: 面向人工智能的形式化方法
  title:
    en: Formal Methods for AI
    zh: 面向人工智能的形式化方法
  lede:
    en: 'Guarding what AI models and agents do and verifying the software they write: from neural networks to LLMs
      and agents, from systematic testing to provable repair.'
    zh: 守护 AI 模型与智能体的行为，验证它们编写的软件：从神经网络到大模型与智能体，从系统化测试到可证明修复。
  figure:
    en: images/research/ai-en.svg
    zh: images/research/ai-zh.svg
  body:
    en: Neural networks, large language models and agents increasingly make decisions, take actions and even write
      software in intelligent systems. We test them systematically for robustness, fairness and safety; verify their
      safety properties and repair defects with provable guarantees; detect abnormal and adversarial inputs at run
      time; verify the code that LLMs and agents generate before it is deployed; and study the security threats
      they face, such as backdoors hidden by quantization, stolen models and data that should have been forgotten.
    zh: 神经网络、大语言模型与智能体在智能系统中越来越多地做出决策、采取行动，甚至编写软件。我们对其鲁棒性、公平性与安全性进行系统化测试；验证其安全性质，并以可证明的保证修复缺陷；在运行时检测异常与对抗输入；在部署前验证大模型与智能体生成的代码；并研究它们面临的安全威胁，如量化中隐藏的后门、模型窃取以及本应被遗忘的数据。
  topics:
    en:
    - Verification & provable repair
    - Robustness & fairness testing
    - LLM safety evaluation
    - Runtime detection & monitoring
    - Verifying AI-generated code
    - Backdoors
    - Model copyright & unlearning
    zh:
    - 验证与可证明修复
    - 鲁棒性与公平性测试
    - 大模型安全评测
    - 运行时检测与监控
    - AI 生成代码的验证
    - 后门
    - 模型版权与遗忘
  venues:
  - NDSS 26
  - WWW 26
  - TSE 26
  - CCS 25
  - ISSTA 25
  - ICSE 25
  - ICSE 24
  - TDSC 24
  - S&P 22
  - ICSE 20
  highlights:
  - venue: CCS 2025
    title: Provable Repair of Deep Neural Network Defects through Pre-image Synthesis and Property Refinement
    intro:
      en: A unified and provable defense based on neural network verification against a range of attacks or safety
        violation of deep neural networks.
      zh: 一种面向多种深度神经网络攻击或安全违反的深度神经网络可证明修复统一框架。
    link: https://dl.acm.org/doi/10.1145/3719027.3765057
  - venue: ICSE 2024
    title: 'VeRe: Verification Guided Synthesis for Repairing Deep Neural Networks'
    intro:
      en: Repairs faulty neural networks by letting formal verification results guide the synthesis of the fix.
      zh: 以形式化验证结果指导修复合成来修补缺陷神经网络。
    link: https://dl.acm.org/doi/10.1145/3597503.3623332
  - venue: ISSTA 2025
    title: 'S-Eval: Automatic and Adaptive Test Generation for Benchmarking Safety Evaluation of Large Language
      Models'
    intro:
      en: An automatic, adaptive test-generation framework that builds large-scale benchmarks for evaluating LLM
        safety — released with an open dataset and a public leaderboard.
      zh: 一种自动且自适应的测试生成框架，为大语言模型安全评估构建大规模基准，并开放数据集与公开排行榜。
    link: https://www.arxiv.org/abs/2405.14191
    project: https://s-eval.github.io/
    code: https://github.com/IS2Lab/S-Eval
  - venue: TSE 2026
    title: 'Agents4PLC: Automating Closed-loop PLC Code Generation and Verification in Industrial Control Systems
      using LLM-based Agents'
    intro: &id001
      en: LLM-based agents that generate PLC code and close the loop with formal verification, so that generated
        control code comes with guarantees rather than just plausibility.
      zh: 基于大模型的智能体自动生成 PLC 代码，并以形式化验证构成闭环，使生成的控制代码具备可验证的保证。
    link: https://doi.org/10.1109/TSE.2026.3667895
  - venue: NDSS 2026
    title: Rounding-Guided Backdoor Injection in Deep Learning Model Quantization
    intro:
      en: 'Reveals a new attack surface: backdoors that stay dormant in a full-precision model and activate only
        after quantization rounding — exposing real risks in on-device model deployment.'
      zh: 揭示一种全新攻击面：后门在全精度模型中保持休眠，仅在量化舍入后被激活，暴露端侧模型部署的真实风险。
    link: https://arxiv.org/abs/2510.09647
  - venue: S&P 2022
    title: Copy, Right? A Testing Framework for Copyright Protection of Deep Learning Models
    intro:
      en: A testing framework that fingerprints deep learning models to detect unauthorized copying, published at
        IEEE S&P — a top-tier security venue.
      zh: 一种对深度学习模型进行指纹测试、以检测未授权抄袭的框架，发表于顶级安全会议 IEEE S&P。
    link: https://ieeexplore.ieee.org/document/9833747
  - venue: TDSC 2024
    title: 'VERIFI: Towards Verifiable Federated Unlearning'
    intro:
      en: Lets a participant in federated learning verify that the server truly removed — ‘unlearned’ — its data,
        turning data deletion into something checkable rather than promised.
      zh: 使联邦学习中的参与方能够验证服务器是否真正删除（“遗忘”）了其数据，使数据删除从“承诺”变为“可验证”。
    link: https://ieeexplore.ieee.org/document/10480645
    award:
      en: Best Paper Award Runner-up
      zh: 最佳论文奖亚军
  - venue: ICSE 2020
    title: White-box Fairness Testing through Adversarial Sampling
    intro:
      en: A white-box technique that uses adversarial sampling to surface individual-discrimination defects in neural
        networks — a foundational result in fairness testing.
      zh: 一种通过对抗采样揭示神经网络中个体歧视缺陷的白盒方法，是公平性测试领域的奠基性成果。
    link: https://dl.acm.org/doi/10.1145/3377811.3380331
    award:
      en: ACM SIGSOFT Distinguished Paper · Research Highlights
      zh: ACM SIGSOFT 杰出论文奖 · Research Highlights
- id: critical
  colour: track-1
  tag:
    en: Formal Methods for Safety-Critical Software
    zh: 面向安全攸关软件的形式化方法
  title:
    en: Formal Methods for Safety-Critical Software
    zh: 面向安全攸关软件的形式化方法
  lede:
    en: Building the foundations that everything runs on, OS kernels and industrial control software, and the theories
      and techniques to prove them safe and secure.
    zh: 构建一切软件运行所依赖的基础——操作系统内核与工业控制软件，并发展证明其安全可靠的理论与技术。
  figure:
    en: images/research/critical-en.svg
    zh: images/research/critical-zh.svg
  body:
    en: 'OS kernels and industrial control software sit where a failure becomes a security breach or a physical
      accident, and their guarantees must hold for the real implementation, not just an idealized model. For kernels,
      we develop security-preserving refinement, which keeps security properties intact from an abstract specification
      down to a concurrent implementation, and apply rely-guarantee reasoning to real-time kernels. For industrial
      control, we give PLC languages formal executable semantics, prove PLC programs and the physical processes
      they control safe together with hybrid refinement logic, generate control code that is verified in a closed
      loop (including with LLM agents), and formally synthesize attacks on supervisory control so they can be defended
      against. Underneath, we advance the methods themselves: refinement theories and program logics for concurrent
      and hybrid systems, sound and efficient statistical model checking for systems too large or uncertain to check
      exhaustively, learning and abstraction of probabilistic models, and optimal symbolic execution.'
    zh: 操作系统内核与工业控制软件处在故障即会演变为安全事件或物理事故的位置，其安全保证必须对真实实现成立，而不仅对理想化模型成立。在内核方面，我们发展保安全精化理论，使安全性质从抽象规约一直保持到并发实现，并将 rely-guarantee
      推理应用于实时内核。在工业控制方面，我们为 PLC 语言建立形式化可执行语义，以混成精化逻辑将 PLC 程序与其控制的物理过程共同证明安全，生成经闭环验证的控制代码（包括借助大模型智能体），并形式化合成针对监督控制的攻击以便防御。在此之下，我们也推进方法本身：面向并发与混成系统的精化理论与程序逻辑、面向规模过大或不确定性过强系统的可靠高效统计模型检测、概率模型的学习与抽象，以及最优符号执行。
  topics:
    en:
    - OS kernel security
    - Security-preserving refinement
    - Rely-guarantee reasoning
    - PLC semantics
    - Hybrid refinement logic
    - Verified control-code generation
    - Statistical model checking
    - Probabilistic model learning
    - Symbolic execution
    zh:
    - 操作系统内核安全
    - 保安全精化
    - Rely-guarantee 推理
    - PLC 语义
    - 混成精化逻辑
    - 可验证的控制代码生成
    - 统计模型检测
    - 概率模型学习
    - 符号执行
  venues:
  - TIFS 26
  - JoS 26
  - ASE 26
  - ISSRE 26
  - TSE 26
  - CCS 25
  - TSE 23
  - FMICS 23
  - TSE 19
  - ICSE 18
  highlights:
  - venue: CCS 2025
    title: Generalized Security-Preserving Refinement for Concurrent Systems
    intro:
      en: Extends refinement-based reasoning so that security properties are provably preserved as concurrent systems
        are refined down toward their implementations.
      zh: 推广基于精化的推理方法，使并发系统在向具体实现精化的过程中可证明地保持安全性质。
    link: https://dl.acm.org/doi/10.1145/3719027.3765138
  - venue: FMICS 2023
    title: 'Applying Rely-Guarantee Reasoning on Concurrent Memory Management and Mailbox in μC/OS-II: A Case Study'
    intro:
      en: Applies rely-guarantee reasoning to verify concurrent components of the μC/OS-II real-time kernel, a step
        towards verifying real-time OS kernels compositionally.
      zh: 运用 rely-guarantee 推理验证 μC/OS-II 实时内核中的并发组件，为组合式验证实时操作系统内核迈出一步。
    link: https://doi.org/10.1007/978-3-031-43681-9_13
  - venue: TIFS 2026
    title: 'ASFuzz: Detecting Linux Kernel Asynchronous Concurrency Bugs via Asynchronous Shadow Fuzzing'
    intro:
      en: A fuzzing approach that exposes asynchronous concurrency bugs in the Linux kernel, which arise when asynchronous
        kernel execution interleaves with ordinary code paths.
      zh: 一种模糊测试方法，用于发现 Linux 内核中由异步执行与常规代码路径交错引发的异步并发缺陷。
    link: https://doi.org/10.1109/TIFS.2026.3725562
  - venue: TSE 2023
    title: 'K-ST: A Formal Executable Semantics of the Structured Text Language for PLCs'
    intro:
      en: Defined the formal executable semantic for the ST language which is the most powerful language for PLC
        programming, whose correctness is validated across commercialized compilers and used to uncover multipile
        bugs in opensource compilers.
      zh: 在K语义框架下定义了工业编程语言ST的形式化语义，在数个商用编译器中验证了其覆盖率和正确性，并发现了开源工业编译器的多个缺陷。
    link: https://dl.acm.org/doi/abs/10.1109/TSE.2023.3315292
  - venue: JoS 2026
    title: Hybrid Refinement Logic
    intro:
      en: A refinement logic for hybrid systems that lets a PLC program and the continuous physical process it controls
        be reasoned about, and proved safe, together.
      zh: 一种面向混成系统的精化逻辑，使 PLC 程序与其所控制的连续物理过程能够被统一推理并共同证明安全。
  - venue: TSE 2026
    title: 'Agents4PLC: Automating Closed-loop PLC Code Generation and Verification in Industrial Control Systems
      using LLM-based Agents'
    intro: *id001
    link: https://doi.org/10.1109/TSE.2026.3667895
  - venue: ISSRE 2026
    title: Synthesis of Sensor Deception Attacks against Security for Timed Supervisory Control Systems
    intro:
      en: Formally synthesizes the sensor-deception attacks a timed supervisory control system is exposed to, so
        they can be understood and defended against.
      zh: 对带时间约束的监督控制系统所面临的传感器欺骗攻击进行形式化合成，以便理解并防御此类攻击。
  - venue: ASE 2026
    title: Sound and Efficient Statistical Model Checking for Probabilities and Bounded Rewards
    intro:
      en: Statistical model checking that estimates probabilities and bounded rewards with sound error guarantees
        while keeping the number of samples low.
      zh: 在保证误差界可靠的前提下，以较少样本估计概率与有界奖励的统计模型检测方法。
  - venue: TSE 2019
    title: Automatically 'Verifying' Discrete-Time Complex Systems through Learning, Abstraction and Refinement
    intro:
      en: Verifies complex discrete-time systems by learning probabilistic models from their behaviour, abstracting
        them, and refining the abstraction until the property is decided.
      zh: 从系统行为中学习概率模型并加以抽象，再不断精化抽象直至判定性质，从而验证复杂离散时间系统。
    link: https://doi.org/10.1109/TSE.2018.2886898
  - venue: ICSE 2018
    title: Towards Optimal Concolic Testing
    intro:
      en: A framework for choosing, at each step, the most cost-effective way to explore a program by combining
        random testing and symbolic execution.
      zh: 提出在随机测试与符号执行之间按成本收益最优地选择程序探索方式的框架。
    link: https://doi.org/10.1145/3180155.3180177
    award:
      en: ACM SIGSOFT Distinguished Paper
      zh: ACM SIGSOFT 杰出论文奖
---
