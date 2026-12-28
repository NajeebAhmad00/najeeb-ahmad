---
layout: page
title: projects
permalink: /projects/
description: Selected machine learning research and AI systems. Publications are listed separately.
nav: true
nav_order: 3
---

<style>
.na-card {background:var(--global-card-bg-color,var(--global-bg-color,#fff));border:1px solid var(--global-divider-color,rgba(127,127,127,.26));border-radius:8px;color:var(--global-text-color,inherit);box-shadow:0 2px 8px rgba(0,0,0,.045)}
.na-muted {color:var(--global-text-color-light,#757575);font-size:.86rem}
.na-chip {font-size:.76rem;display:inline-block;border:1px solid var(--global-theme-color,#247b96);color:var(--global-theme-color,#247b96);border-radius:4px;padding:.16rem .45rem;font-weight:600;line-height:1.3}
.na-link {color:var(--global-theme-color,#247b96)}

.na-project-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:1.05rem;margin-bottom:2rem}
.na-project-grid a{text-decoration:none!important;color:var(--global-text-color,inherit)}
.na-project-card{min-width:0;display:flex;flex-direction:column;overflow:hidden;transition:transform .15s,border-color .15s}
.na-project-card:hover{transform:translateY(-3px);border-color:var(--global-theme-color,#247b96)}
.na-project-banner{display:flex;align-items:center;justify-content:center;min-height:112px;background:linear-gradient(120deg,#17354c,#28747a);color:#edf9ff;font-size:2.25rem}
.na-project-banner.build{background:linear-gradient(120deg,#323054,#5b4b8a)}
.na-project-content{padding:1.1rem;display:flex;flex-direction:column;flex:1;gap:.65rem}
.na-project-content h3{font-size:1.38rem;font-weight:500;line-height:1.28;margin:0}.na-project-content p{font-size:.93rem;margin:0;line-height:1.5}
.na-project-action{font-size:.84rem;color:var(--global-theme-color,#247b96);margin-top:auto;padding-top:.45rem;font-weight:600}
.na-project-category{margin:1.55rem 0 .8rem;border-bottom:1px solid var(--global-divider-color,#ddd);font-size:1.45rem;padding-bottom:.4rem}
@media(max-width:850px){.na-project-grid{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media(max-width:530px){.na-project-grid{grid-template-columns:1fr}}
</style>
<div markdown="0"><h2 class="na-project-category">Research &amp; applied ML</h2><div class="na-project-grid"><a class="na-card na-project-card" href="{{ '/projects/fnirs-depression/' | relative_url }}"><div class="na-project-banner"><i class="fas fa-wave-square" aria-hidden="true"></i></div><div class="na-project-content"><h3>fNIRS-Based Depression Detection</h3><p>Physiological signal processing and classifier robustness under simulated noise.</p><span class="na-project-action">View project &rarr;</span></div></a><a class="na-card na-project-card" href="{{ '/projects/eeg-depression/' | relative_url }}"><div class="na-project-banner"><i class="fas fa-brain" aria-hidden="true"></i></div><div class="na-project-content"><h3>EEG-Based Depression Classification</h3><p>Comparative study of reduced-channel EEG and multichannel feature representations.</p><span class="na-project-action">View project &rarr;</span></div></a></div><h2 class="na-project-category">AI systems &amp; engineering</h2><div class="na-project-grid"><a class="na-card na-project-card" href="{{ '/projects/amd-rl-hackathon/' | relative_url }}"><div class="na-project-banner build"><i class="fas fa-trophy" aria-hidden="true"></i></div><div class="na-project-content"><h3>Multi-Agent Reasoning System</h3><p>Second place at the AMD AI Reinforcement Learning Hackathon, 2026.</p><span class="na-project-action">View project &rarr;</span></div></a><a class="na-card na-project-card" href="{{ '/projects/gpt2-instruction-model/' | relative_url }}"><div class="na-project-banner build"><i class="fas fa-microchip" aria-hidden="true"></i></div><div class="na-project-content"><h3>GPT-2 from Scratch &amp; Instruction Fine-Tuning</h3><p>Transformer implementation, instruction tuning and a conversational web interface.</p><span class="na-project-action">View project &rarr;</span></div></a><a class="na-card na-project-card" href="{{ '/projects/invoice-extraction/' | relative_url }}"><div class="na-project-banner build"><i class="fas fa-file-invoice" aria-hidden="true"></i></div><div class="na-project-content"><h3>Vision-Language Invoice Extraction</h3><p>Extracting key fields from PDF invoices using multimodal AI.</p><span class="na-project-action">View project &rarr;</span></div></a><a class="na-card na-project-card" href="{{ '/projects/smart-waste-classifier/' | relative_url }}"><div class="na-project-banner build"><i class="fas fa-recycle" aria-hidden="true"></i></div><div class="na-project-content"><h3>Smart Waste Classification</h3><p>Real-time dry and wet waste recognition for an edge-based smart bin.</p><span class="na-project-action">View project &rarr;</span></div></a></div></div>
