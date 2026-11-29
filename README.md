+# ResolverAI

The inference service behind a project for comparing related claims and
detecting contradictions. MiniLM embeds the claims so semantically related
text can be paired. A DeBERTa-v3 natural language inference model classifies
each pair as entailment, contradiction, or neutral.

## Run locally

```sh
cd ai-pipeline
python -m pip install -r requirements.txt
python -m uvicorn main:app
```

Open `http://127.0.0.1:8000/docs` for the request schema. The first inference
may download pretrained model files. The optional hosted conclusion feature
reads `NVIDIA_API_KEY` from the environment or `.env`.

This repository contains the inference service. The original web interface
and document ingestion application are separate components.
