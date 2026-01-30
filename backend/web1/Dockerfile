ARG RUBY_VERSION=4.0.1
FROM ruby:${RUBY_VERSION}-slim-trixie

ENV LANG=C.UTF-8 \
    TZ=Asia/Tokyo \
    RUBY_YJIT_ENABLE=1 \
    RUBY_ENV=development \
    APP_ROOT=/web1

RUN apt-get update -qq && apt-get install -y \
    build-essential \
    libpq-dev \
    libyaml-dev \
    pkg-config \
    git \
    nodejs \
    curl \
    npm \
    vim \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

WORKDIR ${APP_ROOT}
COPY Gemfile Gemfile.lock ./
RUN gem install bundler && \
    bundle install --jobs 4 --retry 3
COPY . .
CMD ["bundle", "exec", "puma", "-C", "config/puma.rb"]
