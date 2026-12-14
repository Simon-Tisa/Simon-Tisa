[Zhongguo Cai](https://github.com/Simon-Tisa) / Research note 01

# Fetal monitoring across two time scales

**Project lead** · Cardiotocography (CTG) · Physiological time series

A short dip in fetal heart rate looks very different when you can see the surrounding baseline. How can a model keep both the shape of that dip and the longer trend?

<img src="../assets/ctg.svg" width="640" alt="Synthetic traces of fetal heart rate and uterine activity. A shaded window isolates a short change in the heart rate.">

*Illustration only. The upper trace represents fetal heart rate (FHR), the lower trace uterine activity (TOCO). Both are synthetic.*

### What I built

I led our team’s work on preparing the paired signals, handling missing values, normalizing sliding windows and slicing overlapping segments. I designed two paths through the model. A Transformer tracked the baseline and located events over a longer interval. A multiscale convolutional network captured local changes. We combined both views to classify fetal status.

### How we checked it

We scored the timing of events with Dice overlap and evaluated the final classification separately. With uneven class sizes, overall accuracy can hide missed cases. We tracked sensitivity, specificity, G-mean and F1 so we could see where the classifier struggled.

[Next note · DI-KAN and dataset shift →](dikan.md)
