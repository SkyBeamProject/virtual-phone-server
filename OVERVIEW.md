# Overview

A Rust-based backend for a virtual phone service. Designed for deployment on Heroku with PostgreSQL and Diesel for migrations.

Quick deploy (per `README.md`):

1. Create a Heroku app.
2. Add the Postgres add-on: `heroku addons:create heroku-postgresql:hobby-dev`.
3. Add the Rust buildpack at index 1 (Diesel support): `heroku buildpacks:add --index 1 marcusball/heroku-buildpack-rust`.
