🃏 Playing Card Image Classifier

A deep learning project that classifies playing card images using PyTorch and EfficientNet-B0 from the timm library.
This project demonstrates how to build, train, and evaluate a convolutional neural network (CNN) capable of distinguishing between 53 different card classes (52 playing cards + 1 joker).

📘 Overview

This project trains a SimpleCardClassifier built on top of a pretrained EfficientNet-B0 backbone.
It uses transfer learning to fine-tune the model for playing card classification on a custom dataset.

Key features:

Dataset organized in train/, valid/, and test/ folders.

EfficientNet-B0 pretrained on ImageNet.

Support for GPU training.

Logs training and validation loss over epochs.

Easily extendable to other image classification datasets.

🧠 Model Architecture
EfficientNet-B0 (pretrained)
│
├── Feature Extractor (frozen or fine-tuned)
│
└── Fully Connected Layer → 53 output classes


Implemented with:

self.model = timm.create_model(
    'efficientnet_b0',
    pretrained=True,
    num_classes=53,
    global_pool='avg'
)

📁 Dataset Structure

The dataset should follow this directory format:

cards-image-datasetclassification/
├── train/
│   ├── ace_of_spades/
│   ├── king_of_hearts/
│   └── ...
├── valid/
│   ├── ace_of_spades/
│   ├── king_of_hearts/
│   └── ...
└── test/
    ├── ace_of_spades/
    ├── king_of_hearts/
    └── ...


Each folder inside train, valid, and test represents one class.



