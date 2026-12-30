---
layout: page
permalink: /research/
title: Research
nav: true
nav_order: 3
---

<p class="research-intro">We make large-scale AI and scientific computing faster, leaner, and more dependable. Our work spans algorithms, runtime systems, and emerging hardware, organized around four themes.</p>

<div class="research-themes">
  <section class="research-theme" id="llm-ml-systems">
    <figure class="research-figure"><img src="{{ '/assets/img/publications/peakpilot-ipdps27.webp' | relative_url }}" alt="PeakPilot lowers peak GPU memory through a diagnose, optimize, and validate loop" data-zoomable loading="lazy"></figure>
    <div class="research-body">
      <h2>Efficient LLM and ML Systems</h2>
      <p class="research-question">How can large models train and serve within limited memory and changing load?</p>
      <p>Memory and parallelism decide whether a large model runs at all, and how fast. We build tools that find where GPU memory goes, runtimes that adapt while a model is serving, and partitioning methods that fit large training jobs on fewer devices.</p>
      <h3>Selected work</h3>
      <ul class="research-work">
        <li><strong>PeakPilot</strong> traces the GPU memory peak to the responsible code and validates memory-saving edits. <span>IPDPS'27</span></li>
        <li><a href="https://doi.org/10.1145/3797905.3800525" target="_blank" rel="noopener noreferrer">Flying Serving</a> switches between data and tensor parallelism online while serving LLMs. <span>ICS'26, Best Paper Award nominee</span></li>
        <li><a href="https://doi.org/10.1145/3575693.3575725" target="_blank" rel="noopener noreferrer">Betty</a> splits large GNN batches into balanced micro-batches. <span>ASPLOS'23</span></li>
        <li><a href="https://doi.org/10.1145/3447786.3456251" target="_blank" rel="noopener noreferrer">Tahoe</a> speeds up decision-tree ensemble inference on GPUs. <span>EuroSys'21</span></li>
      </ul>
    </div>
  </section>

  <section class="research-theme" id="ai-accelerators">
    <figure class="research-figure"><img src="{{ '/assets/img/publications/phoenix.webp' | relative_url }}" alt="Phoenix in three steps: sparsify weights, tune a sparse adapter, and merge into a sparse model" data-zoomable loading="lazy"></figure>
    <div class="research-body">
      <h2>Emerging AI Accelerators</h2>
      <p class="research-question">When does a wafer-scale chip pay off, and what has to change in the algorithm?</p>
      <p>Wafer-scale engines place compute and memory side by side, so habits learned on GPUs do not always carry over. We study how irregular and sparse workloads behave on this hardware, and redesign them to match its communication and memory layout.</p>
      <h3>Selected work</h3>
      <ul class="research-work">
        <li><a href="https://github.com/Picomp-lab/WaferVS" target="_blank" rel="noopener noreferrer">Selectivity inversion of vector search</a> shows why scoring fewer vectors can run slower on a wafer-scale engine. <span>HPCA'27</span></li>
        <li><a href="https://doi.org/10.1145/3731599.3767395" target="_blank" rel="noopener noreferrer">Phoenix</a> keeps foundation models sparse through fine-tuning and inference. <span>SC'25 ExHetAI Workshop</span></li>
      </ul>
    </div>
  </section>

  <section class="research-theme" id="llm-agents-hpc">
    <figure class="research-figure"><img src="{{ '/assets/img/publications/sc26.webp' | relative_url }}" alt="Controller, coder, profiler, and validator agents working in a loop around shared state" data-zoomable loading="lazy"></figure>
    <div class="research-body">
      <h2>LLM Agents for HPC</h2>
      <p class="research-question">Can LLM agents write scientific code that is fast as well as correct?</p>
      <p>Code that passes its tests can still be slow, and code tuned for one architecture may perform poorly on another. We benchmark LLM coding agents on scientific data compression and design multi-agent workflows that profile, validate, and improve their own output.</p>
      <h3>Selected work</h3>
      <ul class="research-work">
        <li><a href="https://sc26.supercomputing.org/proceedings/papers/paper_pages/pap282.html" target="_blank" rel="noopener noreferrer">LLM Agents Meet Lossy Compression</a> benchmarks and optimizes agent-written compressors across HPC architectures. <span>SC'26</span></li>
        <li><a href="https://doi.org/10.1109/IPDPSW71298.2026.00111" target="_blank" rel="noopener noreferrer">Evaluating LLM Coding Agents</a> examines performance, convergence, and failure modes on GPUs and Cerebras. <span>IPDPS HPAI4S'26 Workshop</span></li>
      </ul>
    </div>
  </section>

  <section class="research-theme" id="ai-for-science">
    <figure class="research-figure"><img src="{{ '/assets/img/publications/hurricast.webp' | relative_url }}" alt="Historical and HurriCast-generated tracks of category 3 and stronger hurricanes" data-zoomable loading="lazy"></figure>
    <div class="research-body">
      <h2>AI for Science</h2>
      <p class="research-question">When can a learned model stand in for an expensive simulation, and when should we trust it?</p>
      <p>Neural-network surrogates can replace costly parts of a simulation, but only if they are accurate, compact, and reliable. We automate how surrogates are built, detect when they should not be trusted, and apply them to power grids, fluids, and hurricanes.</p>
      <h3>Selected work</h3>
      <ul class="research-work">
        <li><a href="https://doi.org/10.1109/IPDPS65963.2026.00061" target="_blank" rel="noopener noreferrer">LUMOS</a> selects input features and prunes model parameters together during training. <span>IPDPS'26</span></li>
        <li><a href="https://doi.org/10.1109/CloudSummit68932.2026.00014" target="_blank" rel="noopener noreferrer">Reliable ML surrogates</a> detects distribution shift before a prediction is trusted. <span>IEEE Cloud Summit 2026</span></li>
        <li><a href="https://ojs.aaai.org/index.php/AAAI-SS/article/view/35581" target="_blank" rel="noopener noreferrer">HurriCast</a> generates synthetic hurricane tracks from historical records. <span>AAAI 2025 Spring Symposium</span></li>
        <li><a href="https://doi.org/10.1145/3588195.3592985" target="_blank" rel="noopener noreferrer">Auto-HPCnet</a> automates building surrogates that meet quality constraints. <span>HPDC'23</span></li>
        <li><a href="https://doi.org/10.1109/SC41405.2020.00067" target="_blank" rel="noopener noreferrer">Smart-PGSim</a> predicts starting points that speed up power grid optimization. <span>SC'20</span></li>
      </ul>
    </div>
  </section>

