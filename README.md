# CrewAI Fundamentals: Local & Cloud Agents with RAG 🤖

Questo progetto è una raccolta di esempi pratici e sperimentazioni sull'utilizzo di **CrewAI** in combinazione con **Ollama**. Nasce come strumento didattico per esplorare le potenzialità degli agenti AI, passando dall'esecuzione locale pura all'integrazione con servizi Cloud e sistemi RAG (Retrieval-Augmented Generation).

## 🚀 Caratteristiche del Notebook

Il notebook (`notebook_crewai_fundamentals.ipynb`) copre i seguenti scenari:

1.  **Agente Locale**: Configurazione di un agente semplice ("Racconta-storie") che gira interamente sulla macchina locale utilizzando modelli leggeri come `qwen2.5:1.5b`.
2.  **Agente Cloud (Ollama API)**: Esempio avanzato di come connettere CrewAI a endpoint remoti (es. `ollama.com` o server privati) passando header di autenticazione custom per accedere a modelli più potenti (es. `gpt-oss:120b`).
3.  **RAG (Retrieval-Augmented Generation)**: Implementazione di un sistema di ricerca documentale. Un agente "Esperto iscrizione ITS" analizza un PDF (Regolamento ITS) e risponde a domande specifiche estraendo le informazioni pertinenti.

## 🛠️ Requisiti e Installazione

Per evitare conflitti di dipendenze, si raccomanda l'uso di **Python 3.12**.