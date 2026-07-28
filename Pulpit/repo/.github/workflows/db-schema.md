# Schemat bazy danych

Tabela offers:
- offer_id SERIAL PRIMARY KEY
- external_id TEXT
- price NUMERIC(12,2)
- location GEOGRAPHY(POINT,4326)
- hash TEXT
- first_seen TIMESTAMP
- last_seen TIMESTAMP

