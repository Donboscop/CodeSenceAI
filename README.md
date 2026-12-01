# CodeSenceAI

An AI-integrated code analysis and optimization platform combining static analysis tools with multi-LLM reasoning and predictive intelligence.

## Overview
CodeSenceAI unifies insights from static analysis engines (**SonarQube**, **Codacy**, and **DeepSource**) with advanced Large Language Model (LLM) APIs (**GPT**, **Gemini**, and **Groq**). It features 5-factor metric normalization, logistic regression weight prediction for precise code quality scoring, and Explainable AI (XAI) reporting for clear, actionable code improvements.

## Key Features
- **Multi-Tool Static Analysis Aggregation**: Integrates code quality metrics from SonarQube, Codacy, and DeepSource.
- **Multi-LLM Intelligence**: Leverages OpenAI GPT, Google Gemini, and Groq APIs for intelligent automated refactoring and security insights.
- **5-Factor Normalization & Predictive Scoring**: Employs custom 5-factor normalization and logistic regression models to compute precise quality scores.
- **Explainable AI (XAI) Reports**: Generates clear, human-understandable reports explaining code smells, vulnerabilities, and optimization recommendations.

## Tech Stack
- **Languages & Frameworks**: Python, Node.js / TypeScript
- **Static Analysis**: SonarQube, Codacy, DeepSource
- **AI & LLM Engines**: OpenAI GPT, Google Gemini, Groq API
- **Machine Learning**: Logistic Regression, 5-Factor Normalization Algorithms

## Getting Started

### Prerequisites
- Python 3.9+
- API keys for OpenAI / Gemini / Groq APIs

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Donboscop/CodeSenceAI.git
   cd CodeSenceAI
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the platform:
   ```bash
   python main.py
   ```

## License
MIT License
