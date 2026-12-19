FROM python:3.11-alpine3.22

RUN apk add --no-cache git

WORKDIR /app
RUN git clone --depth 1 --branch fix/tydom-stale-state https://github.com/Mazuth/tydom2mqtt.git /tmp/src \
    && cp -r /tmp/src/app/* /app/ \
    && pip3 install --no-cache-dir -r /app/requirements.txt

EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD python /app/healthcheck.py
CMD ["python", "-u", "main.py"]
