# Linköping University: Deep Learning Labs

[![Language](https://img.shields.io/badge/Language-Python-blue.svg)](https://www.python.org/)
[![University](https://img.shields.io/badge/Institution-Linköping%20University-17b5e8.svg)](https://liu.se/)

Welcome to my Deep Learning repository! This monorepo contains a structured collection of laboratory assignments and model implementations completed during the **M.Sc. in Statistics and Machine Learning** at Linköping University (LiU), Sweden.

The projects track the evolution of neural network architectures, starting from fundamental backpropagation concepts up to modern attention mechanisms.

## Repository Structure

* **`1_Back_propagation`**: Fundamental implementations of the backpropagation algorithm, gradient descent, and chain rule computations.
* **`2_DNN`**: Deep Neural Networks (Feedforward / Multi-Layer Perceptrons) implementations and experimentation.
* **`3_CNN`**: Convolutional Neural Networks for computer vision and image processing tasks.
* **`4_RNN`**: Recurrent Neural Networks designed for sequential data and time-series analysis.
* **`5_Transformers`**: Implementations focused on the Transformer architecture and self-attention mechanisms.

## 🛠️ Environment Setup

To run the code in these laboratories, it is highly recommended to set up a virtual environment. All necessary Python dependencies are listed in the provided requirements file.

```bash
# Create a virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`

# Install dependencies
pip install -r DL_lab_python_env_requirements.txt
