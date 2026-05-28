docker run -it --rm -e POSTGRES_USER="root"" -e POSTGRES_PASSWORD="root" -e POSTGRES_DB="ny_taxi"
-v ny_taxi_postgres_data:/var/lib/postgresql \-p 5433:5432 postgres:18

- creates a running container with db named ny_taxi

uv run pgcli -h localhost  -p 5433 -u root -d ny_taxi - logins into the running db above.
