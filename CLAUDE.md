# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Rails 8.1 CRUD notes app (`Note` has `title` and `body` only). Standard Rails conventions throughout — no API mode, no frontend framework beyond Hotwire (Turbo/Stimulus) and importmaps.

## Commands

Setup (idempotent — installs gems, prepares DB, clears logs/tmp, then starts the server):
```
bin/setup
```
Add `--skip-server` to set up without starting the server, `--reset` to also `db:reset`.

Run the dev server directly:
```
bin/dev
```

Run the full CI suite locally (setup, rubocop, gem/importmap/brakeman security audits, tests, seed replant) exactly as defined in `config/ci.rb`:
```
bin/ci
```

Tests (Minitest, not RSpec):
```
bin/rails test                      # full suite
bin/rails test test/models/note_test.rb
bin/rails test test/models/note_test.rb:8   # single test by line number
bin/rails test:system               # system tests (Capybara/Selenium), not run by bin/ci by default
```

Lint (Omakase Rubocop config — do not add custom style rules without reason, see `.rubocop.yml`):
```
bin/rubocop
```

Security scans:
```
bin/brakeman
bin/bundler-audit
bin/importmap audit
```

Database:
```
bin/rails db:prepare      # create + migrate, safe to re-run
bin/rails db:migrate
bin/rails db:seed
```

## Architecture

- **Single resource app**: `resources :notes` in `config/routes.rb` is the entire route surface (plus the default health check at `/up`). Root path is `notes#index`.
- **Controller pattern**: `NotesController` (`app/controllers/notes_controller.rb`) follows the standard Rails 7-action REST shape with a `before_action :set_note` for member actions, strong params via a private `note_params` method, and `render ... status: :unprocessable_entity` on validation failure (create/update) rather than raising.
- **Views**: `app/views/notes/_form.html.erb` is a shared partial used by both `new.html.erb` and `edit.html.erb` — always extend/modify the form there rather than duplicating markup across the two templates.
- **Validation**: `Note` only validates `title` presence. Any new fields/rules go on the model, not the controller.
- **Database**: SQLite (`storage/*.sqlite3` per environment), via `solid_cache`/`solid_queue`/`solid_cable` for Rails' database-backed adapters (no Redis).
- **Deployment**: Kamal-based (`config/deploy.yml`, `.kamal/`), containerized via the repo `Dockerfile`, served by Thruster in front of Puma.
