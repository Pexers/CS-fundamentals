<h1 align='center'>Machine Learning</h1>

Copyright &copy; 2026, [Pexers](https://github.com/Pexers)

**Machine Learning (ML)** is a field of Artificial Intelligence where systems learn patterns from data instead of being explicitly programmed with rules. Rather than writing _"if the email contains these words, mark it as spam"_, we show the system thousands of labeled emails and let it learn what spam looks like.

## AI Vs ML Vs Deep Learning

- **Artificial Intelligence (AI)**: the broad goal of building systems that perform tasks that normally require human intelligence, such as understanding language, recognizing images or making decisions.
- **Machine Learning (ML)**: a subset of AI where systems improve at a task by learning from data.
- **Deep Learning (DL)**: a subset of ML that uses neural networks with many layers. It powers most modern AI, including image recognition and [Large Language Models](./Large%20Language%20Models.md).

## Learning Paradigms

- **Supervised learning**: the model learns from labeled examples (input → expected output).
	- _Classification_: predicts a category, such as spam or not spam.
	- _Regression_: predicts a continuous value, such as the price of a house.
- **Unsupervised learning**: the model finds structure in unlabeled data, such as grouping customers with similar behavior (_clustering_) or reducing the number of features (_dimensionality reduction_).
- **Self-supervised learning**: the labels are derived from the data itself, such as hiding the next word of a sentence and asking the model to predict it. This is how LLMs are pre-trained on huge amounts of text without manual labeling.
- **Reinforcement learning**: an agent learns by interacting with an environment and receiving rewards or penalties for its actions, such as a model learning to play a game.

## Neural Networks

A neural network is made of layers of interconnected _neurons_. Each connection has a **weight** and each neuron has a **bias**. Together, these are the model's **parameters**, and modern models can have billions of them.

- **Input layer**: receives the data (e.g., the pixels of an image).
- **Hidden layers**: transform the data step by step, each one learning increasingly abstract features.
- **Output layer**: produces the prediction (e.g., the probability of each class).

## Training Vs Inference

- **Training**: the process of adjusting the parameters so that the model's predictions match the expected results.
	1. The model makes a prediction for a batch of examples (_forward pass_).
	2. A **loss function** measures how wrong the predictions are.
	3. **Backpropagation** calculates how much each parameter contributed to the error.
	4. **Gradient descent** nudges every parameter in the direction that reduces the loss.
	5. This repeats over the whole dataset multiple times (_epochs_).
- **Inference**: using the trained model, with its parameters frozen, to make predictions on new data. Training is expensive and happens rarely, while inference happens on every request.

Training typically requires GPUs (see [Hardware Components](../Computing%20Systems/Hardware%20Components.md#gpu-graphics-processing-unit)) because it consists of massive amounts of parallel matrix multiplications.

## Datasets and Evaluation

The data is usually split into three sets:
- **Training set**: used to adjust the parameters.
- **Validation set**: used to tune _hyperparameters_ (settings chosen before training, such as the learning rate) and to detect overfitting.
- **Test set**: used only once at the end to estimate how the model performs on unseen data.

A model's goal is to **generalize** to new data, not just to memorize the training set:
- **Overfitting**: the model performs well on the training data but poorly on new data, because it memorized noise instead of learning the underlying pattern.
- **Underfitting**: the model is too simple to capture the pattern, so it performs poorly on both.

Common metrics for classification models:
- **Accuracy**: the percentage of correct predictions. Misleading when classes are imbalanced (e.g., 99% of transactions are not fraud).
- **Precision**: out of everything predicted as positive, how much actually was positive.
- **Recall**: out of everything that was actually positive, how much the model found.
