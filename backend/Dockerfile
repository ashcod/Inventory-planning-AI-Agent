FROM python:3.11-slim

# Set working directory to app root so relative paths (../db/) work correctly
WORKDIR /app

# Copy backend source and db schema
COPY backend/ ./backend/
COPY db/schema.sql ./db/schema.sql

WORKDIR /app/backend

RUN pip install --no-cache-dir -r requirements.txt

# DB is stored in a volume at /app/db — initialize at runtime (not build time)
ENV DB_PATH=/app/db/inventory.db

EXPOSE 8000

# init_db.py is idempotent: creates schema + seeds sample data if not present
CMD ["sh", "-c", "python init_db.py && uvicorn api:app --host 0.0.0.0 --port ${PORT:-8000} --workers 2"]
