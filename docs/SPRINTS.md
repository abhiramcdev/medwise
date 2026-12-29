# MedWise: Sprint Tasks

The 10 stages of the final plan, grouped into 6 sprints over the same 21 working days.

| Sprint | Days | Plan stages | At the end you can |
| --- | --- | --- | --- |
| 1. Foundation and auth | 1–3 | 1 | Register, log in and call a protected route in Swagger |
| 2. Document ingestion | 4–6 | 2 | Upload a PDF and see it become searchable chunks with page numbers |
| 3. Retrieval and reranking | 7–11 | 3, 4, 5 | Compare all three retrieval configurations with numbers |
| 4. Answers and chat | 12–15 | 6, 7 | Ask questions and follow-ups and get validated citations |
| 5. Evaluation and testing | 16–17 | 8 | Show the full comparison table, with key tests passing |
| 6. UI and release | 18–21 | 9, 10 | Use the whole app in a browser from a fresh clone |

**Phase 1 (backend) ends after Sprint 5. Phase 2 (UI) is Sprint 6.**

## Flow

```mermaid
flowchart LR
    S1[Sprint 1<br/>Auth + DB] --> S2[Sprint 2<br/>PDF to vectors]
    S2 --> S3A[Sprint 3<br/>Labelled questions]
    S3A --> S3B[Sprint 3<br/>Dense, hybrid, rerank]
    S3B --> S4[Sprint 4<br/>Gemini + chat]
    S4 --> S5[Sprint 5<br/>Final evaluation]
    S5 --> S6[Sprint 6<br/>React + release]
```

Work through tasks in order; each one builds on those above it. Every task follows the same loop:

1. Read a basic explanation of the step.
2. Write the code from a short snippet.
3. Run it and check the result.
4. Tick the task and commit.

At the end of each stage, compare your work with the complete files. Start the next sprint only when every "Sprint done when" item is true.

---

## Sprint 1: Foundation and authentication (Days 1–3)

**Goal:** a running API with user accounts.

### Day 1: Project setup

- [ ] **1.1** Create the `backend/`, `frontend/`, `eval/` and `docs/` folders, `.gitignore` and `.env.example`. Keep `.env` out of Git.
- [ ] **1.2** Create the FastAPI app with a `/health` route and a settings module that reads environment variables.
- [ ] **1.3** Write the backend Dockerfile and a Compose file with the API, PostgreSQL and Qdrant, with a volume for each data store and one for uploads.
- [ ] **1.4** Check that `docker compose up` starts all three and Swagger opens at `/docs`.

### Day 2: Database and passwords

- [ ] **1.5** Connect SQLAlchemy to PostgreSQL and set up Alembic migrations.
- [ ] **1.6** Create the `users` table and run the first migration.
- [ ] **1.7** Add Argon2 password hashing and verification.
- [ ] **1.8** Build `POST /auth/register`, with email and password validation and a clear duplicate-email error.

### Day 3: Login and protected routes

- [ ] **1.9** Build `POST /auth/login`, returning a JWT with an expiry time.
- [ ] **1.10** Add a `get_current_user` dependency and a protected `GET /auth/me`.
- [ ] **1.11** Make Swagger's **Authorize** button work with the login route.
- [ ] **1.12** Set up pytest and test registration, login, a wrong password, and missing or expired tokens.

**Sprint done when**

- [ ] A user can register, log in and reach `/auth/me` in Swagger.
- [ ] Requests without a valid token get a 401.
- [ ] Data survives a container restart.

---

## Sprint 2: Document ingestion (Days 4–6)

**Goal:** an uploaded PDF becomes searchable chunks that know their page.

### Day 4: Upload and text extraction

- [ ] **2.1** Choose the public medical PDFs for the project. Check that they contain real text and may be used. *They are also the evaluation documents, so choose them now.*
- [ ] **2.2** Create the `documents` table: owner, filename, page count, status (`pending`, `processing`, `ready`, `failed`), error message.
- [ ] **2.3** Build `POST /documents` with file type and size checks. Store files under generated names, not the user's filename.
- [ ] **2.4** Extract text page by page with PyMuPDF. Record pages without text; mark the document failed if no page has any.

### Day 5: Chunking and vectors

