# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Stack

- **Ruby** 3.4.6 / **Rails** 8.1
- **Database**: SQLite3 (via `sqlite3` gem); separate databases for cache, queue, and cable in production
- **Asset pipeline**: Propshaft (not Sprockets/Webpacker)
- **JavaScript**: ESM import maps (no Node/bundler required)
- **Frontend**: Hotwire (Turbo + Stimulus)
- **Background jobs**: Solid Queue (runs inside Puma via `SOLID_QUEUE_IN_PUMA=true`)
- **Caching**: Solid Cache
- **WebSockets**: Solid Cable
- **Deployment**: Kamal (Docker-based, see `config/deploy.yml`)
- **Linting**: RuboCop with `rubocop-rails-omakase` (omakase style, minimal overrides in `.rubocop.yml`)

## Commands

```bash
bin/setup              # Install deps, prepare DB, start server
bin/setup --skip-server  # Install deps + prepare DB only
bin/dev                # Start development server (rails server)
bin/rails test         # Run all tests (parallelized across CPUs)
bin/rails test test/models/foo_test.rb        # Run a single test file
bin/rails test test/models/foo_test.rb:42     # Run a single test by line
bin/rails test:system  # Run system tests (Capybara + Selenium)
bin/rubocop            # Lint Ruby
bin/brakeman --quiet --no-pager  # Static security analysis
bin/bundler-audit      # Audit gems for known vulnerabilities
bin/importmap audit    # Audit JS packages via importmap
bin/ci                 # Full CI pipeline (setup → lint → security → tests)
```

## Architecture

This is a fresh Rails 8.1 application with no domain logic yet. The notable structural decisions:

- **Solid Queue/Cache/Cable** replace Redis entirely; all backed by SQLite. Schemas live in `db/queue_schema.rb`, `db/cache_schema.rb`, `db/cable_schema.rb`. In production these use separate SQLite files (`storage/production_*.sqlite3`).
- **Import maps** (`config/importmap.rb`) manage JS dependencies without a JS build step. Stimulus controllers live in `app/javascript/controllers/`.
- **Active Storage** is configured with `image_processing` for image variants.
- **Tests** use Rails' built-in Minitest with fixtures (`test/fixtures/`) and parallel execution.
- **CI** (`bin/ci`) runs: setup → RuboCop → bundler-audit → importmap audit → Brakeman → `rails test` → seed test. System tests are opt-in.
