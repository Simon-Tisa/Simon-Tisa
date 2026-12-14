[Zhongguo Cai](https://github.com/Simon-Tisa) / Research note 02

# Can a model trace vessels without recognizing the dataset?

**Research member** · DI-KAN · Retinal vessel segmentation

Images from different collections can vary in resolution and appearance. A model can pick up clues about where a photograph came from, even when its task is to trace the vessels.

<img src="../assets/dikan.svg" width="640" alt="DRIVE, HRF and CHASE_DB1 feed a shared retinal segmentation model.">

*Schematic of the three training domains. The vessel pattern is illustrative.*

### What I tested

I brought DRIVE, HRF and CHASE_DB1 into a common input pipeline. Our team used a U-Net with a Kolmogorov–Arnold network (KAN) at its bottleneck. A second branch tried to identify the dataset. Reversing its gradient encouraged the shared features to reveal less about the source.

I compared training with that branch switched off against several strengths of the adversarial signal, keeping the training budget fixed.

### What would convince me?

Joint training lets the model see examples from all three datasets. To test transfer to an unfamiliar source, I would leave one dataset out entirely, evaluate on it, then repeat with each dataset held out.

[Related course experiment · U-KAN and attention](https://github.com/Simon-Tisa/AI_CourseWork#validation-results) · [Previous note · Fetal monitoring](ctg.md)
