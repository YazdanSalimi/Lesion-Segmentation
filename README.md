<div align="center">

# 🎯 Lesion-Segmentation

**Deep-learning lesion segmentation for CT, PET/CT and SPECT**

[![nnU-Net](https://img.shields.io/badge/built%20with-nnU--Net%20v2-1f6feb)](https://github.com/MIC-DKFZ/nnUNet)
[![Python](https://img.shields.io/badge/python-3.9%2B-3776ab?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-GPU-ee4c2c?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

[Models](#-trained-models) · [Install](#-installation) · [Usage](#-usage) · [Contact](#-contact)

</div>

---

Trained [nnU-Net](https://github.com/MIC-DKFZ/nnUNet) models for automated lesion segmentation on **CT**,
**PET**, **PET/CT** and **SPECT** images, from head and neck and lung cancer to pan-cancer FDG and PSMA PET.

- 🧠 **PET, CT or both:** PET-only and PET/CT models where available.
- 🌍 **Multi-centre:** the pan-cancer FDG models were trained on a large multi-centre dataset of various malignancies.
- ⚡ **Fast inference:** use the [Organ-Segmentation](https://github.com/YazdanSalimi/Organ-Segmentation) tools or plain nnU-Net.

> [!NOTE]
> Input images must be NIfTI (`.nii.gz`). PET models expect **body-weight SUV** images; CT inputs are in **HU**.

> [!TIP]
> If PET and CT are misaligned by breathing, use the **PET-only** model; with good alignment, the **PET/CT** model is
> more accurate. You can check for misalignment automatically with
> [PETCT-RMA-Detection](https://github.com/YazdanSalimi/PETCT-RMA-Detection).

## 📦 Trained models

<div align="center">

[![Download all lesion models](https://img.shields.io/badge/⬇%20Download-all%20lesion%20models-1f6feb?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/drive/folders/1MV-84HTqfpNt21gMYm0bObfhVhKGLxTt?usp=sharing)

</div>

| Modality | Models |
|---|---|
| 🩻 **CT** · [all](https://drive.google.com/drive/folders/1pEerYhdErVI1IAawpVVfTGWEhUo8n0ZR?usp=sharing) | [Head & neck cancer](https://drive.google.com/drive/folders/1dXC-oI6Xd3ZWtuGI2bJqqv3NosLqifMg?usp=sharing) · [Lung cancer](https://drive.google.com/drive/folders/12UYlIFNP6K9yhjuWQgeKspBuucqVuBW2?usp=sharing) |
| ☢️ **PET** · [all](https://drive.google.com/drive/folders/1FhzvfQOR054zN4LSy_e4zju9lLO0W266?usp=sharing) | ¹⁸F-FDG pan-cancer: [PET](https://drive.google.com/drive/folders/1gkMOKV1VTxC_FyE70HoSohkxCUoMgBYO?usp=sharing) · [PET/CT](https://drive.google.com/drive/folders/1mjFVcjny1UlWMa9oNsgKlbOlIGxCXKwh?usp=sharing)<br>⁶⁸Ga-PSMA: [PET](https://drive.google.com/drive/folders/1hgCUGIzHQyInf3pUnjpyzuc_eEf8qGn6?usp=sharing) · [PET/CT](https://drive.google.com/drive/folders/1NCbSfMkmISwJ3TFvdufIUAEYkEJyAwSQ?usp=sharing) |
| 🔬 **SPECT** · [all](https://drive.google.com/drive/folders/1kaqmN6w7Ln-wHfQ9Vr7m853HRyYlkMrT?usp=sharing) | [¹⁷⁷Lu-PSMA](https://drive.google.com/drive/folders/1pmJB1an2cM3Efb1alsFo2lIYlrWKQUlE?usp=sharing) · [¹⁷⁷Lu-DOTA](https://drive.google.com/drive/folders/1jlLguzmjOs3hfITCUCJRQpa2OIFRCvy_?usp=sharing) |

🔜 *Coming soon:* FAPI PET and PET/CT, FDG colorectal PET and ¹⁸F-NaF PET/CT.

The ⁶⁸Ga-PSMA models were trained on the dataset of
[Jafari et al., EJNMMI 2023](https://link.springer.com/article/10.1007/s00259-023-06555-z).

## 🔧 Installation

```bash
pip install --upgrade git+https://github.com/MIC-DKFZ/nnUNet.git
pip install --upgrade git+https://github.com/FabianIsensee/hiddenlayer.git
pip install git+https://github.com/YazdanSalimi/Organ-Segmentation.git
```

A CUDA GPU with up-to-date drivers is strongly recommended.

## 🚀 Usage

Download a model folder, then run it with
[nnU-Net's own inference](https://github.com/MIC-DKFZ/nnUNet) or with the large-dataset tools of
Organ-Segmentation, whose options are explained in
[`inference-example.py`](https://github.com/YazdanSalimi/Organ-Segmentation/blob/main/inference-example.py).

## 💬 Contact

Questions, ideas and contributions are welcome: open an issue or email
[salimiyazdan@gmail.com](mailto:salimiyazdan@gmail.com).

<div align="center"><sub>Released under the <a href="LICENSE">MIT License</a>.</sub></div>
