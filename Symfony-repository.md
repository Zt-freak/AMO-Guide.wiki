# De database benaderen via repository classes
<sub>*Door: [[Apodemus|author-Zt-freak]]*</sub>

Een repository-klasse is een klasse die tussen de functionele code en een databron zit (in dit geval een MySQL database). De repository-klasse doet eigenlijk niets anders dan de communicatie met de database afhandelen. Als je repository pattern toepast wil je eigenlijk al je queries naar je database afgehandeld laten worden door de repository-klasse.

Bij het scaffolden van je twee entities zijn er ook twee repositories aangemaakt: `ProductRepository` en `CategoryRepository`.

Als we kijken naar deze repositories, zien we dat deze overerven van `ServiceEntityRepository` uit de namespace `Doctrine\Bundle\DoctrineBundle\Repository`. Dit is een generieke repository waar al bepaalde methodes ingebouwd zijn, zoals: `find()`, `findOneBy()` en `findBy()`.

> Je kan de code van je geïnstalleerde packages/bundles zien, ze zitten in de `vendor` map. `ServiceEntityRepository` is bijvoorbeeld te vinden in `vendor\doctrine\doctrine-bundle\Repository`.

## Methodes

Van de generieke `ServiceEntityRepository` waar je repository van overerft krijg je al een aantal methodes. Een omschrijving van deze methodes staat ook al waarschijnlijk in comments boven de class.

```php
/**
 * @extends ServiceEntityRepository<Product>
 *
 * @method Product|null find($id, $lockMode = null, $lockVersion = null)
 * @method Product|null findOneBy(array $criteria, array $orderBy = null)
 * @method Product[]    findAll()
 * @method Product[]    findBy(array $criteria, array $orderBy = null, $limit = null, $offset = null)
 */
class ProductRepository extends ServiceEntityRepository
{
...
```

Waar staat `Product|null` of `Product[]` is het returntype van de methode. `find()` en `findOneBy()` hebben een `Product` als returntype of `null`. `findAll()` en `findBy()` hebben een array van Producten als returntype (deze kan leeg zijn als er geen resultaten zijn).

### Custom queries

Je kan ook je eigen queries in methodes zetten. In een gescaffolde repository zitten al wat voorbeelden in comments.