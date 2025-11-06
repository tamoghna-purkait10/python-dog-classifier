# Python Dog Classifier 🐶

A pre‑trained dog breed classifier to identify dog breeds from uploaded images.

## Table of Contents
- [About](#about)  
- [Features](#features)  
- [Getting Started](#getting-started)  
  - [Prerequisites](#prerequisites)  
  - [Installation](#installation)  
  - [Usage](#usage)  
- [Model](#model) 
- [Contributing](#contributing)  
- [Contact](#contact)

## About  
This project provides a dog breed classifier built in Python. Users can upload an image of a dog, and the system will return the most likely breed based on a pre‑trained model.

## Features  
- Accepts uploaded image(s) of dogs  
- Predicts the dog breed from the image  
- Uses a pre‑trained model (no need to train from scratch)  
- Easy to set up and run locally  

## Getting Started

### Prerequisites  
Make sure you have the following installed:  
- Python (version 3.x)  
- pip  
- Pytorch, Torchvision  

### Installation  
1. Clone the repository:  
   ```bash
   git clone https://github.com/tamoghna‑purkait10/python‑dog‑classifier.git
   cd python‑dog‑classifier
   ```  
2. Install required packages:  
   ```bash
   pip install torch
   pip install torchvision
   ```  

### Usage  
1. Prepare an image of a dog (e.g., `Dog_01.jpg`).  
2. Run the classifier script (example command):  
   ```bash
   python check_images.py --dir uploaded_images/ --arch vgg #you can use vgg, resnet or alexnet
   ```  
3. The script will output the predicted breed (and optionally a confidence score).  
4. If you want to run all the models at once :
   ```bash
   sh run_models_batch.sh  # this is for the images stored inside pet_images/ directory
   sh run_models_batch_uploaded.sh   # this is for the images stored inside uploaded_images/ directory
   ```

## Model 
- The model is pre‑trained with archs resnet18, alexnet & vgg16

## Contributing  
Contributions are welcome! Here’s how you can help:  
- Create an issue to report a bug or request a feature  
- Fork the repository, make your changes, and submit a pull request  
- Ensure your code follows any style or testing guidelines  

## Contact  
**Author:** Tamoghna Purkait  
**Project Link:** [https://github.com/tamoghna‑purkait10/python‑dog‑classifier](https://github.com/tamoghna‑purkait10/python‑dog‑classifier)
