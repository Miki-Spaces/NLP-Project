# Natural Language Processing

รวมผลงาน **Natural Language Processing (NLP)** 

## 📁 โครงสร้างโปรเจกต์ (Project Structure)

โปรเจกต์นี้ประกอบด้วยหัวข้อหลักต่างๆ ดังนี้:

### 1. Word Embedding
- การสร้างโมเดล Word2Vec (Building Word2Vec models)
- การใช้งาน Pre-trained Word2Vec

### 2. Text Classification & Sentiment Analysis
- **Exploratory Sentiment Analysis:** วิเคราะห์ความรู้สึกจากข้อมูล Amazon และ IMDB
- **Sentiment Tweets:** วิเคราะห์ความรู้สึกจากข้อความบน Twitter
- **Text Classification:** ระบบคัดแยก Spam Email

### 3. Advanced NLP & Applications
- **Chat bot Cosine Similarity:** ระบบแชทบอทพื้นฐานที่ใช้ความคล้ายคลึงของเวกเตอร์ (Cosine Similarity)
- **Question Classifier using ANN:** ระบบคัดแยกประเภทคำถามโดยใช้ Artificial Neural Network (ANN)

---

## 🛠 การเตรียมสภาพแวดล้อม (Environment Setup)

เพื่อให้สามารถรันโค้ดในโปรเจกต์นี้ได้ คุณจำเป็นต้องมี:
- **Python 3.x**
- **Jupyter Notebook** หรือ **VS Code** (พร้อมส่วนขยาย Jupyter)

### ไลบรารีที่จำเป็น (Required Libraries)
คุณสามารถติดตั้งไลบรารีที่จำเป็นได้ผ่านคำสั่ง:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn nltk gensim tensorflow keras
```

---

## 📊 ข้อมูล (Datasets)
โปรเจกต์นี้มีการใช้ Dataset หลากหลาย เช่น:
- IMDB Dataset (Sentiment)
- Amazon Cells Labelled
- Spam Email Classification
- Sentiment Tweets
- Reviews Data (ขนาดใหญ่ - ถูกยกเว้นใน .gitignore)

---

## 📝 บันทึกเพิ่มเติม
- ไฟล์ข้อมูลที่มีขนาดใหญ่มาก (เช่น `reviews_data.txt`) ถูกระบุไว้ใน `.gitignore` เพื่อความสะดวกในการจัดการ Repository บน GitHub
