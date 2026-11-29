# ai_search/ (Member 5: AI Semantic Search)

| Path | What it does |
|---|---|
| `embeddings.py` | Loads MiniLM (`all-MiniLM-L6-v2`) once; TF-IDF fallback if unavailable |
| `incidents.py` | `detect_incidents(text, candidates)`: same building + similarity ≥ 0.50 "likely same", ≥ 0.35 "similar" |
| `assistant.py` | `ask(question)`: FAISS search over the guides, ≥ 0.40 relevance, retrieval only (no external API) |
| `knowledge_base/` | Troubleshooting guides in CampusFix format (`Document:`, `Category:`, `Problem:`, …) |
