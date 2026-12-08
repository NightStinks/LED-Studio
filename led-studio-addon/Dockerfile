# LED Studio as a Home Assistant add-on: the same container as the project's own Dockerfile, built from this
# fork's source. Everything that is yours (lights, scenes, effects, settings, logs) lives in /data, which Home
# Assistant keeps across updates and includes in its backups.
FROM python:3.12-alpine

ARG LED_STUDIO_REF=wled
RUN apk add --no-cache tzdata \
 && wget -qO /tmp/src.tar.gz "https://github.com/NightStinks/LED-Studio/archive/refs/heads/${LED_STUDIO_REF}.tar.gz" \
 && mkdir /tmp/src && tar -xzf /tmp/src.tar.gz -C /tmp/src --strip-components=1 \
 && cp -r /tmp/src/led-studio /app && cp /tmp/src/docker/start.py /start.py \
 && mv /app/studio/my-effects /app/studio/bundled-effects && rm -f /app/install.sh \
 && rm -rf /tmp/src /tmp/src.tar.gz

ENV LED_STUDIO_DATA=/data \
    LED_STUDIO_CONFIG=/data/config.json \
    LED_STUDIO_LAYOUT=/data/layout.json \
    LED_STUDIO_PORT=8097 \
    PYTHONUNBUFFERED=1

COPY run.py /run.py
STOPSIGNAL SIGINT
ENTRYPOINT ["python", "/run.py"]
