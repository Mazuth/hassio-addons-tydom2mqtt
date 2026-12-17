ARG BUILD_FROM=ghcr.io/home-assistant/amd64-base:3.18
FROM ${BUILD_FROM}

RUN apk add --no-cache python3 py3-pip git

WORKDIR /app
RUN git clone --depth 1 --branch fix/tydom-stale-state https://github.com/Mazuth/tydom2mqtt.git /tmp/src \
    && cp -r /tmp/src/app/* /app/ \
    && pip3 install --no-cache-dir -r /app/requirements.txt

EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD python /app/healthcheck.py
CMD ["python", "-u", "main.py"]