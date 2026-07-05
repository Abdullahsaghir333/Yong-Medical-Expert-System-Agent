# 🩺 Yong Medical Expert System Agent

[![Python Version](https://img.shields.io/badge/Python-3.9+-blue.svg?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit App](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)](https://streamlit.io/)
[![API Integration](https://img.shields.io/badge/Integrations-DXGPT%20%7C%20OpenAI-green?style=for-the-badge&logo=azure-functions&logoColor=white)](https://dxgpt.app/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

An advanced medical triage and differential diagnosis support agent. This system leverages state-of-the-art clinical NLP via the **DXGPT API** and generative reasoning via **OpenAI's GPT-5** to analyze complex symptom sets and return calibrated differential diagnoses, clinical rationales, and warning red flags.

---

## 🌟 Key Features

*   **Dual-Engine Diagnostic Pipeline**: Seamless support for specialized clinical triage APIs (DXGPT via Azure API Management) or OpenAI's generative language models.
*   **Interactive Streamlit Dashboard**: A user-friendly, responsive interface allowing clinicians to key in symptoms, expand structured clinical profiles, and receive instant visualizations.
*   **Deep Clinical Context Parsing**: Supports detailed patient attributes such as age group, sex, onset speed, fever status, pregnancy, comorbidities, current medications, allergies, and recent travel/exposure.
*   **Calibrated Heuristic Probabilities**: Runs custom algorithms comparing matching vs. non-matching symptoms to compute dynamic, normalized probability percentages summing to 100%.
*   **Triage Safety Guardrails**: Built-in system prompt limitations enforcing non-definitive phrasing, suppression of direct drug dosing/treatment plans, and automatic red-flag alerts for life-threatening symptoms.

---

## 🗺️ System Architecture

```mermaid
graph TD
    A([User Input: Symptoms & Clinical Context]) --> B{User Interface Mode}
    B -->|Interactive Dashboard| C[Streamlit Web UI]
    B -->|Command Line Interface| D[CLI Python Scripts]
    
    C -->|Constructed Prompt / Payload| E{Select Diagnosis Engine}
    D -->|Targeted Request| E
    
    E -->|DXGPT API Engine| F[DXGPT APIM Azure Gateway]
    E -->|OpenAI API Engine| G[OpenAI GPT-5 Model Endpoint]
    
    F -->|Raw Clinical Payload| H[DXGPT Response Extractor]
    G -->|JSON Structured Schema| I[OpenAI JSON Parser]
    
    H --> J[Heuristic Probability Calculator]
    J -->|Matches vs. Mismatches Score| K[Normalized Probability Formatter]
    I --> K
    
    K -->|Render Dataframe & Details| C
    K -->|Stdout Print Output| D
```

---

## 🚀 Getting Started

### Prerequisites

*   **Python**: Version 3.9 or higher.
*   **API Keys**:
    *   *DXGPT*: Subscription Key and Azure Base URL.
    *   *OpenAI*: Standard OpenAI Developer API Key.

---

### Installation & Setup

1.  **Clone the Repository**:
    ```powershell
    git clone https://github.com/AHA-byte/Yong-Medical-Expert-System-Agent.git
    cd Yong-Medical-Expert-System-Agent
    ```

2.  **Install Required Dependencies**:
    The system relies on Streamlit for the UI, Requests for communication, and python-dotenv for secure environment variables:
    ```powershell
    pip install -r requirements.txt
    ```

3.  **Configure Environment Variables**:
    Create a `.env` file in the root directory to store your API keys safely.
    ```env
    # DXGPT API Gateway Details
    DXGPT_SUBSCRIPTION_KEY=your_dxgpt_subscription_key_here
    DXGPT_BASE_URL=https://dxgpt-apim.azure-api.net/api

    # OpenAI API Details
    OPENAI_API_KEY=your_openai_api_key_here
    ```

> [!WARNING]
> **Security First**: Never commit your `.env` file containing active secrets to Git. The `.gitignore` in this project is pre-configured to exclude `.env` files from version tracking.

---

## 💻 Running the Application

### 1. Interactive Streamlit Dashboard (Recommended)
Launch the web interface for full differential visualization, symptoms detail expanders, and patient context modeling:
```powershell
streamlit run DxGPT_Medical_Expert_System.py
```

### 2. CLI DXGPT Diagnosis
Execute a quick diagnostic command-line query against the DXGPT endpoint with default test symptoms:
```powershell
python Dxgpt.py
```

### 3. CLI OpenAI Diagnosis
Execute a prompt-engineered triage query against OpenAI's GPT-5 model via:
```powershell
python OpenAI_Medical_Expert_System.py
```

---

## 📋 Input & Output Details

### 🧪 Sample Symptoms Input
```text
Persistent cough, Coughing up blood, Shortness of breath, Chest pain, Unexplained weight loss, Fatigue
```

### 📊 Structured Output Schema
The underlying engines strictly return and format data according to this clean JSON design structure:

| Field | Type | Description |
| :--- | :--- | :--- |
| `diagnoses` | `Array` | A collection of the top 3 differential diagnoses. |
| `diagnoses[].name` | `String` | The clinical name of the suspected pathology. |
| `diagnoses[].probability_percent` | `Number` | Calibrated percentage based on matching vs atypical symptoms. |
| `diagnoses[].rationale` | `String` | One-sentence logic explanation for this differential suggestion. |
| `red_flags` | `String` | Immediate warning signs prompting emergency room evaluation. |
| `disclaimer` | `String` | Strict clinical safety notification. |

---

## ⚖️ Safety & Clinical Disclaimer

> [!IMPORTANT]
> This application is a clinical triage research prototype designed for educational demonstration and support analysis. It does **not** provide final medical diagnoses, treatment recommendations, or drug dosing guidelines.
> *   All calculated probabilities are heuristics based on match/mismatch scores and do not reflect absolute diagnostic certainty.
> *   Patients experiencing severe symptoms (e.g., severe chest pain, sudden weakness, difficulty breathing) should immediately contact emergency medical services.
> *   Always consult a licensed medical professional for clinical evaluations and diagnosis.

---

## 📄 License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.
