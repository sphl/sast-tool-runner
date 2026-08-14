FROM ubuntu:20.04

ENV DEBIAN_FRONTEND="noninteractive"

ENV FLAWFINDER_VERSION="2.0.19"
ENV SEMGREP_VERSION="1.24.0"
ENV INFER_VERSION="1.1.0"
ENV CODEQL_VERSION="2.12.0"

# Install core build dependencies + Clang/LLVM (incl. Clang SA)
RUN apt-get update -qq \
    && apt-get install -qqy \
        curl \
        git \
        gnupg \
        python-is-python3 \
        python3 \
        python3-pip \
        unzip \
        wget \
    && curl -fsSL https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add - \
    && echo "deb http://apt.llvm.org/focal/ llvm-toolchain-focal-12 main" \
        > /etc/apt/sources.list.d/llvm.list \
    && apt-get update -qq \
    && apt-get install -qqy \
        clang-12 \
        clang-tools-12 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* \
    && update-alternatives --install /usr/bin/clang clang /usr/bin/clang-12 100 \
    && update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-12 100 \
    && update-alternatives --install /usr/bin/scan-build scan-build /usr/bin/scan-build-12 100

RUN pip3 install --no-cache-dir poetry

# Install Flawfinder + Semgrep
RUN pip3 install --no-cache-dir \
    flawfinder==${FLAWFINDER_VERSION} \
    semgrep==${SEMGREP_VERSION}

WORKDIR /opt

# Install Infer
RUN wget -q "https://github.com/facebook/infer/releases/download/v${INFER_VERSION}/infer-linux64-v${INFER_VERSION}.tar.xz" \
    && tar -xf "infer-linux64-v${INFER_VERSION}.tar.xz" \
    && rm "infer-linux64-v${INFER_VERSION}.tar.xz" \
    && mv "infer-linux64-v${INFER_VERSION}" "infer-${INFER_VERSION}"

# Install CodeQL (tool + library)
RUN mkdir "codeql-${CODEQL_VERSION}" \
    && wget -q "https://github.com/github/codeql-cli-binaries/releases/download/v${CODEQL_VERSION}/codeql-linux64.zip" \
    && unzip -q codeql-linux64.zip \
    && rm codeql-linux64.zip \
    && mv codeql "codeql-${CODEQL_VERSION}/cli" \
    && wget -q "https://github.com/github/codeql/archive/refs/tags/codeql-cli/v${CODEQL_VERSION}.zip" \
    && unzip -q "v${CODEQL_VERSION}.zip" \
    && rm "v${CODEQL_VERSION}.zip" \
    && mv "codeql-codeql-cli-v${CODEQL_VERSION}" "codeql-${CODEQL_VERSION}/lib"

ENV PATH="/opt/infer-${INFER_VERSION}/bin:/opt/codeql-${CODEQL_VERSION}/cli:${PATH}"
