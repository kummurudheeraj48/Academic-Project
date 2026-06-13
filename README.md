**Privacy-Preserving On-Screen Activity Tracking in E-Learning Using Federated Learning**

**📖 Overview**
This project introduces a privacy-focused system for monitoring and classifying student engagement in e-learning environments. By leveraging Federated Learning, the system ensures that sensitive user data remains on local devices while still enabling accurate classification of on-screen activities.

The solution combines real-time monitoring with deep learning models (CNN, Decision Trees, LDA) to distinguish between productive learning and distractions, helping institutions optimize online learning strategies without violating privacy regulations.

**✨ Features**
Privacy-Preserving: No raw data leaves the user’s device. Only encrypted model updates are shared.

Federated Learning: Decentralized training across multiple devices.

Accurate Classification: Uses CNN, Decision Trees, and LDA for engagement analysis.

Real-Time Monitoring: Instant feedback on student activity.

Cost-Effective: Eliminates need for expensive cloud storage and centralized servers.

Compliance: GDPR, HIPAA, and CCPA compliant.

**🏗️ System Architecture**
The system is divided into User Modules and System Modules:

**User Modules**
Data Upload Module: Secure local storage and encrypted updates.

Data Preprocessing Module: Cleans and anonymizes data.

Algorithm Implementation Module: Runs ML models for classification.

Model Evaluation Module: Continuously tests and retrains models.

Prediction Module: Provides real-time feedback and alerts.

**System Modules**
Data Collection Module: Gathers anonymized engagement metrics.

Federated Learning Training Module: Trains models locally, shares encrypted updates.

Classification Engine: Labels activities as productive or unproductive.

Privacy-Preserving Security Module: Implements AES/SSL encryption.

Engagement Analytics & Reporting Module: Generates anonymized reports for educators.

**⚙️ Technologies Used**
Programming Language: Python

Frameworks: TensorFlow, PyTorch, Scikit-learn

Techniques: Convolutional Neural Networks (CNN), Decision Trees, Linear Discriminant Analysis (LDA)

Concepts: Federated Learning, Edge Computing, Privacy-Preserving AI

**🚀 How It Works**
Phase 1 – User Interaction & Data Collection  
Engagement data (screen focus, mouse/keyboard activity, time spent) is collected locally.

Phase 2 – Local Classification & Federated Learning  
ML models classify activities as productive or distractions. Only encrypted model updates are shared.

Phase 3 – Analytics & Reporting  
Aggregated insights are generated for educators without exposing personal data.

**📊 Advantages**
Protects user privacy

Provides accurate engagement tracking

Real-time feedback for educators

Scalable and cost-effective

Compliant with international privacy laws

**👥 Authors**

**K. Dheeraj**

B. Adarsh

Md. Farook

K. Varun Chowdary

**Guide: Mrs. Md. Mobeen, Assistant Professor**
