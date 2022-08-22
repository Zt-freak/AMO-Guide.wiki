# Een Symfony-project opzetten
<sub>*Door: [[Apodemus|author-Zt-freak]]*</sub>

We gaan een nieuw Symfony-project opzetten genaamd "AMOguide". Open je terminal naar keuze en ga naar een folder waar je je projecten in zet. Sommige editors hebben zelf ook een integrated console. In Visual Studio Code kan je de toetsencombinatie `` Ctrl+ ` `` gebruiken om een terminal te openen.

Er zijn meerdere manieren om een nieuw Symfony-project aan te maken of *scaffolden*.

> **Symfony CLI**
> ```shellsession
> symfony new --webapp AMOguide
> ```
> Of als je versie van Symfony CLI in jaren niet geüpdatet is:
> ```shellsession
> symfony new AMOguide --full
> ```

> **Composer**
> ```shellsession
> composer create-project symfony/website-skeleton AMOguide
> ```

Als je project gescaffold is, kan je de development server starten met dit command:

> **Symfony CLI**
> ```shellsession
> symfony server:start
> ```

Dit start een development server op de `localhost`, meestal op poort `8000`. Het poortnummer kan anders zijn, bijvoorbeeld als deze poort al door een ander proces wordt gebruikt.

Meestal runt de server hier: [http://localhost:8000/](http://localhost:8000/)

## Verder

* [[.env configuratie|Symfony-config]]