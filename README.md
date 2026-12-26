<p align="center"><img src=".github/assets/logo.svg" width="96" alt="AskVault logo"></p>
<h1 align="center">AskVault</h1>
<p align="center">Ask your documents questions without sending them anywhere.</p>
<p align="center"><a href="https://huggingface.co/spaces/maazxo1/TheRag"><b>Try the demo on Hugging Face</b></a></p>

![A question about lecture notes, answered from the file](images/1.png)

Some files shouldn't be pasted into a chatbot: contracts, medical letters, a thesis nobody has read yet. AskVault runs the whole thing on your own machine. Drop in a PDF, Word file, slide deck, text or Markdown, ask in plain language, and a local model answers with the passages it used.

The demo is the one exception, since it runs on Hugging Face's servers. Use it to look around, not for private files. It sleeps when idle and can take several minutes to wake up.

## <img src=".github/assets/how.svg" width="22" align="center" alt=""> How it finds an answer

The common recipe is to cut a document into chunks, find the nearest ones and hand them to a model. It fails in familiar ways, so each step here exists to fix one of them.

| Problem | What AskVault does |
|---|---|
| Small chunks are easy to find but lack context | Searches 128-token pieces, then gives the model the 1,024-token section around them |
| Meaning-based search misses names and codes | Runs keyword search (BM25) next to it and merges the two rankings |
| People don't phrase questions the way documents do | Drafts a hypothetical answer and searches with that too, along with three rewordings |
| The top twenty contain a lot of near misses | A reranker reads all twenty and keeps the best five |
| You can't tell when to trust it | Shows a confidence score and the source passages |

You can switch rewording, hypothetical answers and reranking on or off in the sidebar and see what each one is worth.

## <img src=".github/assets/look.svg" width="22" align="center" alt=""> See what it sees

The embedding map plots every piece of your document by meaning, in 3D or flat. Pieces about the same thing sit together, which makes a badly split document easy to spot.

| 3D | Flat |
|---|---|
| ![Embedding map in 3D](images/3.png) | ![Embedding map in 2D](images/4.png) |

## <img src=".github/assets/start.svg" width="22" align="center" alt=""> Run it

**With Docker.** The first start downloads about 3 GB of models. Allow 8 GB of memory, 16 if you have it.

```bash
git clone https://github.com/maazxo1/AskVault-RAG.git
cd AskVault-RAG
docker compose up --build
```

**Without Docker.** You need Python 3.11 and [Ollama](https://ollama.com/download).

```bash
ollama pull llama3.2:latest
ollama pull nomic-embed-text

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Either way, it opens at http://localhost:8000.

## <img src=".github/assets/config.svg" width="22" align="center" alt=""> Changing the parts

Copy `.env.example` to `.env` to change the basics:

| Variable | Default | What it is |
|---|---|---|
| `LLM_MODEL` | `llama3.2:latest` | Any chat model Ollama can run |
| `EMBEDDING_MODEL` | `nomic-embed-text` | Turns text into vectors; re-upload your files after changing it |
| `OLLAMA_URL` | `http://localhost:11434` | Where Ollama is listening |
| `PORT` | `8000` | Web address of the app |

Chunk sizes, how many passages to fetch and which steps are on by default are in [`config/settings.py`](config/settings.py).

## <img src=".github/assets/tests.svg" width="22" align="center" alt=""> Tests and evaluation

```bash
python -m pytest tests/unit -v
python -m pytest tests/integration -v     # needs Ollama running
python evals/run_evals.py
```

The last one asks a set of questions with known answers. It checks whether the right passage was found, how close the answer came, how long it took, and whether the confidence score really is higher when the answer is right.

## <img src=".github/assets/deploy.svg" width="22" align="center" alt=""> Hosting your own copy

The Docker image carries its own Ollama, so it runs as a Hugging Face Space on the free CPU tier: create a Space with the Docker SDK and push this repository to it. Files you upload there disappear when the Space restarts, unless you add persistent storage.

Built with FastAPI, LlamaIndex, ChromaDB and Ollama. [MIT licence](LICENSE).
