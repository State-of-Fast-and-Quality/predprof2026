FROM python:3.11-slim

WORKDIR /app

# Install system deps including curl for healthcheck and libsndfile for audio
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    curl \
    libsndfile1 \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

# Pre-create data and model dirs
RUN mkdir -p /data /model

ENV DB_PATH=/data/galactic.db
ENV MODEL_PATH=/model/model.h5
ENV TRAIN_DATA_PATH=/data/train.npz
ENV PORT=5000

EXPOSE 5000

CMD ["gunicorn", "app:app", "--bind", "0.0.0.0:5000", "--workers", "2", "--timeout", "120", "--preload"]