- [ ] **2.5** Split pages into chunks of about 400 tokens with 50 overlap, never crossing a page. Count tokens with the bge tokenizer.
- [ ] **2.6** Create dense vectors with `BAAI/bge-small-en-v1.5` (384 dimensions).
- [ ] **2.7** Create sparse vectors with `Qdrant/bm25`.
- [ ] **2.8** Create one Qdrant collection holding both named vectors. Enable the IDF modifier on the sparse one, which BM25 needs, and index `user_id` and `document_id`.

### Day 6: Background processing and document management

- [ ] **2.9** Join extract → chunk → embed → store as a background task that updates the status. Mark documents left in `processing` by a restart as failed.
- [ ] **2.10** Build `GET /documents` and `GET /documents/{id}`, showing status and any pages without text.
- [ ] **2.11** Build `DELETE /documents/{id}`, removing the vectors, the file and the database row.
- [ ] **2.12** Test chunk page numbers, a scanned PDF, a corrupt file, complete deletion, and that user B cannot see or delete user A's document.

**Sprint done when**

- [ ] All project PDFs reach `ready`, with correct page numbers in the Qdrant payload.
- [ ] A PDF with no text fails with a helpful message.
- [ ] Deleting a document leaves nothing behind in Qdrant or on disk.

---

## Sprint 3: Retrieval and reranking (Days 7–11)

**Goal:** three retrieval configurations, measured the same way.

### Day 7: Evaluation dataset

- [ ] **3.1** Define the dataset format: question, answerable or not, reference answer, and a list of correct document and page pairs. *Some facts appear on more than one page.*
- [ ] **3.2** Write 40 answerable questions across all documents, mixing exact terms (drug names, doses) with paraphrased wording.
- [ ] **3.3** Write 10 on-topic questions the documents cannot answer.
- [ ] **3.4** Write 10 separate tuning questions, including a few unanswerable ones.
- [ ] **3.5** Check every label against the PDF, then freeze the 50 benchmark questions.

### Day 8: Dense search and metrics

- [ ] **3.6** Build dense top-20 search, always filtered by `user_id`. Add the bge query instruction to questions only, not chunks.
- [ ] **3.7** Add `POST /search` with a `mode` option, for testing in Swagger.
- [ ] **3.8** Write Recall@5, Precision@5 and MRR over the answerable questions, with unit tests on small hand-worked examples. Define a chunk as relevant when its document and page match a label, and Recall@5 as the share of labelled pages found.

### Day 9: Hybrid search

- [ ] **3.9** Build sparse top-20 search with the same `user_id` filter.
- [ ] **3.10** Fuse dense and sparse results with RRF and keep the top 20.
- [ ] **3.11** Test that both modes return only the current user's chunks.

### Day 10: Evaluation runner and tuning

- [ ] **3.12** Write a script that runs any mode over a question set and saves per-question results with the settings used.
- [ ] **3.13** Compare dense and hybrid on the **10 tuning questions only**. Adjust settings if needed and note why.

### Day 11: Cross-encoder reranking

- [ ] **3.14** Load `BAAI/bge-reranker-base` once at startup and rerank the 20 candidates to a top 5.
- [ ] **3.15** Add the `hybrid_rerank` mode and record its response time. *It may be slow on a CPU; that is part of the result.*
- [ ] **3.16** Check it on the tuning questions, then freeze the retrieval settings.
- [ ] **3.17** Run the 50 benchmark questions through all three modes and save the retrieval metrics.

**Sprint done when**

- [ ] `dense`, `hybrid` and `hybrid_rerank` all work through `/search`.
- [ ] Retrieval metrics are saved for all three on the same 50 questions.
- [ ] Settings are frozen, and no benchmark question was used to choose them.

---

## Sprint 4: Answers and chat (Days 12–15)

**Goal:** cited answers, follow-up questions and saved conversations.

### Day 12: Gemini answers

- [ ] **4.1** Add a Gemini client with the model name and key from config, plus a timeout and retries for rate limits.
- [ ] **4.2** Write the prompt: use only the supplied sources, cite source IDs, and say when they do not support an answer. Tell the model to treat source text as content, not instructions.
- [ ] **4.3** Request structured output: answerable or not, answer text, cited source IDs.

### Day 13: Citations and declining

- [ ] **4.4** Label the top 5 chunks with source IDs and map each ID back to its document and page.
- [ ] **4.5** Validate citations: remove IDs that were not supplied, and do not present an answer left with no valid citation as supported.
- [ ] **4.6** Return a clear "not found in your documents" response for unsupported questions.
- [ ] **4.7** Test valid, invented and missing citations with a fake Gemini client, then try the tuning questions for real.

