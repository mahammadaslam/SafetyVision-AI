# 🛡️ SafetyVision AI

### AI-powered safety monitoring that helps identify workplace hazards and PPE violations, supporting safer construction sites, factories, and offices.

**Enterprise Workplace Safety & Intelligence Suite**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Flask](https://img.shields.io/badge/Backend-Flask-green)
![YOLOv8](https://img.shields.io/badge/Computer%20Vision-YOLOv8-orange)
![ChromaDB](https://img.shields.io/badge/Vector%20Database-ChromaDB-purple)
![LangGraph](https://img.shields.io/badge/Agentic%20AI-LangGraph-red)
![License](https://img.shields.io/badge/License-MIT-blue)

**Internship Program:** Infosys Springboard  
**Project Developer:** Mahammad Aslam  
**Project Domain:** Artificial Intelligence and Computer Vision

---

## 1. Project Overview

SafetyVision AI is an AI-powered workplace safety monitoring, compliance analysis, and intelligent incident investigation platform designed to support safer working environments.

Workplaces such as construction sites, factories, and offices generate large amounts of visual and textual information through CCTV recordings, workplace images, safety inspection reports, incident records, compliance documents, and operational manuals. Analysing these sources separately can make it difficult to identify safety violations and understand the context behind workplace incidents.

SafetyVision AI brings these capabilities together by integrating Computer Vision, Document Intelligence, Retrieval-Augmented Generation (RAG), Large Language Models (LLMs), and Agentic AI workflows into a unified platform.

The system is designed to:

- Analyse workplace images and videos to identify PPE compliance issues and potential safety hazards.
- Process safety-related documents, inspection reports, and operational manuals.
- Extract and organise relevant safety information into a searchable knowledge base.
- Retrieve relevant workplace safety policies and supporting information through RAG.
- Correlate visual detection results with relevant document information.
- Support intelligent incident investigation through LangGraph-based agentic workflows.
- Present safety insights and incident information through an interactive dashboard.

By combining visual analysis with document-based intelligence, SafetyVision AI aims to help organisations identify potential risks, understand safety compliance issues, and make more informed workplace safety decisions.

### Project Objectives

- Automate workplace image and video analysis.
- Detect Personal Protective Equipment (PPE) compliance issues.
- Identify configured workplace safety hazards.
- Process safety manuals, inspection reports, and incident documents.
- Build searchable knowledge repositories using ChromaDB.
- Integrate visual detection results with relevant safety policies.
- Implement RAG-based workplace safety question answering.
- Develop multi-step investigation workflows using LangGraph.
- Provide an interactive workplace safety dashboard.
- Generate safety and compliance reports.


### Project Reference

**Assigned Project:** VisionDesk AI – Multimodal Workplace Intelligence System  
**Project Name:** SafetyVision AI

SafetyVision AI follows the objectives, scope, modules, workflows, and functional requirements of the assigned project.

---

## 2. Key Features

| Feature | Description |
|---|---|
| Real-Time PPE & Hazard Detection | Analyse workplace images and supported video inputs using YOLOv8 |
| Document Intelligence | Extract and process information from workplace safety documents |
| OCR Processing | Extract text from supported scanned documents |
| Vector Knowledge Base | Store and retrieve document embeddings using ChromaDB |
| Incident Correlation | Connect visual observations with relevant safety information |
| Safety QA Assistant | Generate contextual answers using RAG |
| Agentic Investigation | Coordinate multi-step investigation workflows using LangGraph |
| Executive Dashboard | Display workplace safety information and analytics |
| Audit Reporting | Support incident review and compliance reporting |
| Live Camera Integration | Support configured CCTV and webcam monitoring |
| Audio Alerts | Provide configured audible alerts for relevant safety events |
| Scenario Presets | Support predefined workplace safety scenarios |
| Incident Inspector | Review available incident details and detection evidence |

*Feature availability and performance depend on the implemented modules, configuration, and testing.*

---

## 3. System Architecture

SafetyVision AI follows a modular architecture that connects visual processing, document intelligence, multimodal analysis, and agentic investigation.

### 3.1 High-Level Architecture

```mermaid
flowchart TD
    A["SafetyVision AI"] --> B["Flask Backend"]

    B --> C["Visual Intelligence"]
    B --> D["Document Intelligence"]

    C --> E["YOLOv8 / OpenCV"]
    E --> F["PPE & Hazard Detection"]

    D --> G["Text Extraction / OCR"]
    G --> H["Chunking & Embeddings"]
    H --> I["ChromaDB"]

    F --> J["Multimodal Intelligence"]
    I --> K["Document Retrieval"]

    J --> L["RAG Question Answering"]
    K --> L

    L --> M["LangGraph Agentic Workflow"]
    M --> N["Investigation Results"]

    N --> O["Dashboard & Reports"]
```

### 3.2 Repository Structure

The project is organised into frontend, backend, sample data, and AI processing modules.

```text
SafetyVision-AI/
│
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
├── app.py
│
├── sample_data/
│   ├── documents/
│   │   ├── workplace_safety_sop.txt
│   │   └── site_inspection_audit.txt
│   │
│   └── images/
│       ├── compliant_heavy_machinery.jpg
│       ├── hazard_electrial_no_ppe.jpg
│       └── ladder_fall_protection.jpg
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
└── modules/
    ├── __init__.py
    ├── vision_detector.py
    ├── document_processor.py
    ├── chunker.py
    ├── embeddings.py
    ├── vector_store.py
    ├── document_pipeline.py
    ├── incident_correlation.py
    ├── safety_qa.py
    │
    └── investigation/
        ├── __init__.py
        ├── state.py
        ├── agents.py
        ├── workflow.py
        └── run.py
```

---

## 4. Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Database Integration | Flask-SQLAlchemy |
| Authentication Security | Flask-Bcrypt |
| Computer Vision | YOLOv8, OpenCV |
| Deep Learning | PyTorch |
| Model Integration | Hugging Face Hub |
| PDF Processing | PyMuPDF |
| OCR | Pytesseract |
| Embeddings | Sentence Transformers |
| Vector Database | ChromaDB |
| Large Language Model | Google Gemini |
| Agentic AI | LangGraph |
| LLM Framework | LangChain |
| Frontend | HTML5, CSS3, JavaScript |
| Data Visualization | Chart.js |

---

# 5. Project Development – Four Milestones

The development of SafetyVision AI is organised into four milestones based on the internship project requirements.

Each milestone focuses on a specific development stage, with defined objectives, implementation activities, expected deliverables, and evaluation criteria.

## MILESTONE 1 – Visual Processing & Safety Detection

**Duration: Weeks 1–2**

### 5.1 Objective

The objective of Milestone 1 is to develop a visual processing and safety detection module capable of analysing workplace images and videos to identify PPE compliance issues and potential safety violations.

### 5.2 Implementation Activities

**1. Image Upload and Processing**

- Implement workplace image upload functionality.
- Validate supported image formats.
- Process uploaded images through the computer vision pipeline.
- Display relevant detection results.

**2. Video Upload and Processing**

- Implement workplace video upload functionality.
- Process video files using OpenCV.
- Extract frames from uploaded videos.
- Analyse extracted frames using the configured detection model.

**3. YOLOv8 Integration**

- Integrate the YOLOv8 object detection model.
- Configure supported object and PPE detection categories.
- Detect relevant workplace objects.
- Analyse visual information for configured safety conditions.

**4. PPE and Safety Violation Detection**

- Identify supported PPE categories such as hardhats, safety vests, gloves, and boots.
- Analyse configured workplace safety conditions.
- Organise detection information for review.

**5. Detection Reports**

- Display visual detection results.
- Prepare violation summaries.
- Present relevant detection information for further analysis.

### 5.3 Main Modules

| Module | Responsibility |
|---|---|
| `vision_detector.py` | Computer vision and YOLOv8 detection |
| `app.py` | Backend application and API integration |
| `frontend/index.html` | User interface |
| `frontend/style.css` | Interface styling |
| `frontend/script.js` | Frontend interaction |

### 5.4 Expected Deliverables

- Image upload and processing.
- Video upload and frame analysis.
- YOLOv8 integration.
- PPE and safety detection.
- Visual violation reports.

### 5.5 Evaluation Criteria

| Evaluation Parameter | Target |
|---|---|
| PPE Detection Accuracy | ≥90% |
| Image Input Processing | Successful |
| Video Input Processing | Successful |

**Milestone 1 Outcome:** A visual processing and safety detection module for identifying workplace safety conditions.

---

## MILESTONE 2 – Document Intelligence & Knowledge Base

**Duration: Weeks 3–4**

### 5.6 Objective

The objective of Milestone 2 is to implement a document intelligence pipeline that extracts useful information from workplace safety documents and creates a searchable knowledge repository.

### 5.7 Implementation Activities

**1. Document Upload**

- Implement document upload functionality.
- Support relevant workplace safety documents.
- Validate uploaded document formats.
- Organise documents for processing.

**2. Document Processing and Text Extraction**

- Extract text from supported PDF documents.
- Use PyMuPDF for PDF processing.
- Integrate OCR using Pytesseract for supported scanned documents.
- Prepare extracted content for further analysis.

**3. Text Preprocessing and Chunking**

- Clean extracted document text.
- Divide large documents into smaller text sections.
- Organise document content into meaningful chunks.
- Preserve relevant document context.

**4. Embedding Generation**

- Integrate Sentence Transformers.
- Convert document chunks into vector embeddings.
- Prepare embeddings for semantic search.

**5. ChromaDB Knowledge Repository**

- Integrate ChromaDB.
- Store document embeddings.
- Organise searchable document information.
- Retrieve relevant content based on user queries.

**6. Knowledge Retrieval**

- Process user queries.
- Search the knowledge repository.
- Retrieve relevant document information.
- Prepare retrieved context for AI-based question answering.

### 5.8 Main Modules

| Module | Responsibility |
|---|---|
| `document_processor.py` | Document extraction and OCR |
| `chunker.py` | Text chunking |
| `embeddings.py` | Embedding generation |
| `vector_store.py` | ChromaDB storage and retrieval |
| `document_pipeline.py` | Document processing pipeline |

### 5.9 Expected Deliverables

- Document upload functionality.
- Text extraction and preprocessing.
- OCR integration.
- Document chunking.
- Embedding generation.
- ChromaDB knowledge repository.
- Searchable document retrieval.

### 5.10 Evaluation Criteria

| Evaluation Parameter | Target |
|---|---|
| Document Extraction Accuracy | ≥95% |
| Searchable Knowledge Repository | Generated successfully |

**Milestone 2 Outcome:** A searchable workplace safety knowledge base containing relevant information extracted from safety documents.

---

## MILESTONE 3 – Multimodal RAG & Agentic Workflows

**Duration: Weeks 5–6**

### 5.11 Objective

The objective of Milestone 3 is to integrate visual intelligence with document retrieval and implement RAG-based question answering and agentic investigation workflows.

### 5.12 Implementation Activities

**1. Multimodal Intelligence Integration**

- Connect visual detection outputs with document knowledge.
- Retrieve relevant safety information.
- Combine available visual and textual context.
- Prepare information for intelligent analysis.

**2. Retrieval-Augmented Generation (RAG)**

- Implement a RAG-based question-answering system.
- Retrieve relevant document information from ChromaDB.
- Integrate retrieved context with the configured language model.
- Generate contextual workplace safety responses.

**3. Incident Correlation**

- Analyse available visual detection information.
- Retrieve relevant workplace safety policies.
- Connect visual observations with supporting document information.
- Organise related information for investigation.

**4. LangGraph Agentic Workflow**

- Define investigation states.
- Develop configured agent processing steps.
- Coordinate document retrieval and visual analysis.
- Manage workflow execution.
- Generate investigation results.

**5. AI-Based Investigation**

- Accept workplace safety queries.
- Analyse available visual and document information.
- Execute configured investigation workflows.
- Generate contextual findings and summaries.

### 5.13 Main Modules

| Module | Responsibility |
|---|---|
| `incident_correlation.py` | Visual and document correlation |
| `safety_qa.py` | RAG-based safety question answering |
| `investigation/state.py` | Investigation state management |
| `investigation/agents.py` | Agent processing |
| `investigation/workflow.py` | LangGraph orchestration |
| `investigation/run.py` | Investigation execution |

### 5.14 Expected Deliverables

- Multimodal intelligence integration.
- RAG-based question answering.
- Document retrieval integration.
- Incident correlation.
- LangGraph agentic workflows.
- Investigation results.

### 5.15 Evaluation Criteria

| Evaluation Parameter | Target |
|---|---|
| Multimodal Query Responses | Generated successfully |
| RAG Retrieval Accuracy | ≥85% |
| Agentic Workflow Execution | Operational |

**Milestone 3 Outcome:** An integrated AI intelligence engine that combines visual information and document knowledge to support workplace safety investigations.

---

## MILESTONE 4 – Dashboard & Deployment

**Duration: Weeks 7–8**

### 5.16 Objective

The objective of Milestone 4 is to develop the workplace intelligence dashboard, integrate all application modules, generate safety and compliance reports, and prepare the application for deployment.

### 5.17 Implementation Activities

**1. Dashboard Development**

- Develop an interactive workplace safety dashboard.
- Display available safety detection results.
- Present violation and compliance information.
- Organise incident information for review.
- Provide access to available AI analysis features.

**2. Analytics and Visualization**

- Display relevant workplace safety metrics.
- Present available compliance information.
- Organise incident records.
- Integrate charts and visual analytics.

**3. Safety and Compliance Reporting**

- Generate workplace safety summaries.
- Organise detection and investigation results.
- Support available report export functionality.
- Validate generated report information.

**4. Complete Application Integration**

- Integrate visual processing.
- Connect document intelligence.
- Integrate ChromaDB retrieval.
- Connect RAG question answering.
- Integrate LangGraph workflows.
- Validate dashboard and backend communication.

**5. Testing and Validation**

- Test image and video processing.
- Validate PPE detection results.
- Test document extraction.
- Validate knowledge retrieval.
- Test RAG responses.
- Verify agentic workflow execution.
- Test dashboard functionality.
- Validate compliance reports.

**6. Performance Optimization**

- Identify performance issues.
- Improve processing workflows.
- Review application error handling.
- Validate external AI service integration.
- Improve application stability.

**7. Deployment Preparation**

- Review application dependencies.
- Configure environment variables.
- Prepare model and database resources.
- Secure API credentials.
- Configure the selected deployment environment.
- Perform deployment validation.

### 5.18 Main Modules

| Component | Responsibility |
|---|---|
| `app.py` | Flask backend and application integration |
| `frontend/index.html` | Dashboard structure |
| `frontend/style.css` | Dashboard styling |
| `frontend/script.js` | Dashboard interaction |
| `modules/` | AI processing and intelligence modules |

### 5.19 Expected Deliverables

- Interactive workplace safety dashboard.
- Integrated application modules.
- Safety and compliance reporting.
- Testing and validation results.
- Performance improvements.
- Deployment-ready application.

### 5.20 Evaluation Criteria

| Evaluation Parameter | Target |
|---|---|
| Dashboard Functionality | Fully functional |
| End-to-End Workflow | Operational |
| Compliance Reports | Generated successfully |
| User Satisfaction | ≥85% |

**Milestone 4 Outcome:** A complete workplace safety intelligence application with dashboard, reporting, and deployment preparation.

---

## 6. End-to-End Application Workflow

The following workflow illustrates how the different modules interact.

```mermaid
flowchart TD
    A["User Opens SafetyVision AI"] --> B["Upload Workplace Data"]

    B --> C{"Input Type"}

    C --> D["Image / Video"]
    C --> E["Safety Documents"]

    D --> F["YOLOv8 and OpenCV"]
    F --> G["PPE and Hazard Detection"]

    E --> H["Text Extraction and OCR"]
    H --> I["Chunking and Embeddings"]
    I --> J["ChromaDB Knowledge Base"]

    G --> K["Multimodal Intelligence"]
    J --> L["Document Retrieval"]

    K --> M["RAG Question Answering"]
    L --> M

    M --> N["LangGraph Investigation"]
    N --> O["Safety Insights"]
    O --> P["Dashboard and Reports"]
```

---

## 7. Development Lifecycle

| Development Stage | Activities | Expected Output |
|---|---|---|
| Requirement Analysis | Understand project objectives and internship requirements | Project scope |
| Environment Setup | Configure Python and dependencies | Development environment |
| Milestone 1 | Visual processing and safety detection | Vision module |
| Milestone 2 | Document intelligence and knowledge base | Document module |
| Milestone 3 | RAG and agentic workflow integration | Multimodal intelligence |
| Milestone 4 | Dashboard and deployment preparation | Integrated application |
| Testing | Functional and integration testing | Validation results |
| Optimization | Improve performance and stability | Refined application |
| Deployment | Configure and validate hosting environment | Deployment-ready application |
| Documentation | Record architecture, milestones, and results | Project documentation |

---

## 8. Installation and Setup

### Prerequisites

- Python 3.10 or later.
- Git.
- Visual Studio Code or another Python IDE.
- Required model files and API credentials, where applicable.
- Internet connection for dependency installation and configured external AI services.

### Step 1: Clone the Repository

```bash
git clone https://github.com/mahammadaslam/SafetyVision-AI.git
cd SafetyVision-AI
```

### Step 2: Create a Virtual Environment

**Windows:**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root using `.env.example` as a reference.

Configure the required values:

```env
SECRET_KEY=your_secret_key
GEMINI_API_KEY=your_gemini_api_key
GOOGLE_API_KEY=your_google_api_key
```

Use the exact variable names required by the application.

**Important:** Never upload actual API keys, passwords, or private credentials to GitHub.

### Step 5: Start the Application

```bash
python app.py
```

Open the application in your browser:

```text
http://127.0.0.1:5000
```

The address and port depend on the Flask application configuration.

---

## 9. Sample Data

The project includes sample workplace safety documents and images for testing.

### Sample Documents

| File | Description |
|---|---|
| `workplace_safety_sop.txt` | Workplace safety standard operating procedures |
| `site_inspection_audit.txt` | Site inspection and audit information |

### Sample Images

| File | Description |
|---|---|
| `compliant_heavy_machinery.jpg` | Example of a compliant workplace scenario |
| `hazard_electrial_no_ppe.jpg` | Example of a workplace PPE hazard |
| `ladder_fall_protection.jpg` | Example of a ladder and fall protection scenario |

---

## 10. REST API Reference

The following endpoints are documented for the application. Their availability and request formats should be verified against the current Flask implementation.

| Endpoint | Method | Description |
|---|---|---|
| `/api/login` | POST | User authentication |
| `/api/signup` | POST | User registration |
| `/api/analyze` | POST | Image and video analysis |
| `/api/process-document` | POST | Document processing |
| `/api/correlate` | POST | Incident correlation |
| `/api/safety-qa` | POST | Safety question answering |
| `/api/investigate` | POST | AI investigation |
| `/api/dashboard/metrics` | GET | Dashboard metrics |
| `/api/dashboard/violations` | GET | Violation information |
| `/api/dashboard/update-status` | POST | Update violation status |
| `/api/dashboard/export/csv` | GET | CSV report export |

---

## 11. Testing and Validation

Testing is an important part of ensuring that the application works as expected.

The following areas should be validated:

- [ ] Application starts successfully.
- [ ] Image upload and processing work.
- [ ] Video upload and frame extraction work.
- [ ] PPE detection results are displayed.
- [ ] Document upload and extraction work.
- [ ] OCR processing works.
- [ ] Text chunking and embedding generation work.
- [ ] ChromaDB storage and retrieval work.
- [ ] RAG question answering works.
- [ ] Incident correlation works.
- [ ] LangGraph workflow executes.
- [ ] Dashboard displays application data.
- [ ] Safety reports are generated correctly.
- [ ] End-to-end application workflow is validated.

Evaluation targets represent the required project criteria. Actual accuracy and performance should be reported only after testing.

---

## 12. Deployment

The deployment phase prepares SafetyVision AI for operation in a selected hosting environment.

### Deployment Activities

1. Review project dependencies and configurations.
2. Verify all four milestone modules.
3. Configure production environment variables.
4. Prepare required model and database resources.
5. Secure API credentials.
6. Configure the selected hosting environment.
7. Configure a production application server.
8. Perform application startup tests.
9. Validate the complete application workflow.
10. Document deployment configuration and limitations.

### Deployment Validation

| Component | Validation |
|---|---|
| Flask Backend | Application starts successfully |
| Computer Vision | Detection pipeline works |
| Document Processing | Documents are processed |
| Vector Database | Retrieval works |
| AI Integration | Configured AI services respond |
| Dashboard | Interface loads correctly |
| Reporting | Reports are generated |
| Security | Credentials are protected |

**Deployment Status:** To be updated after actual deployment.

---

## 13. Future Enhancements

- Improved real-time CCTV monitoring.
- Expanded PPE and hazard detection categories.
- Advanced workplace safety analytics.
- Improved incident correlation.
- Enhanced compliance reporting.
- Role-based access control.
- Optimized video processing.
- Scalable cloud deployment.
- Advanced safety notifications.
- Additional AI-powered investigation capabilities.

---

## 14. Internship Project Disclaimer

SafetyVision AI was developed as part of the Infosys Springboard Internship program. The project focuses on applying artificial intelligence and computer vision techniques to workplace safety monitoring, PPE compliance, hazard identification, and incident analysis.

This project is submitted for internship learning and evaluation purposes. It is not an official Infosys product, and its development does not imply endorsement by Infosys.

---

## 15. License

This project is distributed under the MIT License. Refer to the `LICENSE` file in the repository for the applicable license terms and copyright notices.

---

## Project Repository

**SafetyVision AI – GitHub Repository**

[https://github.com/mahammadaslam/SafetyVision-AI](https://github.com/mahammadaslam/SafetyVision-AI)

**Developer:** Mahammad Aslam

**GitHub Profile:** [https://github.com/mahammadaslam](https://github.com/mahammadaslam)