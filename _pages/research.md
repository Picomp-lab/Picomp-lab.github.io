---
layout: page
permalink: /research/
title: Research
nav: true
nav_order: 3
---

<h1 class="research-intro">We make large-scale AI and scientific computing faster, leaner, and more dependable.</h1>

<div class="research-grid">
  <div class="research-column">
  <section class="research-card" id="llm-ml-systems">
    <img src="{{ '/assets/img/research/gpu-die.webp' | relative_url }}" alt="Close-up of an NVIDIA GPU die" width="1100" height="520" loading="lazy">
    <div class="research-card-body">
      <h2>Efficient LLM and ML Systems</h2>
      <p class="research-lead">We design system software for training and serving large language models and other machine learning workloads. Our research spans memory optimization, parallel execution, scheduling, and runtime adaptation, with the goal of improving performance and resource efficiency on modern GPU systems.</p>
      <ul class="research-projects">
        <li>
          <h3>PeakPilot</h3>
          <p class="research-venue">IPDPS 2027</p>
          <p>Running out of GPU memory often comes down to one brief peak. PeakPilot traces that peak to the code that causes it, edits the code, and checks each fix by running it.</p>
        </li>
        <li>
          <h3><a href="https://doi.org/10.1145/3797905.3800525" target="_blank" rel="noopener noreferrer">Flying Serving</a></h3>
          <p class="research-venue">ICS 2026, Best Paper nominee</p>
          <p>Data parallelism handles heavy traffic; tensor parallelism answers each request faster. Flying Serving switches between them as load changes, without restarting.</p>
        </li>
        <li>
          <h3><a href="https://doi.org/10.1145/3575693.3575725" target="_blank" rel="noopener noreferrer">Betty</a></h3>
          <p class="research-venue">ASPLOS 2023</p>
          <p>Large graph neural network batches may not fit on a GPU. Betty splits them into balanced micro-batches with little repeated work, so even one GPU can train them.</p>
        </li>
        <li>
          <h3><a href="https://doi.org/10.1145/3447786.3456251" target="_blank" rel="noopener noreferrer">Tahoe</a></h3>
          <p class="research-venue">EuroSys 2021</p>
          <p>Decision trees scatter memory accesses, which slows GPUs. Tahoe rearranges tree nodes and groups similar trees so that threads read nearby memory.</p>
        </li>
      </ul>
    </div>
  </section>
  <section class="research-card" id="llm-agents-hpc">
    <img src="{{ '/assets/img/research/frontier-supercomputer.webp' | relative_url }}" alt="Rows of cabinets in the Frontier supercomputer" width="1100" height="520" loading="lazy">
    <div class="research-card-body">
      <h2>LLM Agents for HPC</h2>
      <p class="research-lead">We study how large language models can automate the development, translation, and optimization of high-performance scientific software. Our work combines rigorous benchmarking with multi-agent workflows that use profiling and validation to produce correct, efficient code across heterogeneous architectures.</p>
      <ul class="research-projects">
        <li>
          <h3><a href="https://sc26.supercomputing.org/proceedings/papers/paper_pages/pap282.html" target="_blank" rel="noopener noreferrer">SZ-Gen</a></h3>
          <p class="research-venue">SC 2026</p>
          <p>Agents translate simple kernels well but struggle with full applications. SZ-Gen has separate agents plan, write, profile, and validate the code, so each new attempt builds on measured results across NVIDIA, AMD, and Cerebras hardware.</p>
        </li>
        <li>
          <h3><a href="https://doi.org/10.1109/IPDPSW71298.2026.00111" target="_blank" rel="noopener noreferrer">Evaluating LLM Coding Agents</a></h3>
          <p class="research-venue">IPDPS 2026, HPAI4S Workshop</p>
          <p>Passing tests is not enough for high-performance code. This study follows agents as they write scientific data compressors for GPUs and Cerebras, and examines how fast the code gets, when progress stalls, and why it fails.</p>
        </li>
      </ul>
    </div>
  </section>
  </div>
  <div class="research-column">
  <section class="research-card" id="ai-accelerators">
    <img src="{{ '/assets/img/research/silicon-wafer.webp' | relative_url }}" alt="Silicon wafer covered with chips, reflecting rainbow colors" width="1100" height="520" loading="lazy">
    <div class="research-card-body">
      <h2>Emerging AI Accelerators</h2>
      <p class="research-lead">We investigate how AI and data-intensive workloads can use emerging architectures, with a focus on wafer-scale engines. Through performance characterization and algorithm–hardware co-design, we study how computation, memory, and on-chip communication interact, and develop methods suited to each architecture.</p>
      <ul class="research-projects">
        <li>
          <h3><a href="https://github.com/Picomp-lab/WaferVS" target="_blank" rel="noopener noreferrer">WaferVS</a></h3>
          <p class="research-venue">HPCA 2027</p>
          <p>Vector search indexes save time by scoring fewer vectors. WaferVS shows that this can backfire on a wafer-scale engine, where irregular communication can make an index slower than scanning everything.</p>
        </li>
        <li>
          <h3><a href="https://sc26.supercomputing.org/proceedings/papers/paper_pages/pap282.html" target="_blank" rel="noopener noreferrer">SZ-Gen</a></h3>
          <p class="research-venue">SC 2026</p>
          <p>LLM agents have seen little code for wafer-scale chips and often fail on them. SZ-Gen gives agents details of the target hardware, profiling feedback, and independent validation as they port compression code to Cerebras.</p>
        </li>
        <li>
          <h3><a href="https://doi.org/10.1145/3731599.3767395" target="_blank" rel="noopener noreferrer">Phoenix</a></h3>
          <p class="research-venue">SC 2025, ExHetAI Workshop</p>
          <p>Sparse models are cheaper to run, but merging in a fine-tuned adapter usually makes them dense again. Phoenix gives the adapter the same sparsity pattern, so the model stays sparse from fine-tuning through inference.</p>
        </li>
      </ul>
    </div>
  </section>
  <section class="research-card" id="ai-for-science">
    <img src="{{ '/assets/img/research/hurricane-isabel.webp' | relative_url }}" alt="Eye of Hurricane Isabel seen from the International Space Station" width="1100" height="520" loading="lazy">
    <div class="research-card-body">
      <h2>AI for Science</h2>
      <p class="research-lead">We develop machine learning methods that accelerate scientific simulation and discovery. Our research covers surrogate modeling, model compression, generative modeling, and reliability, and integrates learned models with numerical solvers in applications such as power grids, fluid dynamics, and hurricane forecasting.</p>
      <ul class="research-projects">
        <li>
          <h3><a href="https://doi.org/10.1109/IPDPS65963.2026.00061" target="_blank" rel="noopener noreferrer">LUMOS</a></h3>
          <p class="research-venue">IPDPS 2026</p>
          <p>Choosing inputs and shrinking a model are usually separate steps. LUMOS learns both at once during training.</p>
        </li>
        <li>
          <h3><a href="https://doi.org/10.1109/CloudSummit68932.2026.00014" target="_blank" rel="noopener noreferrer">Reliable Surrogates</a></h3>
          <p class="research-venue">IEEE Cloud Summit 2026</p>
          <p>A surrogate can fail on data unlike its training set. This work detects that shift before a prediction is used.</p>
        </li>
        <li>
          <h3><a href="https://ojs.aaai.org/index.php/AAAI-SS/article/view/35581" target="_blank" rel="noopener noreferrer">HurriCast</a></h3>
          <p class="research-venue">AAAI 2025 Spring Symposium</p>
          <p>Strong hurricanes are rare, so records are limited. HurriCast generates synthetic tracks from historical ones.</p>
        </li>
        <li>
          <h3><a href="https://doi.org/10.1145/3588195.3592985" target="_blank" rel="noopener noreferrer">Auto-HPCnet</a></h3>
          <p class="research-venue">HPDC 2023</p>
          <p>Building a surrogate by hand is slow. Auto-HPCnet automates it while meeting the application's quality target.</p>
        </li>
        <li>
          <h3><a href="https://doi.org/10.1109/SC41405.2020.00067" target="_blank" rel="noopener noreferrer">Smart-PGSim</a></h3>
          <p class="research-venue">SC 2020</p>
          <p>Power grid solvers converge faster from a good first guess. A neural network supplies it, and the solver keeps the answer optimal.</p>
        </li>
      </ul>
    </div>
  </section>
  </div>
