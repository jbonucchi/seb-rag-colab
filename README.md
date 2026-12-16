# Surface Energy Budget RAG Assistant (Free-Tier Colab)

A free-tier Google Colab notebook that runs a 4-bit Qwen2.5-7B model with retrieval-augmented generation (RAG) specialized in the surface energy budget and micrometeorology.

## Features
- Unsloth 4-bit inference (T4 GPU)
- RAG over a persistent knowledge base (Google Drive)
- Gradio chat interface with multi-turn history
- Coverage of SEB equations, AmeriFlux conventions, energy balance closure, Bowen-ratio residual correction, and results from Bonucchi (2025)

## Quick Start
1. Open `SEB_RAG_Colab.ipynb` in Google Colab.
2. Runtime → Change runtime type → T4 GPU.
3. Run the cells top to bottom.
4. On first run, authorize Google Drive.
5. Place your `knowledge_base.json` and `faiss_index.bin` in `/content/drive/MyDrive/SEB_RAG/` (or edit the path in Cell 4).
6. After the final cell, open the local Gradio link.

## Repository Contents
- `SEB_RAG_Colab.ipynb` — ready-to-run notebook
- Add your own `knowledge_base.json` and `faiss_index.bin` as needed

## Notes
- Free Colab sessions are ephemeral. The knowledge base and FAISS index must be reloaded from Drive each session.
- The notebook is self-contained; no other cells are required after the six startup cells.
