---
layout: archive
title: "Projects"
description: "Research and technical leadership by Hitesh Laxmichand Patel in LLM safety, code intelligence, and visual and document understanding at Oracle."
schema_type: CollectionPage
last_modified_at: 2026-12-13
permalink: /projects/
author_profile: true
---

{% include base_path %}

## Research and Systems

My work connects research in language and vision models with the systems built around them. Across these projects, I have contributed to model development and evaluation, led technical design, and worked with product and engineering teams to bring research into production.

<div class="project-card">

<h3>OCI Generative AI: Safety and Evaluation</h3>

<p>I work on model development and evaluation for Oracle's generative AI safeguards, including content moderation, prompt-injection detection, and protection of sensitive information. A central question is how to detect harmful interactions while preserving useful responses to legitimate requests.</p>

<p>My research studies how safety behavior changes across types of harm, languages, and conversational contexts. Our evaluation of 53 models across 11 datasets found that no model family performs best across all safety scenarios. This work provides evidence for selecting and evaluating safeguards against the risks of a particular application.</p>

<p class="project-card__refs-label"><strong>Research and resources</strong></p>
<ul class="project-card__refs">
  <li><a href="https://aclanthology.org/2026.emnlp-main.1748/">No One Model Catches Every Harm</a> (EMNLP 2026)</li>
  <li><a href="{{ base_path }}/research/sweeval/">SweEval: Multilingual safety evaluation</a> (NAACL 2025)</li>
  <li><a href="https://docs.oracle.com/en-us/iaas/Content/generative-ai/guardrails.htm">OCI Generative AI Guardrails documentation</a></li>
</ul>

</div>

<div class="project-card">

<h3>Oracle Code Assist: Code Intelligence</h3>

<p>I contributed research and modeling work to Oracle Code Assist, with a focus on adapting language models to software development. The work covered code completion, explanation, test generation, and code modernization in enterprise engineering environments.</p>

<p>The research focus was on training and evaluating models for code that is correct, secure, and useful in context. This connected model adaptation with practical questions about how generated code behaves and how developers can use it within an existing codebase.</p>

<p class="project-card__refs-label"><strong>Public references</strong></p>
<ul class="project-card__refs">
  <li>Oracle Newsroom: <a href="https://www.oracle.com/news/announcement/ocw24-oracle-announces-new-ai-capabilities-to-help-accelerate-application-development-2024-09-10/">Code Assist beta announcement, CloudWorld 2024</a></li>
</ul>

</div>

<div class="project-card">

<h3>OCI Vision and Document Intelligence: Visual Understanding</h3>

<p>I served as a technical lead for vision and document AI at Oracle, helping bring models for image recognition and document understanding into OCI services. My work spanned image classification, object detection, OCR, document layout analysis, table recognition, and key-value extraction.</p>

<p>This work connects visual recognition with information extraction: recovering useful structure from images and documents with varied layouts and content. It involved developing models and translating them into services that applications could use to classify images and extract information from documents.</p>

<p class="project-card__refs-label"><strong>Public references</strong></p>
<ul class="project-card__refs">
  <li>Oracle Product Page: <a href="https://www.oracle.com/artificial-intelligence/vision/">OCI Vision</a></li>
  <li>Oracle Newsroom: <a href="https://www.oracle.com/news/announcement/oci-ai-services-launch-2021-11-03/">Oracle launches OCI AI Services suite</a></li>
</ul>

</div>
