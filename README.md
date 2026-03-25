# 🎨 Neural Style Transfer using PyTorch

> Combine the *content* of one image with the *style* of another using deep learning.

---

## 📌 Overview

This project implements **Neural Style Transfer**, a deep learning technique that blends two images:

* 🖼 **Content Image** → structure (objects, layout)
* 🎨 **Style Image** → artistic style (colors, textures)

Using a pre-trained **VGG-19 convolutional neural network**, the model extracts features from both images and generates a new image that preserves content while adopting the style.

---

## 🧠 How It Works

1. Load content and style images
2. Preprocess images using PyTorch transforms
3. Use **VGG-19** to extract feature representations
4. Define:

   * Content Loss
   * Style Loss (using Gram Matrix)
5. Optimize the generated image using gradient descent

---

## 🧰 Tech Stack

* Python 🐍
* PyTorch 🔥
* Torchvision
* PIL (Python Imaging Library)

---

## 📂 Project Structure

```
.
├── Neural_style_transfer.ipynb   # Main notebook
├── images/                       # Input images (optional)
└── README.md
```

---

## ▶️ Run on Google Colab

Click below to open and run instantly:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/14yOhwV8h08YwDycs9gorX1r3vk19sb4z)

---

## ⚙️ Installation (Local Setup)

```bash
pip install torch torchvision pillow matplotlib
```

---

## 📊 Results

The model generates a new image that:

* Keeps the **structure** of the content image
* Adopts the **artistic style** of the style image

👉 Example:

* Content → Photo
* Style → Painting
* Output → Photo painted in artistic style

(Add your output images here for best impact!)

---

## 🚀 Key Concepts

* Convolutional Neural Networks (CNNs)
* Feature extraction
* Gram Matrix for style representation
* Optimization-based image generation

---

## 🤝 Contributing

Feel free to fork this repo and improve:

* Faster optimization
* Better style blending
* UI / app integration

---

## 📜 License

This project is open-source and available under the MIT License.

---

## 🙌 Acknowledgements

* PyTorch documentation
* Neural Style Transfer research paper by Gatys et al.
* Online resources for images