### Day 14: Conversations

- [ ] **4.8** Create the `conversations` and `messages` tables, storing citations with each answer.
- [ ] **4.9** Build routes to create, list, open and delete conversations, limited to their owner.
- [ ] **4.10** Build `POST /conversations/{id}/messages`, which runs the full pipeline and saves both messages.

### Day 15: Follow-up questions

- [ ] **4.11** Rewrite follow-ups as standalone questions from recent messages. Skip this for the first message.
- [ ] **4.12** Handle the edge cases: no ready documents, Gemini unavailable, a cited document deleted later.
- [ ] **4.13** Test a three-turn conversation, persistence after a restart, and isolation between two users.

**Sprint done when**

- [ ] Every answer shows valid document and page citations, or clearly declines.
- [ ] "What about its side effects?" works after a question about a drug.
- [ ] Conversations survive a restart and stay private.

---

## Sprint 5: Final evaluation and testing (Days 16–17)

**Goal:** evidence of whether each retrieval step helped.

### Day 16: Run the evaluation

- [ ] **5.1** Freeze the prompt and Gemini model. Extend the runner to generate answers, saving each one so an interrupted run can resume.
- [ ] **5.2** Try the full runner on the tuning questions first.
- [ ] **5.3** Run the 50 benchmark questions through all three configurations: 150 answers. *Check your Gemini quota first; RAGAS makes further calls.*
- [ ] **5.4** Calculate RAGAS faithfulness and answer relevancy, citation accuracy, share correctly declined, and median and 95th percentile response time.

### Day 17: Analyse and test

- [ ] **5.5** Build the comparison table, with per-question wins and losses beside the averages.
- [ ] **5.6** Check a sample of RAGAS scores by hand and note any disagreements.
- [ ] **5.7** Write a short conclusion: what each step improved, what it cost in time, and which differences may be noise.
- [ ] **5.8** Run the whole test suite, fix failures, and walk through the full flow in Swagger.

**Sprint done when**

- [ ] The comparison table is complete for all three configurations.
- [ ] Authentication, isolation, ingestion, retrieval and citation tests pass.
- [ ] The backend is finished: tag it `v0.1-backend`.

---

## Sprint 6: UI and release (Days 18–21)

**Goal:** a complete app that anyone can start.

### Day 18: Frontend base and login

- [ ] **6.1** Create the React + TypeScript app with routing and an API client. Allow its origin in the backend's CORS settings.
- [ ] **6.2** Build the register and login pages, protected routes, logout and expired-session handling.
- [ ] **6.3** Build the main layout with the notice: no diagnosis or treatment advice, and no real patient records.

### Day 19: Documents

- [ ] **6.4** Build PDF upload with file checks and error messages.
- [ ] **6.5** Build the document list with status that refreshes while processing, and warnings for pages without text.
- [ ] **6.6** Add deletion with a confirmation step.

### Day 20: Chat

- [ ] **6.7** Build the conversation list and message view.
- [ ] **6.8** Build the question box with loading and error states.
- [ ] **6.9** Show citations as document name and page, and style declined answers differently.
- [ ] **6.10** Walk through the full flow in the browser with two users.

### Day 21: Release

- [ ] **6.11** Add the frontend to Compose, run migrations on startup, and keep downloaded models in a volume.
- [ ] **6.12** Write the README: architecture, setup, results, limitations and screenshots.
- [ ] **6.13** Test from a fresh clone: copy `.env.example` to `.env`, add the Gemini key, run `docker compose up`.
- [ ] **6.14** Check that no secrets are in the Git history, then tag `v1.0`.

**Sprint done when**

- [ ] Register → upload → ask → follow up → delete works in the browser.
- [ ] A fresh clone starts with one command once `.env` is filled in.
- [ ] Every deliverable in section 7 of the plan is present.

---

## Schedule risks

There is no buffer in the 21 days. These are the likeliest places to slip:

| Risk | What to do |
| --- | --- |
| **Day 7:** 60 labelled questions is a full day's work | Note question ideas while choosing and testing PDFs on Days 4–6 |
| **Day 16:** Gemini rate limits interrupt the evaluation | Check quota on Day 12 and keep the runner resumable |
| **Day 11:** reranking is slow on a CPU | Record the time and report it; if tuning runs drag, compare fewer candidates |
| **Days 18–20:** the UI takes longer than planned | Simplify styling first, then conversation management. Do not cut the evaluation |
