# RAG Queue — Commands

Run everything from `D:\Python learn\chaicode` with the venv active:

```powershell
.\venv\Scripts\activate
```

## Docker (Redis + Qdrant)

```powershell
docker compose up -d        # start (run where docker-compose.yml is)
docker ps                   # check running
docker compose down         # stop
```

Or without compose:

```powershell
docker run -d --name redis  -p 6379:6379 redis:7
docker run -d --name qdrant -p 6333:6333 -p 6334:6334 qdrant/qdrant
```

## Ingest the PDF (run once)

```powershell
python -m rag_async_distr_queue.app.ingestion
```

## FastAPI (terminal 1)

```powershell
python -m rag_async_distr_queue.main
```

## Worker (terminal 2)

```powershell
rq worker --url redis://localhost:6379 --worker-class rq.SimpleWorker
```

(`SimpleWorker` is required on Windows, or jobs stay `queued`.)

## Addresses

| Service | Address | Browser? |
|---------|---------|----------|
| FastAPI | http://localhost:8000/docs | yes |
| Qdrant  | http://localhost:6333/dashboard | yes |
| Redis   | localhost:6379 | no (not HTTP) |

## Using it

```
POST /chat?query=...     -> { "job_id": "..." }
GET  /result/{job_id}    -> the answer (after worker finishes)
```

## Inspect Redis

```powershell
docker exec -it <redis-container> redis-cli
KEYS *
exit
```