# Development Commands

This file is a quick command reference for common development tasks in this app.

Use command wrappers from this repo (`bin/...`) so you run with the project's exact gem and app configuration.

## Most-used commands

```bash
# start app + CSS watcher (recommended local workflow)
bin/dev

# run tests
bin/rails test

# run server only
bin/rails server

# open Rails console
bin/rails console

# inspect routes
bin/rails routes
```

## Day-to-day workflow

```bash
# first-time or refresh setup
bin/setup

# setup without starting the server
bin/setup --skip-server

# start server + Tailwind watcher via Procfile.dev
bin/dev

# run server only
bin/rails server

# pick a different port
PORT=4000 bin/rails server

# open app console (full Rails environment)
bin/rails console

# run arbitrary Ruby in app context
bin/rails runner "puts Product.count"

# inspect route table
bin/rails routes

# grep route table
bin/rails routes -g products

# clear logs and tmp files
bin/rails log:clear tmp:clear
```

## Tests and quality checks

```bash
# run all non-system tests
bin/rails test

# run one test file
bin/rails test test/models/product_test.rb

# run one test line
bin/rails test test/models/product_test.rb:42

# run system tests
bin/rails test:system

# run app CI pipeline (setup, lint, security, tests)
bin/ci

# lint Ruby
bin/rubocop

# security checks
bin/bundler-audit
bin/importmap audit
bin/brakeman --quiet --no-pager --exit-on-warn --exit-on-error
```

## Database and schema commands

```bash
# create/migrate if needed (safe everyday command)
bin/rails db:prepare

# apply pending migrations
bin/rails db:migrate

# rollback one migration
bin/rails db:rollback

# rollback N migrations
bin/rails db:rollback STEP=3

# check migration status
bin/rails db:migrate:status

# load seeds
bin/rails db:seed

# truncate and reseed current env
bin/rails db:seed:replant

# drop + create + migrate + seed
bin/rails db:reset

# full setup for a fresh machine
bin/rails db:setup
```

## Generators and adding new code

```bash
# list generators
bin/rails generate

# generate model
bin/rails generate model Product name:string price:decimal

# generate controller
bin/rails generate controller Products index show

# generate migration
bin/rails generate migration AddPublishedToProducts published:boolean

# run migration after generating
bin/rails db:migrate

# undo latest generator action
bin/rails destroy model Product
```

## Frontend and assets

```bash
# one-time Tailwind build
bin/rails tailwindcss:build

# watch and rebuild Tailwind on changes
bin/rails tailwindcss:watch

# clear generated Tailwind build outputs
bin/rails tailwindcss:clobber

# compile all production assets
bin/rails assets:precompile

# remove compiled assets
bin/rails assets:clobber
```

## Helpful diagnostics

```bash
# verify Zeitwerk autoloading
bin/rails zeitwerk:check

# show Rails/framework versions and configuration summary
bin/rails about

# view middleware stack
bin/rails middleware

# show TODO/FIXME/OPTIMIZE annotations
bin/rails notes

# open a DB console for the configured environment
bin/rails dbconsole
```

## Command help

```bash
# main command list
bin/rails --help

# task list
bin/rails -T

# help for a specific command
bin/rails generate --help
bin/rails db:migrate --help
```

## Docs and Markdown

```bash
# show markdownlint usage and available options
markdownlint --help

# lint all markdown files in this repo
markdownlint "**/*.md"

# lint a specific file
markdownlint DEVELOPMENT.md

# auto-fix issues where possible
markdownlint "**/*.md" --fix
```

If `markdownlint` is not installed globally, use one of these forms:

```bash
npx markdownlint-cli "**/*.md"
npx markdownlint-cli "**/*.md" --fix
```

## Bundler and dependency updates

```bash
# show gems with newer available versions
bundle outdated

# add a new gem to Gemfile and install
bundle add pundit

# update all gems allowed by Gemfile constraints
bundle update

# update only Bundler itself (and lockfile metadata)
bundle update --bundler

# conservative update for a specific gem (avoid broad transitive changes)
bundle update --conservative rubocop

# conservative update for a small set of gems
bundle update --conservative rubocop brakeman

# update one gem (non-conservative)
bundle update rubocop
```

Tip: after dependency changes, run quality checks before opening a PR:

```bash
bin/rubocop
bin/rails test
bin/brakeman --quiet --no-pager --exit-on-warn --exit-on-error
```

## Common workflows

### 1) Start work for the day

```bash
bin/setup --skip-server
bin/dev
```

### 2) Add a new model-backed feature

```bash
# generate model and migration together
bin/rails generate model Category name:string

# apply schema changes
bin/rails db:migrate

# run relevant tests (or full suite)
bin/rails test test/models/category_test.rb
```

### 3) Add or update a migration on existing tables

```bash
# generate migration
bin/rails generate migration AddArchivedToProducts archived:boolean

# migrate
bin/rails db:migrate

# if you need to tweak migration locally
bin/rails db:rollback
bin/rails db:migrate
```

### 4) Add a controller endpoint and verify routes

```bash
bin/rails generate controller Admin::Reports index
bin/rails routes -g reports
bin/rails test test/controllers/admin/reports_controller_test.rb
```

### 5) Debug a failing test quickly

```bash
# run one file
bin/rails test test/models/product_test.rb

# narrow to one example by line number
bin/rails test test/models/product_test.rb:42

# inspect app state in console if needed
bin/rails console
```

### 6) Before opening a PR

```bash
bin/rubocop
bin/bundler-audit
bin/importmap audit
bin/brakeman --quiet --no-pager --exit-on-warn --exit-on-error
bin/rails test
```

Or run the project CI wrapper:

```bash
bin/ci
```

## Official docs

- Rails Command Line guide (start here): <https://guides.rubyonrails.org/v8.0/command_line.html>
- Rails Getting Started: <https://guides.rubyonrails.org/getting_started.html>
- Active Record Migrations: <https://guides.rubyonrails.org/active_record_migrations.html>
- Testing Rails Applications: <https://guides.rubyonrails.org/testing.html>
- Debugging Rails Applications: <https://guides.rubyonrails.org/debugging_rails_applications.html>
- The Rails Command Line (latest): <https://guides.rubyonrails.org/command_line.html>
- tailwindcss-rails gem docs: <https://github.com/rails/tailwindcss-rails>
