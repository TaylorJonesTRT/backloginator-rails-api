# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Rails 8.0.4 API-only application for the Backloginator project. The application is configured as an API-only backend (no views or assets) using PostgreSQL as the database and includes modern Rails 8 features like Solid Cache, Solid Queue, and Solid Cable for caching, background jobs, and Action Cable respectively.

## Technology Stack

- Ruby 3.3.0
- Rails 8.0.4 (API-only mode)
- PostgreSQL database
- Puma web server
- Solid Cache (database-backed caching)
- Solid Queue (database-backed background jobs)
- Solid Cable (database-backed Action Cable)
- Docker/Kamal for deployment
- Thruster for production serving

## Development Commands

### Setup
```bash
bin/setup              # Install dependencies, prepare database, start server
bin/setup --skip-server # Setup without starting server
```

### Server
```bash
bin/dev                # Start development server (via bin/rails server)
bin/rails server       # Start Rails server directly
```

### Database
```bash
bin/rails db:prepare   # Create and migrate database
bin/rails db:migrate   # Run pending migrations
bin/rails db:reset     # Drop, create, and migrate database
bin/rails db:seed      # Load seed data
```

### Testing
```bash
bin/rails test                           # Run all tests (parallelized)
bin/rails test test/models/user_test.rb  # Run specific test file
bin/rails test test/models/user_test.rb:10 # Run specific test at line
```

### Code Quality
```bash
bin/rubocop           # Run RuboCop linter (Omakase Ruby styling)
bin/rubocop -a        # Auto-correct offenses
bin/brakeman          # Run security vulnerability scanner
```

### Console
```bash
bin/rails console     # Start Rails console
bin/rails c           # Shorthand
```

## Architecture

### API-Only Configuration
The application is configured with `config.api_only = true` in config/application.rb:10-30, which means:
- No view layer (no ERB, helpers, or assets)
- Reduced middleware stack (no session, flash, cookies by default)
- Controllers inherit from ActionController::API
- Responses are typically JSON

### Database Architecture
The application uses a multi-database setup in production with separate databases for:
- **Primary**: Main application data (api_production)
- **Cache**: Solid Cache storage (api_production_cache)
- **Queue**: Solid Queue jobs (api_production_queue)
- **Cable**: Solid Cable connections (api_production_cable)

Database schemas for these auxiliary databases are maintained in:
- db/cache_schema.rb
- db/queue_schema.rb
- db/cable_schema.rb

Development uses single database: `api_development`
Test uses single database: `api_test`

### CORS Configuration
CORS is currently disabled (commented out) in config/initializers/cors.rb. If cross-origin requests are needed, uncomment and configure the Rack::Cors middleware.

### Code Style
The project uses the rubocop-rails-omakase gem for Ruby styling, which provides Rails team's default style guide. Configuration is in .rubocop.yml.

## Deployment

The application is containerized and configured for deployment with Kamal. Docker configuration is in the Dockerfile, which:
- Uses multi-stage builds for optimized image size
- Runs as non-root user (rails:1000)
- Exposes port 80
- Uses Thruster to serve the application in production
- Requires RAILS_MASTER_KEY environment variable for production

Kamal configuration is in .kamal/ directory.

## Testing
Tests use Rails' built-in Minitest framework with parallel execution enabled (test/test_helper.rb:8). All fixtures are loaded for tests.

Test structure:
- test/controllers/ - Controller tests
- test/models/ - Model tests
- test/integration/ - Integration tests
- test/mailers/ - Mailer tests
- test/fixtures/ - Test fixtures
