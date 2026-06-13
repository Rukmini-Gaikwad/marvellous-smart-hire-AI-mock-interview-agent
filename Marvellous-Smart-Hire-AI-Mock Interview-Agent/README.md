# Marvellous SmartHire AI Agent
---

AI-Powered Mock Interview System using LLM
Project Overview

Marvellous SmartHire AI Agent is a text-based AI Mock Interview System designed to simulate real technical interviews using Large Language Models (LLMs).

The system asks technical interview questions, accepts candidate responses through text input, evaluates answers intelligently using AI, maintains interview history, and generates a detailed performance report.

This project demonstrates the practical implementation of modern AI concepts such as AI Agents, Prompt Engineering, LLM Integration, Automated Evaluation, and Memory Management.

---

# Technologies Used
```
---
Python
Large Language Models (LLM)
AI Agents
Prompt Engineering 
File Handling
Report Generation
Object-Oriented Programming (OOP)
```
---

# Project Structure 
```
---
Project Structure
MarvellousSmartHire/
│
├── main.py
├── questions.py
├── interview_agent.py
├── report_generator.py
│
├── reports/
│   ├── report_1.txt
│   ├── report_2.txt
│   └── ...
│
└── README.md
```
---
# Workflow

```text
Start
 │
 ▼
Display Project Header
 │
 ▼
Accept Student Name
 │
 ▼
Create MockInterviewAgent Object
 │
 ▼
Display Main Menu
 │
 ├──► Full Interview Mode
 │        │
 │        ▼
 │   Load All Questions
 │        │
 │        ▼
 │   Ask Question
 │        │
 │        ▼
 │   Accept Answer
 │        │
 │        ▼
 │   Send Question + Answer to LLM
 │        │
 │        ▼
 │   Evaluate Answer
 │        │
 │        ▼
 │   Store Evaluation in Memory
 │        │
 │        ▼
 │   Continue Until Interview Ends
 │
 ├──► Topic-wise Interview Mode
 │        │
 │        ▼
 │   Display Available Topics
 │        │
 │        ▼
 │   Select Topic
 │        │
 │        ▼
 │   Load Topic Questions
 │        │
 │        ▼
 │   Ask Questions
 │        │
 │        ▼
 │   Evaluate Using LLM
 │        │
 │        ▼
 │   Store Interview History
 │
 └──► Exit
          │
          ▼
      Terminate Program

After Interview Completion
 │
 ▼
Generate Final Report
 │
 ▼
Save Report in Reports Folder
 │
 ▼
Display Report Path
 │
 ▼
End
```

---