</div>

<section class="research-funding" id="funding">
  <h2>Funding</h2>
  <p>We thank our sponsors for supporting this work.</p>
  <ul>
    <li><span class="research-year">2026</span><div><a href="https://science.osti.gov/-/media/funding/pdf/Awards-Lists/2026/GM-RFA-Awards-List.pdf" target="_blank" rel="noopener noreferrer">An Agentic LLM Workflow for Code Generation and Optimization on Emerging AI Accelerators</a><p>DOE Genesis Mission. Led by Michela Becchi (North Carolina State University); Wenqian Dong is PI of the OSU subaward.</p></div></li>
    <li><span class="research-year">2026</span><div><strong>Argonne National Laboratory subaward</strong><p>U.S. Department of Energy.</p></div></li>
    <li><span class="research-year">2025</span><div><a href="https://www.nsf.gov/awardsearch/showAward?AWD_ID=2505118" target="_blank" rel="noopener noreferrer">AI-Surrogate Enhanced Heterogeneous Acceleration for Large-Scale Power Grid Simulation</a><p>NSF OAC Core, award 2505118.</p></div></li>
    <li><span class="research-year">2024</span><div><a href="https://www.nsf.gov/awardsearch/showAward?AWD_ID=2417849&amp;HistoricalAwards=false" target="_blank" rel="noopener noreferrer">CyberTraining: Pioneering a CI Workforce for Sustainable and Transdisciplinary Environmental Science Research</a><p>NSF OAC, award 2417849.</p></div></li>
    <li><span class="research-year">2024</span><div><strong>Computing resources for AI infrastructure research</strong><p>NSF NAIRR Pilot.</p></div></li>
  </ul>
</section>

<p class="research-more">See all papers, code, and slides on the <a href="{{ '/publications/' | relative_url }}">Publications</a> page.</p>
