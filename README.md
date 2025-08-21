# 🔍 Log Classification with Hybrid Framework

This project implements a **hybrid log classification system** that combines three complementary approaches to handle varying levels of complexity in log patterns. The framework ensures flexibility and effectiveness in processing predictable, complex, and poorly-labeled logs.

---

## ⚡ Classification Approaches

1. **Regex Rules** 📝

   * Best for simple and highly predictable log patterns.
   * Provides quick classification using predefined rules.

2. **Sentence Transformer + Logistic Regression** 🤖

   * Handles moderately complex patterns when sufficient training data is available.
   * Generates embeddings using **Sentence Transformers** and applies a **Logistic Regression** model for classification.

3. **LLM (Large Language Models)** 💡

   * Effective when labeled training data is scarce.
   * Acts as a fallback or complementary classifier for complex patterns.

![Architecture](resources/arch.png)

---

## 📂 Project Structure

* **`training/`** → Code for regex-based classification and ML model training (Sentence Transformer + Logistic Regression).
* **`models/`** → Saved embeddings and trained Logistic Regression model.
* **`resources/`** → Contains datasets, output samples, images, etc.
* **Root Directory** → Includes the FastAPI server (`server.py`).

---

## ⚙️ Setup

1. **Install dependencies**:

   ```bash
   pip install -r requirements.txt
   ```

2. **Run FastAPI server**:

   ```bash
   uvicorn server:app --reload
   ```

   Access endpoints:

   * Main: `http://127.0.0.1:8000/`
   * Swagger Docs: `http://127.0.0.1:8000/docs`
   * ReDoc: `http://127.0.0.1:8000/redoc`

---

## 🚀 Usage

1. Upload a CSV file containing logs via the FastAPI endpoint.
2. Ensure the CSV has the following columns:

   * `source`
   * `log_message`
3. The API will return a classified CSV with an added column `target_label`, indicating the predicted class for each log.

---

## ✅ Example Workflow

**Input CSV:**

```
source,log_message
systemA,Connection timeout at port 443
systemB,User login successful
```

**Output CSV:**

```
source,log_message,target_label
systemA,Connection timeout at port 443,Network Error
systemB,User login successful,Authentication
```
