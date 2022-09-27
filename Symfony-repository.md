# De database benaderen via repository classes
<sub>*Door: [[Apodemus|author-Zt-freak]]*</sub>

Een repository-klasse is een klasse die tussen de functionele code en een databron zit (in dit geval een MySQL database). De repository-klasse doet eigenlijk niets anders dan de communicatie met de database afhandelen. Als je repository pattern toepast wil je eigenlijk al je communicatie met je database afgehandeld laten worden door de repository-klasse.

Bij het scaffolden van je twee entities zijn er ook twee repositories aangemaakt: `ProductRepository` en `CategoryRepository`.

Als we kijken naar deze repositories, zien we dat deze overerven van `ServiceEntityRepository` uit de namespace `Doctrine\Bundle\DoctrineBundle\Repository`. Dit is een generieke repository waar al bepaalde methodes ingebouwd zijn, zoals: `find()`, `findOneBy()` en `findBy()`.

> Je kan de code van je geïnstalleerde packages/bundles zien, ze zitten in de `vendor` map. `ServiceEntityRepository` is bijvoorbeeld te vinden in `vendor\doctrine\doctrine-bundle\Repository`.