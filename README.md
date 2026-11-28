<h1 align="center">Noah Lorch</h1>

<p align="center">
  <b>Biomedical AI · Computer Vision · Medical Imaging</b><br/>
  MSc Biomedical Engineering · TU Berlin
</p>

<p align="center">
  <a href="https://linkedin.com/in/noah-lorch"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://doi.org/10.5281/zenodo.22704988"><img src="https://img.shields.io/badge/Thesis_code-Zenodo-1682D4?style=flat-square&logo=doi&logoColor=white" alt="Thesis code on Zenodo"/></a>
  <a href="https://doi.org/10.5281/zenodo.22704688"><img src="https://img.shields.io/badge/Models_%26_data-Zenodo-1682D4?style=flat-square&logo=doi&logoColor=white" alt="Models and data on Zenodo"/></a>
</p>

<br/>

I build deep learning pipelines for medical imaging. My focus is robustness: what a model does when the image in front of it is noisier, blurrier or more compressed than the ones it was trained on.

For my MSc thesis, in cooperation with the Physikalisch-Technische Bundesanstalt (PTB), I measured how five kinds of image quality degradation change the predictions of mammography classifiers, across 20,000 DICOM images and three architectures.

<br/>

## Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/noah-ml/mammo-iq-metrics">mammo-iq-metrics</a></h3>
      <p>Image quality metrics and degradation pipeline behind my thesis. Noise, motion blur, contrast, JPEG 2000 and resolution loss at six calibrated severities each, measured on fixed ROIs.</p>
      <p>
        <code>20k DICOMs</code> <code>31 variants / image</code> <code>9 models</code><br/>
        Results reproduce from the released predictions, no GPU needed.
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/noah-ml/mammo-convnext-birads45">mammo-convnext-birads45</a></h3>
      <p>ConvNeXt-Tiny classifier for suspicious findings (BI-RADS 4+5 vs. 1–3) on VinDr-Mammo, with two-phase fine-tuning and class-imbalance handling.</p>
      <p>
        <code>AUC 0.84</code> <code>Spec. 0.92</code> <code>1024×384 input</code><br/>
        Official test split, 4,000 images at 5% prevalence.
      </p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <b>6-DOF robotic arm</b> &nbsp;·&nbsp; ROS 2 and YOLO-based object detection for autonomous grasping.
    </td>
  </tr>
</table>

<br/>

## Stack

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py%2Cpytorch%2Ctensorflow%2Csklearn%2Copencv%2Cdocker%2Clinux%2Cgit%2Cros%2Clatex&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=py%2Cpytorch%2Ctensorflow%2Csklearn%2Copencv%2Cdocker%2Clinux%2Cgit%2Cros%2Clatex&theme=light" />
    <img src="https://skillicons.dev/icons?i=py%2Cpytorch%2Ctensorflow%2Csklearn%2Copencv%2Cdocker%2Clinux%2Cgit%2Cros%2Clatex&theme=dark" alt="Python, PyTorch, TensorFlow, scikit-learn, OpenCV, Docker, Linux, Git, ROS, LaTeX" />
  </picture>
</p>

**Also:** Weights & Biases · Hydra · pydicom · scikit-image · SLURM / HPC · SQL

**Domain:** medical imaging · DICOM · mammography · image quality assessment · model robustness and calibration
