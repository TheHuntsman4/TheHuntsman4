<!--
  Still to fill in (hidden until then):
    - LinkedIn badge (needs LinkedIn URL)
    - ASMUS paper code link, US-multiGradICON and TiffinBox repo links
    - "Off Duty: The Hangar" section (hobby fields) - commented out below
    - "Now Playing" section (YouTube video ID; song title/artist in assets/now-playing.svg) - commented out below
-->

<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Aniketh Vijesh, Deep Learning Researcher, Medical AI" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=FF7A1A&center=true&vCenter=true&width=760&lines=Deep+learning+researcher+%40+MAITRI-Labs%2C+Amrita;3D+medical+imaging%3A+cardiac+CT%2C+CMR%2C+ultrasound;Two+MICCAI+2026+workshop+papers+%28STACOM%2C+ASMUS%29;Contributor+%40+MONAI+Ultrasound+Working+Group;Off+duty%3A+Gunpla%2C+Armored+Core%2C+Monster+Hunter" alt="Typing intro" />
</p>

<p align="center">
  <a href="https://obsidiandigitalgarden-ivory.vercel.app/"><img src="https://img.shields.io/badge/Blog-Digital_Garden-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white" alt="Blog" /></a>
  <a href="mailto:anikethvij464@gmail.com"><img src="https://img.shields.io/badge/Email-Say_hi-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://arxiv.org/abs/2609.17068"><img src="https://img.shields.io/badge/arXiv-2609.17068-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white" alt="arXiv" /></a>
  <img src="https://komarev.com/ghpvc/?username=TheHuntsman4&style=for-the-badge&color=FF7A1A&label=PROFILE+VIEWS" alt="Profile views" />
</p>

---

## 👋 Hey, I'm Aniketh

I'm a deep learning researcher at **MAITRI-Labs, Amrita Vishwa Vidyapeetham**, working with clinicians at **Amrita Hospital, Kochi**. I build models for 3D medical image analysis (segmentation, registration and disease grading) across cardiac CT, cardiovascular MR and ultrasound.

What I care about most is evaluation that holds up in the clinic: out-of-distribution robustness, class imbalance, and patient-level metrics.

📝 What I'm working on right now goes on my **[blog](https://obsidiandigitalgarden-ivory.vercel.app/)**.

```python
class Aniketh:
    role        = "Deep Learning Researcher @ MAITRI-Labs, Amrita Vishwa Vidyapeetham"
    clinic      = "Amrita Hospital, Kochi"
    research    = ["3D segmentation", "deformable registration", "disease grading"]
    modalities  = ["cardiac CT", "cardiovascular MR", "ultrasound"]
    cares_about = ["OOD robustness", "class imbalance", "patient-level metrics"]
    currently   = "liver ultrasound steatosis + fibrosis grading (~2 x 1,400 patients)"
    open_source = ["MONAI Ultrasound Working Group", "amFOSS"]
    off_duty    = ["Gunpla", "Armored Core", "Monster Hunter"]
```

---

## 🔬 Research Highlights

- 🫀 **Segmentation on hospitals the model never saw.** Benchmarked four segmentation architectures and two self-supervised pretraining schemes (MAE, JEPA) across three congenital heart disease cohorts. nnU-Net dropped from **0.77 → 0.51 Dice** on an unseen cohort; SwinUNETR held **0.67**. *(STACOM 2026)*
- 🔊 **CT/MR → ultrasound registration with a foundation model.** Adapted multiGradICON with a global-to-local pipeline; kidney target registration error went from **4.92 → 2.07 mm** against the strongest baseline. *(ASMUS 2026)*
- 🧠 **One model, many ultrasound tasks.** Task-adaptive multi-task learning for the FMC-UIA challenge at IEEE ISBI 2026: **7th place globally**.
- 🩺 **Now:** patient-level steatosis and fibrosis grading from liver ultrasound on two cohorts of ~1,400 patients each, under severe class imbalance.

---

## 📄 Publications

