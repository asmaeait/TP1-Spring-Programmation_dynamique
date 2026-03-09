#  TP1 : Programmation Dynamique par Réflexion

> Utilisation de la **réflexion Java** pour instancier des classes et injecter des dépendances dynamiquement à partir d'un fichier de configuration.

---

##  Objectif

Charger dynamiquement des classes et configurer une application **sans dépendre de la configuration statique**, en utilisant `Class.forName()` et la réflexion Java.



---

## ⚙️ Technologies

![Java](https://img.shields.io/badge/Java-11%2B-orange?logo=java)
![Maven](https://img.shields.io/badge/Maven-3.x-red?logo=apachemaven)

---


##  Fichier de Configuration (`config.txt`)

```
dao.DaoImpl
metier.MetierImpl
```

> Ce fichier est lu à l'exécution pour charger dynamiquement les classes. Pour changer d'implémentation, il suffit de modifier ce fichier — **sans toucher au code Java**.

---

## 💻 Code Principal

### Réflexion dans `Presentation2.java`

```java
// 1. Lire le nom de la classe depuis config.txt
Scanner scanner = new Scanner(new File("config.txt"));
String daoClassName = scanner.nextLine();

// 2. Charger la classe dynamiquement
Class<?> cDao = Class.forName(daoClassName);
IDao dao = (IDao) cDao.getDeclaredConstructor().newInstance();

// 3. Charger MetierImpl dynamiquement
String metierClassName = scanner.nextLine();
Class<?> cMetier = Class.forName(metierClassName);
IMetier metier = (IMetier) cMetier.getDeclaredConstructor().newInstance();

// 4. Injecter dao dans metier via réflexion
Method setDaoMethod = cMetier.getMethod("setDao", IDao.class);
setDaoMethod.invoke(metier, dao);

// 5. Afficher le résultat
System.out.println("Resultat final : " + metier.calcul2());
```

---

## 🔄 Flux d'Exécution

```
Lecture config.txt
      ↓
Class.forName("dao.DaoImpl")     → charge DaoImpl dynamiquement
      ↓
newInstance()                    → crée l'objet dao
      ↓
Class.forName("metier.MetierImpl") → charge MetierImpl dynamiquement
      ↓
newInstance()                    → crée l'objet metier
      ↓
setDao(dao)                      → injecte dao dans metier via réflexion
      ↓
metier.calcul2()                 → dao.getValue() * 2 = 199.0 * 2 = 398.0 
```
---
## Résultat attendu

Resultat final : 600.0

##  Méthodes de Réflexion Utilisées

| Méthode | Rôle |
|---|---|
| `Class.forName("nom")` | Charge une classe dynamiquement par son nom |
| `getDeclaredConstructor().newInstance()` | Crée une instance sans `new` |
| `getMethod("setDao", IDao.class)` | Récupère la méthode `setDao` |
| `method.invoke(objet, args)` | Appelle la méthode sur l'objet |

---

## Avantages de cette approche

- Changer d'implémentation **sans modifier le code** → juste éditer `config.txt`
- Application **flexible et modulaire**
- Facilite la **maintenance et l'évolution** du projet
