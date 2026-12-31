# 🐾 Animal and Bird Image Classifier

Upload a photo and the model predicts which animal or bird is in it.

## Features
- Covers 398 ImageNet animal categories, including many birds and the giant panda
- Shows the top 3 predictions with confidence scores
- Says when it is unsure or finds no known animal
- Saves the list of known classes to `animal_classes.csv`

## Tools
Python, TensorFlow/Keras, EfficientNetV2S, NumPy, pandas, Matplotlib, Pillow, Google Colab

## How to run
1. Open `animal_bird_classifier.ipynb` in Google Colab.
2. Select **Runtime → Change runtime type → T4 GPU**.
3. Select **Runtime → Run all**.
4. Upload an animal or bird photo when asked.

## How it works
The photo is resized with padding to 384×384 pixels and passed to EfficientNetV2S, a model already trained on ImageNet. No extra training is done in this project.

## Limitations
- It does not know every animal or species.
- It can be wrong, even with high confidence.
- Blurry photos, or photos with several animals, may give poor results.

## Author
**Awais Tahir**
