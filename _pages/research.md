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
    <figure class="research-figure"><img src="{{ '/assets/img/research/llm-ml-systems.webp' | relative_url }}" alt="Stacked memory blocks rising to a peak and falling again over one training step" width="1200" height="800" loading="lazy"><figcaption>Illustration: GPU memory during one training step. Orange marks the blocks behind the peak.</figcaption></figure>
    <div class="research-body">
      <h2>Efficient LLM and ML Systems</h2>
      <p>Memory and parallelism decide whether a large model runs at all, and how fast. We build tools that find where GPU memory goes, runtimes that adapt while a model is serving, and partitioning methods that fit large training jobs on fewer devices.</p>
      <h3>Selected work</h3>
      <ul class="research-work">
        <li><div><strong>PeakPilot</strong><p>Traces the GPU memory peak to the responsible code and validates memory-saving edits.</p></div><span>IPDPS'27</span></li>
        <li><div><a href="https://doi.org/10.1145/3797905.3800525" target="_blank" rel="noopener noreferrer">Flying Serving</a><p>Switches between data and tensor parallelism online while serving LLMs.</p></div><span>ICS'26<br>Best Paper nominee</span></li>
        <li><div><a href="https://doi.org/10.1145/3575693.3575725" target="_blank" rel="noopener noreferrer">Betty</a><p>Splits large GNN batches into balanced micro-batches.</p></div><span>ASPLOS'23</span></li>
        <li><div><a href="https://doi.org/10.1145/3447786.3456251" target="_blank" rel="noopener noreferrer">Tahoe</a><p>Speeds up decision-tree ensemble inference on GPUs.</p></div><span>EuroSys'21</span></li>
      </ul>
    </div>
  </section>

  <section class="research-theme" id="ai-accelerators">
    <figure class="research-figure"><img src="{{ '/assets/img/research/ai-accelerators.webp' | relative_url }}" alt="Grid of processing elements on a wafer with orange lines where traffic concentrates" width="1200" height="800" loading="lazy"><figcaption>Illustration: traffic across a wafer-scale mesh. Orange marks congested routes.</figcaption></figure>
    <div class="research-body">
      <h2>Emerging AI Accelerators</h2>
      <p>Wafer-scale engines place compute and memory side by side, so habits learned on GPUs do not always carry over. We study how irregular and sparse workloads behave on this hardware, and redesign them to match its communication and memory layout.</p>
      <h3>Selected work</h3>
      <ul class="research-work">
        <li><div><a href="https://github.com/Picomp-lab/WaferVS" target="_blank" rel="noopener noreferrer">Selectivity inversion of vector search</a><p>Shows why scoring fewer vectors can run slower on a wafer-scale engine.</p></div><span>HPCA'27</span></li>
        <li><div><a href="https://doi.org/10.1145/3731599.3767395" target="_blank" rel="noopener noreferrer">Phoenix</a><p>Keeps foundation models sparse through fine-tuning and inference.</p></div><span>ExHetAI'25<br>SC Workshop</span></li>
      </ul>
    </div>
  </section>

  <section class="research-theme" id="llm-agents-hpc">
    <figure class="research-figure"><img src="{{ '/assets/img/research/llm-agents-hpc.webp' | relative_url }}" alt="Search tree with many short branches and one highlighted path rising to the best result" width="1200" height="800" loading="lazy"><figcaption>Illustration: agents explore many code variants and keep the path that improves.</figcaption></figure>
    <div class="research-body">
      <h2>LLM Agents for HPC</h2>
      <p>Code that passes its tests can still be slow, and code tuned for one architecture may perform poorly on another. We benchmark LLM coding agents on scientific data compression and design multi-agent workflows that profile, validate, and improve their own output.</p>
      <h3>Selected work</h3>
      <ul class="research-work">
        <li><div><a href="https://sc26.supercomputing.org/proceedings/papers/paper_pages/pap282.html" target="_blank" rel="noopener noreferrer">LLM Agents Meet Lossy Compression</a><p>Benchmarks and optimizes agent-written compressors across HPC architectures.</p></div><span>SC'26</span></li>
        <li><div><a href="https://doi.org/10.1109/IPDPSW71298.2026.00111" target="_blank" rel="noopener noreferrer">Evaluating LLM Coding Agents</a><p>Examines performance, convergence, and failure modes on GPUs and Cerebras.</p></div><span>HPAI4S'26<br>IPDPS Workshop</span></li>
      </ul>
    </div>
  </section>

  <section class="research-theme" id="ai-for-science">
    <figure class="research-figure"><img src="{{ '/assets/img/research/ai-for-science.webp' | relative_url }}" alt="Alternating vortices trailing behind a cylinder in a fluid flow" width="1200" height="800" loading="lazy"><figcaption>Simulated flow behind a cylinder, the kind of costly simulation that surrogates speed up.</figcaption></figure>
    <div class="research-body">
      <h2>AI for Science</h2>
      <p>Neural-network surrogates can replace costly parts of a simulation, but only if they are accurate, compact, and reliable. We automate how surrogates are built, detect when they should not be trusted, and apply them to power grids, fluids, and hurricanes.</p>
      <h3>Selected work</h3>
      <ul class="research-work">
        <li><div><a href="https://doi.org/10.1109/IPDPS65963.2026.00061" target="_blank" rel="noopener noreferrer">LUMOS</a><p>Selects input features and prunes model parameters together during training.</p></div><span>IPDPS'26</span></li>
        <li><div><a href="https://doi.org/10.1109/CloudSummit68932.2026.00014" target="_blank" rel="noopener noreferrer">Reliable ML surrogates</a><p>Detects distribution shift before a prediction is trusted.</p></div><span>Cloud Summit'26</span></li>
        <li><div><a href="https://ojs.aaai.org/index.php/AAAI-SS/article/view/35581" target="_blank" rel="noopener noreferrer">HurriCast</a><p>Generates synthetic hurricane tracks from historical records.</p></div><span>AAAI'25<br>Spring Symposium</span></li>
        <li><div><a href="https://doi.org/10.1145/3588195.3592985" target="_blank" rel="noopener noreferrer">Auto-HPCnet</a><p>Automates building surrogates that meet quality constraints.</p></div><span>HPDC'23</span></li>
        <li><div><a href="https://doi.org/10.1109/SC41405.2020.00067" target="_blank" rel="noopener noreferrer">Smart-PGSim</a><p>Predicts starting points that speed up power grid optimization.</p></div><span>SC'20</span></li>
      </ul>
    </div>
  </section>

</div>

<section class="research-funding" id="funding">
  <h2>Supported by</h2>
  <p><strong>U.S. Department of Energy:</strong> <a href="https://science.osti.gov/-/media/funding/pdf/Awards-Lists/2026/GM-RFA-Awards-List.pdf" target="_blank" rel="noopener noreferrer">Genesis Mission</a> (agentic LLM workflows for AI accelerators) and an Argonne National Laboratory subaward.</p>
  <p><strong>National Science Foundation:</strong> <a href="https://www.nsf.gov/awardsearch/showAward?AWD_ID=2505118" target="_blank" rel="noopener noreferrer">OAC Core</a> (AI surrogates for power grid simulation), <a href="https://www.nsf.gov/awardsearch/showAward?AWD_ID=2417849&amp;HistoricalAwards=false" target="_blank" rel="noopener noreferrer">CyberTraining</a> (environmental science workforce), and NAIRR Pilot computing resources.</p>
</section>

<p class="research-more">See all papers, code, and slides on the <a href="{{ '/publications/' | relative_url }}">Publications</a> page.</p>
