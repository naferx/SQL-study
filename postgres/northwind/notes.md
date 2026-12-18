
docker compose up -d

SELECT * FROM northwind.public.categories


/Users/naf/projects/playground/SQL-study/postgres/northwind/export.csv
public.categories

COPY public.categories FROM '/Users/naf/projects/playground/SQL-study/postgres/northwind/export.csv';

northwind=# \copy public.categories FROM '/Users/naf/projects/playground/SQL-study/postgres/northwind/export.csv' WITH (FORMAT csv, HEADER true, DELIMITER ',');
COPY 1