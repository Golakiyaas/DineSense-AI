# 🍽️ DineSense AI  
**Your AI-powered restaurant assistant — find the best restaurants, reviews, and timings instantly!** 🚀  

![n8n](https://img.shields.io/badge/Automation-n8n-orange?style=for-the-badge)
![Groq](https://img.shields.io/badge/AI-Groq%20LLaMA-blue?style=for-the-badge)
![SerpAPI](https://img.shields.io/badge/Data-SerpAPI-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Beta-yellow?style=for-the-badge)

---

## 🎥 Demo Video  
▶️[![Watch the DineSense AI Demo](https://github.com/user-attachments/assets/7372e6f6-3b8e-47f2-8792-61389fd54e53)](https://drive.google.com/file/d/1It2mqNW503HdhEuZUnCVfN-n0XVVZYWW/view?usp=sharing)  

> **Click on the photo above** ⬆️ to watch the demo video!

---

## 📌 Project Overview  
DineSense AI is an **AI-powered restaurant insights assistant** built using **n8n**, **Groq LLM chat model**, **SerpAPI**, and **memory integration**.  
Just ask simple questions like:  

- *“Best restaurants near me?”*  
- *“When does **Gangor** (restaurant name) open?”*  
- *“Where can I find the best pav bhaji in Surat?”*  

…and DineSense AI will fetch **real-time data** and give you **smart, verified answers**! ✅  

---

## ✨ Features  
- 🕒 **Opening Hours** → Know when your favorite restaurants open & close  
- ⭐ **Best-Rated Places** → Find top-rated restaurants instantly  
- 📝 **Verified Reviews** → Get accurate, cross-checked feedback  
- 🔄 **Memory-Powered Conversations** → DineSense remembers your previous questions  
- ⚡ **Automation-First** → Powered by **n8n workflows**  

---

## 🛠️ Tech Stack  
| Technology        | Purpose                          |
|-------------------|----------------------------------|
| **n8n**          | Workflow automation             |
| **Groq LLM**   | AI model for chat & reasoning   |
| **SerpAPI**      | Real-time Google search data    |
| **Memory**       | Context-aware conversations     |
| **JavaScript**   | Custom workflow scripting       |

---

## 🔄 Workflow  
```mermaid
graph TD;
    User[👤 User Query] -->|Ask about restaurants| n8n[n8n Workflow];
    n8n --> Groq[Groq LLM Model 🧠];
    n8n --> SerpAPI[SerpAPI 🌐];
    Groq --> Memory[Memory Context 🗂️];
    SerpAPI --> n8n;
    n8n --> Answer[✅ Final Verified Answer];
