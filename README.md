# Cigarette Detection Dataset

This repository provides a cigarette detection dataset for object detection tasks.

Due to the large size of the dataset, the complete dataset is hosted separately on Hugging Face.

## Dataset

The dataset can be downloaded from:

🤗 Hugging Face Dataset: [zsc-bdic/cigarretteData](https://huggingface.co/datasets/zsc-bdic/cigarretteData)

After downloading, extract `data.zip` to obtain the complete dataset.

## Dataset Structure

The dataset is organized as follows:

```text
data/
├── train/
│   ├── images/
│   └── labels/
├── valid/
│   ├── images/
│   └── labels/
└── test/
    ├── images/
    └── labels/
```

Each folder contains images and corresponding YOLO-format annotation files.

## Annotation Format

The annotations follow the YOLO object detection format:

```text
<class_id> <x_center> <y_center> <width> <height>
```

All bounding box coordinates are normalized to the range of [0, 1].

## Usage

The dataset can be directly used for YOLO-based object detection models.

Example:

```bash
python train.py --data data.yaml
```

## Dataset Information

| Item    | Description          |
| ------- | -------------------- |
| Task    | Object Detection     |
| Format  | YOLO                 |
| Classes | Cigarette            |
| Split   | Train / Valid / Test |
| Size    | ~10 GB               |

## License

This dataset is released for academic research purposes only.
