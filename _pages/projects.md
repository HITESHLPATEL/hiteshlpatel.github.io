---
layout: archive
title: "Projects"
description: "AI products and systems developed by Hitesh Laxmichand Patel at Oracle, including generative AI safety, Oracle Code Assist, OCI Vision, and document intelligence."
schema_type: CollectionPage
last_modified_at: 2026-12-14
permalink: /projects/
author_profile: true
---

{% include base_path %}

<div class="project-card">

<h3>Foundation Model Safety</h3>

<p>I led safety for Oracle's foundation models, from aligning the models themselves to the guardrail models that checked their inputs and outputs, for multilingual, multimodal, and agentic use. I led their large-scale safety post-training with supervised fine-tuning and reinforcement learning, along with red-teaming and evaluation against jailbreaks, prompt injection, and harmful content. A central goal was improving safety without over-refusing legitimate requests, and this work carried into the guardrails that enterprises configure for their own safety and compliance needs.</p>

<p class="project-card__refs-label"><strong>Public references</strong></p>
<ul class="project-card__refs">
  <li>Oracle Documentation: <a href="https://docs.oracle.com/en-us/iaas/Content/generative-ai/guardrails.htm">Guardrails for OCI Generative AI</a></li>
  <li>Oracle Release Notes: <a href="https://docs.oracle.com/iaas/releasenotes/generative-ai/ai-guardrails.htm">OCI Generative AI supports AI Guardrails for on-demand mode</a></li>
</ul>

</div>

<div class="project-card">

<h3>Oracle Code Assist</h3>

<p>I led research on the code foundation models behind Oracle Code Assist, specialized for code reasoning and generation in Oracle's languages and codebases, including Java, SQL, and SuiteScript. I led their large-scale continued pretraining on GPU clusters with repository-level context, followed by post-training with reinforcement learning from execution feedback and developer preference data. The models handled code completion, explanation, test generation, and modernization, and were delivered to developers across Oracle.</p>

<p class="project-card__refs-label"><strong>Public references</strong></p>
<ul class="project-card__refs">
  <li>Oracle Product Page: <a href="https://www.oracle.com/application-development/code-assist/">Oracle Code Assist</a></li>
  <li>Oracle Blog: <a href="https://blogs.oracle.com/cloud-infrastructure/oracle-code-assist-ai-companion-boost-velocity">Oracle Code Assist: AI companion to boost developer velocity</a></li>
  <li>Oracle Newsroom: <a href="https://www.oracle.com/news/announcement/ocw24-oracle-announces-new-ai-capabilities-to-help-accelerate-application-development-2024-09-10/">Code Assist beta announcement, CloudWorld 2024</a></li>
</ul>

</div>

<div class="project-card">

<h3>OCI Vision and Document Intelligence</h3>

<p>I was the technical lead for the vision and document AI models behind OCI Vision, from small, efficient models to vision-language foundation models for multilingual, multimodal document understanding. I led their distributed pretraining and post-training on large GPU clusters, using a mix of real and synthetic documents across many languages and layouts. The models handled OCR, layout and table understanding, key-value extraction, and image classification and detection, and were delivered as cloud services that enterprises use for workflows such as finance, procurement, and logistics.</p>

<p class="project-card__refs-label"><strong>Public references</strong></p>
<ul class="project-card__refs">
  <li>Oracle Product Page: <a href="https://www.oracle.com/artificial-intelligence/vision/">OCI Vision</a></li>
  <li>Oracle Newsroom (archived): <a href="https://web.archive.org/web/20211206220327/https://www.oracle.com/news/announcement/oracle-announces-new-ai-services-for-oracle-cloud-infrastructure-2021-11-3/">Oracle Announces New AI Services for Oracle Cloud Infrastructure</a></li>
  <li>Oracle Blog: <a href="https://blogs.oracle.com/cloud-infrastructure/post/introducing-oracle-ai-services">Introducing Oracle AI Services</a></li>
</ul>

</div>
