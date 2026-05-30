# Edge-Optimized Transformer for IoT-Enabled Vulnerable Road User Safety in Smart Transportation Systems

Official repository accompanying the paper:

**Edge-Optimized Transformer for IoT-Enabled Vulnerable Road User Safety in Smart Transportation Systems**

---

## Overview

This repository provides the official implementation, datasets, trained models, experimental protocols, and reproducibility resources associated with our work on communication-aware Vulnerable Road User (VRU) safety in intelligent transportation systems.

The proposed framework combines:

* Edge-optimized Transformer-based VRU detection
* IoT-enabled smart transportation infrastructure
* Communication-aware pedestrian signaling
* Adaptive traffic signal control
* VRU prioritization protocols
* Edge deployment for resource-constrained environments

The goal is to support future research on intelligent crosswalks, smart transportation systems, edge AI, and communication-aware traffic management.

---

## Repository Structure

```bash
VRU-Safety-Framework/
│
├── README.md
├── LICENSE
├── requirements.txt
├── environment.yml
│
├── configs/
│   ├── model_config.yaml
│   ├── training_config.yaml
│   └── evaluation_config.yaml
│
├── data/
│   ├── dataset_description.md
│   ├── dataset_statistics.md
│   ├── class_definitions.md
│   ├── annotation_guidelines.md
│   ├── sample_annotations/
│   └── splits/
│       ├── train.txt
│       ├── val.txt
│       └── test.txt
│
├── src/
│   ├── models/
│   ├── datasets/
│   ├── training/
│   ├── evaluation/
│   ├── losses/
│   └── utils/
│
├── checkpoints/
│   ├── pretrained_models/
│   └── optimized_models/
│
├── communication_framework/
│   ├── architecture/
│   ├── signal_control/
│   ├── communication_protocols/
│   └── deployment_examples/
│
├── vru_prioritization/
│   ├── prioritization_protocols.md
│   ├── adaptive_signaling.md
│   ├── crossing_time_estimation.md
│   └── example_scenarios/
│
├── edge_deployment/
│   ├── raspberry_pi5/
│   ├── jetson_orin_nano/
│   ├── latency_benchmarks/
│   └── deployment_guidelines/
│
├── results/
│   ├── quantitative_results/
│   ├── qualitative_results/
│   ├── confusion_matrices/
│   ├── robustness_analysis/
│   └── logs/
│
├── protocols/
│   ├── training_protocol.md
│   ├── evaluation_protocol.md
│   ├── robustness_protocol.md
│   ├── edge_benchmark_protocol.md
│   └── reproducibility_checklist.md
│
└── docs/
    ├── installation.md
    ├── usage.md
    ├── deployment.md
    ├── reproducibility.md
    └── citation.md
```

---

## Dataset

The repository includes resources related to the proposed VRU dataset consisting of six categories:

* Adult Pedestrians
* Child Pedestrians
* Elderly Pedestrians
* Impaired Users
* Wheelchair Users
* Pedestrians with Pets

Detailed dataset statistics, annotation formats, class definitions, and data preparation guidelines are provided within the repository.

---

## Communication-Aware Framework

Beyond object detection, this repository includes the system-level framework proposed in the paper for communication-aware VRU safety.

Resources include:

* Smart crosswalk architecture
* Edge-to-signal communication workflow
* Traffic management integration
* Adaptive pedestrian signaling protocols
* Infrastructure-assisted decision-making mechanisms

---

## VRU Prioritization Protocols

The repository includes the VRU prioritization protocols proposed in the paper.

The protocols consider:

* VRU category
* Mobility characteristics
* Crossing behavior
* Group size
* Vehicle density
* Environmental conditions
* Predicted crossing duration

Example scenarios include:

* Elderly pedestrians requiring extended crossing times
* Children crossing individually or in groups
* Wheelchair users requiring additional safety margins
* Peak-hour traffic conditions
* Adverse weather situations

---

## Experimental Reproducibility

To facilitate reproducibility and future research, this repository provides:

* Complete source code
* Trained model weights
* Configuration files
* Experimental protocols
* Dataset preparation instructions
* Hyperparameter settings
* Evaluation scripts
* Robustness testing procedures
* Edge deployment benchmarks
* Computational efficiency analysis

All experiments reported in the paper can be reproduced using the resources provided in this repository.

---

## Citation

If you use this repository, dataset, trained models, or experimental protocols in your research, please cite:



---

## Acknowledgement

This work was supported by the Regional Innovation System Education (RISE) through the Seoul RISE Center, funded by the Ministry of Education (MOE) and the Seoul Metropolitan Government.