</div>

<p class="research-more">See all papers, code, and slides on the <a href="{{ '/publications/' | relative_url }}">Publications</a> page.</p>

<div class="research-notes">
  <p>Supported by the U.S. Department of Energy, the National Science Foundation, and Argonne National Laboratory.</p>
  <p>Photos, cropped: <a href="https://commons.wikimedia.org/wiki/File:Nvidia_G71_die_shot_-_39984187741.jpg" target="_blank" rel="noopener noreferrer">NVIDIA GPU die</a> by Martijn Boer (public domain); <a href="https://commons.wikimedia.org/wiki/File:12-inch_silicon_wafer.jpg" target="_blank" rel="noopener noreferrer">silicon wafer</a> by Peellden (<a href="https://creativecommons.org/licenses/by-sa/3.0" target="_blank" rel="noopener noreferrer">CC BY-SA 3.0</a>); <a href="https://commons.wikimedia.org/wiki/File:Frontier_Supercomputer_(2).jpg" target="_blank" rel="noopener noreferrer">Frontier supercomputer</a> by OLCF at ORNL (<a href="https://creativecommons.org/licenses/by/2.0" target="_blank" rel="noopener noreferrer">CC BY 2.0</a>); <a href="https://commons.wikimedia.org/wiki/File:Hurricane_Isabel_eye_from_ISS_(edit_1).jpg" target="_blank" rel="noopener noreferrer">Hurricane Isabel</a> by NASA astronaut Ed Lu (public domain).</p>
</div>
