# Configuratie
<sub>*Door: [[Apodemus|author-Zt-freak]]*</sub>

We gaan de databaseconnectie configureren, dit wordt in het `.env` bestand gedaan. Verder worden configuratiebestanden gebruikt voor het bewaren voor keys en om de environment in te stellen.

<details>
<summary>Zo ziet een default .env er uit</summary>

```env
# In all environments, the following files are loaded if they exist,
# the latter taking precedence over the former:
#
#  * .env                contains default values for the environment variables needed by the app
#  * .env.local          uncommitted file with local overrides
#  * .env.$APP_ENV       committed environment-specific defaults
#  * .env.$APP_ENV.local uncommitted environment-specific overrides
#
# Real environment variables win over .env files.
#
# DO NOT DEFINE PRODUCTION SECRETS IN THIS FILE NOR IN ANY OTHER COMMITTED FILES.
# https://symfony.com/doc/current/configuration/secrets.html
#
# Run "composer dump-env prod" to compile .env files for production use (requires symfony/flex >=1.2).
# https://symfony.com/doc/current/best_practices.html#use-environment-variables-for-infrastructure-configuration

###> symfony/framework-bundle ###
APP_ENV=dev
APP_SECRET=680ca8ad95828d429b46570099db4a7e
###< symfony/framework-bundle ###

###> symfony/webapp-pack ###
MESSENGER_TRANSPORT_DSN=doctrine://default?auto_setup=0
###< symfony/webapp-pack ###

###> doctrine/doctrine-bundle ###
# Format described at https://www.doctrine-project.org/projects/doctrine-dbal/en/latest/reference/configuration.html#connecting-using-a-url
# IMPORTANT: You MUST configure your server version, either here or in config/packages/doctrine.yaml
#
# DATABASE_URL="sqlite:///%kernel.project_dir%/var/data.db"
# DATABASE_URL="mysql://app:!ChangeMe!@127.0.0.1:3306/app?serverVersion=8&charset=utf8mb4"
DATABASE_URL="postgresql://app:!ChangeMe!@127.0.0.1:5432/app?serverVersion=14&charset=utf8"
###< doctrine/doctrine-bundle ###

###> symfony/messenger ###
# Choose one of the transports below
# MESSENGER_TRANSPORT_DSN=doctrine://default
# MESSENGER_TRANSPORT_DSN=amqp://guest:guest@localhost:5672/%2f/messages
# MESSENGER_TRANSPORT_DSN=redis://localhost:6379/messages
###< symfony/messenger ###

###> symfony/mailer ###
# MAILER_DSN=null://null
###< symfony/mailer ###
```

</details>

## Databaseconfiguratie

In het deel `DATABASE_URL` kan je je connection string voor je database plaatsen.

> ***LET OP!*** Als je project publiek is op bijvoorbeeld GitHub, plaats dan **NOOIT** je connection string van een database die niet je localhost is in de .env! Je connection string bevat je inloggegevens. Het is beter om in production de environment settings van je web server te gebruiken.

Hier is een voorbeeld van een MySQL connection string: `"mysql://username:password@127.0.0.1:3306/DatabaseSchemaNaam?serverVersion=8&charset=utf8mb4"`

> Handig om te weten: Het domein `localhost` komt by default over met het IP-adres `127.0.0.1`. Deze twee dingen betekenen onder normale omstandigheden hetzelfde, namelijk: je lokale computer.

Let op dat je het juiste poortnummer gebruikt. Normaal gesproken is dit `3306` voor MySQL.

Als je een andere soort connection string nodig hebt kan [deze site](https://www.connectionstrings.com/) handig zijn.

## App Environment

Symfony heeft standaard die soorten app enviornments: `prod`, `dev` en `test`. Elke van deze modi kan gebruik maken van zijn eigen configuratie.

Dit kan worden ingesteld in het deel `APP_ENV`.

Op dit moment hoef je dit nog niet aan te passen, maar het is goed om te weten dat dit er is.