# LogSense

**Know which log failures matter, and why.** Log anomaly detection with evidence-grounded explanations and draft incident tickets (capstone project).

- **Live app:** https://logsense-production-24c7.up.railway.app/ (no login needed)
- **Demo video (3:40):** https://youtu.be/Fgj806s_040
- **Project page:** https://venkata-murari-sunkara.netlify.app/logsense/

![A LogSense case showing the detector flag, the three similar past cases, and the AI explanation.](docs/screenshot.png)

## What it does

- **Flags and ranks suspicious log blocks.** A trained detector scores every HDFS log block, and flagged blocks appear in a priority queue with the most urgent first.
- **Explains each case with evidence.** For a flagged block, LogSense finds the 3 most similar past cases and a language model uses them as evidence to explain the likely cause in plain English and suggest next steps.
- **Drafts an incident ticket.** A ticket is drafted from a fixed template and ends with "Generated automatically by LogSense AI — verify before taking action." A person reviews it; the app never acts on a system by itself.
- **Answers questions in a chat panel.** You can ask what has happened and what is happening in the app.

## Architecture diagram

![Architecture diagram: HDFS logs are prepared and used to train the detector and build the pgvector evidence library in PostgreSQL; when an engineer opens a case, the app checks the stored flag, finds similar past cases, and Gemini/Groq explains the result and drafts a ticket for review.](docs/architecture.png)

## How it works

**Set up once**
1. **Prepare the data.** The Loghub HDFS_v1 dataset (575,061 log blocks) is loaded into PostgreSQL. For each block, the app counts how often each of the 29 standard HDFS event templates appears.
2. **Train the detector.** A scikit-learn logistic regression model scores every block, and each block's flag and score are stored in PostgreSQL (hosted on Neon).
3. **Build the evidence library.** Each block's history is embedded with all-MiniLM-L6-v2 and stored in the same PostgreSQL database using pgvector, with an HNSW index for fast similarity search.

**Every time an engineer opens a case**
1. **Check** the stored flag and confidence for the block.
2. **Find evidence:** pgvector returns the 3 most similar past cases.
3. **Explain:** the language model (Gemini as currently configured, or Groq, chosen by one setting) writes the explanation and next steps using those cases as evidence.
4. **Draft** a ticket from a fixed template for a person to review.

The backend is a FastAPI app that also serves the HTML/CSS/JavaScript frontend.

## Results

- **Detector:** 99.88% accuracy and 0.979 F1 on anomalies, on 115,013 held-out HDFS blocks (80/20 stratified split). Only about 2.9% of blocks are anomalies, so precision (96.0%) and recall (99.9%) are reported too.
- **Explanations:** in a 300-case test (150 anomalies, 150 normal), explanations backed by retrieved evidence reached the right anomaly-or-normal call about 86% of the time, versus about 31% without evidence. These scores come from a keyword check, so treat them as estimates; they measure whether the verdict leans the right way, not whether the root cause is right.

Full evaluation details, user-testing results and limitations are on the [project page](https://venkata-murari-sunkara.netlify.app/logsense/).

## Tech stack

| Layer | Tools |
|---|---|
| Detection | Python, scikit-learn (logistic regression) |
| Records and evidence search | PostgreSQL on Neon, with pgvector |
| Embeddings | sentence-transformers (all-MiniLM-L6-v2) |
| Explanations and chat | Gemini (current), Groq with gpt-oss-120b (supported alternative) |
| App | Python backend (FastAPI), HTML, CSS, JavaScript |
| Hosting | Railway |

## Run it locally

You need Python 3.13 (the version pinned in `render.yaml`), a PostgreSQL database with the pgvector extension available (for example, a free Neon database), and API keys for Groq and, optionally, Gemini.

```bash
git clone https://github.com/venkata-murari-sunkara/logsense.git
cd logsense
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt   # installs the CPU-only PyTorch build

cp .env.example .env              # then fill in the values
```

Set up the database once, in this order. The dataset CSVs are already in `data/`. Embedding all 575,061 blocks takes a while.

```bash
python backend/scripts/init_db.py          # create tables and the pgvector extension
python backend/scripts/ingest_blocks.py    # load the HDFS blocks and labels into PostgreSQL
python backend/scripts/train_and_score.py  # train the detector and store a flag + score for every block
python backend/scripts/build_embeddings.py # embed every block and build the similarity index
```

Start the app, then open http://localhost:8000/:

```bash
uvicorn app.main:app --reload --app-dir backend
```

The health check is at `/api/health`.

### Environment variables

Names only; put the values in `.env` (which is gitignored) or in your hosting platform's settings. See `.env.example`.

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | Yes | PostgreSQL connection string (with pgvector available) |
| `GROQ_API_KEY` | Yes | Groq API key (required by the settings file even when Gemini is the selected provider) |
| `GEMINI_API_KEY` | When `LLM_PROVIDER=gemini` | Gemini API key |
| `LLM_PROVIDER` | No | `groq` (default) or `gemini` |
| `GEMINI_MODEL_NAME` | No | Defaults to `gemini-3.1-flash-lite` |
| `GROQ_MODEL_NAME` | No | Defaults to `openai/gpt-oss-120b` |
| `EMBEDDING_MODEL_NAME` | No | Defaults to `all-MiniLM-L6-v2` |

## Dataset

LogSense uses the **HDFS_v1** dataset from Loghub: 11,175,629 log messages from a single 38.7-hour Hadoop file-system run, grouped into 575,061 blocks with anomaly labels. The `data/` folder holds the per-block event-count matrix and the labels.

> Zhu, J., He, S., He, P., Liu, J., & Lyu, M. R. (2023). *Loghub: A large collection of system log datasets for AI-driven log analytics*. arXiv. https://arxiv.org/abs/2008.06448

## Limitations

- **One benchmark dataset.** LogSense is trained and tested on HDFS only, not on a company's live systems or other log formats. The 99.88% accuracy applies only to this dataset.
- **Flags are scored ahead of time,** not on live log streams. The live simulation replays stored cases.
- **No authentication or rate limiting.** The public demo has no accounts.
- **Not for confidential logs.** Real logs can contain credentials or personal information, and explanations are sent to outside AI providers. Do not use it with sensitive data without adding authentication, redaction and access controls.
- **Evidence can mislead.** When the closest past cases point the wrong way, the explanation can too, especially on normal blocks.
- **Provider gaps.** There is no automatic fallback from Gemini to Groq yet, and evaluation runs don't record which provider answered each case.

LogSense recommends and drafts; an engineer verifies and decides.

## License

[MIT](LICENSE) © 2026 Venkata Murari Sunkara
