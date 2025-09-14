# Digital literacy agent
🧠 Digital Financial Literacy AI Agent

An AI-powered digital literacy assistant designed to help users understand and navigate essential financial concepts. The agent leverages Retrieval-Augmented Generation (RAG), IBM Cloud Lite services, and IBM Granite models to deliver accurate, contextual, and multilingual guidance on digital finance practices.

🚀 Features

📚 Retrieval-Augmented Generation (RAG): Fetches reliable information from government portals, banking websites, and educational platforms.

🌐 Multilingual Support: Provides financial literacy assistance in multiple Indian and international languages.

🔒 Safe Finance Practices: Educates users about:

Using UPI safely

Avoiding online scams

Understanding interest rates

Basics of budgeting & expense management

☁️ IBM Cloud Integration: Uses IBM Cloud Lite services for deployment, storage, and scalability.

🧩 Modular Design: Easy to extend for additional financial topics or integrations.

🛠️ Tech Stack

Language Model: IBM Granite

Frameworks: Python, LangChain

Retrieval: Vector Databases (e.g., FAISS / IBM Watson Discovery)

Deployment: IBM Cloud Lite services

Frontend (optional): React / Streamlit for chatbot interface

📂 Project Structure
digital-literacy-agent/
│── data/                  # Financial knowledge sources  
│── notebooks/             # Development & testing notebooks  
│── src/                   
│   ├── agent.py           # Core AI agent logic  
│   ├── retriever.py       # RAG implementation  
│   ├── interface.py       # Chatbot / frontend integration  
│── requirements.txt       # Python dependencies  
│── README.md              # Project documentation  
│── LICENSE                # Open-source license  

⚙️ Installation

Clone the repository:

git clone https://github.com/your-username/digital-literacy-agent.git
cd digital-literacy-agent


Create a virtual environment & install dependencies:

python -m venv venv
source venv/bin/activate   # (Linux/Mac)
venv\Scripts\activate      # (Windows)
pip install -r requirements.txt


Configure your IBM Cloud credentials in .env:

IBM_API_KEY=your_api_key
IBM_CLOUD_URL=your_service_url


Run the agent:

python src/agent.py

🎯 Use Cases

Students & beginners: Learn digital finance fundamentals interactively.

Rural communities: Multilingual financial education for wider accessibility.

Banks & NGOs: Deploy as a chatbot for financial awareness program
