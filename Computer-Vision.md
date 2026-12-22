<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Vis%C3%A3o-Computacional">Português</a></p>

*Image formation, spatial representations and visual tasks*

## From physical scenes to pixels

An image is a sampled measurement of light after interaction with a scene, optics, a sensor and processing. A pixel array does not uniquely determine the physical scene. Illumination, viewpoint, exposure, motion and sensor noise can alter appearance without changing object identity. Color spaces encode channels for different purposes; a grayscale conversion discards chromatic information. Sampling and resampling can introduce aliasing when high spatial frequencies are not sufficiently filtered.

Image filtering can replace each interior pixel with the mean of its neighbors. Compare a flat patch with a sharp edge. Where does smoothing erase detail?

Classical image processing uses local filters, gradients, morphology, geometric transformations and descriptors. Convolutional filtering combines neighboring measurements with a kernel. Boundary conditions change results near borders. A linear smoothing filter can suppress noise but blur edges; gradient filters emphasize local changes and may amplify noise. A visual representation must be selected according to the task and expected transformations rather than an assumption of universal invariance.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/edge-detection.en.svg" alt="Coins, Sobel gradient, Canny edges and a morphological mask" width="720">
</p>

*Figure 1 — Sobel highlights intensity changes and Canny traces thin edges. The final mask comes from thresholding followed by opening and closing.* [Source](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/b8f591c3a27d21dcee2bdb953b605e2719f48c2f/08_image_analysis_classification/05_bordas_gradientes_morfologia.ipynb) · [Brooklyn Museum / scikit-image](https://scikit-image.org/docs/stable/api/skimage.data.html#skimage.data.coins).

## Task definitions and validation

Classification assigns an image-level category. Detection localizes and labels individual instances, typically with bounding boxes. Semantic segmentation labels pixels by class; instance segmentation distinguishes separate objects of the same class. The output determines which errors matter. A classifier cannot be judged as a detector merely because it predicts the correct image category.

Intersection over Union (IoU) measures overlap between predicted region A and reference region B for a nonempty union. Detection metrics additionally require matching predictions to references under defined class and overlap rules; average precision depends on the protocol. For segmentation, pixel accuracy can be dominated by background; report appropriate class-wise overlap metrics and define behavior for empty masks. Split by subject, device, video or scene when neighboring frames or images share identity. Augmentation should preserve the task's labels and be applied within the training process.

$$
IoU(A,B)=\frac{|A\cap B|}{|A\cup B|}
$$

**Where:**

- $IoU(A,B)$: intersection over union.
- $A$: predicted region.
- $B$: reference region.
- $A\cap B$: overlap of the regions.
- $A\cup B$: union of the regions, counting overlap once.
- $|\cdot|$: area or pixel count.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/segmentation-mask.en.svg" alt="Coin photograph alongside the binary mask" width="720">
</p>

*Figure 2 — Some background pixels survive thresholding and small-object removal. Evaluating this candidate mask requires an independent reference.* [Source](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/b8f591c3a27d21dcee2bdb953b605e2719f48c2f/08_image_analysis_classification/06_limiarizacao_segmentacao_contornos.ipynb) · [Brooklyn Museum / scikit-image](https://scikit-image.org/docs/stable/api/skimage.data.html#skimage.data.coins).

## Worked example: overlap

Suppose a synthetic reference mask contains 80 pixels, a prediction contains 100 pixels, and their intersection contains 60 pixels. Their union contains 120 pixels, so IoU=0.5. The Dice coefficient is 2×60/(80+100)≈0.667. Both describe overlap rather than clinical or operational usefulness; two errors with the same overlap can differ in their location and consequences. The annotation protocol and inter-annotator variability matter as much as the scoring formula. If both masks are empty, IoU is undefined by the ratio because its denominator is zero. One explicit reporting convention is to count these cases separately and exclude them from the overlap mean, stating its denominator. If only one mask is empty, IoU is zero.

## Keep related images together

A video yields 600 consecutive frames of one object. A random frame split can put nearly identical views in training and evaluation. Assign videos or objects to partitions before cropping and augmentation. Report how many independent objects were tested alongside the frame count.

Continue with [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation).

## Related articles

- [Deep Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Deep-Learning)
- [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation)
- [Ethics, Privacy and Reproducibility](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Scientific-Responsibility)

## Study materials

- **Technical guide** · [16_avaliacao_etica_reproducibilidade.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/08_image_analysis_classification/reference_materials/16_avaliacao_etica_reproducibilidade.pdf)
- **Practice notebook** · [16_avaliacao_etica_reproducibilidade.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/08_image_analysis_classification/16_avaliacao_etica_reproducibilidade.ipynb)

## References

- Szeliski, R. (2022). *Computer Vision: Algorithms and Applications*. 2nd ed. Springer. [DOI](https://doi.org/10.1007/978-3-030-34372-9)
- Prince, S. J. D. (2023). *Understanding Deep Learning*. MIT Press. [mitpress.mit.edu](https://mitpress.mit.edu/9780262048644/understanding-deep-learning/)

[↑ Back to top](#wiki-top)
