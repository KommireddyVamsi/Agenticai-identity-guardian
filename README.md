# AgenticAI Identity Guardian

## AI Data Validation Agent

### Overview

This project demonstrates an Agentic AI solution designed to eliminate manual bottlenecks caused by poor data quality in Identity Management (IDM) systems.

The AI Data Validation Agent automatically processes incoming user data, cleans inconsistencies, validates records, and outputs structured datasets. This significantly improves efficiency, accuracy, and scalability.

---

### Problem Statement

Organizations often receive user profile data with:

* Garbage or special characters
* Incorrect formats (emails, IDs, etc.)
* Missing mandatory fields

#### Challenges

* Manual data correction by admin teams
* Delays in user onboarding and access provisioning
* Increased support tickets and operational overhead

**Manual Effort:**
Approximately 2–3 hours per 1,000 records

---

### Solution: AI Data Validation Agent

An end-to-end automated pipeline that replaces manual processing with intelligent validation.

#### Process Flow

1. Upload File

   * Accepts raw `.txt` input files

2. AI Processing

   * Cleans and standardizes data
   * Removes invalid characters
   * Normalizes formats

3. Validation Engine

   * Identifies invalid or incomplete records
   * Applies predefined validation rules

4. Output Generation

   * Valid Records File
   * Invalid Records File

---

### Business Impact

#### Key Outcomes

* Faster data processing and onboarding
* Reduced incidents and system errors
* Significant reduction in manual effort
* Ability to handle large datasets efficiently
* Improved compliance with data standards

---

### Architecture (High-Level)

```
Input TXT File
      ↓
AI Processing Layer
      ↓
Validation Engine
      ↓
-----------------------
| Valid Data Output   |
| Invalid Data Output |
-----------------------
```

---

### Features

* Automated data cleaning
* Rule-based validation
* Structured output segregation
* Scalable for large datasets
* Reduced human intervention

---

### Project Structure

```
├── input/              # Raw input files
├── output/
│   ├── valid/          # Clean and valid records
│   └── invalid/        # Rejected records
```


---

### How to Run

```bash
# Clone the repository
git clone https://github.com/KommireddyVamsi/Agenticai-identity-guardian.git

# Go to project folder
cd ai-file-chat-app

# Start the application
python app.py
```

Open your browser and go to:
[http://127.0.0.1:5000/](http://127.0.0.1:5000/)

Upload your file and the system will automatically process and generate the results.

---

### Configuration

Before running the app, update your Azure OpenAI credentials in `app.py`:

```python
AZURE_OPENAI_ENDPOINT = "your-endpoint"
AZURE_OPENAI_API_KEY = "your-api-key"
```

Make sure these values are set correctly for the application to work.

---


---

### Future Enhancements

* Integration with real-time IDM systems
* API-based validation service
* Machine learning-based anomaly detection
* Dashboard for monitoring and analytics
