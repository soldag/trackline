FROM python:3.13-alpine

ENV PORT=80 \
    UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never \
    UV_PROJECT_ENVIRONMENT=/usr/local

COPY --from=ghcr.io/astral-sh/uv:0.13.10 /uv /bin/uv

WORKDIR /app

ADD pyproject.toml uv.lock /app/
RUN apk add --update-cache --virtual build-deps build-base git \
    && uv sync --frozen --no-dev --no-install-project --no-cache \
    && apk del build-deps

ADD . /app

CMD ["python3", "main.py"]
