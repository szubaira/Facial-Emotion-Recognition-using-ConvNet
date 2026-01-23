# Emotion Classification Using Convolutional Neural Networks (CNN)

## Overview

The objective of this project was to build a deep learning–based image classification model to identify human emotions from facial expressions. Using a labeled facial emotion dataset, this project applied convolutional neural networks (CNNs) to automatically classify emotions from image pixel data. The final CNN model demonstrated strong predictive performance across multiple emotion classes, highlighting the effectiveness of deep learning for visual emotion recognition tasks.

This project emphasizes the end-to-end machine learning workflow, including data preprocessing, model training, evaluation, and performance optimization using regularization techniques such as dropout.

## Business Understanding

Emotion recognition has practical applications across multiple industries, including customer experience analytics, mental health monitoring, human–computer interaction, and marketing research. Accurately identifying emotional states from facial expressions can help organizations better understand user sentiment, improve service personalization, and enhance decision-making.

The primary business problem addressed in this project was determining whether facial emotion data could be reliably classified using deep learning models, thereby reducing the need for manual interpretation and enabling scalable, automated emotion detection systems.

## Data Understanding

The dataset used in this project consisted of labeled grayscale facial images representing multiple emotional states (such as happiness, sadness, anger, fear, surprise, and neutrality). Each image was represented as pixel-level numerical data suitable for deep learning input.

The dataset contained pre-labeled emotion categories and was split into training, validation, and test sets to ensure unbiased model evaluation. A limitation of the dataset is the inherent class imbalance across certain emotions, which can affect predictive performance for underrepresented classes.

<img width="771" height="767" alt="Screen Shot 2026-01-24 at 00 17 03" src="https://github.com/user-attachments/assets/c4aa16fc-4b41-4708-b053-528218a562ff" />
<img width="768" height="392" alt="Screen Shot 2026-01-24 at 00 17 35" src="https://github.com/user-attachments/assets/e0d7909c-2230-4ea6-bce4-90a1b7eccb21" />

## Modeling and Evaluation

A convolutional neural network (CNN) architecture was implemented to capture spatial patterns in facial images. The model included multiple convolutional and pooling layers, followed by fully connected layers for classification. Dropout layers were added to reduce overfitting and improve generalization performance.

Model evaluation was conducted using standard classification metrics, including accuracy (80%), precision (92%), recall (91%), and F1-score (91%). Confusion matrices were used to analyze per-class performance and identify emotions that were more difficult to classify. The CNN model (80%) demonstrated improved performance compared to simpler neural network (60%) baselines, particularly in distinguishing visually similar emotional expressions.

<img width="728" height="272" alt="Screen Shot 2026-01-24 at 00 26 07" src="https://github.com/user-attachments/assets/732c4994-7ca1-4fa6-8e34-cfd1d233c2e0" />
<img width="785" height="553" alt="Screen Shot 2026-01-24 at 00 26 29" src="https://github.com/user-attachments/assets/a86f7dc3-599f-498f-8748-3b2300ceb2c9" />

## Conclusion

This project demonstrates that convolutional neural networks are well-suited for facial emotion classification tasks and can effectively learn complex visual patterns from image data. The results indicate that deep learning models can support automated emotion recognition systems with practical real-world applications.

Future improvements include addressing class imbalance, experimenting with deeper CNN architectures, incorporating data augmentation techniques, and evaluating transfer learning approaches using pre-trained computer vision models. Expanding the dataset and testing the model on real-time image inputs would further enhance the applicability of this solution for production-level emotion recognition systems.
