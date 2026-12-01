# Contexto de build = raíz del repo (reutiliza client/identity_token.py):
#   docker build -f gateway/Dockerfile .
# Tag legible + digest fijo (build reproducible); Dependabot propone el digest nuevo.
FROM python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016

ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /srv

COPY gateway/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY client/identity_token.py .
COPY gateway/app ./app

USER nobody
CMD ["sh", "-c", "exec uvicorn app.main:create_app --factory --host 0.0.0.0 --port ${PORT:-8080}"]
