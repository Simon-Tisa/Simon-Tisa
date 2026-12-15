<picture>
  <source media="(max-width: 700px)" srcset="assets/profile-mobile.svg">
  <img src="assets/profile-banner.svg" width="100%" alt="Zhongguo Cai (Simon) · Machine learning for health">
</picture>

I’m **Zhongguo Cai (Simon)**, an Electronic Information Engineering undergraduate at **Jinan University**. I study how well models for medical images and physiological signals generalize across datasets.

## Featured project · PulseTrust

**[Try the demo](https://simon-tisa.github.io/PulseTrust/#test)** · [Watch the film (1:37)](https://simon-tisa.github.io/PulseTrust/film/) · [View the code](https://github.com/Simon-Tisa/PulseTrust)

[![Two watches show 61 bpm. Which reading would you trust? Open the PulseTrust demo.](https://raw.githubusercontent.com/Simon-Tisa/PulseTrust/main/media/cover.jpg)](https://simon-tisa.github.io/PulseTrust/#test)

I built PulseTrust to compare wrist heart-rate estimates with chest ECG recordings. Across 15 riders, the updated algorithm reduced mean absolute error by **38.8%**. Under the [same simulated alert rule](https://simon-tisa.github.io/PulseTrust/?sample=cycling#report), missed episodes rose **from 25 to 27**.

*The replay uses [PPG-DaLiA recordings](https://github.com/Simon-Tisa/PulseTrust/tree/main/research). The [sample archive](https://simon-tisa.github.io/PulseTrust/#archive) uses synthetic records.*

## Featured publication

**[A review of Kolmogorov–Arnold networks for medical image analysis](https://doi.org/10.1016/j.compmedimag.2026.102827)**  
Co-first author · *Computerized Medical Imaging and Graphics*, 2026 · [Companion repository](https://github.com/Simon-Tisa/KAN-Medical-Imaging-Review)

When a model performs better, how much of the gain comes from the KAN itself? We graded **138 studies** by how well their experiments isolated that contribution. I built an [interactive atlas](https://simon-tisa.github.io/KAN-Medical-Imaging-Review/) so readers can inspect the evidence behind each grade.

<a href="https://simon-tisa.github.io/KAN-Medical-Imaging-Review/">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="assets/evidence-mobile-dark.svg">
    <source media="(max-width: 700px)" srcset="assets/evidence-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/evidence-dark.svg">
    <img src="assets/evidence.svg" width="100%" alt="Explore the KAN Evidence Atlas. Evidence for the KAN component across 138 studies: 0 strong, 48 moderate, 46 weak or confounded, 44 insufficient.">
  </picture>
</a>

## Selected research

<a href="https://github.com/Simon-Tisa/Simon-Tisa/blob/main/research/ctg.md"><img width="49%" src="assets/ctg.svg" alt="Fetal monitoring · Team lead · Read how we combined short changes in heart rate with longer trends."></a>
<a href="https://github.com/Simon-Tisa/Simon-Tisa/blob/main/research/dikan.md"><img width="49%" src="assets/dikan.svg" alt="DI-KAN · Research member · Read how I tested domain alignment for retinal vessel segmentation."></a>

**[Fetal monitoring](https://github.com/Simon-Tisa/Simon-Tisa/blob/main/research/ctg.md)** · I led a team building a model that combines short changes in fetal heart rate with longer trends to classify fetal status.

**[DI-KAN](https://github.com/Simon-Tisa/Simon-Tisa/blob/main/research/dikan.md)** · I tested whether domain-adversarial training could help our retinal vessel segmentation model learn across DRIVE, HRF and CHASE_DB1.

**[U-KAN](https://github.com/Simon-Tisa/AI_CourseWork)** · Our team reproduced U-KAN for a course project. I added an attention module and led our [review of the results](https://github.com/Simon-Tisa/AI_CourseWork#validation-results). With the same seed and training budget, attention lowered validation Dice on both datasets. [See the error maps →](https://github.com/Simon-Tisa/AI_CourseWork#prediction-gallery)

**Broad learning** · I explored lightweight models for biomedical data and built a vision module to classify contaminants on solar panels for a cleaning robot.

## Foxconn internship · 2026

**Manufacturing ML** · I rebuilt a system that recommends injection molding parameters for new molds. I used leave-one-mold-out validation to compare learned models, engineering rules and statistical baselines.

**AI applications** · I led a team building four agents that answer questions and generate reports with citations to customer visit records. I also worked on a marketing knowledge base and a meeting assistant that illustrates minutes with video frames.

*Industry code and data remain private.*

## More projects

| Project | A question you can explore |
| :--- | :--- |
| **[PulseTrust](https://github.com/Simon-Tisa/PulseTrust)** | [Would you ship the update?](https://simon-tisa.github.io/PulseTrust/case/) One rider’s alert came two seconds late. Move the signal quality cutoff to see how it changes missed alerts and false alarms across all 15 riders. |
| **[NIPT timing and risk](https://github.com/Simon-Tisa/CUMCM-2025-NIPT)** | [When can 31/32 beat 9/9?](https://github.com/Simon-Tisa/CUMCM-2025-NIPT#comparing-two-thresholds) I led our team to a **National First Prize** in the 2025 China Undergraduate Mathematical Contest in Modeling. My Python companion reproduces the fitted curves and compares two timing scores. |
| **[Speech recognition](https://github.com/Simon-Tisa/Digital-Signal-Processing-Course-Design)** | [How many test voices were new?](https://github.com/Simon-Tisa/Digital-Signal-Processing-Course-Design#how-to-interpret-this-score) I trained an MFCC-based classifier for six commands, then audited speaker overlap and added a speaker-independent split. |
| **[Image Brief Agent](https://github.com/Simon-Tisa/image-brief-agent)** | [What should the agent ask before drawing?](https://github.com/Simon-Tisa/image-brief-agent#what-changes-after-review) I built a Streamlit app that lets users check assumptions, edit a brief and assess the generated image. |

## Learning together

As vice president and software lead of Jinan University’s Huawei Smart Base student club, I helped build a shared machine learning repository with study notes, tutorials and project examples for club members.
