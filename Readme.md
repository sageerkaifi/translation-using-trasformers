
---

# Machine Translation using Pretrained Transformer Models (TensorFlow)

This project demonstrates **Neural Machine Translation (NMT)** using **pretrained transformer models** from the [Hugging Face Transformers](https://huggingface.co/models) library with a **TensorFlow backend**.
We use the **MarianMT model** (`Helsinki-NLP/opus-mt-en-fr`) to translate English sentences into French.

---

## 🚀 Features

* Uses **pretrained transformer-based models** (MarianMT)
* Implemented with **TensorFlow** (`TFMarianMTModel`)
* Supports multilingual translation (EN→FR, EN→DE, FR→EN, etc.)
* Handles batch translation with padding and truncation
* Easily extendable to other Hugging Face translation models

---

## 📂 Project Structure

```
├── mt_pretrained_tf.ipynb   # Jupyter Notebook with code
├── requirements.txt         # Dependencies
└── README.md                # Documentation
```

---

## ⚡ Setup & Usage

### 1️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 2️⃣ Open the Notebook

```bash
jupyter notebook mt_pretrained_tf.ipynb
```

Or run it directly in **Google Colab** by uploading the notebook.

---

## 📊 Example Output

Input Sentences:

```
Machine Learning is transforming the world.
This project demonstrates machine translation using pretrained models.
How are you today?
```

Output (English → French):

```
EN: Machine Learning is transforming the world.
FR: L'apprentissage automatique transforme le monde.

EN: This project demonstrates machine translation using pretrained models.
FR: Ce projet démontre la traduction automatique utilisant des modèles pré-entraînés.

EN: How are you today?
FR: Comment allez-vous aujourd'hui?
```

---

## 🌍 Multilingual Models

You can easily switch to different models for other language pairs:

* English → German : `Helsinki-NLP/opus-mt-en-de`
* French → English : `Helsinki-NLP/opus-mt-fr-en`
* English → Spanish : `Helsinki-NLP/opus-mt-en-es`

Check full list of MarianMT models here: [Hugging Face MarianMT Models](https://huggingface.co/Helsinki-NLP)

---

## 🧑‍💻 Author

**Sagheer Kaifi**
Graduate Student | Data Science & AI Enthusiast

---

