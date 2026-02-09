# Text_generator

# 🎭 AI Text Generation: From Custom LSTMs to LLMs

This repository explores the evolution of Natural Language Processing (NLP) through two distinct approaches: a custom-trained **Character-Level LSTM** and a modern **Large Language Model (LLM)** integration.

## 🚀 Projects Included

### 1. Shakespearean Text Generator (`Text_Generator.ipynb`)
A deep learning project that trains an LSTM neural network to mimic the writing style of William Shakespeare.
* **Architecture:** Sequential model with an LSTM layer (128 units), Dense layer, and Softmax activation.
* **Training:** Trained on 500,000+ characters of Shakespeare's works over 30 epochs.
* **Techniques:** Character-level one-hot encoding, sliding window sequence generation, and temperature-based sampling.
* **Key Feature:** Includes a `generate_polished_text` function that handles custom "seeds" (prompts) to guide the AI's creativity.


### 2. A Simple Chatbot (`A_Simple_Chatbot.ipynb`)
A modern implementation of generative AI using API-based models.
* **Model:** Utilizes the OpenAI `gpt-5-nano` model.
* **Functionality:** Demonstrates how to handle system and user roles to generate high-quality, descriptive prose.
* **Comparison:** While the LSTM learns style from scratch, this LLM implementation shows the power of pre-trained knowledge and zero-shot generation.

---

## 🛠️ Installation & Usage

### Prerequisites
* Python 3.x
* TensorFlow / Keras
* NumPy
* OpenAI Python Library

### Running the LSTM Generator
1. Open `Text_Generator.ipynb` in Google Colab or Jupyter.
2. Run the training cells (Note: GPU acceleration is recommended for the 30-epoch training).
3. Use the `generate_poetry("your seed word")` function to see the model in action.

### Running the OpenAI Chatbot
1. Open `A_Simple_Chatbot.ipynb`.
2. Replace the API key placeholder with your own secure key.
3. Run the completion block to generate descriptive text.

---

## 📈 Results & Observations
The LSTM model shows significant improvement after 30 epochs, reducing loss from **2.69** to **1.23**.
* **Low Temperature (0.2):** High stability, repetitive Shakespearean motifs.
* **High Temperature (1.0):** High creativity, increased "hallucinations" (invented words).


---

## 🛡️ Security Note
**Warning:** Do not commit your
