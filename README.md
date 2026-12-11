 🛡️ ARGUS
 Machine Learning Powered Money Laundering Detection and Investigation Platform

 Every Transaction Leaves a Trace.

ARGUS is a machine learning-powered financial crime intelligence and investigation platform designed to detect potentially illicit cryptocurrency transactions, analyze transaction networks, assess financial risk, and generate structured investigation reports.

Combining machine learning, explainable AI, graph analytics, and full-stack engineering, ARGUS provides an integrated environment for financial transaction analysis and investigation workflows.

> Disclaimer: ARGUS is an academic and portfolio project. Machine learning predictions indicate statistical suspicion, not proof of criminal activity. All results require appropriate human review.

 🚀 Key Features

- Transaction Analysis: Dataset upload, preprocessing, model training, and transaction-level predictions.
- Machine Learning: Supervised classification using multiple machine learning algorithms.
- Explainable AI: SHAP-based feature attribution for interpreting model predictions.
- Graph Intelligence: Transaction relationship analysis, network exploration, and path tracing.
- Money Flow Analysis: Investigation of upstream and downstream transaction relationships.
- Risk Intelligence: Risk assessment using machine learning predictions and graph-derived evidence.
- Investigation Management: Structured investigation cases and supporting information.
- Report Generation: Automated PDF reports for transaction analysis and investigations.


 🖥️ Application Screenshots

 Financial Investigation

![Financial Investigation](Docs/Screenshots/Financial-Investigation.png)

 Dashboard

![ARGUS Dashboard](Docs/Screenshots/Dashboard.png)

 Transaction Analysis

![Transaction Analysis](Docs/Screenshots/Transaction-Analysis.png)

 Model Training And Evaluation

![Model Training](Docs/Screenshots/Model-Training.png)

 Money Flow Intelligence

![Money Flow](Docs/Screenshots/Money-Flow.png)

 Risk Intelligence

![Risk Intelligence](Docs/Screenshots/Risk-Intelligence.png)

 Individual Transaction Analysis

![Individual Transaction Analysis](Docs/Screenshots/Individual-Transaction-Analysis.png)

 Investigation Cases

![Investigation Cases](Docs/Screenshots/Investigation-Cases.png)

 Reports

![Reports](Docs/Screenshots/Reports.png)



 🛠️ Technology Stack

| Component | Technologies |
|||
| Frontend | React, TypeScript, Vite |
| UI Framework | Tailwind CSS |
| Backend | Python, FastAPI |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Explainable AI | SHAP |
| Graph Analytics | NetworkX |
| Visualization | Recharts, React Flow |
| API Communication | REST API |
| Deployment | Vercel, Render |



 🏗️ System Architecture

```text
                    ARGUS PLATFORM
                          |
              +--+--+
              |                       |
          FRONTEND                 BACKEND
       React + TypeScript           FastAPI
              |                       |
              +--+--+
                          |
                  DATA PROCESSING
                          |
                  MACHINE LEARNING
                          |
                   EXPLAINABLE AI
                          |
                   GRAPH ANALYTICS
                          |
                  RISK INTELLIGENCE
                          |
                INVESTIGATION ENGINE
                          |
                  REPORT GENERATION
```



 📊 Core Modules

| Module | Description |
|||
| Dashboard | Centralized overview of platform activity and system status. |
| Transaction Analysis | Dataset processing, model training, evaluation, and predictions. |
| Money Flow | Graph-based transaction relationship and path analysis. |
| Risk Intelligence | Investigation risk assessment using available analytical evidence. |
| Investigation Cases | Investigation case management and supporting information. |
| Reports | Generation and management of downloadable PDF reports. |
| About ARGUS | Project information, architecture, and technology details. |
| System Status | Backend and analytical component readiness. |



 🤖 Machine Learning Pipeline

ARGUS uses supervised machine learning to classify cryptocurrency transactions based on their associated features.

 Workflow

1. Upload transaction feature, class, and graph datasets.
2. Validate and preprocess the uploaded data.
3. Prepare labeled transaction records.
4. Train and compare machine learning models.
5. Evaluate model performance using classification metrics.
6. Generate transaction-level predictions.
7. Interpret selected predictions using explainability techniques.

 Machine Learning Models

- Logistic Regression
- Random Forest
- XGBoost
- Soft-Voting Ensemble

 Evaluation Metrics

- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC
- Confusion Matrix

Model selection prioritizes held-out illicit-class F1, with PR-AUC used as a tie-breaker.

 Explainable AI

SHAP-based explanations help identify influential features contributing to model predictions.

Where SHAP execution is unavailable, a feature-ablation fallback is used.

These explanations describe model behavior and should not be interpreted as causal evidence.



 🔗 Graph Intelligence

