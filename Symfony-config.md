We gaan de databaseconnectie configureren, dit wordt in het `.env` bestand gedaan. Verder worden configuratiebestanden gebruikt voor het bewaren voor keys en om de environment in te stellen.
## App Environment

Symfony heeft standaard die soorten app enviornments: `prod`, `dev` en `test`. Elke van deze modi kan gebruik maken van zijn eigen configuratie.

Dit kan worden ingesteld in het deel `APP_ENV`.

Op dit moment hoef je dit nog niet aan te passen, maar het is goed om te weten dat dit er is.

## Databaseconfiguratie

In het deel `DATABASE_URL` kan je je connection string voor je database plaatsen.

> ***LET OP!*** Als je project publiek is op bijvoorbeeld GitHub, plaats dan **NOOIT** je connection string van een database die niet je localhost is in de .env! Je connection string bevat je inloggegevens. Het is beter om in production de environment settings van je web server te gebruiken.

