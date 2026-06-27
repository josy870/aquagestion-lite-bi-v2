FROM python:3.11-slim

RUN pip install --no-cache-dir \
    dbt-core==1.7.4 \
    dbt-postgres==1.7.4

WORKDIR /usr/app

CMD ["dbt", "--help"]
