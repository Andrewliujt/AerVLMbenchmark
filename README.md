# AerVLM Benchmark

AerVLM is an aviation-oriented vision-language benchmark and training pipeline. It is designed to help researchers evaluate and improve multimodal models on aircraft recognition, airport operations, and aviation-domain reasoning.

- **GitHub repository:** [Andrewliujt/AerVLMbenchmark](https://github.com/Andrewliujt/AerVLMbenchmark)
- **Benchmark assets and code:** [Baidu Netdisk](https://pan.baidu.com/s/1qPQKmvhLM35udPsnBQyJdw?pwd=gknr)
- **Access code:** `gknr`

## Benchmark Overview

AerVLM evaluates aviation vision-language understanding across eight target-centric capabilities:

- Target type
- Target behavior
- Target potential intention
- Target attribute
- Target quantity
- Target location
- Target state
- Target domain knowledge

The benchmark contains examples from military aircraft, civil aviation, and UAV scenarios. The following chart summarizes the distribution of questions across the eight task categories.

<img width="855" height="508" alt="AerVLM benchmark task distribution" src="https://github.com/user-attachments/assets/31c90a50-1871-4ad1-8868-6ae9ad676a73" />

## Released Assets

The Baidu Netdisk package contains the materials required to reproduce and extend the benchmark:

- Prompt templates for supervised fine-tuning (SFT) and direct preference optimization (DPO)
- The canonical 81-class aircraft label list
- IYOLO detector and ECAM/EMCAD implementation code
- Random seeds used by the reported experiments

The implementation code is distributed as a separate directory in the same Baidu Netdisk package. This GitHub repository is reserved for benchmark documentation, prompt design, and generated-data examples.

## Data Construction

The benchmark data are generated through a two-stage, model-assisted pipeline. Prompt templates define the required category coverage, aviation context, reasoning process, and output schema. The generated records are reviewed and formatted for multimodal training.

### SFT Prompt Engineering

The SFT prompt asks a model to generate a specified number of question-answer pairs from an image description. It defines a senior civil aviation expert role, decomposes the task into aircraft recognition, ground-service analysis, airport-environment analysis, and operational reasoning, and requests questions across the eight benchmark categories. The output uses an explicit `Q`/`A` format with a category annotation for every pair.

![SFT prompt engineering design](图片/0a01f50e-506d-4b19-aee8-7313964e6e33.png)

### DPO Prompt Engineering

The DPO prompt generates a question together with a preferred answer (`chosen`) and a dispreferred answer (`rejected`). The preferred response should be specific, grounded in the image and human needs, and provide useful details. The rejected response may be generic, underspecified, unhelpful, or factually incorrect.

![DPO prompt engineering design](图片/3e3ea74f-46e8-4311-9eef-bd0852096539.png)

### Generated Data Examples

The SFT records use a conversation schema with `messages` and an `images` list. Each user turn contains an image placeholder and a category-annotated question, while each assistant turn contains the target response.

![Generated SFT data sample](图片/65620ed8-5f96-46db-bbed-4e08799497dd.png)

The DPO records contain the original conversation, a `chosen` response, and a `rejected` response, followed by the associated image path. This format supports preference optimization from visually grounded aviation question-answer pairs.

![Generated DPO data sample](图片/48a24753-3f1b-4353-9cb7-783f633c6fd1.png)

The four screenshots above are stored in the [`图片/`](图片/) directory. They document the prompt design and the generated SFT/DPO record structure used by the benchmark.

## IYOLO and ECAM

The released detector code supports an 81-class aircraft taxonomy. The IYOLO configuration modifies YOLO12 with pinwheel-shaped convolutions (`PConv`) and multi-dilated local attention (`MultiDilatelocalAttention`). The package also provides the efficient multi-scale convolutional attention block (`ECAM/EMCAD`) and reusable detector utilities.

The multimodal assistant pipeline connects the detector and language model:

```text
Input image
    -> IYOLO detector
    -> class labels, confidence scores, boxes, and counts
    -> structured detection context
    -> Qwen-Agent
    -> locally served fine-tuned Qwen model
    -> grounded aviation response
```

The downloadable implementation includes the 81-class labels, the modified YOLO12/IYOLO configuration, detection and training scripts, and Qwen-Agent integration.

## Training Configuration

The reported model was trained in three runs with random seeds `123`, `456`, and `789`. The resulting checkpoints can be evaluated independently to measure seed sensitivity and report variance.

## Implementation Access

Download the implementation directory from the Baidu Netdisk package and follow the usage notes included with the code. The local inference service can be launched with vLLM; vLLM is officially supported on Linux/WSL2, so Windows users should run the service inside WSL2.

## Question Examples

The benchmark includes multiple-choice visual question-answering examples. Each example is paired with responses from AerVLM and baseline vision-language models for comparison.

<img width="865" height="366" alt="AerVLM question examples" src="https://github.com/user-attachments/assets/84adc462-f39c-48b2-bbdc-edd24fff23e0" />

## Citation

Citation information will be added after publication.
