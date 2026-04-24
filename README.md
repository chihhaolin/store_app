# Store App

A Ruby on Rails 8.1 store application.

## Requirements

- Ruby 3.4.6
- Bundler

## Setup

```bash
bin/setup
```

This installs dependencies, prepares the database, and starts the server.

## Development

```bash
bin/dev           # start server
bin/rails console # Rails console
```

## Testing

```bash
bin/rails test                              # all tests
bin/rails test test/models/product_test.rb # single file
bin/ci                                      # full CI pipeline (lint + security + tests)
```

## Deployment

Deployed via [Kamal](https://kamal-deploy.org). See `config/deploy.yml` for server configuration.

```bash
bin/kamal deploy
```
