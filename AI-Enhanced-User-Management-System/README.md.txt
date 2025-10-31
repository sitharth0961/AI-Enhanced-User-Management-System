# AI-Enhanced User Management System

**AI-Enhanced User Management System** is a hybrid **Java + Python** web application that integrates Machine Learning (ML) and Natural Language Processing (NLP) for intelligent user behavior analytics, sentiment analysis, and personalized recommendations.

---

## 🚀 Project Overview
This project demonstrates a cross-language integration between **Java (Servlets + JSP)** and **Python (Flask + ML models)**.  
It analyzes user feedback, predicts sentiment, and suggests personalized events or activities using basic offline models.

---

## 🧩 Key Features
- 🧠 Predictive user behavior analytics using dummy ML data  
- 💬 Sentiment analysis with NLP (TextBlob / NLTK)  
- 🎯 Personalized recommendation engine based on user history  
- ⚙️ Hybrid setup: Java handles UI + data flow; Python handles ML logic  
- 💻 Works completely offline — no external API or database required  

---

## 🏗️ Tech Stack
| Component | Technology |
|------------|-------------|
| **Frontend / Backend** | Java Servlets, JSP |
| **ML / NLP Service** | Python, Flask, scikit-learn, TextBlob |
| **Integration** | RESTful API (JSON exchange between Java & Python) |
| **IDE / Tools** | IntelliJ IDEA, Eclipse, VS Code |
| **Version Control** | Git + GitHub |
| **Data** | Dummy CSV (for offline simulation) |

---

## 📂 Folder Structure
```
AI-Enhanced-User-Management-System/
├─ backend-java/      → Java web module (Servlets, JSP)
├─ ml-service/        → Python ML microservice
├─ assets/            → Images or documentation
├─ .gitignore
├─ LICENSE
└─ README.md
```

---

## ⚙️ Setup Instructions

### 🧩 1. Run the Python ML Service
```bash
cd ml-service
python3 -m venv venv
source venv/bin/activate     # (Windows: venv\Scripts\activate)
pip install -r requirements.txt
python app.py
```
✅ Flask service runs at: `http://127.0.0.1:5000/`

---

### 🖥️ 2. Run the Java Web App
1. Open `backend-java` in **IntelliJ IDEA** or **Eclipse**.  
2. Build the project using Maven (`mvn clean package`).  
3. Deploy the `.war` file to **Apache Tomcat** or run directly via IDE.  
4. Access your app at `http://localhost:8080/aiems/`.

---

### 🔍 3. Test It
- Enter a user name and feedback on the web form.  
- Feedback is sent to the Python ML microservice.  
- The ML model performs **sentiment analysis** and **returns suggestions** to the Java frontend.

---

## 🧠 ML/NLP Models Used
- **Sentiment Model:** Uses basic text polarity analysis with dummy data (works offline).  
- **Recommendation Engine:** Suggests random or rule-based activities depending on sentiment category (positive, negative, neutral).  

---

## 🧾 Future Enhancements
- Replace dummy models with trained ML models (e.g., sklearn pipeline).  
- Add Hibernate + MySQL for persistent storage.  
- Implement login system and role-based access.  
- Integrate charts/graphs for sentiment visualization.  

---

## 🧑‍💻 Author
**R Sidhu**  
📫 [Your Email Here]  
🌐 [Your GitHub Profile Link]  
💼 [Your LinkedIn Profile Link]  

---

## 📜 License
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
