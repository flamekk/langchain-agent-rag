# 🚀 TP LangChain : Agent Intelligent & RAG Agentique

## 👩‍💻 Réalisé par

* Hiba Zbari

---

# 📌 Description du projet

Ce projet consiste à développer :

### 🔹 Partie 1 : Agent intelligent avec LangChain

Un agent conversationnel capable de :

* mémoriser les interactions
* utiliser des outils (tools)
* effectuer des calculs
* rechercher sur le web
* exécuter du code Python
* intégrer des middlewares avancés

### 🔹 Partie 2 : Chatbot RAG Agentique

Un chatbot basé sur le principe du **Retrieval Augmented Generation (RAG)** permettant :

* d'exploiter une base documentaire
* de rechercher des informations pertinentes
* de générer des réponses contextualisées

Une interface interactive a été développée avec **Streamlit**.

---

# ⚙️ Technologies utilisées

* Python
* LangChain
* LangGraph
* ChromaDB
* Streamlit
* OpenAI API
* DuckDuckGo Search
* Tavily (optionnel)

---

# 🧠 Partie 1 : Agent LangChain

## 🔧 Fonctionnalités

* Mémoire conversationnelle
* Tools personnalisés :

  * addition
  * multiplication
  * sauvegarde de notes
* Tools externes :

  * recherche web (DuckDuckGo)
  * exécution Python (PythonREPL)

## ⚙️ Middlewares

* Dynamic Model Selection
* Dynamic Prompt
* GuardRails (sécurité)
* Human-in-the-loop
* Gestion d’erreurs

---

# 📚 Partie 2 : RAG Agentique

## 🔄 Pipeline RAG

1. Chargement des documents
2. Découpage en chunks
3. Génération des embeddings
4. Stockage dans ChromaDB
5. Recherche via retriever
6. Génération de réponse

## 🤖 Fonctionnement

L’agent décide dynamiquement :

* s’il doit répondre directement
* ou utiliser le retriever pour chercher dans les documents

---

# 🖥️ Interface utilisateur

Interface développée avec **Streamlit** permettant :

* de tester l’agent simple
* de tester le chatbot RAG
* d’interagir facilement avec les modèles

---

# 📸 Screenshots

## 🔹 Interface principale

![Interface](screenshots/interface.png)

## 🔹 Agent simple

![Agent](screenshots/agent.png)

## 🔹 Mémoire

![Mémoire](screenshots/memory.png)

## 🔹 RAG Agent

![RAG](screenshots/rag.png)

---

# 📂 Structure du projet

```
tp_langchain_agent_rag/
│
├── part1_agent.py
├── rag_agent.py
├── app.py
├── requirements.txt
├── .gitignore
├── docs/
│   └── cours_rag.txt
└── screenshots/
    └── (images ici)
```

---

# ▶️ Installation

```bash
pip install -r requirements.txt
```

---

# ▶️ Lancement

### Partie 1

```bash
python part1_agent.py
```

### Partie 2

```bash
python rag_agent.py
```

### Interface

```bash
streamlit run app.py
```

---

# ⚠️ Sécurité

Les clés API ne sont pas incluses dans le projet.
Utiliser un fichier `.env` :

```
OPENAI_API_KEY=your_key
TAVILY_API_KEY=your_key
```

---

# 🎯 Conclusion

Ce projet démontre :

* la création d’agents intelligents
* l’utilisation de tools et middleware
* l’implémentation d’un RAG agentique
* la mise en place d’une interface utilisateur

---

# 🔗 Auteur

Projet réalisé dans le cadre du module Big Data & AI.
