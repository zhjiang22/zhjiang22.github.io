---
title:          "OpsHarness: A Self-Evolving Agent Harness for Automated Root Cause Analysis"
date:           2027-04-25 00:00:01 +0800
selected:       false
pub:            >-
                The IEEE/ACM International Conference on Software Engineering.
pub_pre:        >-
                <span class="badge badge-custom badge-icse">ICSE'27</span>
pub_venue: "Dublin, Ireland"
abstract: >-
    Our empirical study of automated root cause analysis (RCA) shows that general-purpose coding agents outperform specialized RCA agents across four LLMs, yet lack the system-specific expertise that site reliability engineers accumulate over successive incidents.
    We propose OpsHarness, a self-evolving agent harness that distills reusable diagnostic procedures and tools from successful trajectories and derives corrective rules from failed ones.
    A dual-gate verification mechanism admits an update only if it improves accuracy or reduces token consumption on the source cases without introducing regressions on held-out cases.
    On OpenRCA and RCAEval, OpsHarness improves the average top-1 accuracy of general-purpose coding agents from 36.1% to 59.0%.

authors:
    - Haiyu Huang
    - Jiewei Lyu
    - Zhihan Jiang
    - Jinyang Liu
    - Xiao He
    - Tieying Zhang
    - Wu Xiang
    - Michael Lyu

links:
  Paper: https://arxiv.org/pdf/2608.25661
  Arxiv: https://arxiv.org/abs/2608.25661
  BibTex: /files/ICSE27/OpsHarness-bibtex.txt
---
