# Seeders & Factories dans Laravel

## 1) Le problème avant les Seeders et Factories

Lors du développement d’une application Laravel, après la migration, la base de données est vide.

Cela provoquait plusieurs difficultés :

* Insertion manuelle des données avec phpMyAdmin ou des requêtes SQL
* Impossible de tester correctement les relations (utilisateurs, équipes, produits…)
* L’interface (pagination, recherche, filtres) ne pouvait pas être testée
* Chaque membre de l’équipe possédait une base différente
* Après suppression de la base, toutes les données de test disparaissaient

En résumé : l’application existait, mais **les données n’existaient pas**, donc le système ne pouvait pas être testé de manière réaliste.

---

## 2) La solution

Laravel a introduit les **Factories** et les **Seeders** pour générer automatiquement de fausses données mais réalistes.

Au lieu d’insérer manuellement des enregistrements, le développeur écrit des règles décrivant à quoi les données doivent ressembler.

Ensuite Laravel remplit automatiquement la base de données.

Ainsi, l’application se comporte comme un système réel pendant le développement.

---

## 3) Définitions

### Factory

Une **Factory** définit la structure d’un modèle et la manière dont les fausses données doivent être générées.

Elle agit comme un modèle (recette) pour créer un seul enregistrement.

Exemple : comment doit être un utilisateur, un joueur ou un produit.

### Seeder

Un **Seeder** insère les enregistrements dans la base de données en utilisant la factory.

Il sert à peupler la base de données avec plusieurs enregistrements.

---

## 4) Rôles

| Composant      | Rôle                                                |
| -------------- | --------------------------------------------------- |
| Factory        | Décrit les données                                  |
| Seeder         | Insère les données dans la base                     |
| Faker          | Génère des valeurs réalistes (nom, email, nombres…) |
| DatabaseSeeder | Classe centrale qui lance tous les seeders          |

---

## 5) Avantages

* Gain de temps (plus d’insertion manuelle)
* Même base de données pour toute l’équipe
* Tests faciles après réinitialisation
* Utile pour tester pagination, recherche et filtres
* Aide pour les tests unitaires et fonctionnels
* Permet de présenter rapidement un projet fonctionnel

---

## 6) Fonctions et bibliothèques utilisées

Laravel utilise la bibliothèque **Faker PHP** pour générer des données réalistes.

Fonctions Faker courantes :

``` 
fake()->name()
fake()->email()
fake()->address()
fake()->sentence()
fake()->numberBetween(1, 100)
fake()->randomElement(['A','B','C'])
fake()->date()
fake()->phoneNumber()
```

Utilisation d’une factory dans un seeder :

```
Model::factory()->count(10)->create();
```

Création de relations :

```
'equipe_id' => Equipe::factory()
```

Méthodes utiles :

| Méthode  | Utilité                     |
| -------- | --------------------------- |
| create() | Insère dans la base         |
| make()   | Crée l’objet sans insertion |
| count(n) | Nombre d’enregistrements    |
| state()  | Personnaliser les valeurs   |

---

## 7) Commandes obligatoires

### Créer une Factory

```
php artisan make:factory JoueurFactory --model=Joueur
```

### Créer un Seeder

```
php artisan make:seeder JoueurSeeder
```

### Enregistrer le Seeder

Dans :

```
database/seeders/DatabaseSeeder.php
```

Ajouter :

```
$this->call([
    JoueurSeeder::class,
]);
```

### Lancer migrations + seed

```
php artisan migrate:fresh --seed
```

### Lancer uniquement les seeders

```
php artisan db:seed
```

### Lancer un seeder spécifique

```
php artisan db:seed --class=JoueurSeeder
```

---

## 8) Condition importante

Dans le Model, il faut activer les factories :

```
use Illuminate\Database\Eloquent\Factories\HasFactory;

class Joueur extends Model
{
    use HasFactory;
}
```

Sans cela, la factory ne fonctionnera pas.

---

## Conclusion

Les Factories et les Seeders permettent aux développeurs Laravel de générer automatiquement des données réalistes et de simuler un environnement d’application réel. Ce sont des outils essentiels pour le développement, les tests et le travail en équipe.
