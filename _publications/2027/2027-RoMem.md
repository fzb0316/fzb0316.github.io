---
title:          "RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems"
date:           2027-12-1 00:01:00 +0800
selected:       false
pub:            "The Forty-First AAAI Conference on Artificial Intelligence (AAAI)"
# pub_pre:        "Submitted to "
# pub_post:       'Under review.'
# pub_last:       ' <span class="badge badge-pill badge-publication badge-success">Spotlight</span>'
pub_date:       "2027"

abstract: >-
  We propose RoMem, a role-owned memory framework that aligns memory organization with this collaborative generation process. RoMem stores agent-produced records in owner-specific raw memory pools, represents collaboration traces with a SegmentGraph, and evolves recurring patterns into private, pairwise, and subteam insights. During retrieval, complete raw records remain directly accessible only to their owners, while graph-hop retrieval exposes controlled graph views and scoped insights for role-aware memory augmentation. Experiments on MARBLE/MultiAgentBench and G-Memory show that RoMem achieves the highest overall average score of 67.94, outperforming the strongest baseline by 5.69 points. Across nine framework-task settings under AutoGen, DyLAN, and MacNet, RoMem obtains the best result in eight cases while maintaining favorable runtime-token trade-offs. These results suggest that MAS memory should preserve record ownership, collaboration structure, and evidence-grounded reusable experience.

cover:          /assets/images/covers/aaai-romem.png
authors:
  - Yuanyuan Liu
  - "<b style='font-weight:900;color:#000;'>Zhenbo Fu</b>"
  - Chaoyi Chen
  - Qiange Wang
  - Yanfeng Zhang
links:
  Paper: 
  Code: 
---