| | Paper | Venue |
|:-:|---|---|
| 🫀 | **Beyond In-Distribution Metrics: A Systematic Out-of-Distribution Evaluation of Congenital Heart Disease Segmentation** | STACOM @ MICCAI 2026, Strasbourg · [arXiv](https://arxiv.org/abs/2609.17068) |
| 🔊 | **Anatomy-Guided Cross-Modal Transfer of Pretrained Models for CT/MR–Ultrasound Registration** | ASMUS @ MICCAI 2026, Strasbourg |
| 🧠 | **Towards a Generalist Ultrasound via Task-Adaptive Multi-Task Learning** | FMC-UIA Challenge, IEEE ISBI 2026 · 🏅 7th place |
| 🩸 | **A Systematic Review of Pre-Trained Models for C-NMC Leukemia Classification Using Deep Learning** | EasyChair Preprint, 2024 · [DOI](https://doi.org/10.29007/6rfl) |

---

## 🛠️ Projects

<table>
<tr>
<td width="50%" valign="top">

### 🔊 US-multiGradICON
CT/MR → ultrasound registration. Global-to-local adaptation of the pretrained multiGradICON model, plus a MONAI-based benchmark for reproducible evaluation of pretrained registration models.

`PyTorch` `MONAI` `ITK`

</td>
<td width="50%" valign="top">

### 🫀 VR-Heart
Two-stage pipeline that segments cardiac chambers and great vessels from CT and turns them into patient-specific 3D models for congenital heart disease surgical planning. Invention disclosure prepared.

`PyTorch Lightning` `MONAI` `W&B`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🦷 [Klepio](https://github.com/TheHuntsman4/Klepio)
Open-source AI dental diagnosis platform. Lead developer and maintainer of the web app and the ML pipeline; curated a new dataset and trained classical and deep models on it.

`scikit-learn` `TensorFlow` `React` `FastAPI`

</td>
<td width="50%" valign="top">

### 📦 TiffinBox
A Distrobox container manager. 🏆 Won FOSSHacks 2025 (FOSS United) with Team Lemonade, recognised for utility, design and technical depth.

`Linux` `Containers` `Open Source`

</td>
</tr>
</table>

---

## 🌐 Open Source & Community

- **MONAI Ultrasound Working Group:** working with researchers and engineers from NVIDIA and academic labs on ultrasound support in MONAI, mainly ultrasound registration (USRegistrator) and dataset-specific teaching material.
- **amFOSS:** core member and mentor since 2022; led the 2024 recruitment drive and its selection pipeline for 500+ applicants.
- **Tech4Good Lab, UC Santa Cruz:** summer research intern (2025) on simulating social environments with agentic AI.

---

## ⚙️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,js,pytorch,tensorflow,react,nextjs,tailwind,fastapi,linux,git,vercel&theme=dark" alt="Tech stack icons" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MONAI-0B0F14?style=flat-square&labelColor=0B0F14&color=FF7A1A" />
  <img src="https://img.shields.io/badge/PyTorch_Lightning-792EE5?style=flat-square&logo=lightning&logoColor=white" />
  <img src="https://img.shields.io/badge/nnU--Net-0B0F14?style=flat-square&color=2DD4BF" />
  <img src="https://img.shields.io/badge/ITK-0B0F14?style=flat-square&color=FF7A1A" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Weights_&_Biases-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black" />
  <img src="https://img.shields.io/badge/Hydra-0B0F14?style=flat-square&color=2DD4BF" />
  <img src="https://img.shields.io/badge/SLURM-0B0F14?style=flat-square&color=FF7A1A" />
</p>

---

<!-- Hidden until placeholders are filled in
## 🎮 Off Duty: The Hangar

<table>
<tr>
<td valign="top">

```text
[ HANGAR LOG ]
GUNPLA
------------------------
ON THE BENCH  YOUR_KIT
GRADE         HG/RG/MG
FAVOURITE     YOUR_FAV
BACKLOG       too many
```

</td>
<td valign="top">

```text
[ OPERATOR FILE ]
ARMORED CORE
------------------------
CALLSIGN      ANIKETH
AC NAME       YOUR_AC
BUILD         YOUR_BUILD
STATUS        SORTIE OK
```

</td>
<td valign="top">

```text
[ HUNTER CARD ]
MONSTER HUNTER
------------------------
HUNTER        Aniketh
MAIN WEAPON   YOUR_WEAPON
PALICO        YOUR_PALICO
NEMESIS       YOUR_NEMESIS
```

</td>
</tr>
</table>

---

## 🎧 Now Playing

<p align="center">
  <a href="https://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID">
    <img src="https://img.youtube.com/vi/YOUTUBE_VIDEO_ID/hqdefault.jpg" height="200" alt="Video thumbnail" />
  </a>
  <a href="https://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID">
    <img src="./assets/now-playing.svg" height="200" alt="Now playing, click to open on YouTube" />
  </a>
</p>

-->

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=TheHuntsman4&show_icons=true&hide_border=true&bg_color=0B0F14&title_color=FF7A1A&icon_color=2DD4BF&text_color=E5E7EB&rank_icon=github" height="170" alt="GitHub stats" />
  <img src="https://streak-stats.demolab.com?user=TheHuntsman4&hide_border=true&background=0B0F14&ring=FF7A1A&fire=FF7A1A&currStreakLabel=FF7A1A&sideLabels=E5E7EB&currStreakNum=E5E7EB&sideNums=E5E7EB&dates=9CA3AF" height="170" alt="GitHub streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=TheHuntsman4&bg_color=0B0F14&color=E5E7EB&line=FF7A1A&point=2DD4BF&area=true&area_color=FF7A1A&hide_border=true" width="100%" alt="Contribution graph" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TheHuntsman4/TheHuntsman4/output/github-snake-dark.svg" />
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/TheHuntsman4/TheHuntsman4/output/github-snake.svg" />
  </picture>
</p>

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B0F14,100:FF7A1A&height=120&section=footer" width="100%" alt="" />
</p>