ARGUS uses NetworkX to construct and analyze transaction networks.

Key capabilities include:

- Transaction network construction.
- Directed relationship analysis.
- Upstream and downstream neighborhood exploration.
- Shortest-path analysis.
- Network statistics.
- Suspicious-neighbor analysis.

The Money Flow module enables investigators to explore transaction relationships through available graph connections.



 ⚠️ Risk Intelligence

ARGUS combines machine learning predictions and graph-derived evidence to support investigation prioritization.

Risk scores are represented on a scale of 0–100.

| Risk Level | Score |
||:|
| Low | 0–39.99 |
| Medium | 40–69.99 |
| High | 70–89.99 |
| Critical | 90–100 |

Risk assessments are analytical indicators and do not establish criminal activity.



 📂 Dataset

 Elliptic++

ARGUS uses the Elliptic++ cryptocurrency transaction graph dataset.

| Dataset File | Description |
|||
| `txs_features.csv` | Transaction feature information |
| `txs_classes.csv` | Transaction classification labels |
| `txs_edgelist.csv` | Transaction relationship information |

 Classification Labels

| Label | Description |
|||
| 1 | Illicit |
| 2 | Licit |
| 3 | Unknown |

Note: Elliptic++ represents cryptocurrency transaction activity, not conventional banking transactions. Dataset files are not included in this repository.



 📁 Project Structure

```text
ARGUS/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── main.py
│   ├── tests/
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── types/
│   │   └── utils/
│   ├── package.json
│   └── vite.config.ts
│
├── demo/
│   ├── demo-dataset/
│   ├── generate_demo_dataset.py
│   ├── prepare_demo_run.py
│   └── README.md
│
├── Docs/
│   ├── Screenshots/
│   │   ├── Financial-Investigation.png
│   │   ├── Dashboard.png
│   │   ├── Transaction-Analysis.png
│   │   ├── Model-Training.png
│   │   ├── Money-Flow.png
│   │   ├── Risk-Intelligence.png
│   │   ├── Individual-Transaction-Analysis.png
│   │   ├── Investigation-Cases.png
│   │   └── Reports.png
│   ├── build_project_report.py
│   ├── ARGUS_Project_Report.html
│   └── ARGUS_Project_Report.pdf
│
├── render.yaml
├── README.md
└── .gitignore
```



 ⚙️ Installation And Setup

 Prerequisites

- Python 3.11+
- Node.js 18+
- npm
- Git

 1. Clone The Repository

```bash
git clone https://github.com/sujankharvi167/Argus.git
cd Argus
```

 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the environment variables using `.env.example`.

Start the backend:

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8001
```

Backend Endpoints:

- API: `http://localhost:8001`
- Swagger Documentation: `http://localhost:8001/api/docs`
- ReDoc Documentation: `http://localhost:8001/api/redoc`

 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm run dev
```

Frontend:

`http://localhost:5173`

Run both services simultaneously for complete application functionality.



 🔐 Environment Configuration

 Backend

Use `backend/.env.example` as the reference for backend environment variables.

 Frontend

Use `frontend/.env.example` to configure frontend settings.

For production deployment, configure:

```env
VITE_API_BASE_URL=your_backend_api_url
```

Never commit credentials, API keys, or actual environment files.



 🧪 Testing And Build

 Backend Tests

From the backend directory:

```bash
python -m unittest discover -s tests -p "test_*.py"
```

 Frontend Production Build

From the frontend directory:

```bash
npm run build
```



 ☁️ Deployment

ARGUS supports separate frontend and backend deployment.

| Component | Platform |
|||
| Frontend | Vercel |
| Backend | Render |

The repository includes `render.yaml` for backend deployment configuration.

Production deployment requires appropriate API configuration, CORS settings, persistent storage, and environment variables.



 🔮 Future Enhancements

- Integration with additional financial crime datasets.
- Synthetic banking transaction analysis.
- Advanced graph-based anomaly detection.
- Improved investigation prioritization.
- Enhanced transaction relationship visualization.
- Expanded investigation and compliance reporting.



 📌 Project Information

| Attribute | Details |
|||
| Project Name | ARGUS |
| Project Title | Machine Learning Powered Money Laundering Detection and Investigation Platform |
| Domain | FinTech / Financial Crime Intelligence |
| Repository | [ARGUS GitHub Repository](https://github.com/sujankharvi167/Argus) |
| Tagline | Every Transaction Leaves a Trace. |



 📜 Disclaimer

ARGUS is developed for educational, research, and portfolio purposes.

Machine learning predictions and investigation outputs are intended to support analytical workflows. They must not be treated as definitive evidence of financial crime or as a substitute for professional investigation.