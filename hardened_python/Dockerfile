ARG BASE_IMAGE
ARG BASE_IMAGE_TAG
ARG PYTHON_VERSION

FROM ${BASE_IMAGE}:${BASE_IMAGE_TAG}

RUN apt-get update && apt-get install -y --no-install-recommends \
    python${PYTHON_VERSION} \
    python${PYTHON_VERSION}-dev \
    python${PYTHON_VERSION}-venv \
    python3-pip \
    python3-setuptools \
    python3-wheel \
    && rm -rf /var/lib/apt/lists/*