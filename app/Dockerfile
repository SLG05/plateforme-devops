# Image de base maintenue : corrige les vulnérabilités trouvées par Trivy.
FROM python:3.12-slim
# Applique les correctifs de sécurité Debian publiés depuis la sortie de l'image de base
RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
ARG VERSION=dev
ENV VERSION=$VERSION
EXPOSE 8080
USER 1000
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "1", "app:creer_app()"]
