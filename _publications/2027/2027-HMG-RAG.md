---
title:          "HMG-RAG: RAG with Hierarchical Multimodal Knowledge Graphs for Document Understanding"
date:           2027-11-3 00:01:00 +0800
selected:       false
pub:            "International Conference on Web Search and Data Mining (ICMD)"
# pub_pre:        "Submitted to "
# pub_post:       'Under review.'
# pub_last:       ' <span class="badge badge-pill badge-publication badge-success">Spotlight</span>'
pub_date:       "2027"

abstract: >-
  In this work, we propose a Hierarchical Multimodal Graph RAG (HMG-RAG) with two core designs: hierarchical knowledge graph construction and hierarchical query-aware knowledge retrieval. HMG-RAG constructs a hierarchical multimodal graph by first linking fine-grained elements (named entities, images, tables, and equations) based on semantic relatedness, and then aggregating them layer by layer into paragraphs, sections, and higher document units. For retrieval, HMG-RAG retrieves nodes from all hierarchical levels and selects the most relevant knowledge based on their joint semantic-and-structural scores. Different levels naturally suit different query intents, with higher levels for summarization and lower levels for precise QA. Experiments on five datasets show that HMG-RAG achieves strong overall performance, delivering an average accuracy improvement of about 9.02\% over state-of-the-art MRAG baselines, with the largest gain reaching 16.0\%.

cover:          /assets/images/covers/icdm-hmgrag.png
authors:
  - Xinyu Ning
  - Mingxuan Yang
  - Xinyu Yuan
  - Qiange Wang
  - Yanfeng Zhang
  - Xin Ai
  - "<b style='font-weight:900;color:#000;'>Zhenbo Fu</b>"
  - Guodong Wang
links:
  Paper: 
  Code: 
---