# NotetakingApp

A simple Rails CRUD app for taking notes. Each note has a `title` and a `body` — create, list, view, edit, and delete notes.

## Features

- Create, list, view, edit, and delete notes
- Title is required (server-side validation)
- Strong parameters in the controller (`title`, `body` only)
- Shared form partial (`app/views/notes/_form.html.erb`) used for both new and edit

## Stack

- Ruby 3.4.9 / Rails 8.1
- SQLite (via `solid_cache`, `solid_queue`, `solid_cable` for database-backed caching/jobs/websockets — no Redis)
- Hotwire (Turbo + Stimulus), import maps (no JS bundler)
- Puma + Thruster, deployed via Kamal

## Setup

```
bin/setup
```

This installs gems, prepares the database, clears logs/tmp, and starts the dev server. Pass `--skip-server` to set up without starting the server, or `--reset` to also reset the database.

## Running the app

```
bin/dev
```

Visit `http://localhost:3000` — notes are listed at the root path.

## Running tests

```
bin/rails test              # unit/controller tests
bin/rails test:system       # system tests (Capybara/Selenium)
```

## Linting & security

```
bin/rubocop           # Omakase Rubocop style
bin/brakeman          # static security analysis
bin/bundler-audit     # gem vulnerability audit
bin/importmap audit   # JS dependency audit
```

## CI

```
bin/ci
```

Runs setup, rubocop, the security audits, and the test suite in one pass (see `config/ci.rb`).
