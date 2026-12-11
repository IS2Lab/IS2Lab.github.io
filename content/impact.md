<!-- REAL-WORLD PROBLEMS shown as picture cards on the home page, one row per research area.
     Each item: layer (an id from content/research.md: ai, critical), image (in images/impact/),
     title, problem, impact (en:/zh:), and an optional link (an area page, a paper or a project page).
     Cards appear in the order of the areas, then in the order written here.
     Replace an illustration by dropping a photo (e.g. .jpg) in images/impact/ and pointing 'image' at it. -->

---
impact:
- layer: ai
  image: images/impact/ai-spectrum.svg
  title:
    en: Formal guarantees for AI, from neural networks to LLMs and agents
    zh: 为 AI 提供形式化保证：从神经网络到大模型与智能体
  problem:
    en: AI now ranges from neural networks in cars and control loops to LLMs and autonomous agents that act, and
      write code, on users' behalf. Each can fail in ways that ordinary testing misses, and finding a defect is
      not the same as fixing it.
    zh: AI 已从汽车与控制回路中的神经网络，扩展到代表用户行动、甚至编写代码的大语言模型与自主智能体。它们都可能以常规测试难以发现的方式出错，而发现缺陷并不等于修复缺陷。
  impact:
    en: A line of work from systematic testing to provable repair. Robustness and fairness testing (ICSE 2020 Distinguished
      Paper, ICSE 2021) and LLM safety evaluation (S-Eval, ISSTA 2025) find the defects; verification-guided and
      provable repair fixes them with guarantees (ICSE 2024, CCS 2025). Agents4PLC (TSE 2026) verifies the control
      code that LLM agents write before it is deployed.
    zh: 一条从系统化测试到可证明修复的研究主线：鲁棒性与公平性测试（ICSE 2020 杰出论文、ICSE 2021）与大模型安全评测（S-Eval，ISSTA 2025）负责发现缺陷；以验证为导向的可证明修复则以形式化保证修复缺陷（ICSE
      2024、CCS 2025）。Agents4PLC（TSE 2026）则在部署前验证大模型智能体编写的控制代码。
  link: pillar.html?id=ai
- layer: critical
  image: images/impact/critical-software.svg
  title:
    en: Formal guarantees for safety-critical software
    zh: 为安全攸关软件提供形式化保证
  problem:
    en: The OS kernel is the trusted foundation that isolates applications and enforces security policies; if it
      fails, nothing running above it can be trusted. Industrial control software is only safe with respect to the
      physical process it drives. In both, a guarantee shown on an abstract model can break in the concurrent implementation
      or in contact with the physical world.
    zh: 操作系统内核是隔离应用、执行安全策略的可信基础；一旦内核失守，其上运行的一切都无从可信。工业控制软件是否安全，则取决于它所驱动的物理过程。在这两类软件中，在抽象模型上成立的保证都可能在并发实现中、或在与物理世界交互时失效。
  impact:
    en: Security-preserving refinement, which carries security properties from an abstract model to its concurrent
      implementation (CCS 2025), and rely-guarantee verification of a real-time kernel (FMICS 2023); hybrid refinement
      logic, which proves PLC programs and the physical processes they control safe together (JoS 2026), built on
      K-ST, our formal executable semantics of Structured Text (TSE 2023).
    zh: 保安全精化，将安全性质从抽象模型保持到其并发实现（CCS 2025），以及实时内核的 rely-guarantee 验证（FMICS 2023）；混成精化逻辑，将 PLC 程序与其所控制的物理过程共同证明安全（JoS
      2026），其基础是我们为 ST 语言建立的形式化可执行语义 K-ST（TSE 2023）。
  link: pillar.html?id=critical
---
