_# PromptChain-Studio

Visual prompt chain builder with testing, versioning, and performance analytics for LLM workflows.

![PromptChain-Studio Cover](images/cover.png)

## 🚀 Features

- **Visual Workflow Builder**: Design and build complex prompt chains with a drag-and-drop interface.
- **A/B Testing**: Test different versions of your prompt chains to see which performs best.
- **Versioning**: Keep track of all your prompt chain versions and easily roll back to previous versions.
- **Performance Analytics**: Get detailed analytics on the performance of your prompt chains.

## 🛠️ Tech Stack

- **Python**: Core programming language.
- **React**: For the frontend visual builder.
- **FastAPI**: For the backend API.
- **PostgreSQL**: For storing prompt chain data.
- **LangChain**: For executing prompt chains.

## 📦 Installation

```bash
# Backend
pip install -r requirements.txt
uvicorn api.main:app --reload

# Frontend
cd frontend
npm install
npm start
```

## Usage

1.  **Launch the Studio**: Start both the backend and frontend services.
2.  **Design a Chain**: Use the visual builder to create a new prompt chain.
3.  **Test and Deploy**: Test your chain and then deploy it as an API endpoint.
_
