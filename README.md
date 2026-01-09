This is a fantastic roadmap. Since you are starting from scratch and need to meet all the **Mandatory Technical Requirements** (Local LLM, Distributed Architecture, Chairman Separation), we will build this in a modular way.

To ensure your team gets the **Bonus Points** for model health checks and a clear visualization of the workflow, we will structure the project into three main parts: **Config**, **Backend (The Orchestrator)**, and **Frontend (The Dashboard)**.

---

### 📂 Project Structure

Create this folder structure on your main PC (The Chairman's PC):

```text
llm-council-local/
├── backend/
│   ├── __init__.py
│   ├── config.py       # Distributed Network Map
│   ├── council.py      # Stage 1, 2, & 3 Logic
│   └── main.py         # FastAPI REST Server
├── frontend/
│   └── dashboard.py    # Streamlit UI
├── requirements.txt    # Dependencies
└── README.md           # Documentation & AI Statement

```

---

### 🛠️ Step 1: The Network Map (`backend/config.py`)

This file fulfills the **Distributed Architecture** requirement. You must put your teammates' real ngrok URLs here.

```python
# backend/config.py

COUNCIL_MEMBERS = {
    "Member_1": {
        "url": "https://your-friend-1.ngrok-free.app", 
        "model": "smollm2:latest"
    },
    "Member_2": {
        "url": "https://your-friend-2.ngrok-free.app",
        "model": "gemma2:2b"
    },
    "Chairman": {
        "url": "http://localhost:11434", # Running locally on your PC
        "model": "llama3.2:1b"
    }
}

COUNCIL_MODELS = ["Member_1", "Member_2"]
CHAIRMAN_MODEL = "Chairman"
TIMEOUT = 60 # Seconds

```

---

### 🧠 Step 2: The Logic (`backend/council.py`)

This script handles the **3-Stage Workflow** using standard REST calls to Ollama.

```python
# backend/council.py
import httpx
import asyncio
from backend.config import COUNCIL_MEMBERS, COUNCIL_MODELS, CHAIRMAN_MODEL

async def call_ollama(node_name, prompt):
    node = COUNCIL_MEMBERS[node_name]
    try:
        async with httpx.AsyncClient() as client:
            response = await client.post(
                f"{node['url']}/api/generate",
                json={"model": node['model'], "prompt": prompt, "stream": False},
                timeout=60.0
            )
            return response.json().get("response", "")
    except Exception as e:
        return f"Error from {node_name}: {str(e)}"

async def run_council_stages(user_query):
    # STAGE 1: First Opinions
    tasks = [call_ollama(m, user_query) for m in COUNCIL_MODELS]
    responses = await asyncio.gather(*tasks)
    results = dict(zip(COUNCIL_MODELS, responses))

    # STAGE 2: Review & Ranking (Anonymized)
    rankings = {}
    for reviewer in COUNCIL_MODELS:
        others_text = "\n".join([f"Option: {res}" for m, res in results.items() if m != reviewer])
        ranking_prompt = f"Review these answers to: '{user_query}'. Rate each out of 10. Just give the number.\n{others_text}"
        rankings[reviewer] = await call_ollama(reviewer, ranking_prompt)

    # STAGE 3: Chairman Synthesis
    context = "\n".join([f"{m}: {res}" for m, res in results.items()])
    ranks = "\n".join([f"{m} Review: {rank}" for m, rank in rankings.items()])
    chairman_prompt = f"As Chairman, synthesize a final answer. Original query: {user_query}\n\nAnswers:\n{context}\n\nRankings:\n{ranks}"
    
    final_answer = await call_ollama(CHAIRMAN_MODEL, chairman_prompt)
    
    return {
        "responses": results,
        "rankings": rankings,
        "final_response": final_answer
    }

```

---

### 🖥️ Step 3: The API Server (`backend/main.py`)

This runs your PC as the **Orchestrator**.

```python
# backend/main.py
from fastapi import FastAPI
from backend.council import run_council_stages
import uvicorn

app = FastAPI()

@app.get("/health")
def health():
    return {"status": "online"}

@app.post("/api/chat")
async def chat(payload: dict):
    query = payload.get("query")
    return await run_council_stages(query)

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000)

```

---

### 📊 Step 4: The Presentation Dashboard (`frontend/dashboard.py`)

This meets the **Bonus Requirement** for Model Health and Side-by-Side comparison.

```python
# frontend/dashboard.py
import streamlit as st
import requests
import pandas as pd
from backend.config import COUNCIL_MEMBERS

st.set_page_config(page_title="LLM Council", layout="wide")
st.title("🏛️ Distributed LLM Council")

# Health Checks (Bonus Idea)
st.sidebar.title("📡 Node Status")
for name, info in COUNCIL_MEMBERS.items():
    try:
        r = requests.get(f"{info['url']}/api/tags", timeout=2)
        status = "🟢 Online" if r.status_code == 200 else "🔴 Error"
    except:
        status = "🔴 Offline"
    st.sidebar.write(f"**{name}:** {status}")

# User Interaction
query = st.text_input("Ask the Council:", "What is the future of local AI?")

if st.button("Start Deliberation"):
    with st.spinner("Council is deliberating..."):
        res = requests.post("http://localhost:8000/api/chat", json={"query": query})
        data = res.json()
        
        # Stage 1 View
        st.subheader("Stage 1: Opinions")
        cols = st.columns(len(data['responses']))
        for i, (name, text) in enumerate(data['responses'].items()):
            cols[i].text_area(f"Node: {name}", text, height=200)

        # Stage 2 View
        st.subheader("Stage 2: Rankings")
        st.json(data['rankings'])

        # Stage 3 View
        st.subheader("👑 Final Chairman Response")
        st.success(data['final_response'])

```

---

### 📝 Final Checklist for the Demo

1. **Requirement 1:** Ensure all 3 laptops have **Ollama** installed and the models pulled.
2. **Requirement 2:** Ensure your teammates run `ngrok http 11434` and give you the links.
3. **Requirement 3:** Update `backend/config.py` with the new links right before the demo.
4. **Run:** * Terminal 1: `python3 -m backend.main`
* Terminal 2: `streamlit run frontend/dashboard.py`



**Would you like me to help you write the "Technical Report" or the "Generative AI Usage Statement" for your README?**
