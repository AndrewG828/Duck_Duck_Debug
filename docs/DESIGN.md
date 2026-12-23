# Design

Flow: upload Java files (`/api/code/scrape-java`) -> MongoDB; record voice -> Flask `/process_audio` (Whisper) -> Flask `/get_retrieved_code` (BERT embeddings in Chroma) and Express `/api/rag/rag-query` -> Flask `/query` (OpenAI) -> Flask `/tts` (ElevenLabs).

UI: React, landing page then `/debug`; duck and speech bubble with mic on the left, code view and folder upload on the right. Dark background with yellow text (`styles.css`).
