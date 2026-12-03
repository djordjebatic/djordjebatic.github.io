---
layout: page
permalink: /cv/
title: cv
description: Selected experience and research.
nav: true
nav_order: 5
---

<div class="cv-page">
  <section class="cv-intro" aria-label="Professional profile">
    <p class="cv-kicker">Djordje Batic, PhD</p>
    <p class="cv-intro-copy">Lead Engineer scaling AI Safety at Lloyds Banking Group. Previously an AI researcher with expertise in knowledge distillation, AI inference, graph neural networks, and deep domain knowledge in the energy sector.</p>
    <nav class="cv-links" aria-label="CV and research links">
      <a class="cv-primary-link" href="{{ '/assets/pdf/CV_Djordje_Batic.pdf' | relative_url }}">Download CV <span aria-hidden="true">↗</span></a>
      <a href="https://www.linkedin.com/in/djordjebatic">LinkedIn <span aria-hidden="true">↗</span></a>
      <a href="https://scholar.google.com/citations?user=N7Xwzs4AAAAJ">Google Scholar <span aria-hidden="true">↗</span></a>
    </nav>
  </section>

  <div class="cv-content-grid">
    <section class="cv-experience" aria-labelledby="cv-experience-title">
      <header class="cv-section-heading">
        <h2 id="cv-experience-title">Experience</h2>
      </header>
      <ol class="cv-timeline">
        <li>
          <span class="cv-period">2026–present</span>
          <div class="cv-entry">
            <h3>Lead Engineer · AI Safety</h3>
            <p class="cv-organisation">Lloyds Banking Group</p>
            <p>Lead Engineer since October 2026; previously Senior AI &amp; Data Scientist (January–September 2026).</p>
            <ul class="cv-achievements">
              <li><strong>Technical Leadership:</strong> Lead the AI Safety team of 8 within the GenAI Lab and Chief Data and Analytics Office, setting technical direction for generative and agentic AI safeguards.</li>
              <li><strong>AI Safety &amp; Guardrails:</strong> Led guardrail architecture changes spanning context caching, decision models and multi-tier safety pipelines, reducing median latency by 20%, tail latency by up to 90%, and serving costs by over 40%, while scaling risk coverage by 3x.</li>
              <li><strong>Vendor Collaborations:</strong> Led more than 3 collaboration projects with vendors spanning startups and big tech, directing technical design, evaluation and delivery.</li>
              <li><strong>Synthetic Data &amp; Evaluation:</strong> Led synthetic data generation for simulated environments and built reusable generation and human-in-the-loop labelling pipelines for guardrail evaluation and prompt optimisation.</li>
              <li><strong>Agentic Safeguards and Representation-Based Safety:</strong> Led work on the Group's first agentic safeguard and developed emerging safety approaches based on model representations, including linear probes and steering vectors.</li>
              <li><strong>Observability &amp; Sustainability Accounting:</strong> Built near-real-time monitoring of guardrail latency, concurrency, token use, caching and classifier behaviour, alongside LLM inference carbon accounting adopted for bank-wide sustainability reporting and auditing.</li>
            </ul>
          </div>
        </li>
        <li>
          <span class="cv-period">2021–2025</span>
          <div class="cv-entry">
            <h3>Marie Skłodowska-Curie Fellow &amp; Postdoctoral Researcher</h3>
            <p class="cv-organisation">University of Strathclyde</p>
            <p>Marie Skłodowska-Curie Fellow (2021–2025); Postdoctoral Researcher (2025).</p>
            <ul class="cv-achievements">
              <li><strong>Explainable Knowledge Distillation for Edge AI:</strong> Developed an explainability-guided knowledge distillation method for edge deployment of energy disaggregation models, improving predictive performance by up to 22.6% at low computational overhead.</li>
              <li><strong>Trustworthy AI Evaluation &amp; Training:</strong> Proposed a framework for evaluating trustworthiness of (X)AI systems with metrics for robustness, faithfulness, and sparsity; developed a model-agnostic training approach using attribution priors, jointly improving interpretability and predictive performance across architectures.</li>
              <li><strong>GNNs for Spatio-Temporal Systems:</strong> Applied GNNs to optimal EV charging infrastructure placement, combining graph embeddings with greedy search for scalable planning, improving simulated charging utilization by up to 55%.</li>
              <li><strong>Large-Scale Datasets:</strong> Created and open-sourced GridCharge, a dataset of 5M+ public EV charging sessions in Scotland with carbon intensity, occupancy, and weather data, leveraging LLMs to structure thousands of unstructured tariff documents. <a href="https://github.com/djordjebatic/GridCharge">Github ↗</a> / <a href="https://huggingface.co/datasets/djordjebatic/GridCharge">HuggingFace ↗</a></li>
              <li><strong>Consultancy:</strong> PictureIT - built an on-device speech-to-image app generating AAC-style images for education of neurodivergent children (fine-tuned diffusion adapter), securing two rounds of government funding; Hugo Energy - led energy-flexibility profiling of 50,000+ UK smart-meter customers in partnership with University of Oxford and University of East Anglia, creating behavioral segments for demand-response programs; Flock Energy - developed an energy disaggregation training pipeline delivering usage insights to customers in Asian markets. <a href="https://github.com/djordjebatic/OpenNILM">Github ↗</a></li>
            </ul>
          </div>
        </li>
        <li>
          <span class="cv-period">2021</span>
          <div class="cv-entry">
            <h3>Research Assistant</h3>
            <p class="cv-organisation">BioSense Institute</p>
            <p>Computer vision for satellite remote sensing and precision agriculture.</p>
          </div>
        </li>
      </ol>
    </section>

    <div class="cv-secondary">
      <section aria-labelledby="cv-education-title">
        <header class="cv-section-heading">
          <h2 id="cv-education-title">Education</h2>
        </header>
        <div class="cv-education-entry">
          <span class="cv-period">2021–2025</span>
          <h3>PhD, Electronic and Electrical Engineering</h3>
          <p class="cv-organisation">University of Strathclyde</p>
          <p>Thesis: <cite>Towards Trustworthy AI Systems for Smart Grid Management: Facilitating Robustness, Transparency and Fairness in the Energy Transition</cite>.</p>
        </div>
        <div class="cv-education-entry">
          <span class="cv-period">2020–2021</span>
          <h3>Master's in Electrical and Computer Engineering</h3>
          <p class="cv-organisation">Faculty of Technical Sciences, University of Novi Sad</p>
          <p>Thesis: <cite>Multi-Task Learning for Joint Boundary Delineation and Segmentation of Agricultural Parcels</cite>.</p>
        </div>
        <div class="cv-education-entry">
          <span class="cv-period">2016–2020</span>
          <h3>Bachelor's in Electrical and Computer Engineering</h3>
          <p class="cv-organisation">Faculty of Technical Sciences, University of Novi Sad</p>
          <p>Thesis: <cite>Facial Affect Analysis on Mobile Devices Using Convolutional Neural Networks</cite>.</p>
        </div>
      </section>

      <section aria-labelledby="cv-research-title">
        <header class="cv-section-heading">
          <h2 id="cv-research-title">Research</h2>
        </header>
        <p>My current work covers generative and agentic AI safety, synthetic data generation, and model evaluation. My published research includes explainability-guided knowledge distillation, AI inference, trustworthy AI evaluation, and graph neural networks.</p>
        <p><a class="cv-text-link" href="https://scholar.google.com/citations?user=N7Xwzs4AAAAJ">Browse publications on Google Scholar <span aria-hidden="true">↗</span></a></p>
      </section>
    </div>

  </div>
</div>
