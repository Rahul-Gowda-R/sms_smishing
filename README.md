# 🛡️ AI SMS Smishing Detector

An intelligent Android application that detects **SMS phishing (smishing)** and spam messages using a hybrid AI approach. Built with **Flutter**, the app combines an offline machine learning model, rule-based URL analysis, and trusted sender verification to classify incoming SMS messages in real time and help users identify potential cyber threats.

---

# ✨ Features

* 📩 Real-time SMS monitoring and classification
* 🤖 Offline machine learning–based spam detection
* 🔗 Phishing URL detection
* 🏦 Trusted bank and transaction message verification
* 📊 Probability-based risk scoring
* 🔔 Local notifications for suspicious messages
* 📱 Modern Flutter user interface
* ⚡ Works without requiring an internet connection for classification

---

# 🛠️ Tech Stack

| Technology                  | Purpose                         |
| --------------------------- | ------------------------------- |
| Flutter                     | Cross-platform Mobile App       |
| Dart                        | Application Logic               |
| Python                      | Machine Learning Model Training |
| Scikit-learn                | Spam Classification Model       |
| JSON                        | Model Storage                   |
| Android SMS API             | SMS Access                      |
| Flutter Local Notifications | Alert System                    |

---

# 📂 Project Structure

```text
sms_smishing/
│
├── lib/
│   ├── main.dart
│   ├── notification_service.dart
│   └── ml/
│       ├── classifier.dart
│       ├── model_loader.dart
│       └── tokenize.dart
│
├── assets/
│   └── model_new.json
│
├── android/
├── dataset.csv
├── requirements.txt
├── pubspec.yaml
└── README.md
```

---

# 🚀 Features Overview

### 🤖 AI-Based Detection

The application uses a trained machine learning classifier to analyze SMS content and calculate the probability of a message being malicious.

### 🔗 URL-Based Threat Detection

Messages containing suspicious or shortened URLs are flagged using predefined security rules.

### 🏦 Trusted Sender Verification

Legitimate banking and transaction messages are identified to reduce false positives.

### 📊 Risk Scoring

Each SMS receives a probability score indicating the likelihood of being a smishing attempt.

### 🔔 Instant Notifications

Incoming suspicious messages trigger local notifications, helping users respond quickly.

---

# ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/Rahul-Gowda-R/sms_smishing.git
cd sms_smishing
```

### Install Flutter dependencies

```bash
flutter pub get
```

### Run the application

```bash
flutter run
```

> **Note:** SMS monitoring currently targets Android devices and requires SMS permissions.

---

# 🧠 How It Works

```text
Incoming SMS
      │
      ▼
Preprocessing & Tokenization
      │
      ▼
Rule-Based Analysis
(URL Detection & Trusted Sender Check)
      │
      ▼
Machine Learning Classifier
      │
      ▼
Risk Score Generation
      │
      ▼
Safe / Smishing Classification
      │
      ▼
User Notification

---

# 🚀 Future Enhancements

* Deep learning–based NLP models
* User feedback to improve detection
* Cloud-assisted threat intelligence
* QR code phishing detection
* Multi-language SMS analysis
* Explainable AI predictions
* Detection history and analytics dashboard
* iOS support (where platform capabilities permit)

---

# 📚 Learning Outcomes

* Mobile application development with Flutter
* Machine learning model integration
* SMS classification techniques
* Rule-based security analysis
* Android permissions and background services
* Offline AI deployment on mobile devices

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push your branch.

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

# 👨‍💻 Author

**Rahul Gowda R**

* GitHub: https://github.com/Rahul-Gowda-R
* LinkedIn: https://www.linkedin.com/in/rahul-gowda-r/

---

# 📄 License

This project is intended for educational and research purposes.

---

## ⭐ Support

If you found this project useful, consider giving it a **⭐ Star** on GitHub. Your support helps improve and grow the project!
