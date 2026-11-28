FROM rust:slim AS chef

RUN apt-get update && apt-get install -y --no-install-recommends \
    pkg-config libssl-dev curl && rm -rf /var/lib/apt/lists/*

# add wasm target
RUN rustup target add wasm32-unknown-unknown

# install `cargo-binstall` for binary downloads
RUN curl -L --proto "=https" --tlsv1.2 -sSf \
    https://raw.githubusercontent.com/cargo-bins/cargo-binstall/main/install-from-binstall-release.sh | bash

# install `cargo-chef` for caching dependencies and `dx` for later builds
RUN cargo binstall -y cargo-chef dioxus-cli@0.7.10

WORKDIR /app

FROM chef AS planner

COPY . .

# generate the recipe for caching dependencies
RUN cargo chef prepare --recipe-path recipe.json

FROM chef AS builder

COPY --from=planner /app/recipe.json recipe.json

# build server dependencies based on the recipe
RUN cargo chef cook --release --package nekit-dev --no-default-features --features server \
    --recipe-path recipe.json

# build web dependencies afterwards
RUN cargo chef cook --release --package nekit-dev --target wasm32-unknown-unknown \
    --no-default-features --features web --recipe-path recipe.json

COPY . .

# bundle the web application
RUN dx bundle --web --release --package nekit-dev --debug-symbols false

FROM debian:trixie-slim AS runtime

# install `ca-certificates` for requests to work, and clean apt cache to reduce image size
RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY --from=builder /app/target/dx/nekit-dev/release/web ./nekit-dev

# listen to all interfaces and the given port
ENV IP=0.0.0.0
ENV PORT=6942

EXPOSE 6942

ENTRYPOINT ["./nekit-dev/server"]
