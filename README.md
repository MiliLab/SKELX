<div align="center">

<h2 align="center"><strong>From Surface to Interior: Articulated Fine-Grained Body Modeling with Decoupled Skin and Skeleton</strong></h2>
<div align="center">
<h5>
<em>Duojie Chen<sup>1</sup>, Junhan Liu<sup>1</sup>, Wentao Jiang<sup>1</sup>, Zhiyi Yang<sup>1</sup>, Jing Zhang<sup>1</sup></em>
<br><br>
<sup>1</sup> School of Computer Science, Wuhan University, Wuhan, China
</h5>
</div>
<h5 align="center">
<img src="https://img.shields.io/badge/Status-Under_Review-orange" alt="Status: Under Review">
<a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-Version_TBD-blue" alt="Python: version to be determined"></a>
</h5>

<strong>SKEL-X is a parametric 3D human body model that combines an expressive outer skin with a fine-grained articulated skeleton. AnaForge provides 4,729 CT-registered skin–skeleton pairs for model learning and evaluation.</strong>

<p align="center">
  <a href="#-introduction">Introduction</a> | <a href="#-method-overview">Method</a> | <a href="#-anaforge-dataset">AnaForge</a> | <a href="#-results">Results</a> | <a href="#-release-status">Release Status</a> | <a href="#-citation">Citation</a>
</p>

</div>

---

## 📅 Release Status

- Manuscript under review.
- The paper describes a planned release of the SKEL-X model, registration and evaluation code, and AnaForge dataset through this repository. Links, installation instructions, pretrained resources, and reproducibility details will be added when available.
- Dataset access and use will be subject to the applicable source-dataset licenses and terms.

---

## 📖 Introduction

Human body models capture the external shape and pose of the body, but applications in biomechanics, medical imaging, and robotics also require information about the anatomy beneath the skin. Existing approaches often use simplified spinal representations or lack the paired skin and skeletal observations needed to learn person-specific vertebral variation.

SKEL-X addresses this gap with a decoupled representation of skin and skeleton, connected through a shared pose. Its articulated spine provides position and orientation controls for individual vertebrae. To obtain paired training data, we introduce an anatomically anchored registration pipeline that fits skin and skeleton to clinical CT scans and use it to construct AnaForge.

### Highlights

- **Decoupled skin and skeleton:** Edit outer body shape and spinal configuration separately while retaining a shared kinematic pose.
- **Fine-grained spinal control:** An 18-vertebra chain from C7 to L5 supports per-vertebra position and orientation control, together with learned, factorized spaces for spinal centers and orientations.
- **Anatomically anchored registration:** Fit visible vertebrae first and use bone-anchored virtual markers to guide skin fitting. The pipeline also accounts for table-contact flattening and incomplete CT views.
- **AnaForge:** 4,729 quality-filtered CT-registered skin–skeleton pairs derived from AbdomenAtlas and TotalSegmentator.
- **Downstream studies:** Explore spinal-parameter-based scoliosis classification and virtual robotic ultrasound kidney targeting.

## 🧩 Method Overview

<p align="center">
  <img src="assets/skelx_method.png" width="100%" alt="SKEL-X method overview: CT-supervised fitting, vertebra-level control, and decoupled shape with shared pose">
</p>

*Overview of CT-supervised fitting, vertebra-level control, and decoupled skin and skeleton with a shared pose.*

1. **CT-supervised registration.** Fit the articulated spine to visible vertebral observations, then fit the skin using bone anchors and virtual markers. An anterior-driven refit accounts for flattening caused by table contact.
2. **Vertebra-level control.** Independently adjust the positions and orientations of vertebrae along the C7–L5 chain.
3. **Decoupled shape, shared pose.** Model skin shape and spinal configuration separately, while driving the skin and skeleton with a shared pose.

SKEL-X builds on MHR and SKEL. Bone geometry and upper-body kinematic attachments are inherited from SKEL; the proposed spine controls change vertebral placement and orientation.

## 📦 AnaForge Dataset

AnaForge contains **4,729 patient-disjoint paired records** that passed quality gates from 9,262 collected CT scans. Its splits are:

| Split | Records |
|:--|--:|
| Training | 3,750 |
| Validation | 507 |
| Test | 472 |
| **Total** | **4,729** |

Each record includes visible, quality-masked vertebral observations; the CT-measured body surface; the registered MHR skin; and the registered skeleton. Provenance tags distinguish measured, fitted, inherited, and transferred quantities.

## 📊 Results

### Held-out spine registration

Mean vertebral-center error is evaluated against CT-extracted centers over observed T1–L5 levels. These results measure **registration fitting capacity**, rather than learned-model generalization.

| Held-out cohort | Cases | SKEL ↓ | SKEL-X ↓ |
|:--|--:|--:|--:|
| TotalSegmentator | 22 | 5.84 mm | **3.88 mm** |
| AbdomenAtlas | 100 | 5.39 mm | **3.54 mm** |

### Skin fitting and downstream studies

- **Skin sliding:** On 562 cases, bone-anchored markers reduced the held-out marker height residual from 25.7 mm to 14.2 mm, with a paired mean reduction of 11.47 mm. The residual is measured against a calibrated skin-height prior rather than independent landmark ground truth.
- **Spinal parameter analysis:** A classifier using fitted spinal parameters achieved 79.2% accuracy and 0.814 AUROC on a single proxy-label test split. This does not establish clinical diagnostic performance.
- **Virtual robotic ultrasound:** Adding AnaForge to training reduced right-kidney coverage error from 2.1% to 1.6% on QUADRA_HC, evaluated over 192 virtual placements from 48 volunteers.

See the paper and supplementary material for protocols, baselines, and limitations.

## ⭐ Citation

If you find this work useful, please cite:

```bibtex
@unpublished{chen_skelx,
  title  = {From Surface to Interior: Articulated Fine-Grained Body Modeling with Decoupled Skin and Skeleton},
  author = {{Duojie Chen} and {Junhan Liu} and {Wentao Jiang} and {Zhiyi Yang} and {Jing Zhang}},
  note   = {Under review}
}
```

## 🙏 Acknowledgements

SKEL-X builds on MHR and SKEL. AnaForge is constructed using CT scans from AbdomenAtlas and TotalSegmentator. We thank the authors and contributors of these works and datasets.
