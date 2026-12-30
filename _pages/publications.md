---
layout: page
permalink: /publications/
title: Publications
nav: true
nav_order: 5
---

<div class="publication-explorer" data-publication-explorer>
  <div class="publication-filters" aria-label="Publication filters">
    <label class="publication-search">
      <span class="sr-only">Search publications</span>
      <i class="ti ti-search" aria-hidden="true"></i>
      <input type="search" data-publication-search placeholder="Search publications by title, author, or venue..." autocomplete="off">
    </label>
    <div class="publication-selects">
      <label>
        <span>Year</span>
        <select data-publication-year>
          <option value="all">All Years</option>
        </select>
      </label>
      <label>
        <span>Topic</span>
        <select data-publication-topic>
          <option value="all">All Topics</option>
        </select>
      </label>
    </div>
  </div>

  <p class="publication-empty" data-publication-empty hidden>No publications found with the selected filters.</p>

  <div class="publication-year-groups" data-publication-results>
    <article class="publication-card" data-year="2027" data-topics="High-Performance Computing|Machine Learning Systems">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/peakpilot-ipdps27.webp' | relative_url }}" alt="PeakPilot lowers peak GPU memory through a diagnose, optimize, and validate loop" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>PeakPilot: Peak-Memory Optimization through Hierarchical Memory Attribution and Runtime Feedback</h3></div>
      <p class="publication-authors">Shouwei Gao, Xu Zheng, Dongsheng Luo, Dongkuan Xu, Wenqian Dong</p>
      <p class="publication-venue"><strong>IEEE International Parallel &amp; Distributed Processing Symposium (IPDPS'27)</strong><small>To appear · Acceptance rate: 17%</small></p>
      <p class="publication-summary">An automated framework that traces the GPU memory peak back to the code responsible, then applies and validates memory-saving edits in a closed runtime loop.</p>
      <div class="publication-tags"><span>High-Performance Computing</span><span>Machine Learning Systems</span></div>
      <div class="publication-links">
        <a href="https://github.com/Picomp-lab/PeakPilot" target="_blank" rel="noopener noreferrer" aria-label="Code: PeakPilot"><i class="ti ti-brand-github" aria-hidden="true"></i>Code</a>
      </div>
    </article>

    <article class="publication-card" data-year="2027" data-topics="AI Accelerators|Database Systems">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/selectivity-inversion-hpca27.webp' | relative_url }}" alt="Graph-based vector search mapped onto the processing elements of a wafer-scale engine" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>When Less Work Costs More: Selectivity Inversion of Vector Search on Wafer-Scale Engine</h3></div>
      <p class="publication-authors">Changqing Li, Sheng Di, Wenqian Dong</p>
      <p class="publication-venue"><strong>IEEE International Symposium on High-Performance Computer Architecture (HPCA'27)</strong><small>Accepted · Acceptance rate: 17.9%</small></p>
      <p class="publication-summary">A systematic study of vector search on a wafer-scale engine, showing that indexes that score fewer vectors can run slower than an exhaustive scan because of irregular communication.</p>
      <div class="publication-tags"><span>AI Accelerators</span><span>Database Systems</span></div>
      <div class="publication-links">
        <a href="https://conf.researchr.org/home/hpca-2027" target="_blank" rel="noopener noreferrer" aria-label="Conference: When Less Work Costs More"><i class="ti ti-calendar-event" aria-hidden="true"></i>Conference</a>
        <a href="https://github.com/Picomp-lab/WaferVS" target="_blank" rel="noopener noreferrer" aria-label="Code: When Less Work Costs More"><i class="ti ti-brand-github" aria-hidden="true"></i>Code</a>
      </div>
    </article>

    <article class="publication-card" data-year="2026" data-topics="High-Performance Computing|LLM Systems">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/sc26.webp' | relative_url }}" alt="Controller, coder, profiler, and validator agents working in a loop around shared state" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>LLM Agents Meet Lossy Compression: Benchmark, Demystify and Optimize across HPC Architectures</h3></div>
      <p class="publication-authors">Changqing Li, Sheng Di, Kai Zhao, Wenqian Dong</p>
      <p class="publication-venue"><strong>ACM/IEEE International Conference for High Performance Computing, Networking, Storage, and Analysis (SC'26)</strong></p>
      <p class="publication-summary">A benchmark and multi-agent workflow for understanding and optimizing LLM-generated lossy compression code across HPC architectures.</p>
      <div class="publication-tags"><span>High-Performance Computing</span><span>LLM Systems</span></div>
      <div class="publication-links">
        <a href="https://sc26.conference-program.com/presentation/?id=pap282&amp;sess=sess224" target="_blank" rel="noopener noreferrer" aria-label="Conference: LLM Agents Meet Lossy Compression"><i class="ti ti-calendar-event" aria-hidden="true"></i>Conference</a>
        <a href="https://sc26.supercomputing.org/proceedings/papers/paper_pages/pap282.html" target="_blank" rel="noopener noreferrer" aria-label="Proceedings: LLM Agents Meet Lossy Compression"><i class="ti ti-file-text" aria-hidden="true"></i>Proceedings</a>
        <a href="https://github.com/Picomp-lab/SZ-Gen" target="_blank" rel="noopener noreferrer" aria-label="Code: LLM Agents Meet Lossy Compression"><i class="ti ti-brand-github" aria-hidden="true"></i>Code</a>
        <a href="{{ '/slides/publication/SC26-LLM-Agents-Lossy-Compression.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="Slides: LLM Agents Meet Lossy Compression"><i class="ti ti-presentation" aria-hidden="true"></i>Slides</a>
      </div>
    </article>

    <article class="publication-card" data-year="2026" data-topics="AI for Science|Machine Learning Systems">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/reliable-surrogates.webp' | relative_url }}" alt="Reliability check that separates in-range inputs from shifted inputs" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>Towards Building Reliable Machine Learning Surrogates for Scientific Applications</h3></div>
      <p class="publication-authors">Bohan Zhang, Wenqian Dong, Guanpeng Li</p>
      <p class="publication-venue"><strong>IEEE Cloud Summit 2026</strong></p>
      <p class="publication-summary">An approach to making machine-learning surrogates more dependable by detecting distribution shift before a prediction is trusted.</p>
      <div class="publication-tags"><span>AI for Science</span><span>Machine Learning Systems</span></div>
      <div class="publication-links">
        <a href="https://doi.org/10.1109/CloudSummit68932.2026.00014" target="_blank" rel="noopener noreferrer" aria-label="Paper: Towards Building Reliable Machine Learning Surrogates for Scientific Applications"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
      </div>
    </article>

    <article class="publication-card" data-year="2026" data-topics="LLM Systems|Machine Learning Systems">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/flying-serving.webp' | relative_url }}" alt="Flying Serving KV cache adaptation (Figure 5 from the paper)" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>FLYING SERVING: On-the-Fly Parallelism Switching for Large Language Model Serving</h3><span class="publication-award"><i class="ti ti-award" aria-hidden="true"></i> Best Paper Award nominee</span></div>
      <p class="publication-authors">Shouwei Gao, Junqi Yin, Feiyi Wang, Wenqian Dong</p>
      <p class="publication-venue"><strong>ACM International Conference on Supercomputing (ICS'26)</strong></p>
      <p class="publication-summary">A vLLM-based serving system that switches between data and tensor parallelism online, without restarting engine workers, to adapt to changing load.</p>
      <div class="publication-tags"><span>LLM Systems</span><span>Machine Learning Systems</span></div>
      <div class="publication-links">
        <a href="https://doi.org/10.1145/3797905.3800525" target="_blank" rel="noopener noreferrer" aria-label="Paper: FLYING SERVING"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
        <a href="https://arxiv.org/abs/2602.22593" target="_blank" rel="noopener noreferrer" aria-label="arXiv: FLYING SERVING"><i class="ti ti-file-text" aria-hidden="true"></i>arXiv</a>
        <a href="https://github.com/Picomp-lab/Flying-Serving" target="_blank" rel="noopener noreferrer" aria-label="Code: FLYING SERVING"><i class="ti ti-brand-github" aria-hidden="true"></i>Code</a>
        <a href="{{ '/slides/publication/ICS26-Flying-Serving.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="Slides: FLYING SERVING"><i class="ti ti-presentation" aria-hidden="true"></i>Slides</a>
      </div>
    </article>

    <article class="publication-card" data-year="2026" data-topics="AI for Science|Scientific Machine Learning">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/lumos.webp' | relative_url }}" alt="LUMOS gates integrated with fully connected, convolutional, graph, and attention layers" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>LUMOS: Democratizing SciML Workflows with L0-Regularized Learning for Unified Feature and Parameter Adaptation</h3></div>
      <p class="publication-authors">Shouwei Gao, Xu Zheng, Dongsheng Luo, Sheng Di, Wenqian Dong</p>
      <p class="publication-venue"><strong>IEEE International Parallel &amp; Distributed Processing Symposium (IPDPS'26)</strong></p>
      <p class="publication-summary">An end-to-end framework that uses L0-regularized gates to select input features and prune model parameters together during training.</p>
      <div class="publication-tags"><span>AI for Science</span><span>Scientific Machine Learning</span></div>
      <div class="publication-links">
        <a href="https://doi.org/10.1109/IPDPS65963.2026.00061" target="_blank" rel="noopener noreferrer" aria-label="Paper: LUMOS"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
        <a href="https://arxiv.org/abs/2602.22537" target="_blank" rel="noopener noreferrer" aria-label="arXiv: LUMOS"><i class="ti ti-file-text" aria-hidden="true"></i>arXiv</a>
        <a href="https://github.com/Picomp-lab/LUMOS-IPDPS26" target="_blank" rel="noopener noreferrer" aria-label="Code: LUMOS"><i class="ti ti-brand-github" aria-hidden="true"></i>Code</a>
        <a href="{{ '/slides/publication/LUMOS_ Democratizing SciML Workflows with L0-Regularized Learning for Unified Feature and Parameter Adaptation (1).pdf' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="Slides: LUMOS"><i class="ti ti-presentation" aria-hidden="true"></i>Slides</a>
      </div>
    </article>

    <article class="publication-card" data-year="2026" data-topics="High-Performance Computing|LLM Systems">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/llm-coding-agents.webp' | relative_url }}" alt="LLM coding agent generating and refining code for GPU and Cerebras platforms" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>Evaluating LLM Coding Agents on SZ-Family Lossy Compression Across Architectures</h3></div>
      <p class="publication-authors">Changqing Li, Shouwei Gao, Kai Zhao, Sheng Di, Wenqian Dong</p>
      <p class="publication-venue"><strong>IPDPS HPAI4S'26 Workshop</strong><small>IEEE IPDPS Workshops</small></p>
      <p class="publication-summary">An evaluation of LLM coding agents on SZ-family compressors for GPUs and Cerebras, examining performance, convergence, and failure modes beyond correctness.</p>
      <div class="publication-tags"><span>High-Performance Computing</span><span>LLM Systems</span></div>
      <div class="publication-links">
        <a href="https://doi.org/10.1109/IPDPSW71298.2026.00111" target="_blank" rel="noopener noreferrer" aria-label="Paper: Evaluating LLM Coding Agents on SZ-Family Lossy Compression Across Architectures"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
        <a href="https://arxiv.org/abs/2606.17058" target="_blank" rel="noopener noreferrer" aria-label="arXiv: Evaluating LLM Coding Agents on SZ-Family Lossy Compression Across Architectures"><i class="ti ti-file-text" aria-hidden="true"></i>arXiv</a>
        <a href="{{ '/slides/publication/ShengDi_HPAI4S_IPDPS26.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="Slides: Evaluating LLM Coding Agents on SZ-Family Lossy Compression Across Architectures"><i class="ti ti-presentation" aria-hidden="true"></i>Slides</a>
      </div>
    </article>

    <article class="publication-card" data-year="2025" data-topics="AI Accelerators|Machine Learning Systems">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/phoenix.webp' | relative_url }}" alt="Phoenix in three steps: sparsify weights, tune a sparse adapter, and merge into a sparse model" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>Enabling Unstructured Sparse Fine-Tuning and Inference for Foundation Models on Wafer-Scale Engine</h3></div>
      <p class="publication-authors">Haoyu Zheng, Yifan Zeng, Linghao Song, Murali Emani, Wenqian Dong</p>
      <p class="publication-venue"><strong>SC'25 ExHetAI Workshop</strong></p>
      <p class="publication-summary">Phoenix fine-tunes sparse foundation models on the Cerebras wafer-scale engine while preserving sparsity when adapters are merged.</p>
      <div class="publication-tags"><span>AI Accelerators</span><span>Machine Learning Systems</span></div>
      <div class="publication-links">
        <a href="https://doi.org/10.1145/3731599.3767395" target="_blank" rel="noopener noreferrer" aria-label="Paper: Enabling Unstructured Sparse Fine-Tuning and Inference for Foundation Models on Wafer-Scale Engine"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
        <a href="https://github.com/Picomp-lab/Phoenix" target="_blank" rel="noopener noreferrer" aria-label="Code: Enabling Unstructured Sparse Fine-Tuning and Inference for Foundation Models on Wafer-Scale Engine"><i class="ti ti-brand-github" aria-hidden="true"></i>Code</a>
        <a href="{{ '/slides/publication/Phoenix%20-%20SC%2725.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="Slides: Enabling Unstructured Sparse Fine-Tuning and Inference for Foundation Models on Wafer-Scale Engine"><i class="ti ti-presentation" aria-hidden="true"></i>Slides</a>
      </div>
    </article>

    <article class="publication-card" data-year="2025" data-topics="AI for Science|Generative AI">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/hurricast.webp' | relative_url }}" alt="Historical and HurriCast-generated tracks of category 3 and stronger hurricanes" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>HurriCast: Synthetic Tropical Cyclone Track Generation for Hurricane Forecasting</h3></div>
      <p class="publication-authors">Shouwei Gao, Meiyan Gao, Yuepeng Li, Wenqian Dong</p>
      <p class="publication-venue"><strong>AAAI 2025 Spring Symposium Series</strong></p>
      <p class="publication-summary">A hybrid method that combines ARIMA, K-means, and an autoencoder to generate synthetic hurricane tracks from historical records.</p>
      <div class="publication-tags"><span>AI for Science</span><span>Generative AI</span></div>
      <div class="publication-links">
        <a href="https://ojs.aaai.org/index.php/AAAI-SS/article/view/35581" target="_blank" rel="noopener noreferrer" aria-label="Paper: HurriCast"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
        <a href="https://github.com/Picomp-lab/Hurricast" target="_blank" rel="noopener noreferrer" aria-label="Code: HurriCast"><i class="ti ti-brand-github" aria-hidden="true"></i>Code</a>
        <a href="https://github.com/Picomp-lab/Hurricast/blob/main/HurriCast%20Slides.pdf" target="_blank" rel="noopener noreferrer" aria-label="Slides: HurriCast"><i class="ti ti-presentation" aria-hidden="true"></i>Slides</a>
      </div>
    </article>

    <article class="publication-card" data-year="2025" data-topics="AI for Science|High-Performance Computing">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/metadata-lineage.webp' | relative_url }}" alt="Hybrid simulation and AI workflow with Common Metadata Framework logging (Figure 1 from the paper)" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>Framework for tracking metadata, lineage and model provenance in hybrid simulation-AI HPC exascale workflows</h3></div>
      <p class="publication-authors">Martin Foltin, Andrew Shao, Rishabh Sharma, Shreyas Kulkarni, Annmary Justine Koomthanam, Aalap Tripathy, Cong Xu, Wenqian Dong, Suparna Bhattacharya, Brian Sammuli, Paolo Faraboschi</p>
      <p class="publication-venue"><strong>CUG'25: Proceedings of the Cray User Group</strong></p>
      <p class="publication-summary">An extension of the Common Metadata Framework that tracks lineage and provenance across simulation, AI training, and AI inference.</p>
      <div class="publication-tags"><span>AI for Science</span><span>High-Performance Computing</span></div>
      <div class="publication-links">
        <a href="https://doi.org/10.1145/3757348.3757364" target="_blank" rel="noopener noreferrer" aria-label="Paper: Framework for tracking metadata, lineage and model provenance in hybrid simulation-AI HPC exascale workflows"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
      </div>
    </article>

    <article class="publication-card" data-year="2024" data-topics="Explainable AI|Time Series">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/timex.webp' | relative_url }}" alt="TimeX++ compared with TimeX on ECG time series (Figure 1 from the paper)" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>TimeX++: Learning Time-Series Explanations with Information Bottleneck</h3></div>
      <p class="publication-authors">Zichuan Liu, Tianchun Wang, Jimeng Shi, Xu Zheng, Zhuomin Chen, Lei Song, Wenqian Dong, Jayantha Obeysekera, Farhad Shirani, Dongsheng Luo</p>
      <p class="publication-venue"><strong>41st International Conference on Machine Learning (ICML'24)</strong></p>
      <p class="publication-summary">An information-bottleneck approach that explains time-series models with instances that stay in distribution and preserve the predicted label.</p>
      <div class="publication-tags"><span>Explainable AI</span><span>Time Series</span></div>
      <div class="publication-links">
        <a href="https://proceedings.mlr.press/v235/liu24bl.html" target="_blank" rel="noopener noreferrer" aria-label="Paper: TimeX++"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
        <a href="https://arxiv.org/abs/2405.09308" target="_blank" rel="noopener noreferrer" aria-label="arXiv: TimeX++"><i class="ti ti-file-text" aria-hidden="true"></i>arXiv</a>
        <a href="https://github.com/zichuan-liu/TimeXplusplus" target="_blank" rel="noopener noreferrer" aria-label="Code: TimeX++"><i class="ti ti-brand-github" aria-hidden="true"></i>Code</a>
        <a href="https://zichuan-liu.github.io/talk/ib_slides.pdf" target="_blank" rel="noopener noreferrer" aria-label="Slides: TimeX++"><i class="ti ti-presentation" aria-hidden="true"></i>Slides</a>
      </div>
    </article>

    <article class="publication-card" data-year="2023" data-topics="AI for Science|High-Performance Computing">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/auto-hpcnet.webp' | relative_url }}" alt="Four steps for building a neural-network surrogate model" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>Auto-HPCnet: An Automatic Framework to Build Neural Network-based Surrogate Models for HPC Applications</h3></div>
      <p class="publication-authors">Wenqian Dong, Gokcen Kestor, Dong Li</p>
      <p class="publication-venue"><strong>ACM International Symposium on High-Performance Parallel and Distributed Computing (HPDC'23)</strong></p>
      <p class="publication-summary">A framework that automates building neural-network surrogates for HPC applications while meeting application-specific quality constraints.</p>
      <div class="publication-tags"><span>AI for Science</span><span>High-Performance Computing</span></div>
      <div class="publication-links">
        <a href="https://doi.org/10.1145/3588195.3592985" target="_blank" rel="noopener noreferrer" aria-label="Paper: Auto-HPCnet"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
      </div>
    </article>

    <article class="publication-card" data-year="2023" data-topics="Graph Neural Networks|Machine Learning Systems">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/betty.webp' | relative_url }}" alt="Two ways to partition a graph batch and the redundant nodes each creates" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>Betty: Enabling Large-Scale GNN Training with Batch-Level Graph Partitioning</h3></div>
      <p class="publication-authors">Shuangyan Yang, Minjia Zhang, Wenqian Dong, Dong Li</p>
      <p class="publication-venue"><strong>International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS'23)</strong></p>
      <p class="publication-summary">Batch-level partitioning that splits large GNN batches into micro-batches, reducing redundant nodes and balancing memory to train on as few as one GPU.</p>
      <div class="publication-tags"><span>Graph Neural Networks</span><span>Machine Learning Systems</span></div>
      <div class="publication-links">
        <a href="https://doi.org/10.1145/3575693.3575725" target="_blank" rel="noopener noreferrer" aria-label="Paper: Betty"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
        <a href="https://zenodo.org/records/7439846" target="_blank" rel="noopener noreferrer" aria-label="Code: Betty"><i class="ti ti-code" aria-hidden="true"></i>Code</a>
      </div>
    </article>

    <article class="publication-card" data-year="2021" data-topics="Database Systems|Machine Learning">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/fauce.webp' | relative_url }}" alt="Overview of Fauce (Figure 1 from the paper)" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>Fauce: Fast and Accurate Deep Ensembles with Uncertainty for Cardinality Estimation</h3></div>
      <p class="publication-authors">Jie Liu, Wenqian Dong, Qingqing Zhou, Dong Li</p>
      <p class="publication-venue"><strong>International Conference on Very Large Data Bases (VLDB'21)</strong></p>
      <p class="publication-summary">A lightweight deep-ensemble estimator for join cardinality that also reports the uncertainty of each estimate.</p>
      <div class="publication-tags"><span>Database Systems</span><span>Machine Learning</span></div>
      <div class="publication-links">
        <a href="https://www.vldb.org/pvldb/vol14/p1950-liu.pdf" target="_blank" rel="noopener noreferrer" aria-label="Paper: Fauce"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
      </div>
    </article>

    <article class="publication-card" data-year="2021" data-topics="High-Performance Computing|Scientific Computing">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/md-hm.webp' | relative_url }}" alt="Subgrid patterns used to build the MD-HM lookup table" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>MD-HM: Memoization-based Molecular Dynamics Simulations on Big Memory System</h3></div>
      <p class="publication-authors">Zhen Xie, Wenqian Dong, Jie Liu, Ivy Peng, Yanbao Ma, Dong Li</p>
      <p class="publication-venue"><strong>ACM International Conference on Supercomputing (ICS'21)</strong></p>
      <p class="publication-summary">A molecular dynamics framework that trades memory capacity for computation, replacing subgrid calculations with lookups on terabyte-scale memory.</p>
      <div class="publication-tags"><span>High-Performance Computing</span><span>Scientific Computing</span></div>
      <div class="publication-links">
        <a href="https://doi.org/10.1145/3447818.3460365" target="_blank" rel="noopener noreferrer" aria-label="Paper: MD-HM"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
      </div>
    </article>

    <article class="publication-card" data-year="2021" data-topics="GPU Computing|Machine Learning Systems">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/tahoe.webp' | relative_url }}" alt="Tahoe rearranges decision-tree nodes so that threads read adjacent memory" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>Tahoe: Tree Structure-Aware High Performance Inference Engine for Decision Tree Ensemble on GPU</h3></div>
      <p class="publication-authors">Zhen Xie, Wenqian Dong, Jiawen Liu, Hang Liu, Dong Li</p>
      <p class="publication-venue"><strong>ACM European Conference on Computer Systems (EuroSys'21)</strong></p>
      <p class="publication-summary">A GPU inference engine that rearranges nodes and groups similar trees to improve memory access and balance work across threads.</p>
      <div class="publication-tags"><span>GPU Computing</span><span>Machine Learning Systems</span></div>
      <div class="publication-links">
        <a href="https://doi.org/10.1145/3447786.3456251" target="_blank" rel="noopener noreferrer" aria-label="Paper: Tahoe"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
      </div>
    </article>

    <article class="publication-card" data-year="2020" data-topics="AI for Science|High-Performance Computing">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/smart-pgsim.webp' | relative_url }}" alt="Smart-PGSim multitask-learning model (Figure 2 from the paper)" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>Smart-PGSim: Using Neural Network to Accelerate AC-OPF Power Grid Simulation</h3></div>
      <p class="publication-authors">Wenqian Dong, Zhen Xie, Gokcen Kestor, Dong Li</p>
      <p class="publication-venue"><strong>ACM/IEEE International Conference for High Performance Computing (SC'20)</strong></p>
      <p class="publication-summary">A multitask neural network predicts high-quality starting points for the AC-OPF solver, speeding up convergence without losing solution optimality.</p>
      <div class="publication-tags"><span>AI for Science</span><span>High-Performance Computing</span></div>
      <div class="publication-links">
        <a href="https://doi.org/10.1109/SC41405.2020.00067" target="_blank" rel="noopener noreferrer" aria-label="Paper: Smart-PGSim"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
        <a href="https://arxiv.org/abs/2008.11827" target="_blank" rel="noopener noreferrer" aria-label="arXiv: Smart-PGSim"><i class="ti ti-file-text" aria-hidden="true"></i>arXiv</a>
      </div>
    </article>

    <article class="publication-card" data-year="2019" data-topics="AI for Science|High-Performance Computing">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/adaptive-neural-network.webp' | relative_url }}" alt="Smart-fluidnet switching among neural networks at runtime until quality loss meets the user target" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>Adaptive Neural Network-Based Approximation to Accelerate Eulerian Fluid Simulation</h3></div>
      <p class="publication-authors">Wenqian Dong, Jie Liu, Zhen Xie, Dong Li</p>
      <p class="publication-venue"><strong>ACM/IEEE International Conference for High Performance Computing (SC'19)</strong></p>
      <p class="publication-summary">Smart-fluidnet generates multiple neural networks and switches among them at runtime to meet speed and quality requirements in fluid simulation.</p>
      <div class="publication-tags"><span>AI for Science</span><span>High-Performance Computing</span></div>
      <div class="publication-links">
        <a href="https://doi.org/10.1145/3295500.3356147" target="_blank" rel="noopener noreferrer" aria-label="Paper: Adaptive Neural Network-Based Approximation to Accelerate Eulerian Fluid Simulation"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
        <a href="https://arxiv.org/abs/2008.11832" target="_blank" rel="noopener noreferrer" aria-label="arXiv: Adaptive Neural Network-Based Approximation to Accelerate Eulerian Fluid Simulation"><i class="ti ti-file-text" aria-hidden="true"></i>arXiv</a>
      </div>
    </article>

    <article class="publication-card" data-year="2018" data-topics="High-Performance Computing|Resilience">
      <figure class="publication-teaser"><img src="{{ '/assets/img/publications/application-resilience.webp' | relative_url }}" alt="Small-scale fault injection used to predict resilience at large scale" data-zoomable loading="lazy"></figure>
      <div class="publication-card-heading"><h3>Modeling Application Resilience in Large Scale Parallel Execution</h3></div>
      <p class="publication-authors">Kai Wu, Wenqian Dong, Qiang Guan, Nathan DeBardeleben, Dong Li</p>
      <p class="publication-venue"><strong>International Conference on Parallel Processing (ICPP'18)</strong></p>
      <p class="publication-summary">A methodology that predicts how applications respond to errors at large scale using fault injection in serial and small-scale runs.</p>
      <div class="publication-tags"><span>High-Performance Computing</span><span>Resilience</span></div>
      <div class="publication-links">
        <a href="https://doi.org/10.1145/3225058.3225119" target="_blank" rel="noopener noreferrer" aria-label="Paper: Modeling Application Resilience in Large Scale Parallel Execution"><i class="ti ti-file-text" aria-hidden="true"></i>Paper</a>
      </div>
    </article>
  </div>
</div>

<script defer src="{{ '/assets/js/publications.js' | relative_url }}"></script>
