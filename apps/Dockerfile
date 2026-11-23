FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY common ./common
COPY collector ./collector
COPY controller ./controller
COPY field_web ./field_web
COPY image ./image
RUN useradd -u 10001 -r -s /usr/sbin/nologin app \
 && mkdir -p /var/lib/coldguard && chown 10001 /var/lib/coldguard
USER 10001
CMD ["python", "-m", "collector.data_collector"]
