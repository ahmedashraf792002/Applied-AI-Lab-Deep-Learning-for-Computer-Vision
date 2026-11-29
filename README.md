# 🤖 Applied AI Lab: Deep Learning for Computer Vision

> Six computer vision labs, each built around a real-world scenario: classification, transfer learning, object detection, face recognition, GANs and text-to-image generation.

## Overview

My work for the **Applied AI Lab: Deep Learning for Computer Vision** course from WorldQuant University. Each lab is a folder of notebooks that walks from the data, to a model, to (in several labs) a small app.

## Labs

| # | Lab | What is inside |
|---|---|---|
| 1 | **Wildlife Conservation in Côte d'Ivoire** | Images as data, binary classification (validation accuracy about 0.94 to 0.95) and multiclass classification (about 0.84) with PyTorch. |
| 2 | **Crop Disease in Uganda** | Exploring the dataset, transfer learning and training callbacks. Validation accuracy is about 0.60 to 0.62, so this one is a modest result. |
| 3 | **Traffic Monitoring in Bangladesh** | Images and video as data, object detection with YOLOv8, training on custom objects and dataset augmentation, plus the assignment. |
| 4 | **Celebrity Sightings in India** | Data exploration, face detection with MTCNN, face recognition with InceptionResnet, and a Flask app (`MTCNN with Flask/`) that labels faces in an uploaded image. |
| 5 | **Medical Data in Spain** | A vanilla GAN, synthetic medical images with the `medigan` library, and a Streamlit app (`APP/`) with a model selector that generates images. |
| 6 | **Social Media Marketing at WQU** | Stable Diffusion prompting and pipelines, LoRA fine-tuning (`train_text_to_image_lora.py`), a Streamlit meme generator that loads LoRA weights with `diffusers`, and the final assignment. |

Each lab also has a `fix-my-code` notebook (debugging exercise) and, in labs 1 and 2, a `training.py` helper with the train and evaluate loops.

## Tech stack

Python, PyTorch, torchvision, YOLOv8 (Ultralytics), MTCNN and InceptionResnet (facenet-pytorch), Hugging Face `diffusers`, `medigan`, Flask, Streamlit, Pandas, Matplotlib

## How to run

The notebooks were written for a GPU environment (Colab, Kaggle or a similar service). Install what a lab needs and open its notebooks in order:

```bash
pip install torch torchvision ultralytics diffusers medigan flask streamlit jupyter
jupyter notebook
```

The apps run from their folders:

```bash
streamlit run "ai-lab-05 5. Medical Data in Spain/APP/app.py"
python "4. Celebrity Sightings in India/MTCNN with Flask/app.py"
```

Datasets and model weights are not stored in the repo. The labs download or load them themselves.

## Credit

This is coursework from WorldQuant University's Applied AI Lab. The helper files such as `training.py` carry WorldQuant University's license notice (CC BY-NC-ND 4.0) and are credited to them. They are shared here as the license allows and are not my own work.

---

Made by Ahmed Ashraf.
