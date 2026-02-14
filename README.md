# News Topic Classifier Using BERT
# Objective
The goal of this project is to fine-tune a transformer model (BERT) to classify news headlines into predefined topic categories. By leveraging transfer learning, the model can understand text semantics and categorize news efficiently.

 # Dataset
-Dataset Used: AG News Dataset
-Description: The AG News dataset contains 120,000 training and 7,600 testing news headlines divided into 4 categories:
1.World
2.Sports
3.Business
4.Science/Technology

Source: Hugging Face Datasets

# Instructions / Steps

1.Tokenize and Preprocess
-Use bert-base-uncased tokenizer from Hugging Face Transformers.
-Convert text to token IDs, add attention masks, and handle padding.

2.Fine-tune BERT
-Load bert-base-uncased pre-trained model.
-Add a classification head for 4 categories.
-Train the model using Hugging Face Trainer API or PyTorch.
-Apply techniques like learning rate scheduling and gradient clipping for stable training.

3.Model Evaluation
-Evaluate the model on the test set.
-Metrics used:
-Accuracy: Overall correctness of predictions.
-F1-score: Balance between precision and recall for each class.

4.Deployment
-Use Streamlit or Gradio to deploy the model for live user interaction.
-Users can input news headlines and get predicted categories in real-time.


# Skills Gained
-Natural Language Processing (NLP) using transformers
-Transfer learning and fine-tuning pre-trained models
-Evaluating text classification models using metrics like accuracy and F1-score
-Deploying lightweight ML models for interactive web apps


