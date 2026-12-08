---
title: "Shiyu Jin | Senior Robotics & AI Researcher"
description: "Shiyu Jin is a Senior Researcher at Baidu Research (Sunnyvale, CA) and UC Berkeley Ph.D. specializing in Embodied AI, Robot Learning, Multimodal LLMs, and Robotic Manipulation."
draft: false
---

<section id="about" class="section-block bio-lead">

I am a **Senior Researcher** at [Baidu Research](http://research.baidu.com/) in Sunnyvale, California. My research lies at the intersection of **robot learning, embodied AI, and dexterous robotic manipulation**, focusing on bridging **multimodal foundation models (VLMs/LLMs)**, **reinforcement learning**, and **physics-informed spatial representations** so robots can reason, adapt, and interact reliably in unstructured real-world environments.

I received my Ph.D. (2021) and M.S. (2018) in Mechanical Engineering from the [University of California, Berkeley](https://www.berkeley.edu/), advised by [Prof. Masayoshi Tomizuka](https://msc.berkeley.edu/people/tomizuka.html) in the Mechanical Systems Control (MSC) Lab. Across academia and industry—including prior research roles and internships at [Google X](https://x.company/) / [Intrinsic](https://www.intrinsic.ai/), [Mitsubishi Electric Research Laboratories (MERL)](https://www.merl.com/), and [FANUC](https://www.fanucamerica.com/)—I have built learning and control algorithms spanning foundation-model-driven grasping, contact-rich precision assembly, deformable linear object manipulation, and autonomous heavy machinery.

</section>

<section id="experience" class="profile-grid">
  <div class="info-card">
    <h2 class="info-card-title"><i class="fas fa-briefcase" aria-hidden="true"></i> Research &amp; Industry Experience</h2>
    <ul class="timeline-list">
      <li class="timeline-item">
        <div class="timeline-role">Senior Researcher</div>
        <div class="timeline-org">Baidu Research (Robotics &amp; Autonomous Driving Lab)</div>
        <div class="timeline-meta">Sunnyvale, CA &middot; Multimodal LLMs, RL &amp; Autonomous Manipulation</div>
      </li>
      <li class="timeline-item">
        <div class="timeline-role">Prior Industry Robotics Research</div>
        <div class="timeline-org">Google X / Intrinsic &middot; MERL &middot; FANUC</div>
        <div class="timeline-meta">Industrial Assembly, Deformable Manipulation &amp; Robot Learning</div>
      </li>
      <li class="timeline-item">
        <div class="timeline-role">Graduate Student Researcher</div>
        <div class="timeline-org">UC Berkeley &middot; Mechanical Systems Control (MSC) Lab</div>
        <div class="timeline-meta">Berkeley, CA &middot; Advisor: Prof. Masayoshi Tomizuka</div>
      </li>
    </ul>
  </div>

  <div class="info-card">
    <h2 class="info-card-title"><i class="fas fa-graduation-cap" aria-hidden="true"></i> Education</h2>
    <ul class="timeline-list">
      <li class="timeline-item">
        <div class="timeline-role">Ph.D. in Mechanical Engineering</div>
        <div class="timeline-org">University of California, Berkeley</div>
        <div class="timeline-meta">Dec 2021 &middot; Advisor: Prof. Masayoshi Tomizuka</div>
      </li>
      <li class="timeline-item">
        <div class="timeline-role">M.S. in Mechanical Engineering</div>
        <div class="timeline-org">University of California, Berkeley</div>
        <div class="timeline-meta">May 2018</div>
      </li>
      <li class="timeline-item">
        <div class="timeline-role">B.Sc. in Vehicle Engineering</div>
        <div class="timeline-org">Beijing Institute of Technology</div>
        <div class="timeline-meta">Jun 2016 &middot; Beijing, China</div>
      </li>
    </ul>
  </div>
</section>

<section id="publications" class="section-block">
  <div class="pub-header-wrap">
    <h2 class="section-heading">Publications &amp; Research</h2>
    <div class="pub-filters" role="toolbar" aria-label="Filter publications by topic">
      <button type="button" class="pub-filter-btn active" data-filter="all" aria-pressed="true">All (15)</button>
      <button type="button" class="pub-filter-btn" data-filter="selected" aria-pressed="false">Selected</button>
      <button type="button" class="pub-filter-btn" data-filter="vlm" aria-pressed="false">Foundation Models &amp; 3D</button>
      <button type="button" class="pub-filter-btn" data-filter="rl" aria-pressed="false">RL &amp; Autonomous Systems</button>
      <button type="button" class="pub-filter-btn" data-filter="manipulation" aria-pressed="false">Deformable &amp; Assembly</button>
    </div>
  </div>

  <div class="pub-list">

{{< pub
  img="/images/reasoning_grasping.png"
  fit="contain"
  title="Reasoning Grasping via Multimodal Large Language Model"
  authors="**Shiyu Jin**, Jinxuan Xu, Yutian Lei, Liangjun Zhang"
  venue="CoRL 2024"
  category="vlm"
  featured="true"
  paper="https://arxiv.org/pdf/2402.06798.pdf"
  website="https://reasoning-grasping.github.io/"
>}}
End-to-end multimodal LLM framework and benchmark enabling object- and part-level robotic grasping from implicit human instructions and world knowledge.
{{< /pub >}}

{{< pub
  img="/images/rt_grasp.png"
  fit="contain"
  title="RT-Grasp: Reasoning Tuning Robotic Grasping via Multi-modal Large Language Model"
  authors="Jinxuan Xu, **Shiyu Jin**, Yutian Lei, Yuqian Zhang, Liangjun Zhang"
  venue="IROS 2024"
  venue_note="Also presented at CoRL 2023 Workshop"
  category="vlm"
  featured="true"
  paper="https://arxiv.org/pdf/2411.05212.pdf"
  website="https://sites.google.com/view/rt-grasp"
>}}
Reasoning-tuning methodology adapting multimodal LLMs to bridge semantic chain-of-thought reasoning with precise numerical grasp pose prediction.
{{< /pub >}}

{{< pub
  img="/images/vihe_combined.gif"
  fit="cover"
  title="VIHE: Virtual In-Hand Eye Transformer for 3D Robotic Manipulation"
  authors="Weiyao Wang, Yutian Lei, **Shiyu Jin**, Gregory D. Hager, Liangjun Zhang"
  venue="IROS 2024"
  venue_note="Also presented at CoRL 2023 Workshop"
  category="vlm"
  featured="true"
  paper="https://arxiv.org/pdf/2403.11461.pdf"
  website="https://vihe-3d.github.io/"
>}}
Action-aware virtual in-hand view rendering with 3D Transformers for high-precision 6-DoF robotic manipulation tasks.
{{< /pub >}}

{{< pub
  img="/images/RL_llm.png"
  fit="contain"
  title="RLingua: Improving Reinforcement Learning Sample Efficiency in Robotic Manipulations with Large Language Models"
  authors="Liangliang Chen, Yutian Lei, **Shiyu Jin**, Ying Zhang, Liangjun Zhang"
  venue="IEEE RA-L 2024"
  category="vlm rl"
  featured="true"
  paper="https://arxiv.org/pdf/2403.06420.pdf"
  website="https://rlingua.github.io/"
>}}
Extracts rule-based controller priors from LLMs via prompt engineering to dramatically accelerate reinforcement learning sample efficiency in manipulation.
{{< /pub >}}

{{< pub
  img="/images/water_scooping.gif"
  fit="contain"
  title="GOATS: Goal Sampling Adaptation for Scooping with Curriculum Reinforcement Learning"
  authors="Yaru Niu, **Shiyu Jin**, Zeqing Zhang, Jiacheng Zhu, Ding Zhao, Liangjun Zhang"
  venue="IROS 2023"
  category="rl"
  paper="https://arxiv.org/pdf/2303.05193.pdf"
  website="https://sites.google.com/view/goatscooping"
>}}
Adaptive curriculum goal-sampling strategy improving RL generalization across complex deformable and fluid-material scooping dynamics.
{{< /pub >}}

{{< pub
  img="/images/rigid_excavation.png"
  fit="contain"
  title="Robotic Excavation of Rigid Objects using Offline Reinforcement Learning"
  authors="**Shiyu Jin**, Zhixian Ye, Liangjun Zhang"
  venue="arXiv 2023"
  category="rl"
  paper="https://arxiv.org/pdf/2303.16427.pdf"
>}}
Offline RL framework learning robust rigid-object excavation policies from pre-collected interaction trajectories in cluttered granular media.
{{< /pub >}}

{{< pub
  img="/images/excavation_gif.gif"
  fit="cover"
  title="Autonomous Excavator System for Construction Earth Moving"
  authors="**Shiyu Jin**, Liuwang Kang, Yuan-Chih Peng, Zhenpeng He, Ruitao Song, Lingfeng Qian, Liangjun Zhang"
  venue="ISARC / ICRA & RSS Workshops 2023"
  category="rl"
  featured="true"
  paper="https://www.iaarc.org/publications/fulltext/07_ICRA_2023_Paper_42.pdf"
  video="https://www.youtube.com/watch?v=mMPLjP5OVNk"
>}}
Full-stack perception, planning, and control system deployed on full-scale autonomous excavators for continuous real-world earth-moving operations.
{{< /pub >}}

{{< pub
  img="/images/wheel_loader_simulation.gif"
  fit="cover"
  title="Autonomous Wheel Loader Simulation"
  authors="**Shiyu Jin**"
  venue="Simulation & Autonomy"
  category="rl"
>}}
Physics and granular-material interaction simulation platform for developing and evaluating autonomous wheel-loader loading policies.
{{< /pub >}}

{{< pub
  img="/images/cable_routing_ral22.png"
  fit="contain"
  title="Robotic Cable Routing with Spatial Representation"
  authors="**Shiyu Jin**, Wenzhao Lian, Changhao Wang, Masayoshi Tomizuka, Stefan Schaal"
  venue="IEEE RA-L 2022"
  category="manipulation"
  featured="true"
  paper="https://lianwenzhao.github.io/cable_routing.pdf"
  code="https://github.com/shiyujin0/cable_routing"
>}}
Hierarchical spatial representation integrating high-level path planning and low-level manipulation primitives for multi-fixture deformable cable routing.
{{< /pub >}}

{{< pub
  img="/images/ral22_gnn.gif"
  fit="cover"
  title="Offline-Online Learning of Deformation Model for Cable Manipulation with Graph Neural Networks"
  authors="Changhao Wang, Yuyou Zhang, Xiang Zhang, Zheng Wu, Xinghao Zhu, **Shiyu Jin**, Te Tang, Masayoshi Tomizuka"
  venue="IEEE RA-L 2022"
  category="manipulation"
  paper="https://arxiv.org/pdf/2203.15004.pdf"
  website="https://msc.berkeley.edu/research/deformable-GNN.html"
  code="https://github.com/ChanghaoWang/cable_manipulation_gnn"
>}}
Combines offline Graph Neural Network deformation pretraining with online residual adaptation for accurate real-time cable manipulation.
{{< /pub >}}

{{< pub
  img="/images/insert_primitive.gif"
  fit="cover"
  title="Learning Insertion Primitives with Hybrid Action Space for Robotic Assembly Tasks"
  authors="Xiang Zhang, **Shiyu Jin**, Changhao Wang, Xinghao Zhu, Masayoshi Tomizuka"
  venue="ICRA 2022"
  category="manipulation rl"
  featured="true"
  paper="https://arxiv.org/pdf/2110.12618.pdf"
  website="https://msc.berkeley.edu/research/insertion-primitives.html"
>}}
Discrete-continuous hybrid action reinforcement learning enabling reliable contact-rich precision assembly via parameterized insertion primitives.
{{< /pub >}}

{{< pub
  img="/images/bpomp.gif"
  fit="contain"
  title="BPOMP: A Bilevel Path Optimization Formulation for Motion Planning"
  authors="Changhao Wang, Hsien-Chung Lin, **Shiyu Jin**, Xinghao Zhu, Liting Sun, Masayoshi Tomizuka"
  venue="ACC 2022"
  category="manipulation"
  paper="https://ieeexplore.ieee.org/document/9867454"
  website="https://changhaowang.github.io/BPOMP/BPOMP.html"
>}}
Bilevel trajectory optimization formulation accelerating collision-free robot motion planning in constrained workspaces.
{{< /pub >}}

{{< pub
  img="/images/belt_drive_unit.gif"
  fit="contain"
  title="Trajectory Optimization for Manipulation of Deformable Objects: Assembly of Belt Drive Units"
  authors="**Shiyu Jin**, Diego Romeres, Arvind Ragunathan, Devesh K. Jha, Masayoshi Tomizuka"
  venue="ICRA 2021"
  category="manipulation"
  featured="true"
  paper="https://arxiv.org/pdf/2106.00898.pdf"
>}}
Model-based trajectory optimization under tension and geometric constraints for automated deformable belt-drive unit assembly.
{{< /pub >}}

{{< pub
  img="/images/contact_pose_id.png"
  fit="contain"
  title="Contact Pose Identification for Peg-in-Hole Assembly under Uncertainties"
  authors="**Shiyu Jin**, Xinghao Zhu, Changhao Wang, Masayoshi Tomizuka"
  venue="ACC 2021"
  category="manipulation"
  paper="https://arxiv.org/pdf/2101.12467.pdf"
>}}
Exploratory tilt-then-rotate force/torque sensing strategy paired with deep classification for precision peg-in-hole assembly under pose uncertainty.
{{< /pub >}}

{{< pub
  img="/images/sprrwls.gif"
  fit="contain"
  title="Robust Deformation Model Approximation for Robotic Cable Manipulation"
  authors="**Shiyu Jin***, Changhao Wang*, Masayoshi Tomizuka"
  venue="IROS 2019"
  venue_note="* Equal contribution"
  category="manipulation"
  paper="https://ieeexplore.ieee.org/abstract/document/8968157"
  website="https://changhaowang.github.io/IROS2019/SPRRWLS"
>}}
Outlier-robust online Jacobian approximation enabling closed-loop real-time shape servoing of deformable cables.
{{< /pub >}}

  </div>
</section>
