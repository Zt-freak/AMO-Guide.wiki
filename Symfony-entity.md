# Entiteitsklassen
<sub>*Door: [[Apodemus|author-Zt-freak]]*</sub>

In je `src/Entity` folder kan je je entiteiten toevoegen. Dit zijn dataklassen die eigenlijk modellen zijn voor het gebruik door andere classes, ze doen meestal zelf niets.

## Entity class
In de console voeren we dit uit:

> **Terminal**
> ```shellsession
> php bin/console make:entity Product
> ```

Dit maakt een entity class aan. We geven dit product de volgende waarden:

- string Name
- float Price

We hoever geen Id mee te geven, want dat wordt automatisch gegenereerd.

## Mapping

### Primary key

Meestal komen entities overeen met tabellen in een SQL-database, hun onderlinge relaties en properties zijn dan gemapped met de tabellen. Dit heet **Object-Relational Mapping** of ORM.

Kijk in je `Product` class, boven `id` staan annotations:

```php
#[ORM\Id]
#[ORM\GeneratedValue]
#[ORM\Column]
private ?int $id = null;
```

Dit is hoe in Symfony de ORM wordt aangegeven. We zien de `[ORM\Id]`, dit geeft aan dat het een primary key betreft.

### Foreign key

We gaan zo zien hoe een foreign key in de ORM eruit ziet. Maak een tweede class aan genaamd "Category", op dezelfde manier als de class Prodeuct.

Het Product geven we het volgende veld:

- string Name

Nadat de Category class gemaakt is kan je opnieuw `php bin/console make:entity Product` uitvoeren. Je krijgt een melding in de console dat de entity al bestaat en vervologens kan je extra velden toevoegen. We gaan een nieuw veld aanmaken.

- ManyToOne Category

In de console verschijnt de vraag:
> `Do you want to add a new property to Category so that you can access/update Product objects from it - e.g. $category->getProducts()?`

Als je `yes` kiest, wordt er een nieuwe property gemaakt in Category om Products op te halen. Dit worden ook wel **navigation properties** genoemd. Het is wel makkelijker om deze navigation properties te laten genereren voor in het geval dat je het nodig hebt.

<details>
  <summary>Klik om het voorbeeld te laten zien</summary>
  
  ```php
#[ORM\Entity(repositoryClass: ProductRepository::class)]
class Product
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    private ?string $Name = null;

    #[ORM\Column]
    private ?float $Price = null;

    #[ORM\ManyToOne(inversedBy: 'products')]
    private ?Category $Category = null;

    public function getId(): ?int
    {
        return $this->id;
    }

    public function setId(int $Id): self
    {
        $this->Id = $Id;

        return $this;
    }

    public function getName(): ?string
    {
        return $this->Name;
    }

    public function setName(string $Name): self
    {
        $this->Name = $Name;

        return $this;
    }

    public function getPrice(): ?float
    {
        return $this->Price;
    }

    public function setPrice(float $Price): self
    {
        $this->Price = $Price;

        return $this;
    }

    public function getCategory(): ?Category
    {
        return $this->Category;
    }

    public function setCategory(?Category $Category): self
    {
        $this->Category = $Category;

        return $this;
    }
}
  ```
  ```php
#[ORM\Entity(repositoryClass: CategoryRepository::class)]
class Category
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    private ?string $Name = null;

    #[ORM\OneToMany(mappedBy: 'Category', targetEntity: Product::class)]
    private Collection $products;

    public function __construct()
    {
        $this->products = new ArrayCollection();
    }

    public function getId(): ?int
    {
        return $this->id;
    }

    public function getName(): ?string
    {
        return $this->Name;
    }

    public function setName(string $Name): self
    {
        $this->Name = $Name;

        return $this;
    }

    /**
     * @return Collection<int, Product>
     */
    public function getProducts(): Collection
    {
        return $this->products;
    }

    public function addProduct(Product $product): self
    {
        if (!$this->products->contains($product)) {
            $this->products->add($product);
            $product->setCategory($this);
        }

        return $this;
    }

    public function removeProduct(Product $product): self
    {
        if ($this->products->removeElement($product)) {
            // set the owning side to null (unless already changed)
            if ($product->getCategory() === $this) {
                $product->setCategory(null);
            }
        }

        return $this;
    }
}
  ```
</details>

## Entity-first vs. Database-first

Je kan met Symfony en de meeste andere ORM zowel een database genereren uit classes als andersom.

**Entity-first** is wat we zojuist hebben gedaan. We maken eerst de entiteitklassen en daaruit gaan we tabellen in een database genereren.

**Database-first** is wanneer we eerst databasetabelen maken om daarna vervolgens klassen uit te genereren. Dit kan handig zijn als jouw Symfony-applicatie een al bestaande database benaderd die misschien ook door andere applicaties wordt aangesproken.

* **Zie ook:** [[DB-first in Symfony|Symfony-Db-first]]

## Volgende stappen

* [[Database aanmaken en tabellen genereren|Symfony-Db]]