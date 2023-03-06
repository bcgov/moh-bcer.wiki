# BCER-API build and tag docker image
1. Created database in AWS Aurora Postgres, provided conncetion information to app team.
    see ./aurora_create_db.sql for script

2. Docker, from the app folder
    docker build -f ./Dockerfile.dev -t bcer-api-dev .
    docker run -p 4000:4000/tcp bcer-api-dev:latest

# BCER-RETAILER deploy to s3 bucket

# BCER-DATAPORTAL deploy to s3 bucket