## **Facial Expression Recognition via Convolutional Neural Networks (CNN) for Automated Sentiment Analysis**

### **Project Overview**

This project involved the development of a deep learning-based image classification model designed to identify human emotions from facial expressions. Using a labeled dataset of grayscale facial images, I implemented a **Convolutional Neural Network (CNN)** to automatically categorize emotions such as happiness, sadness, and anger. The final model achieved a classification **accuracy of 80%**, significantly outperforming baseline neural networks and demonstrating the efficacy of deep learning for high-fidelity visual emotion recognition.

### **Business Understanding**

The primary stakeholders for this technology include customer experience (CX) analysts, mental health professionals, and marketing researchers. The core business problem is the inability to scale the interpretation of human sentiment through manual observation. Automated emotion recognition allows organizations to:

* **Enhance Customer Experience:** Analyze user reactions to products or services in real-time.
* **Mental Health Monitoring:** Assist in the clinical assessment of emotional states through non-invasive visual cues.
* **Human-Computer Interaction (HCI):** Develop adaptive interfaces that respond to a user’s current emotional state.
By replacing manual interpretation with an automated system, businesses can achieve objective, scalable sentiment detection across large-scale video or image-based datasets.

### **Data Understanding**

The model was trained and validated using a dataset of labeled grayscale facial images representing various emotional states (happiness, sadness, anger, fear, surprise, neutrality, etc.).

* **Data Format:** Images were converted into pixel-level numerical data for deep learning processing.
* **Methodology:** The data was partitioned into training, validation, and test sets to maintain a rigorous evaluation framework.
* **Limitations:** The dataset exhibited **class imbalance**, where certain emotions were more frequently represented than others. This inherent bias can lead to lower predictive sensitivity for underrepresented categories, such as "fear" or "disgust," compared to "happiness" or "neutrality."
<img width="771" height="767" alt="Screen Shot 2026-01-24 at 00 17 03" src="https://github.com/user-attachments/assets/c4aa16fc-4b41-4708-b053-528218a562ff" />
<img width="768" height="392" alt="Screen Shot 2026-01-24 at 00 17 35" src="https://github.com/user-attachments/assets/e0d7909c-2230-4ea6-bce4-90a1b7eccb21" />

### **Modeling and Evaluation**

The project utilized a **Convolutional Neural Network (CNN)** architecture to capture complex spatial hierarchies in facial features.

* **Architecture:** The model consisted of multiple convolutional and pooling layers for feature extraction, followed by fully connected layers for final classification.
* **Optimization:** **Dropout layers** were integrated as a regularization technique to mitigate overfitting and improve generalization on the test set.
* **Performance Metrics:** The CNN model demonstrated superior performance over a baseline neural network (which achieved only 60% accuracy). The final evaluation metrics for the CNN included:
* **Accuracy:** 80%
* **Precision:** 92%
* **Recall:** 91%
* **F1-Score:** 91%
* **Confusion Matrix:** Utilized to identify specific "confusion pairs," such as the visual similarity between "sadness" and "neutrality."
<img width="724" height="271" alt="Screen Shot 2026-01-24 at 00 26 07" src="https://github.com/user-attachments/assets/95712ee1-3ed0-4d68-bc5c-d730e7626c45" />
<img width="785" height="553" alt="Screen Shot 2026-01-24 at 00 26 29" src="https://github.com/user-attachments/assets/a86f7dc3-599f-498f-8748-3b2300ceb2c9" />

### **Conclusion**

The results confirm that CNN architectures are highly effective at learning the complex visual patterns required for automated emotion recognition. To solve the business problem of scalable sentiment detection, I recommend deploying this model as a backend service for customer feedback platforms.

**Future Steps:**

* **Data Augmentation:** Implement image rotation, flipping, and zooming to address class imbalance and improve model robustness.
* **Transfer Learning:** Evaluate the performance of pre-trained models (e.g., ResNet or VGG16) to leverage features learned from larger image databases.
* **Real-Time Integration:** Adapt the model for live video stream processing to enable real-time emotional monitoring in retail or clinical environments.
