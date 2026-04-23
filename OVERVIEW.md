# Overview

Backend for a virtual phone service, designed for deployment on Heroku with PostgreSQL and Diesel migrations. Note: the repository contains both a Rust code base and a PHP-flavored `Procfile` (`vendor/bin/heroku-php-nginx`) — review both to understand which stack is active before deploying.

Quick deploy (per `README.md`):

1. Create a Heroku app.
2. Add the Postgres add-on: `heroku addons:create heroku-postgresql:mini`.
3. Add the Rust buildpack at index 1 (Diesel support): `heroku buildpacks:add --index 1 https://github.com/marcusball/heroku-buildpack-rust`.
