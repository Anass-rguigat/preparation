# COMMENT UTILISER CE GUIDE

Pour chaque question, répondre dans cet ordre :

1. **Définition** — une phrase simple.
2. **Fonctionnement** — comment et pourquoi.
3. **Exemple** — code ou situation concrète.
4. **Limite / piège** — quand cela ne marche pas ou quel compromis existe.

### Niveaux
- **Junior :** savoir définir, utiliser et illustrer.
- **Confirmé :** savoir expliquer le fonctionnement, choisir une solution et déboguer.
- **Senior :** savoir discuter des compromis, des performances, de la fiabilité, de la sécurité et des conséquences architecturales.

### Méthode de mémorisation
- Retenir d'abord les phrases **À retenir**.
- Comparer les notions proches dans les tableaux.
- Refaire les petits exemples sans regarder.
- Pour chaque technologie, savoir expliquer : *problème → solution → compromis*.

# TABLE DES MATIÈRES

1. Java Fundamentals
2. Programmation orientée objet
3. Types, opérateurs, chaînes et classes utilitaires
4. Exceptions et gestion des erreurs
5. Generics
6. Collections Framework
7. Java moderne : lambdas, Streams, Optional
8. Date/Time, I/O, NIO et sérialisation
9. JVM, JDK, JRE, mémoire et Garbage Collector
10. Concurrence, threads et programmation parallèle
11. Réflexion, annotations, modules et class loading
12. Java versions et nouveautés
13. JDBC, SQL et bases de données
14. Maven, Gradle, Git et qualité du code
15. Spring Framework et Spring Boot
16. Spring MVC, REST et API HTTP
17. JPA, Hibernate et Spring Data
18. Transactions et cohérence des données
19. Spring Security, authentification et autorisation
20. Backend avancé : cache, messaging, tâches asynchrones
21. Tests : JUnit, Mockito et intégration
22. JavaScript
23. TypeScript
24. HTML, CSS, navigateur et accessibilité
25. React
26. Angular
27. RxJS, Redux, NgRx et gestion d'état
28. Frontend : sécurité, performance, tests et architecture
29. Communication Frontend / Backend
30. Design Patterns
31. Principes de conception et architecture logicielle
32. Domain-Driven Design, CQRS et Event Sourcing
33. System Design et systèmes distribués
34. Microservices
35. DevOps, Docker, CI/CD et déploiement
36. Linux, systèmes d'exploitation et réseaux
37. Sécurité applicative
38. Algorithmes et structures de données
39. UML et modélisation
40. Questions pratiques, debugging et scénarios d'entretien
41. Checklist de révision

---

# 1. JAVA FUNDAMENTALS

## 1.1 Qu'est-ce que Java ?
Java est un langage de programmation généraliste, fortement typé, orienté objet et conçu pour être portable. Le code source est compilé en bytecode, exécuté par une JVM.

**À retenir :** Java = langage + bytecode + JVM.

## 1.2 Comment un programme Java s'exécute-t-il ?
1. Le développeur écrit un fichier `.java`.
2. `javac` compile le code en bytecode `.class`.
3. La JVM charge les classes.
4. Le bytecode est vérifié puis interprété et/ou compilé à la volée par le JIT.
5. Le système d'exploitation exécute les instructions machine produites.

```bash
javac Main.java
java Main
```

## 1.3 JDK, JRE et JVM : différence ?
| Élément | Rôle |
|---|---|
| JVM | Exécute le bytecode et gère mémoire, threads, GC |
| JRE | Environnement d'exécution : JVM + bibliothèques nécessaires |
| JDK | Outils de développement : compilateur, outils + runtime |

**Mémo :** JVM exécute ; JRE fait tourner ; JDK développe. Depuis les versions modernes, la distribution et l'installation du runtime ont évolué, mais la distinction conceptuelle reste utile.

## 1.4 Pourquoi Java est-il portable ?
Le compilateur produit du bytecode indépendant du système. Une JVM compatible avec la plateforme cible exécute ce bytecode. La portabilité dépend toutefois des bibliothèques natives, chemins, encodages et comportements spécifiques à l'OS.

## 1.5 Java est-il purement orienté objet ?
Non. Java possède des types primitifs (`int`, `boolean`, etc.) qui ne sont pas des objets. Il combine programmation orientée objet, impérative, générique, fonctionnelle et concurrente.

## 1.6 Java est-il pass-by-value ou pass-by-reference ?
Java est **toujours pass-by-value**.
- Pour un primitif, la valeur primitive est copiée.
- Pour un objet, la valeur de la référence est copiée. Les deux références pointent initialement vers le même objet, mais réassigner le paramètre ne réassigne pas la variable du caller.

```java
void change(Person p) { p.setName("Ali"); } // modifie l'objet partagé
void replace(Person p) { p = new Person(); } // ne remplace pas la référence du caller
```

## 1.7 Qu'est-ce qu'une variable locale, d'instance et statique ?
- Locale : déclarée dans une méthode/bloc ; doit être initialisée avant lecture.
- Instance : appartient à chaque objet ; possède une valeur par défaut.
- `static` : appartient à la classe, partagée par les instances.

## 1.8 Valeurs par défaut
Les champs primitifs ont une valeur par défaut (`0`, `false`, `'\u0000'`) et les références `null`. Les variables locales n'ont pas de valeur par défaut utilisable : elles doivent être initialisées.

## 1.9 Types primitifs
`byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`.
- `char` représente une unité de code UTF-16, pas nécessairement un caractère Unicode complet.
- `float` et `double` sont approximatifs.
- Utiliser `BigDecimal` pour les calculs financiers nécessitant une précision décimale contrôlée.

## 1.10 Casting et promotion
- Widening : conversion généralement automatique sans perte de plage (ex. `int` vers `long`).
- Narrowing : conversion explicite, possible perte/troncature (ex. `double` vers `int`).
- Les opérations arithmétiques sur `byte`, `short`, `char` sont généralement promues en `int`.

## 1.11 `final`, `finally`, `finalize`
| Mot | Signification |
|---|---|
| `final` | variable assignée une fois, méthode non redéfinissable, classe non extensible |
| `finally` | bloc de nettoyage exécuté après `try` dans le déroulement normal des exceptions, sauf arrêt brutal/conditions extrêmes |
| `finalize()` | ancien mécanisme de nettoyage, déprécié et à ne pas utiliser |

`final` sur une référence empêche la réassignation, pas la mutation de l'objet.

## 1.12 `static`
Un membre `static` est associé à la classe. Une méthode statique n'a pas de `this`, ne peut pas accéder directement aux membres d'instance et ne participe pas au polymorphisme dynamique : une méthode statique est masquée, pas override.

## 1.13 `this` et `super`
- `this` référence l'instance courante.
- `super` permet d'accéder aux membres de la classe parente.
- `this()` appelle un autre constructeur de la même classe.
- `super()` appelle un constructeur parent ; l'appel doit respecter les règles de position imposées par la version Java.

## 1.14 Surcharge et redéfinition
- **Overloading :** même nom, paramètres différents ; résolution principalement à la compilation.
- **Overriding :** sous-classe fournit une implémentation compatible ; dispatch dynamique à l'exécution.
Une méthode ne peut pas être surchargée uniquement par son type de retour.

## 1.15 `break`, `continue`, `return`
- `break` quitte une boucle ou un `switch`.
- `continue` passe à l'itération suivante.
- `return` quitte la méthode et peut renvoyer une valeur.

## 1.16 `switch`
Peut utiliser différents types selon la version Java (primitifs compatibles, wrappers, `String`, enum et formes modernes). Les switch expressions peuvent retourner une valeur. Connaître les règles de fall-through et la syntaxe `case ... ->`.

## 1.17 `var`
Depuis Java 10, `var` permet une inférence de type **locale** à la compilation. Ce n'est pas du typage dynamique ; le type reste statique. Il faut un initialiseur et `var` n'est pas un type utilisable partout.

## 1.18 `equals()` et `hashCode()`
- `equals()` définit l'égalité logique.
- `hashCode()` aide les structures de hachage à localiser les objets.
- Si deux objets sont égaux selon `equals`, ils doivent avoir le même hash code.
- L'inverse n'est pas obligatoire : collision possible.
- Si un objet est utilisé comme clé d'une map, éviter de modifier les champs participant à `equals/hashCode` pendant son stockage.

## 1.19 `==` contre `equals()`
`==` compare les valeurs primitives ou l'identité des références. `equals()` compare l'égalité logique selon l'implémentation.

```java
String a = new String("Java");
String b = new String("Java");
a == b;      // false
a.equals(b); // true
```

## 1.20 String pool
Les chaînes littérales peuvent être internées dans un pool. `intern()` retourne la représentation canonique de la chaîne. Ne pas utiliser `==` pour comparer le contenu des chaînes.

## 1.21 Immutabilité
Un objet immutable ne change pas d'état après sa création.
Bonnes pratiques : classe non extensible si nécessaire, champs `private final`, pas de setters, copies défensives des objets mutables, invariants vérifiés au constructeur.
Avantages : sûreté concurrente, simplicité, cache et clés fiables.

## 1.22 `String`, `StringBuilder`, `StringBuffer`
| Type | Mutable ? | Thread-safe ? | Usage |
|---|---:|---:|---|
| String | Non | Oui par immutabilité | Texte stable |
| StringBuilder | Oui | Non | Construction dans un thread |
| StringBuffer | Oui | Synchronisé | Ancien besoin multi-thread |

Pour concaténer répétitivement dans une boucle, préférer `StringBuilder`.

## 1.23 `Object` : méthodes importantes
`equals`, `hashCode`, `toString`, `getClass`, `clone` (historique, délicat), `wait`, `notify`, `notifyAll`. `wait/notify` doivent être utilisés sous le moniteur correspondant ; les abstractions de concurrence sont souvent préférables.

## 1.24 Classes imbriquées
- Static nested class : pas de référence implicite à l'instance externe.
- Inner class : liée à une instance externe.
- Local class : déclarée dans un bloc.
- Anonymous class : classe sans nom, souvent remplacée par lambda lorsque l'interface fonctionnelle le permet.

## 1.25 Enum
Un `enum` représente un ensemble fixe de constantes typées. Il peut avoir champs, constructeur privé, méthodes et implémenter des interfaces.

## 1.26 Record
Un `record` est une forme concise de classe de données, avec composants, accesseurs, `equals`, `hashCode` et `toString` générés. Il vise les données, pas les objets à identité mutable. Ses composants sont `final`, mais un objet contenu peut rester mutable.

## 1.27 Sealed classes
`sealed`, `non-sealed` et `final` contrôlent quelles classes peuvent étendre une classe scellée. Utile pour modéliser des hiérarchies fermées.

## 1.28 Questions rapides Java
- **Java compile-t-il directement en code machine ?** Non, le compilateur Java produit du bytecode ; le JIT peut compiler du bytecode en code machine.
- **Peut-on avoir plusieurs classes dans un fichier ?** Oui, mais au plus une classe top-level `public` dont le nom correspond au fichier, selon les règles usuelles.
- **Peut-on avoir plusieurs `main` ?** Oui, différentes classes peuvent en avoir ; le lanceur choisit le point d'entrée.
- **Le constructeur est-il hérité ?** Non.
- **Peut-on instancier une classe abstraite ?** Non directement.
- **Une interface peut-elle avoir des méthodes concrètes ?** Oui : `default`, `static` et méthodes privées selon les versions.
- **Une classe peut-elle implémenter plusieurs interfaces ?** Oui.
- **Une classe peut-elle hériter de plusieurs classes ?** Non.
- **Une méthode privée est-elle override ?** Non, elle n'est pas héritée comme méthode redéfinissable.
- **Un constructeur peut-il être final/static/abstract ?** Non.

---

# 2. PROGRAMMATION ORIENTÉE OBJET (POO)

## 2.1 Les quatre piliers
1. **Encapsulation :** protéger l'état et exposer des opérations contrôlées.
2. **Abstraction :** montrer l'essentiel, cacher les détails.
3. **Héritage :** réutiliser/spécialiser une relation « est-un ».
4. **Polymorphisme :** même contrat, comportements différents selon l'objet réel.

Mémo : protéger, simplifier, spécialiser, substituer.

## 2.2 Classe et objet
Une classe définit structure et comportement ; un objet est une instance concrète de cette classe.

## 2.3 Encapsulation
Mettre les champs en `private`, contrôler les changements par des méthodes qui préservent les invariants. Un getter/setter systématique n'est pas une bonne encapsulation si l'objet devient un simple sac de données.

## 2.4 Abstraction : classe abstraite vs interface
| Classe abstraite | Interface |
|---|---|
| État d'instance possible | Pas d'état d'instance |
| Constructeur possible | Pas de constructeur |
| Une seule classe parente | Plusieurs interfaces |
| Peut définir méthodes concrètes/abstraites | Contrat, `default`, `static`, privées |
| Partage une base commune | Décrit une capacité/contrat |

Choisir une classe abstraite pour partager état et comportement communs ; une interface pour définir un contrat composable.

## 2.5 Héritage et composition
L'héritage exprime « is-a ». La composition exprime « has-a ». Préférer souvent la composition : elle réduit le couplage et permet de remplacer un comportement à l'exécution.

## 2.6 Polymorphisme
Une variable de type parent/interface peut référencer différents types concrets. La méthode d'instance redéfinie est choisie à l'exécution.

## 2.7 Liskov Substitution Principle
Un sous-type doit pouvoir remplacer son type de base sans casser les attentes du client. Une sous-classe ne doit pas renforcer abusivement les préconditions ni affaiblir les postconditions.

## 2.8 Couplage et cohésion
- Couplage faible : composants dépendant peu des détails des autres.
- Cohésion forte : un composant a une responsabilité claire et liée.
Objectif : faible couplage, forte cohésion.

## 2.9 Association, agrégation, composition
- Association : relation générale.
- Agrégation : relation tout-partie faible, cycle de vie indépendant.
- Composition : relation forte, cycle de vie de la partie dépend du tout dans le modèle.
Ces distinctions sont surtout des concepts de modélisation UML ; leur sens précis dépend du domaine.

## 2.10 Objet mutable vs immutable
Un mutable peut changer après création ; un immutable non. L'immutabilité simplifie le partage, les tests et la concurrence.

## 2.11 Questions pièges POO
- **L'héritage privé existe-t-il en Java ?** Non, Java n'a pas les niveaux d'héritage de C++.
- **Peut-on override une méthode `final` ?** Non.
- **Peut-on réduire la visibilité lors d'un override ?** Non ; on peut la conserver ou l'élargir.
- **Peut-on lancer une exception plus large lors d'un override ?** Pas une checked exception plus large que le contrat parent.
- **Les champs sont-ils polymorphes ?** Non, leur résolution dépend du type de référence ; le polymorphisme dynamique concerne les méthodes d'instance.
- **Une interface peut-elle étendre plusieurs interfaces ?** Oui.
- **Une classe abstraite peut-elle ne contenir aucune méthode abstraite ?** Oui.

---

# 3. TYPES, OPÉRATEURS, CHAÎNES ET CLASSES UTILITAIRES

## 3.1 Wrapper classes
`Integer`, `Long`, `Double`, `Boolean`, etc. enveloppent les primitifs. Elles permettent notamment l'utilisation dans les collections génériques.

## 3.2 Autoboxing / unboxing
Conversion automatique primitif ↔ wrapper. Attention à `NullPointerException` lors de l'unboxing d'une référence `null`, et aux allocations/coûts éventuels.

## 3.3 Comparaison de wrappers
Ne pas comparer des wrappers avec `==` pour tester la valeur : le cache de certaines valeurs peut rendre le résultat trompeur. Utiliser `equals` ou comparer après conversion primitive.

## 3.4 BigDecimal
Pour les montants :
```java
BigDecimal total = new BigDecimal("19.99")
    .multiply(new BigDecimal("2"));
total = total.setScale(2, RoundingMode.HALF_UP);
```
Éviter `new BigDecimal(0.1)` car le `double` est déjà approximatif. Préférer une chaîne ou `BigDecimal.valueOf`.

## 3.5 `null`, Optional et NullPointerException
`null` signifie absence de référence. Une déréférence de `null` déclenche une NPE. Concevoir des contrats clairs, valider les entrées et utiliser `Optional` principalement comme type de retour représentant une absence possible.

## 3.6 `Objects` et utilitaires
`Objects.requireNonNull`, `Objects.equals`, `Objects.hash`, `Objects.toString` aident à écrire du code sûr et concis.

---

# 4. EXCEPTIONS ET GESTION DES ERREURS

## 4.1 Hiérarchie
`Throwable`
- `Error` : problème grave généralement non récupérable par l'application.
- `Exception`
  - Checked exceptions : vérifiées à la compilation.
  - RuntimeException : unchecked, souvent erreurs de programmation ou conditions métier selon le design.

## 4.2 Checked vs unchecked
- Checked : le code doit capturer ou déclarer ; utile pour des situations récupérables que l'appelant doit traiter.
- Unchecked : pas d'obligation de déclaration ; souvent utilisées pour erreurs d'usage, validation ou règles métier selon conventions du projet.
Le choix dépend du contrat API, pas d'une règle absolue.

## 4.3 `try-catch-finally`
`try` contient l'opération risquée ; `catch` traite un type d'erreur ; `finally` effectue le nettoyage qui doit être tenté.

## 4.4 Try-with-resources
Ferme automatiquement les ressources `AutoCloseable`, même si une exception survient.
```java
try (var input = Files.newBufferedReader(path)) {
    return input.readLine();
}
```
Les exceptions de fermeture peuvent être suppressed si une exception principale est déjà en cours.

## 4.5 `throw` vs `throws`
- `throw` lance une instance d'exception.
- `throws` déclare les exceptions qu'une méthode peut propager.

## 4.6 Créer une exception métier
Créer une exception spécifique lorsque cela clarifie le contrat ; conserver la cause :
```java
throw new OrderNotFoundException("Commande introuvable", cause);
```

## 4.7 Bonnes pratiques
- Ne pas avaler une exception avec un `catch` vide.
- Ne pas utiliser les exceptions pour le flux normal.
- Ajouter un contexte utile sans exposer secrets ou données sensibles.
- Préserver la cause avec `cause`.
- Attraper le type le plus précis possible.
- Ne pas logger la même exception à chaque couche.
- Traduire les exceptions techniques en réponses API adaptées au niveau frontière.

## 4.8 Questions fréquentes
- **Peut-on avoir plusieurs catch ?** Oui, du plus spécifique au plus général.
- **`finally` s'exécute-t-il toujours ?** Non : arrêt brutal, crash JVM, arrêt du processus ou cas extrêmes.
- **Peut-on retourner dans finally ?** Techniquement oui, mais à éviter : cela peut masquer le résultat ou l'exception.
- **Peut-on capturer `Throwable` ?** Rarement ; cela capture aussi les `Error`.
- **Que sont les suppressed exceptions ?** Exceptions secondaires attachées à une exception principale, notamment en try-with-resources.

---

# 5. GENERICS

## 5.1 Pourquoi les Generics ?
Ils apportent sécurité de type à la compilation, réutilisation et réduction des casts.
```java
List<String> names = new ArrayList<>();
```

## 5.2 Type parameter
`T`, `E`, `K`, `V`, `R` sont des conventions, pas des mots réservés.

## 5.3 Bounded types
`<T extends Number>` limite T à Number ou ses sous-types. `extends` peut aussi borner par une interface.

## 5.4 Wildcards
- `? extends T` : producteur de T ; lecture sûre comme T, ajout généralement impossible (sauf `null`).
- `? super T` : consommateur de T ; on peut ajouter des T, lecture comme Object.
- `?` : type inconnu.

**PECS : Producer Extends, Consumer Super.**

## 5.5 Invariance
`List<Integer>` n'est pas un sous-type de `List<Number>`, même si Integer étend Number. Les wildcards expriment la variance contrôlée.

## 5.6 Type erasure
Les informations génériques sont principalement effacées à l'exécution pour compatibilité. Conséquences : pas de `new T()`, pas de `T.class`, pas de surcharge distinguée uniquement par paramètres génériques effacés ; certaines restrictions sur exceptions et tableaux génériques.

## 5.7 Raw types
`List` sans paramètre générique. À éviter : perte de vérification et risques de `ClassCastException`.

## 5.8 Questions
- **Pourquoi pas de primitifs en generics ?** Les generics utilisent des types références ; utiliser les wrappers.
- **Peut-on créer `new List<String>[10]` ?** Non directement à cause des tableaux génériques et de l'effacement.
- **Différence `<?>` et raw type ?** Wildcard conserve la sécurité de type ; raw type la contourne.

---

# 6. COLLECTIONS FRAMEWORK

## 6.1 Hiérarchie essentielle
- `Iterable` → `Collection`
  - `List`
  - `Set`
  - `Queue` / `Deque`
- `Map` est une interface séparée, pas une sous-interface de Collection.

## 6.2 List
Ordonnée, indexée, doublons autorisés.
- `ArrayList` : tableau dynamique ; accès indexé rapide, insertions au milieu coûteuses.
- `LinkedList` : liste doublement chaînée ; accès indexé lent ; opérations aux extrémités efficaces, mais souvent moins performante en pratique à cause de la mémoire/cache CPU.
- `Vector` : ancienne classe synchronisée.
- `CopyOnWriteArrayList` : lectures concurrentes fréquentes, écritures rares et coûteuses.

## 6.3 Set
Pas de doublons selon `equals/hashCode` ou comparateur.
- `HashSet` : pas d'ordre garanti.
- `LinkedHashSet` : ordre d'insertion.
- `TreeSet` : ordre trié, opérations typiquement O(log n).
- `EnumSet` : efficace pour enums.

## 6.4 Queue et Deque
- `PriorityQueue` : priorité selon ordre naturel/comparateur, pas FIFO.
- `ArrayDeque` : deque efficace, souvent préférée à Stack.
- `BlockingQueue` : coordination producteur/consommateur.

## 6.5 Map
- `HashMap` : hachage, une clé `null` et valeurs `null` autorisées.
- `LinkedHashMap` : ordre insertion ou accès.
- `TreeMap` : clés triées.
- `ConcurrentHashMap` : accès concurrent, pas de clé/valeur null.
- `Hashtable` : ancienne classe synchronisée, généralement à éviter.

## 6.6 Comment fonctionne HashMap ?
1. Calcule le hash de la clé.
2. Transforme le hash en index de bucket.
3. Cherche dans le bucket.
4. Compare hash puis `equals`.
5. En cas de collision, plusieurs entrées partagent le bucket ; implémentation moderne peut transformer un bucket très chargé en arbre sous conditions.
6. Redimensionne quand le seuil lié à capacité et load factor est dépassé.

Les détails internes peuvent varier selon la version JDK. `hashCode` ne donne pas directement un index unique.

## 6.7 Collision
Deux clés ont le même bucket (ou hash). La map distingue les clés grâce à l'égalité. Une mauvaise distribution de hash dégrade les performances.

## 6.8 Complexité indicative
| Structure | Recherche | Ajout | Particularité |
|---|---:|---:|---|
| ArrayList | O(n) valeur / O(1) index | amorti O(1) fin | insertion milieu O(n) |
| LinkedList | O(n) | O(1) à une extrémité/position connue | surcoût mémoire |
| HashMap | O(1) moyen | O(1) moyen | pire cas dépend implémentation |
| TreeMap | O(log n) | O(log n) | ordre trié |
| HashSet | O(1) moyen | O(1) moyen | basé sur map |
| PriorityQueue | O(1) tête | O(log n) | extraction O(log n) |

## 6.9 Comparable vs Comparator
- `Comparable<T>` définit l'ordre naturel via `compareTo`.
- `Comparator<T>` définit un ordre externe via `compare`, permet plusieurs tris.

## 6.10 Fail-fast vs fail-safe
Les itérateurs fail-fast détectent généralement une modification structurelle non prévue et peuvent lancer `ConcurrentModificationException`. Ce mécanisme est best-effort, pas une garantie de synchronisation. Les collections concurrentes peuvent fournir des itérateurs faibles-cohérents ou snapshot.

## 6.11 Iterator vs ListIterator
`Iterator` parcourt et peut supprimer selon contrat ; `ListIterator` fonctionne sur List, dans les deux sens, et permet add/set.

## 6.12 Collections immutables
`List.of`, `Set.of`, `Map.of` créent des collections non modifiables et refusent généralement les éléments null. `Collections.unmodifiableList` crée une vue non modifiable, mais la collection sous-jacente peut encore changer.

## 6.13 Questions pièges
- **HashMap est-elle thread-safe ?** Non.
- **ConcurrentHashMap accepte-t-elle null ?** Non.
- **Set garantit-il l'ordre ?** Pas nécessairement.
- **TreeSet utilise-t-il toujours equals ?** L'unicité est déterminée par comparaison (`compareTo`/Comparator) ; un ordre incohérent avec equals peut surprendre.
- **ArrayList est-elle synchronisée ?** Non.
- **Pourquoi redéfinir hashCode avec equals ?** Pour respecter le contrat des collections de hachage.

---

# 7. JAVA MODERNE : LAMBDAS, STREAMS, OPTIONAL

## 7.1 Interface fonctionnelle
Interface avec une seule méthode abstraite (SAM). Peut avoir méthodes `default` et `static`. Annotation `@FunctionalInterface` facultative mais utile.

Exemples : `Predicate<T>`, `Function<T,R>`, `Consumer<T>`, `Supplier<T>`, `UnaryOperator<T>`, `BinaryOperator<T>`.

## 7.2 Lambda
Expression qui implémente une interface fonctionnelle :
```java
names.forEach(name -> System.out.println(name));
```

## 7.3 Method reference
Raccourci vers une méthode existante : `System.out::println`, `String::toUpperCase`, `Person::new`.

## 7.4 Stream
Pipeline de traitement de données :
- Source
- Opérations intermédiaires lazy (`filter`, `map`, `sorted`, `distinct`)
- Opération terminale (`collect`, `count`, `reduce`, `forEach`)

Un Stream n'est pas une collection et ne stocke pas les données.

## 7.5 map vs flatMap
- `map` transforme un élément en un élément.
- `flatMap` transforme un élément en flux/structure puis aplatit les résultats.

## 7.6 filter, reduce, collect
- `filter` sélectionne.
- `reduce` agrège en une valeur.
- `collect` accumule dans une structure mutable via un collector.

## 7.7 findFirst vs findAny
`findFirst` respecte le premier élément de l'ordre de rencontre lorsqu'il existe ; `findAny` permet plus de liberté, utile notamment en parallèle.

## 7.8 Stream parallèle
Peut exploiter le ForkJoinPool commun. N'est pas automatiquement plus rapide : coût de partitionnement, fusion, contention, taille et nature des tâches comptent. Éviter effets de bord et ressources partagées non sûres.

## 7.9 Optional
Représente une valeur éventuellement absente. Méthodes : `of`, `ofNullable`, `empty`, `map`, `flatMap`, `filter`, `orElse`, `orElseGet`, `orElseThrow`, `ifPresent`.
- `orElse` évalue son argument immédiatement.
- `orElseGet` évalue le Supplier seulement si vide.
Ne pas utiliser Optional partout comme champ, paramètre ou remplacement universel de null.

## 7.10 Questions pièges Streams
- **Un Stream peut-il être réutilisé ?** Non, après une opération terminale il est consommé.
- **Les opérations intermédiaires s'exécutent-elles immédiatement ?** Non, elles sont lazy.
- **Peut-on modifier la source pendant le traitement ?** À éviter ; comportement non défini selon la source/contrat.
- **forEachOrdered ?** Préserve l'ordre de rencontre lorsque pertinent, avec coût possible.
- **Pourquoi éviter les side effects ?** Ils rendent le pipeline difficile à raisonner et dangereux en parallèle.

---

# 8. DATE/TIME, I/O, NIO ET SÉRIALISATION

## 8.1 API Date/Time moderne
`java.time` :
- `LocalDate` : date sans heure/fuseau.
- `LocalTime` : heure locale.
- `LocalDateTime` : date/heure sans fuseau.
- `Instant` : point sur la timeline UTC.
- `ZonedDateTime` : date/heure avec zone.
- `OffsetDateTime` : date/heure avec offset.
- `Duration` : durée basée sur le temps.
- `Period` : durée calendaire.
Utiliser une zone explicite pour les événements locaux ; stocker souvent les instants en UTC et conserver la zone métier si nécessaire.

## 8.2 I/O classique et NIO
`InputStream/OutputStream` pour bytes ; `Reader/Writer` pour caractères. NIO ajoute `Path`, `Files`, buffers, channels et APIs non bloquantes selon usage.

## 8.3 Encodage
Toujours préciser UTF-8 lors des conversions et lectures/écritures lorsque le format l'exige. Ne pas dépendre de l'encodage par défaut de la machine.

## 8.4 Sérialisation Java
La sérialisation native (`Serializable`) transforme un graphe d'objets en flux binaire. Attention compatibilité, sécurité de désérialisation, versionnement et couplage. Ne jamais désérialiser aveuglément des données non fiables. JSON/Protobuf sont souvent préférés pour les échanges.

## 8.5 `transient`
Un champ `transient` est exclu de la sérialisation Java par défaut.

---

# 9. JVM, JDK, JRE, MÉMOIRE ET GARBAGE COLLECTOR

## 9.1 Zones mémoire
- Heap : objets, partagé entre threads.
- Stack : frames de méthodes, variables locales et références locales ; une stack par thread.
- Metaspace : métadonnées de classes, mémoire native.
- PC register et piles natives par thread.
Les détails exacts d'implémentation varient.

## 9.2 Stack vs Heap
| Stack | Heap |
|---|---|
| Frames d'appels | Objets |
| Par thread | Partagé |
| Durée liée aux appels | Durée liée à l'accessibilité |
| StackOverflowError possible | OutOfMemoryError possible |

Les variables locales peuvent contenir des références vers des objets du heap ; l'optimisation JIT peut modifier la représentation réelle.

## 9.3 Garbage Collector
Le GC récupère la mémoire des objets qui ne sont plus accessibles depuis les racines GC. Il ne garantit pas le moment de collecte et ne remplace pas la fermeture des ressources.

## 9.4 GC générationnel
Les collectors peuvent exploiter le fait que beaucoup d'objets meurent jeunes : régions/espaces jeunes et anciens selon le collector. Ne pas supposer que tous les GC ont exactement la même architecture.

## 9.5 Collectors connus
Serial, Parallel, G1, ZGC, Shenandoah selon distribution/version. Choix selon latence, débit, taille heap et environnement. Les disponibilités et comportements évoluent selon versions.

## 9.6 Memory leak en Java
Une fuite existe lorsqu'un objet inutile reste référencé et donc non collectable : cache sans limite, listener non retiré, ThreadLocal oublié, collection statique qui grandit, classloader retenu.

## 9.7 OutOfMemoryError vs StackOverflowError
- OOME : JVM ne peut plus allouer une ressource mémoire nécessaire.
- SOE : profondeur d'appels récursifs ou stack insuffisante.
Diagnostic : heap dump, GC logs, profiler, thread dump, métriques mémoire.

## 9.8 ClassLoader
Charge les classes. Délégation parent-first est le modèle courant ; certains environnements utilisent d'autres stratégies. Classes sont identifiées notamment par leur nom **et** leur classloader.

## 9.9 JIT
Compile à l'exécution des portions fréquemment utilisées en code machine optimisé. Exploite profilage et optimisations ; le warm-up peut influencer les benchmarks.

## 9.10 Diagnostic JVM
Outils utiles : `jcmd`, `jstack`, `jmap` (selon JDK), Java Flight Recorder, Java Mission Control, GC logs, heap dump, profiler. Savoir distinguer thread dump, heap dump et logs GC.

---

# 10. CONCURRENCE, THREADS ET PROGRAMMATION PARALLÈLE

## 10.1 Processus vs thread
Un processus possède son espace mémoire ; ses threads partagent l'espace du processus et ont leurs propres stacks.

## 10.2 Créer un thread
Préférer généralement `ExecutorService` / abstractions de tâches à la création manuelle répétée de threads.
```java
ExecutorService pool = Executors.newFixedThreadPool(4);
try {
    Future<Integer> result = pool.submit(() -> 42);
    System.out.println(result.get());
} finally {
    pool.shutdown();
}
```

## 10.3 Runnable vs Callable
- `Runnable.run()` ne retourne pas de résultat et ne déclare pas d'exception checked.
- `Callable<V>.call()` retourne V et peut déclarer une exception.
`Future` représente un résultat futur.

## 10.4 États d'un thread
NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED. RUNNABLE peut inclure un thread prêt ou en cours d'exécution selon le modèle JVM.

## 10.5 synchronized
Protège une section critique par un moniteur, assure exclusion mutuelle et garanties de visibilité/ordre (happens-before). Peut provoquer contention et deadlock si mal utilisé.

## 10.6 volatile
Garantit visibilité et certaines relations d'ordre pour les lectures/écritures d'une variable ; ne rend pas une opération composée atomique (`count++` reste non atomique).

## 10.7 Atomic classes
`AtomicInteger`, `AtomicReference`, etc. offrent opérations atomiques, souvent via CAS. Attention ABA et contention ; `LongAdder` peut être préférable pour compteurs très concurrents.

## 10.8 Race condition
Résultat dépendant de l'ordre d'exécution concurrent. Éviter par immutabilité, confinement, synchronisation ou structures concurrentes.

## 10.9 Deadlock, livelock, starvation
- Deadlock : threads bloqués en attente circulaire.
- Livelock : threads actifs mais n'avancent pas.
- Starvation : un thread n'obtient jamais suffisamment de ressources.
Prévention : ordre global de verrous, sections courtes, timeout, réduire le partage.

## 10.10 wait / notify
`wait` libère le moniteur et suspend le thread ; `notify` réveille un thread en attente, qui doit reprendre le moniteur. Utiliser une boucle `while` autour de la condition à cause des réveils spurious et changements d'état.

## 10.11 Lock et ReadWriteLock
`ReentrantLock` offre fonctionnalités supplémentaires (tryLock, interruptible, fairness configurable). Toujours libérer dans `finally`. `ReadWriteLock` sépare lecteurs et écrivains, utile si les lectures dominent.

## 10.12 ExecutorService et pools
Contrôle le nombre de threads, la file et le cycle de vie. Choisir taille du pool selon tâche CPU-bound ou I/O-bound ; une file non bornée peut provoquer accumulation mémoire.

## 10.13 CompletableFuture
Compose des traitements asynchrones : `thenApply` transforme, `thenCompose` enchaîne un Future, `thenCombine` combine, `exceptionally` récupère. Contrôler l'executor, la propagation d'erreur et les timeouts.

## 10.14 ForkJoinPool
Divise une tâche en sous-tâches et les exécute avec work-stealing. Adapté au parallélisme de tâches divisibles, pas à tous les workloads bloquants.

## 10.15 ThreadLocal
Stocke une valeur par thread. Risque de fuite avec les pools si la valeur n'est pas nettoyée (`remove()`).

## 10.16 Virtual Threads
Depuis Java 21, les virtual threads sont finalisés. Ils permettent de traiter de nombreuses tâches bloquantes avec un coût de thread réduit. Ils ne rendent pas le CPU plus rapide, ne remplacent pas la limitation de ressources externes et ne dispensent pas de gérer la concurrence. Éviter de les pooler comme des platform threads ; limiter les accès aux ressources par sémaphores/contrôle adapté.

## 10.17 Happens-before
Relation de visibilité/ordre définie par le Java Memory Model : unlock→lock ultérieur du même moniteur, écriture volatile→lecture ultérieure correspondante, start/join et autres règles. Sans relation adéquate, une data race peut produire des observations inattendues.

## 10.18 Questions pièges
- **volatile rend-il `i++` atomique ?** Non.
- **sleep libère-t-il le verrou ?** Non.
- **wait libère-t-il le moniteur ?** Oui, celui sur lequel il est appelé.
- **Un Future annule-t-il toujours le travail ?** Non, l'annulation est coopérative et dépend de l'exécution.
- **Plus de threads = plus rapide ?** Non : contention, context switch et limites CPU/I/O.
- **ConcurrentHashMap suffit-elle à rendre toute logique atomique ?** Non ; utiliser `compute`, `merge` ou une synchronisation appropriée pour une opération composée.

---

# 11. RÉFLEXION, ANNOTATIONS, MODULES ET CLASS LOADING

## 11.1 Reflection
Permet d'inspecter classes, méthodes, champs et constructeurs à l'exécution. Utilisée par frameworks, sérialiseurs et outils. Coûts : complexité, encapsulation, sécurité et performances potentielles.

## 11.2 Annotations
Métadonnées associées au code. Rétention :
- SOURCE : compilateur seulement.
- CLASS : bytecode, pas nécessairement disponible par reflection.
- RUNTIME : accessible à l'exécution.
Cibles : type, méthode, champ, paramètre, etc.

## 11.3 Annotation processor
Traite les annotations à la compilation et peut générer du code ou des fichiers.

## 11.4 Java Platform Module System
Introduit avec Java 9 : modules, `module-info.java`, `requires`, `exports`, `opens`. Il renforce l'encapsulation et la modularité.

---

# 12. JAVA VERSIONS ET NOUVEAUTÉS

Connaître les versions réellement utilisées par l'entreprise. Repères :
- Java 8 : lambdas, Streams, Optional, API Date/Time, méthodes default.
- Java 9 : modules, JShell, améliorations API.
- Java 10 : `var` local.
- Java 11 : version LTS ; API HTTP Client standardisée, améliorations String et fichiers.
- Java 14 : switch expressions finalisées.
- Java 15 : text blocks finalisés.
- Java 16 : records finalisés, pattern matching instanceof.
- Java 17 : LTS, sealed classes finalisées.
- Java 21 : LTS, virtual threads, record patterns, pattern matching for switch, sequenced collections.
- Versions ultérieures : vérifier les JEP et le statut exact (preview, incubator ou final) de chaque fonctionnalité.

**Question : LTS signifie quoi ?** Long-Term Support : une version pour laquelle les distributeurs fournissent généralement un support prolongé ; la durée dépend du fournisseur.

---

# 13. JDBC, SQL ET BASES DE DONNÉES

## 13.1 JDBC
API Java d'accès relationnel : connexion, statement, exécution SQL, ResultSet, transactions et fermeture des ressources.

## 13.2 Statement vs PreparedStatement vs CallableStatement
- Statement : SQL direct.
- PreparedStatement : paramètres liés, réutilisation potentielle du plan, protection contre injection si utilisé correctement.
- CallableStatement : procédures stockées.
Ne jamais concaténer des entrées utilisateur dans une requête SQL.

## 13.3 Transaction ACID
- Atomicity : tout ou rien.
- Consistency : contraintes préservées.
- Isolation : transactions concurrentes contrôlées.
- Durability : données validées persistantes selon garanties du système.

## 13.4 Isolation SQL
| Niveau | Risques généralement permis |
|---|---|
| Read Uncommitted | dirty reads possibles |
| Read Committed | dirty reads évitées ; non-repeatable reads possibles |
| Repeatable Read | non-repeatable reads évitées ; phantom selon SGBD/implémentation |
| Serializable | résultat équivalent à une exécution séquentielle, coût/conflits possibles |

Les détails exacts diffèrent selon le SGBD.

## 13.5 Anomalies
- Dirty read : lire une donnée non validée.
- Non-repeatable read : relire une ligne et obtenir une valeur différente.
- Phantom read : une requête répétée renvoie un ensemble de lignes différent.
- Lost update : une mise à jour écrase une autre.

## 13.6 Index
Accélère certaines recherches/tri/jointures au prix de stockage et de coût d'écriture. Choisir selon cardinalité, sélectivité, requêtes et plan d'exécution. Indexer toutes les colonnes n'est pas une bonne stratégie.

## 13.7 JOIN
- INNER : correspondances.
- LEFT : toutes les lignes gauche + correspondances.
- RIGHT : toutes les lignes droite.
- FULL : toutes les lignes des deux côtés selon correspondances.
- CROSS : produit cartésien.

## 13.8 Normalisation
- 1NF : valeurs atomiques, lignes identifiables.
- 2NF : pas de dépendance partielle d'un attribut non-clé sur une partie d'une clé candidate.
- 3NF : pas de dépendance transitive inappropriée d'attribut non-clé sur clé.
La dénormalisation peut être un compromis de performance mesuré.

## 13.9 Clés
Primary key identifie une ligne ; foreign key assure une relation référentielle ; unique impose l'unicité ; candidate key peut identifier ; composite combine plusieurs colonnes.

## 13.10 Optimiser une requête
Lire `EXPLAIN` / plan d'exécution, vérifier scans, index, cardinalité, jointures, statistiques, N+1, volume transféré et pagination. Mesurer avant/après.

## 13.11 Pagination
Offset/limit simple mais coûteux sur grandes pages et instable si données changent. Keyset/cursor pagination utilise une clé de tri stable et est souvent plus performante.

## 13.12 SQL vs NoSQL
SQL : schéma, relations, transactions et requêtes riches. NoSQL : familles document, key-value, wide-column, graph, souvent adaptées à des modèles d'accès spécifiques. Le choix dépend des besoins, pas d'une mode.

## 13.13 Optimistic vs pessimistic locking
- Optimistic : détecte conflit au commit (version).
- Pessimistic : verrouille la ressource.
Choisir selon contention et coût de conflit.

---

# 14. MAVEN, GRADLE, GIT ET QUALITÉ DU CODE

## 14.1 Maven
Gestion de build et dépendances basée sur `pom.xml` et conventions. Phases courantes : validate, compile, test, package, verify, install, deploy. Un lifecycle contient phases et plugins exécutent des goals.

## 14.2 Gradle
Build system configurable via DSL Groovy/Kotlin, tâches et graphe de dépendances. Peut utiliser build cache et configuration cache.

## 14.3 Dépendances
Transitive dependencies, scopes, versions, conflits, exclusions, BOM et dependency management. Utiliser versions maîtrisées et scanner les vulnérabilités.

## 14.4 Git
- `clone`, `fetch`, `pull`, `push`
- `add`, `commit`, `status`, `log`
- `merge`, `rebase`, `cherry-pick`
- `reset`, `revert`, `stash`, `tag`
Différence : `revert` crée un commit inverse ; `reset` déplace la référence et peut modifier l'index/worktree selon option.

## 14.5 Merge vs rebase
Merge conserve la topologie et crée éventuellement un commit de merge. Rebase rejoue les commits sur une nouvelle base et réécrit leurs identifiants. Éviter de rebaser une branche publique partagée sans coordination.

## 14.6 Qualité
Clean code, conventions, revues, analyse statique, formatage, couverture pertinente, tests, gestion des dépendances et documentation des décisions. La couverture seule ne garantit pas la qualité.

---

# 15. SPRING FRAMEWORK ET SPRING BOOT

## 15.1 Qu'est-ce que Spring ?
Écosystème Java modulaire facilitant injection de dépendances, gestion des composants, transactions, web, sécurité et intégration.

## 15.2 IoC et DI
- IoC : le framework contrôle la création et le cycle de vie.
- DI : les dépendances sont fournies à un composant.
Préférer l'injection par constructeur : dépendances explicites, testabilité et possibilité de champs `final`.

## 15.3 Bean
Objet géré par le conteneur Spring. Déclaré via `@Component`, `@Service`, `@Repository`, `@Controller`, `@Bean`, etc.

## 15.4 Bean scopes
- singleton (par défaut, une instance par conteneur et définition)
- prototype
- request, session, application, websocket dans contexte web
Un singleton Spring n'est pas nécessairement thread-safe : éviter état mutable partagé.

## 15.5 Cycle de vie
Instantiation → injection → callbacks d'initialisation → utilisation → destruction pour les scopes concernés. `@PostConstruct`, `@PreDestroy` et interfaces/callbacks selon besoin.

## 15.6 `@Component`, `@Service`, `@Repository`, `@Controller`
Stéréotypes de composants ; `@Service` exprime service métier, `@Repository` couche accès données et traduction de certaines exceptions, `@Controller` MVC, `@RestController` réponse corps HTTP par défaut.

## 15.7 `@Configuration` et `@Bean`
`@Configuration` déclare une classe de configuration ; `@Bean` déclare explicitement un objet géré par Spring. Les méthodes de configuration peuvent bénéficier du proxy selon mode de configuration.

## 15.8 Spring Boot
Simplifie la configuration par auto-configuration, starters, serveur embarqué, configuration externalisée et Actuator. Il ne remplace pas Spring : il facilite son démarrage et son intégration.

## 15.9 Auto-configuration
Configuration conditionnelle selon classpath, beans et propriétés. Peut être inspectée via logs/debug report. Elle peut être exclue ou remplacée.

## 15.10 Starter
Dépendance agrégée qui rassemble un ensemble cohérent de bibliothèques et configurations.

## 15.11 `application.properties` / YAML
Configuration par profils et propriétés. Priorité des sources de configuration selon l'environnement. Secrets : variables sécurisées ou secret manager, jamais commités.

## 15.12 Profiles
`dev`, `test`, `prod` activent des configurations spécifiques. Ne pas confondre profil et isolation de sécurité ; vérifier les valeurs réellement actives.

## 15.13 Spring AOP
Programmation orientée aspect pour préoccupations transverses : transactions, sécurité, logs. Les proxies Spring interceptent les appels ; les appels internes à `this` peuvent contourner le proxy (self-invocation).

## 15.14 Proxy JDK vs CGLIB
Proxy JDK s'appuie sur interfaces ; CGLIB crée une sous-classe. Contraintes : classes/méthodes finales et visibilité selon mécanisme.

## 15.15 Questions pièges Spring
- **Pourquoi injection constructeur ?** Immutabilité, testabilité, dépendances explicites.
- **Singleton = thread-safe ?** Non.
- **Pourquoi `@Transactional` ne fonctionne pas parfois ?** Appel interne, méthode non interceptée, proxy absent, visibilité, mauvaise configuration ou exception non déclenchant rollback.
- **`@SpringBootApplication` ?** Combine principalement configuration, auto-configuration et component scanning.
- **Différence `@Bean` / `@Component` ?** `@Component` marque une classe détectée ; `@Bean` déclare explicitement le résultat d'une méthode.

---

# 16. SPRING MVC, REST ET API HTTP

## 16.1 MVC
Model, View, Controller. Dans une API REST Spring, `DispatcherServlet` reçoit la requête, route vers un handler/controller et coordonne le traitement.

## 16.2 Annotations web
`@RestController`, `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping`, `@PathVariable`, `@RequestParam`, `@RequestBody`, `@RequestHeader`.

## 16.3 REST
Style architectural basé sur ressources, représentations, interface uniforme, statelessness et cacheabilité. REST n'est pas synonyme de JSON ni simplement de CRUD.

## 16.4 Méthodes HTTP
| Méthode | Intention | Idempotente ? |
|---|---|---|
| GET | Lire | Oui |
| POST | Créer/traiter | Pas garantie |
| PUT | Remplacer/mettre à jour ressource | Oui selon contrat |
| PATCH | Modification partielle | Pas nécessairement |
| DELETE | Supprimer | Oui selon sémantique |
| HEAD | En-têtes de GET | Oui |
| OPTIONS | Capacités | Oui |

Idempotent signifie répéter la même requête a le même effet serveur attendu, pas nécessairement la même réponse.

## 16.5 Codes HTTP essentiels
- 2xx : succès (200, 201, 202, 204)
- 3xx : redirection/cache
- 4xx : erreur côté requête (400, 401, 403, 404, 409, 422, 429)
- 5xx : erreur serveur (500, 502, 503, 504)

401 = non authentifié/identifiants invalides ; 403 = authentifié mais non autorisé, dans le sens usuel.

## 16.6 DTO
Data Transfer Object sépare le contrat API du modèle interne/entité. Évite d'exposer les entités, contrôle les champs modifiables et stabilise l'API.

## 16.7 Validation
Jakarta Bean Validation : `@NotNull`, `@NotBlank`, `@Size`, `@Email`, `@Min`, `@Valid`, validations personnalisées. Valider à la frontière et appliquer aussi les invariants métier dans le domaine.

## 16.8 Gestion globale d'erreurs
`@RestControllerAdvice` et `@ExceptionHandler` centralisent la traduction d'erreurs en réponses cohérentes. Utiliser un format stable (ex. Problem Details), identifiant de corrélation, sans stack trace ni secret exposé au client.

## 16.9 CORS
Politique navigateur contrôlant les requêtes cross-origin. Ce n'est pas un mécanisme d'authentification. Configurer origines, méthodes, headers et credentials explicitement ; éviter wildcard avec credentials.

## 16.10 Pagination et tri
`Pageable`, `Page`, `Slice`, `Sort`. `Page` peut nécessiter un count query ; `Slice` évite parfois ce coût. Ne pas accepter sans limite une taille de page arbitraire.

## 16.11 OpenAPI / Swagger
Décrit endpoints, paramètres, schémas et réponses. Facilite documentation et génération de clients, mais doit rester synchronisé avec le contrat réel.

## 16.12 API versioning
Version dans URL, header ou média type. Concevoir compatibilité additive, dépréciation, migration et calendrier de retrait.

---

# 17. JPA, HIBERNATE ET SPRING DATA

## 17.1 JPA vs Hibernate
JPA (aujourd'hui Jakarta Persistence) est une spécification ; Hibernate est une implémentation ORM populaire.

## 17.2 ORM
Mappe objets Java vers tables relationnelles. Simplifie le mapping mais ne dispense pas de comprendre SQL, transactions, index et plans d'exécution.

## 17.3 Entité
Classe persistante identifiée par une clé. Les entités ont un cycle de vie et un contexte de persistance ; elles ne sont pas de simples DTO.

## 17.4 États d'une entité
Transient/new, managed, detached, removed. Une entité managed est suivie par le persistence context.

## 17.5 Persistence Context
Cache de premier niveau et unité de travail : identité unique d'une entité par clé dans le contexte, dirty checking, synchronisation au flush.

## 17.6 `persist`, `merge`, `remove`, `flush`
- `persist` rend une nouvelle entité managed.
- `merge` copie l'état d'une entité détachée/nouvelle vers une instance managed et retourne cette instance.
- `remove` marque pour suppression.
- `flush` synchronise le contexte vers la base sans nécessairement commit la transaction.

## 17.7 FetchType LAZY vs EAGER
LAZY charge à la demande ; EAGER exige une disponibilité eager selon contrat/provider. Préférer contrôler le fetch par cas d'usage (fetch join, entity graph, projection) plutôt que rendre tout EAGER.

## 17.8 N+1
Une requête récupère N lignes puis déclenche N requêtes additionnelles pour associations. Détecter avec logs/profiling ; corriger avec fetch join, entity graph, batch fetching ou projections selon besoin.

## 17.9 Relations
`@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany`. Définir côté propriétaire (`mappedBy` côté inverse), cascade et fetch selon cycle de vie. Éviter ManyToMany automatique si la relation porte des attributs métier : créer une entité d'association.

## 17.10 Cascade vs orphanRemoval
Cascade propage certaines opérations de cycle de vie ; orphanRemoval supprime une entité enfant retirée de la relation selon les règles du mapping. Ne pas mettre `CascadeType.ALL` sans comprendre les conséquences.

## 17.11 `@JoinColumn` et `mappedBy`
`@JoinColumn` configure la colonne FK côté propriétaire ; `mappedBy` indique que l'association est mappée par l'autre côté.

## 17.12 Optimistic locking
`@Version` permet de détecter une modification concurrente. Une mise à jour conflictuelle déclenche une exception de verrouillage.

## 17.13 JPQL vs SQL natif
JPQL interroge les entités et leurs propriétés ; SQL natif cible directement le schéma. JPQL est portable dans une certaine mesure ; SQL natif donne accès aux fonctions spécifiques.

## 17.14 Spring Data repositories
`CrudRepository`, `PagingAndSortingRepository`, `JpaRepository` selon version/hiérarchie. Méthodes dérivées, `@Query`, projections, specifications.

## 17.15 Problèmes fréquents
LazyInitializationException, N+1, cascade excessive, entité exposée en JSON, récursion bidirectionnelle, transaction trop longue, requête non indexée, pagination avec collection fetch join.

## 17.16 Questions pièges
- **`save()` fait-il toujours INSERT ?** Non, comportement dépend de l'état/identification et de l'implémentation.
- **`flush()` = commit ?** Non.
- **`merge()` retourne-t-il la même instance ?** Pas nécessairement.
- **LAZY est-il toujours respecté ?** Dépend du mapping, provider, requête et contexte.
- **Une entité est-elle un DTO ?** Non.

---

# 18. TRANSACTIONS ET COHÉRENCE DES DONNÉES

## 18.1 `@Transactional`
Délimite une transaction via l'infrastructure Spring. Par défaut, les RuntimeException et Error déclenchent généralement rollback ; les checked exceptions ne le font pas par défaut, sauf configuration `rollbackFor`.

## 18.2 Propagation
- REQUIRED : rejoint ou crée une transaction.
- REQUIRES_NEW : suspend l'existante et crée une nouvelle.
- SUPPORTS : rejoint si présente, sinon sans.
- MANDATORY : exige une transaction.
- NOT_SUPPORTED : suspend la transaction.
- NEVER : refuse une transaction existante.
- NESTED : transaction imbriquée via savepoints si supportée.

## 18.3 Isolation
Définit la visibilité des changements concurrents. Doit être choisi selon les anomalies métier à empêcher et le support SGBD.

## 18.4 Read-only
Indication/optimisation potentielle, pas garantie universelle d'interdiction d'écriture.

## 18.5 Self-invocation
Une méthode qui appelle une autre méthode `@Transactional` du même objet peut contourner le proxy Spring ; placer la frontière transactionnelle dans un bean séparé ou revoir la conception.

## 18.6 Transaction longue
Maintient verrous/connexions, augmente contention et risque timeout. Limiter la transaction aux opérations nécessaires ; ne pas garder une transaction ouverte pendant un appel réseau lent.

---

# 19. SPRING SECURITY, AUTHENTIFICATION ET AUTORISATION

## 19.1 Authentification vs autorisation
- Authentification : qui es-tu ?
- Autorisation : as-tu le droit de faire cette action ?

## 19.2 Spring Security
Chaîne de filtres qui applique authentification, autorisation, protections web et intégrations.

## 19.3 Password storage
Ne jamais stocker un mot de passe en clair ou avec un hash rapide simple (SHA-256 seul). Utiliser un algorithme de hachage de mot de passe adaptatif comme BCrypt, Argon2 ou scrypt avec paramètres appropriés et salt.

## 19.4 Session vs JWT
| Session | JWT |
|---|---|
| État côté serveur | Jeton signé vérifiable |
| Révocation souvent directe via session | Révocation plus délicate sans stratégie |
| Cookie de session | Header/cookie selon architecture |
| Simple pour application web classique | Utile pour certains systèmes distribués |

JWT n'est pas automatiquement plus sécurisé ni nécessairement le meilleur choix.

## 19.5 Structure JWT
Header, payload (claims), signature. Le payload est généralement encodé, **pas chiffré**. Ne pas y placer secrets ou données sensibles.

## 19.6 Access token / refresh token
Access token court ; refresh token sert à obtenir un nouveau token. Protéger le refresh token, rotation, détection de réutilisation, révocation et stockage sécurisé.

## 19.7 OAuth 2.0 et OpenID Connect
OAuth 2.0 est un cadre d'autorisation déléguée ; OpenID Connect ajoute une couche d'identité/authentification. Ne pas confondre access token et ID token.

## 19.8 RBAC et ABAC
- RBAC : droits associés à des rôles.
- ABAC : décision basée sur attributs du sujet, ressource, action et contexte.
Une application peut combiner les deux.

## 19.9 CSRF
Attaque où le navigateur authentifié envoie une requête non voulue. Protection : tokens CSRF, SameSite, vérification origin selon contexte. Si authentification par cookie, évaluer CSRF ; un bearer token non automatiquement envoyé par navigateur a un profil différent, sans supprimer tous les risques.

## 19.10 XSS
Injection de script dans contenu consulté par une victime. Défenses : encodage contextuel, sanitization si HTML autorisé, CSP, éviter DOM sinks dangereux, cookies HttpOnly pour limiter le vol direct de cookies (sans empêcher l'action XSS).

## 19.11 CORS
Contrôle navigateur de l'accès cross-origin ; ne remplace ni authentification ni autorisation.

## 19.12 Méthodes d'autorisation
`authorizeHttpRequests`, `requestMatchers`, `hasRole`, `hasAuthority`, `@PreAuthorize`, `@PostAuthorize`. Comprendre différence ROLE_ et authority selon configuration.

## 19.13 Questions sécurité
- **JWT est-il chiffré ?** Non, signé en général ; payload lisible.
- **Logout JWT ?** Expiration courte, révocation/denylist, rotation refresh token ou stratégie serveur.
- **401 vs 403 ?** Authentification absente/invalide vs permission insuffisante, dans l'usage standard.
- **HttpOnly protège-t-il contre XSS ?** Il limite la lecture du cookie par JavaScript, mais XSS peut encore agir au nom de l'utilisateur.
- **HTTPS suffit-il ?** Non : validation, autorisation, stockage, CSRF/XSS, secrets et configuration restent nécessaires.

---

# 20. BACKEND AVANCÉ : CACHE, MESSAGING, TÂCHES ASYNCHRONES

## 20.1 Cache
Réduit latence et charge en stockant temporairement des résultats. Stratégies : cache-aside, read-through, write-through, write-behind. Questions essentielles : TTL, invalidation, cohérence, éviction, cache stampede, données sensibles.

## 20.2 Cache-aside
L'application lit le cache ; en absence, lit la base, puis remplit le cache. Simple, mais invalidation et cohérence restent à gérer.

## 20.3 Redis
Base en mémoire souvent utilisée comme cache, store key-value, compteurs, structures et coordination. Ce n'est pas seulement un cache ; persistance et garanties dépendent configuration.

## 20.4 Messaging
Un message broker découple producteurs et consommateurs. RabbitMQ est souvent orienté queues/routage ; Kafka est une plateforme de log distribué/streaming. Le choix dépend du modèle de consommation, ordre, rétention, débit et opérations.

## 20.5 Queue vs Pub/Sub
Queue : travail distribué entre consommateurs selon modèle. Pub/Sub : diffusion à plusieurs abonnés. Les brokers ont leurs propres sémantiques précises.

## 20.6 At-most-once, at-least-once, exactly-once
- At-most-once : zéro ou une livraison, pertes possibles.
- At-least-once : une ou plusieurs livraisons, doublons possibles.
- Exactly-once : garantie de traitement très difficile à l'échelle de plusieurs systèmes ; souvent limitée à un périmètre précis. Concevoir consommateurs idempotents.

## 20.7 Idempotence
Répéter une opération produit le même effet métier qu'une seule exécution. Utiliser clé d'idempotence, contrainte unique, table de traitement ou déduplication.

## 20.8 Retry et backoff
Réessayer uniquement erreurs transitoires ; backoff exponentiel avec jitter ; limite de tentatives ; éviter retry sur opération non idempotente sans protection.

## 20.9 Circuit breaker
Arrête temporairement les appels vers un service défaillant après un seuil ; états closed/open/half-open. Évite d'amplifier une panne.

## 20.10 Bulkhead et rate limiting
Bulkhead isole les ressources ; rate limiting limite le débit. Complètent timeout, retry et circuit breaker.

## 20.11 Scheduling
`@Scheduled`, tâches planifiées et verrous distribués si plusieurs instances. Un scheduler local peut exécuter la même tâche sur chaque instance : concevoir l'idempotence ou l'élection/coordination.

## 20.12 WebSocket et SSE
WebSocket : communication bidirectionnelle persistante. SSE : flux serveur vers client via HTTP. Polling est plus simple mais peut augmenter la charge/latence.

---

# 21. TESTS : JUNIT, MOCKITO ET INTÉGRATION

## 21.1 Pyramide des tests
- Unitaires : rapides, isolés.
- Intégration : plusieurs composants réels (DB, broker, web).
- End-to-end : parcours complet, plus coûteux.
Garder beaucoup de tests unitaires utiles, des intégrations ciblées et peu d'E2E critiques.

## 21.2 JUnit
`@Test`, `@BeforeEach`, `@AfterEach`, `@ParameterizedTest`, `@ValueSource`, `assertEquals`, `assertThrows`, `assertAll`.

## 21.3 Mockito
`@Mock`, `@InjectMocks`, `when(...).thenReturn(...)`, `verify(...)`, `ArgumentCaptor`. Mock les frontières externes, pas chaque objet interne sans raison.

## 21.4 Mock vs Stub vs Fake
- Stub : fournit réponses prédéfinies.
- Mock : vérifie interactions attendues.
- Fake : implémentation simplifiée fonctionnelle (ex. repository mémoire).
Terminologie parfois variable selon équipe.

## 21.5 Test Spring
`@SpringBootTest` charge un contexte large ; tests slice (`@WebMvcTest`, `@DataJpaTest`) chargent une partie. `MockMvc` teste la couche MVC sans serveur réel selon configuration.

## 21.6 Testcontainers
Lance des dépendances réelles (PostgreSQL, Kafka, etc.) en conteneurs pour des tests reproductibles, si environnement le permet.

## 21.7 Bon test
Arrange-Act-Assert, nom explicite, déterministe, indépendant, vérifie un comportement observable. Éviter tests dépendant de l'ordre, de l'heure ou d'un réseau réel non maîtrisé.

---

# 22. JAVASCRIPT

## 22.1 JavaScript vs Java
Langages différents. JavaScript est dynamique, prototype-based et utilisé dans navigateur/serveur ; Java est statiquement typé et s'exécute généralement sur JVM.

## 22.2 `var`, `let`, `const`
- `var` : portée fonction, hoisting, redéclaration possible.
- `let` : portée bloc, réassignable.
- `const` : portée bloc, pas réassignable ; un objet référencé peut rester mutable.
Préférer `const`, puis `let` si réassignation nécessaire.

## 22.3 Hoisting et TDZ
Les déclarations sont traitées avant l'exécution ; `var` est initialisé à `undefined`, `let/const` restent en Temporal Dead Zone jusqu'à leur déclaration.

## 22.4 Types
Primitifs : string, number, bigint, boolean, undefined, symbol, null. Objets : objets, tableaux, fonctions. `typeof null` renvoie historiquement `"object"`.

## 22.5 `==` vs `===`
`==` effectue une coercition ; `===` compare sans coercition. Préférer `===` sauf raison explicite.

## 22.6 Truthy / falsy
Falsy : `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`. Les tableaux et objets vides sont truthy.

## 22.7 `null` vs `undefined`
`undefined` : valeur absente/non initialisée dans plusieurs situations ; `null` : absence explicitement assignée.

## 22.8 Scope et closures
Une closure conserve l'accès aux variables de son environnement lexical même après la fin de la fonction externe. Utile pour encapsulation et callbacks ; attention aux références retenues.

## 22.9 `this`
Dépend du mode d'appel pour fonctions classiques ; les arrow functions héritent lexicalement de `this`. `bind`, `call`, `apply` contrôlent l'appel des fonctions classiques.

## 22.10 Prototype et héritage
Les objets peuvent déléguer la recherche de propriétés à leur prototype. Les classes ES sont une syntaxe au-dessus du système prototype.

## 22.11 Event loop
JavaScript navigateur exécute généralement le code JS sur un thread principal avec event loop. Les tâches et microtasks sont ordonnancées ; les microtasks (Promises) sont traitées à des points spécifiques avant certaines tâches suivantes. Web Workers permettent du calcul parallèle dans un autre contexte.

## 22.12 Promise
États : pending, fulfilled, rejected. `then`, `catch`, `finally`. Une Promise ne représente pas un thread.

## 22.13 async/await
Syntaxe de composition de Promises. `await` suspend la fonction async, pas nécessairement le thread. Gérer les erreurs avec try/catch.

## 22.14 Promise combinators
- `Promise.all` : échoue dès qu'une Promise rejette.
- `Promise.allSettled` : attend tous les résultats.
- `Promise.race` : première settled.
- `Promise.any` : première fulfilled.

## 22.15 Shallow vs deep copy
Copie superficielle copie les références imbriquées ; copie profonde duplique récursivement selon stratégie. `structuredClone` couvre de nombreux types structurés mais pas tous les objets/comportements.

## 22.16 DOM
Arbre d'objets représentant le document. Manipulation DOM, événements, propagation capture/bubble, delegation. Éviter manipulations répétées coûteuses et injection HTML non fiable.

## 22.17 Modules
`import` / `export`, modules ES, portée de module, chargement selon environnement. Différencier CommonJS (`require`) et ES Modules.

## 22.18 Questions JavaScript pièges
- **`const` rend-il l'objet immutable ?** Non.
- **Une Promise est-elle un thread ?** Non.
- **Arrow function a-t-elle son propre `this` ?** Non.
- **`NaN === NaN` ?** False ; utiliser `Number.isNaN`.
- **`[] == false` ?** Coercition surprenante ; préférer strict equality.
- **setTimeout(fn, 0) s'exécute-t-il immédiatement ?** Non, après le code courant et selon l'event loop.

---

# 23. TYPESCRIPT

## 23.1 Qu'est-ce que TypeScript ?
Sur-ensemble typé de JavaScript qui compile/transpile vers JavaScript. Les types sont principalement vérifiés à la compilation et effacés à l'exécution.

## 23.2 `type` vs `interface`
Les deux décrivent des formes de données. `interface` supporte extension et declaration merging ; `type` permet unions, intersections, alias primitifs, tuples et types conditionnels. Le choix dépend du cas et conventions.

## 23.3 `any` vs `unknown` vs `never`
- `any` désactive une grande partie du contrôle.
- `unknown` exige une vérification avant usage.
- `never` représente une valeur qui ne survient pas (fonction qui ne retourne pas, branche impossible).

## 23.4 Union et intersection
`A | B` : l'une ou l'autre forme. `A & B` : combine les contraintes.

## 23.5 Narrowing
Affiner le type via `typeof`, `instanceof`, `in`, discriminant, type guards et contrôle de flux.

## 23.6 Generics
Réutiliser des fonctions/classes typées sans perdre l'information :
```ts
function identity<T>(value: T): T { return value; }
```

## 23.7 Utility types
`Partial`, `Required`, `Readonly`, `Pick`, `Omit`, `Record`, `Exclude`, `Extract`, `ReturnType`, `Parameters`, `Awaited`.

## 23.8 `enum` vs union literal
Les unions littérales (`'open' | 'closed'`) évitent parfois l'émission runtime d'un enum et s'intègrent bien aux API ; enum est utile selon besoins de représentation.

## 23.9 `strictNullChecks`
Force à traiter explicitement `null` et `undefined`. Activer le mode strict améliore la fiabilité.

## 23.10 Types vs validation runtime
TypeScript ne valide pas automatiquement les données HTTP à l'exécution. Valider les entrées avec schémas/runtime validators (Zod, Valibot, etc.) selon projet.

## 23.11 Decorators
Métadonnées et mécanismes de décoration ; leur modèle et statut dépendent de la version TypeScript et de l'écosystème. Angular utilise son propre usage de décorateurs.

---

# 24. HTML, CSS, NAVIGATEUR ET ACCESSIBILITÉ

## 24.1 HTML sémantique
Utiliser `header`, `nav`, `main`, `section`, `article`, `footer`, `button`, `form`, labels. Sémantique améliore accessibilité, SEO et compréhension.

## 24.2 `div` vs `span`
`div` est un conteneur block générique ; `span` est inline générique. Préférer éléments sémantiques quand ils existent.

## 24.3 CSS box model
Content + padding + border + margin. `box-sizing: border-box` inclut padding et border dans la dimension déclarée.

## 24.4 Specificity
Cascade dépend origine, importance, couches, spécificité et ordre. Éviter l'abus de `!important`.

## 24.5 Display
`block`, `inline`, `inline-block`, `flex`, `grid`, `none`. `visibility:hidden` garde l'espace ; `display:none` retire du layout.

## 24.6 Flexbox vs Grid
Flexbox : disposition principalement unidimensionnelle. Grid : lignes et colonnes, deux dimensions. Les deux peuvent être combinés.

## 24.7 Position
`static`, `relative`, `absolute`, `fixed`, `sticky`. Comprendre containing block et contexte d'empilement (`z-index`).

## 24.8 Responsive design
Media queries, unités relatives, layouts fluides, images adaptatives, mobile-first. Tester plusieurs tailles et zoom.

## 24.9 CSS architecture
BEM, CSS Modules, scoped styles, utility-first ou design tokens. Choisir cohérence, maintenabilité et limitation des collisions.

## 24.10 Browser rendering
HTML → DOM ; CSS → CSSOM ; construction render tree ; layout ; paint ; compositing. Les détails sont optimisés par navigateur. Layout thrashing peut arriver avec lectures/écritures DOM alternées.

## 24.11 Storage
- localStorage : persistant par origine, synchrone.
- sessionStorage : par onglet/session.
- cookies : envoyés selon règles aux requêtes ; attributs Secure, HttpOnly, SameSite.
- IndexedDB : stockage structuré asynchrone.
Ne pas stocker de secrets sensibles dans localStorage sans évaluer le risque XSS.

## 24.12 Accessibilité
Clavier, focus visible, labels, contrastes, structure heading, alt text, ARIA uniquement quand sémantique native insuffisante. Un contrôle interactif doit être utilisable sans souris.

---

# 25. REACT

## 25.1 Qu'est-ce que React ?
Bibliothèque JavaScript pour construire des interfaces à partir de composants. Le rendu est déclaratif : décrire l'UI à partir de l'état et des props.

## 25.2 Composant
Fonction qui retourne une description d'interface (JSX). Un composant doit rester prévisible et respecter les règles des Hooks.

## 25.3 JSX
Syntaxe proche HTML transformée en appels JavaScript. Utilise `className`, expressions `{}`, composants en PascalCase, et un seul parent racine logique (fragment possible).

## 25.4 Props vs State
- Props : données reçues du parent, non modifiées par le composant.
- State : données locales qui déclenchent un nouveau rendu lorsqu'elles changent via le setter.
Ne pas muter directement props/state.

## 25.5 Virtual DOM et reconciliation
React compare l'arbre d'éléments entre rendus et détermine les changements à appliquer. « Virtual DOM » est une simplification : le mécanisme réel inclut Fiber, scheduling et règles de reconciliation.

## 25.6 `useState`
État local. Mise à jour basée sur ancienne valeur : utiliser fonction updater (`setCount(c => c + 1)`). Les mises à jour peuvent être batchées.

## 25.7 `useEffect`
Synchronise un composant avec un système externe : abonnement, timer, API selon architecture. Dépendances contrôlent la resynchronisation ; cleanup libère la ressource. Ne pas l'utiliser pour calculer simplement une valeur dérivée.

## 25.8 `useLayoutEffect`
S'exécute après mutations DOM et avant peinture dans les cas concernés ; utile pour mesures/layout synchrones, mais peut bloquer le rendu.

## 25.9 `useMemo` et `useCallback`
Mémorisent respectivement une valeur calculée et une fonction selon dépendances. Optimisations, pas garanties de sémantique ni outils à appliquer partout.

## 25.10 `useRef`
Référence mutable persistante entre rendus, sans déclencher de rendu lors de mutation. Utile pour DOM et valeurs impératives.

## 25.11 Rules of Hooks
Appeler Hooks au niveau supérieur des composants/fonctions custom hooks, pas dans conditions, boucles ou fonctions ordinaires. Ordre stable à chaque rendu.

## 25.12 Controlled vs uncontrolled
Controlled : valeur pilotée par React via state. Uncontrolled : valeur gérée par DOM, lue via ref. Controlled utile pour validation et cohérence ; uncontrolled peut simplifier certains formulaires.

## 25.13 Lifting state up
Déplacer l'état vers le plus proche ancêtre commun pour partager une source de vérité.

## 25.14 Context
Partager des données sans passer props à chaque niveau. Context n'est pas automatiquement un store optimisé ; changements de valeur peuvent rerendre les consommateurs.

## 25.15 Keys
Clés stables et uniques parmi les frères pour aider React à identifier les éléments. Éviter index comme key si liste réordonnée/ajoutée/supprimée.

## 25.16 Component lifecycle
Avec composants fonctionnels, raisonner en rendus et effets : montage, mises à jour, nettoyage/unmount. Les classes ont lifecycle methods historiques (`componentDidMount`, etc.).

## 25.17 React Router
Gestion des routes côté client : routes, paramètres, nested routes, navigation, loaders/actions selon version. Les routes client nécessitent fallback serveur pour deep links.

## 25.18 Gestion de formulaires
État contrôlé, validation, erreurs, accessibilité, soumission, champs dynamiques. Bibliothèques possibles : React Hook Form, Formik ; schémas de validation possibles.

## 25.19 Data fetching
Gérer loading, success, error, cancellation/obsolescence, cache, retries, invalidation et synchronisation. Utiliser souvent une bibliothèque de server state (TanStack Query) plutôt que reproduire manuellement tout le cache.

## 25.20 Server state vs client state
Server state vient d'une source distante et doit être synchronisé/cache ; client state concerne l'interface locale (modal, sélection, thème). Ne pas tout mettre dans Redux par défaut.

## 25.21 React performance
Profiler avant optimisation ; éviter state trop haut, composants trop gros, calculs coûteux, clés instables, effets en boucle. `memo`, `useMemo`, `useCallback`, lazy loading, virtualization selon mesure.

## 25.22 React lazy et Suspense
`lazy` charge un composant à la demande ; `Suspense` affiche un fallback pendant certaines opérations compatibles. Le support des données dépend de l'architecture/framework.

## 25.23 Error boundaries
Capturent certaines erreurs de rendu dans l'arbre descendant et affichent un fallback. Ne capturent pas toutes les erreurs asynchrones ou événements ; gérer ces cas séparément.

## 25.24 Portals
Rendent un sous-arbre DOM ailleurs, utile modals/popovers ; propagation des événements suit l'arbre React.

## 25.25 SSR, CSR, SSG, hydration
- CSR : rendu principalement client.
- SSR : HTML généré serveur par requête.
- SSG : HTML généré à la construction.
- Hydration : React attache comportement à HTML pré-rendu.
Attention mismatch entre rendu serveur et client.

## 25.26 React StrictMode
Aide à détecter certains problèmes en développement ; peut exécuter certains cycles/effets supplémentaires selon version et mode. Ne pas confondre avec le comportement production.

## 25.27 React vs Angular
React est une bibliothèque UI avec choix d'écosystème ; Angular est un framework intégré avec DI, router, forms, RxJS et conventions officielles. Le choix dépend équipe, taille, contraintes et écosystème.

## 25.28 Questions pièges React
- **Changer une variable locale déclenche-t-il un rendu ?** Non.
- **Modifier directement un objet state ?** Non, créer une nouvelle référence/structure.
- **useEffect est-il un lifecycle exact ?** Non, c'est un mécanisme de synchronisation.
- **useMemo doit-il être partout ?** Non.
- **Key index toujours correct ?** Non, surtout si liste change.
- **Context remplace-t-il Redux ?** Pas dans tous les cas ; besoins de cache, selectors, middleware et tooling diffèrent.

---

# 26. ANGULAR

## 26.1 Qu'est-ce qu'Angular ?
Framework TypeScript pour applications web, avec composants, templates, DI, routing, formulaires, HttpClient et outils intégrés.

## 26.2 Architecture
Application composée de composants, services, directives, pipes, routes et providers. Angular moderne utilise standalone components par défaut dans les nouveaux projets, tandis que NgModules restent présents dans de nombreux projets.

## 26.3 Component
Classe TypeScript + template + styles + métadonnées `@Component`. Le composant gère une partie de l'interface.

## 26.4 Data binding
- Interpolation : `{{ value }}`
- Property binding : `[value]="x"`
- Event binding : `(click)="doSomething()"`
- Two-way binding : `[(ngModel)]="value"` (syntaxe banana-in-a-box)
Comprendre flux parent/enfant et unidirectionnalité sous-jacente.

## 26.5 Directives
- Component : directive avec template.
- Structural (historique `*ngIf`, `*ngFor`; nouvelles control-flow blocks `@if`, `@for`).
- Attribute : modifie apparence/comportement.
Les syntaxes disponibles dépendent de version Angular.

## 26.6 Pipes
Transforme une valeur dans template (`date`, `currency`, `async`). Pure par défaut ; pipe impure peut être coûteuse. Éviter logique métier complexe dans templates/pipes.

## 26.7 Services et DI
Services partagés pour logique et accès données. Injection via constructeur ou `inject()`. `providedIn: 'root'` crée généralement un singleton au niveau root injector.

## 26.8 Hiérarchie des injecteurs
Angular dispose d'injecteurs hiérarchiques ; provider au niveau composant peut créer une instance différente. Comprendre portée et cycle de vie.

## 26.9 Lifecycle hooks
`ngOnChanges`, `ngOnInit`, `ngDoCheck`, `ngAfterContentInit`, `ngAfterContentChecked`, `ngAfterViewInit`, `ngAfterViewChecked`, `ngOnDestroy`. Utiliser le hook adapté et éviter travail coûteux à chaque vérification.

## 26.10 Change Detection
Angular vérifie les bindings et met à jour le DOM. Stratégies et mécanismes ont évolué ; connaître `Default`/`OnPush`, signals et zoneless selon version. `OnPush` réduit certaines vérifications mais ne signifie pas « jamais de détection ».

## 26.11 Signals
Primitives réactives (`signal`, `computed`, `effect`) pour état réactif. `computed` dérive une valeur ; `effect` réagit à des changements pour effets externes, à utiliser avec discipline. Les signals coexistent avec RxJS.

## 26.12 RxJS
Observables, operators, subscriptions et gestion de flux asynchrones. Voir chapitre 27.

## 26.13 Routing
Routes, paramètres, query params, lazy loading, guards, resolvers, nested routes. Un guard côté client n'est jamais une sécurité serveur : l'API doit autoriser elle-même.

## 26.14 Lazy loading
Charge un ensemble de routes/features à la demande via `loadChildren`/`loadComponent`. Réduit le bundle initial si bien configuré.

## 26.15 Reactive Forms vs Template-driven Forms
- Template-driven : logique davantage dans template, simple formulaire.
- Reactive : modèle explicite en TypeScript, validation dynamique, testabilité et formulaires complexes.
`FormControl`, `FormGroup`, `FormArray`, validators.

## 26.16 HttpClient
Retourne des Observables ; requêtes typées au niveau TypeScript mais la réponse serveur n'est pas validée automatiquement. Interceptors pour auth, logs, erreurs, correlation ID. Éviter d'ajouter tokens à des domaines non fiables.

## 26.17 Interceptors
Traitent requêtes/réponses de manière transverse. Gérer ordre, erreurs, retries, refresh token et boucles de refresh.

## 26.18 Guards
`CanActivate`, `CanActivateChild`, `CanDeactivate`, `CanMatch` selon cas/version. Servent à navigation/UX, pas à remplacer l'autorisation backend.

## 26.19 Content projection
`ng-content` permet de projeter du contenu parent dans un composant enfant. Comprendre slots/selectors et content queries.

## 26.20 ViewChild et ContentChild
Accès à éléments/composants de vue ou contenu projeté. Éviter de coupler excessivement composants et DOM.

## 26.21 Angular performance
OnPush, signals, track/trackBy, lazy loading, code splitting, virtual scrolling, éviter fonctions coûteuses dans templates, unsubscribe/cleanup, profiler et budgets de bundle.

## 26.22 Standalone vs NgModules
Standalone réduit la dépendance aux NgModules et simplifie imports/providers. NgModules restent importants pour maintenir des applications plus anciennes.

## 26.23 SSR et hydration
Angular Universal/SSR (outillage intégré selon version), rendu serveur et hydration. Attention code browser-only, accès à `window` et données différentes serveur/client.

## 26.24 Questions pièges Angular
- **Guard protège-t-il l'API ?** Non.
- **Observable et Promise identiques ?** Non : Observable peut être multi-valeur, lazy et annulable par unsubscribe selon source.
- **OnPush signifie-t-il aucun rendu ?** Non.
- **`providedIn: root` ?** Provider au niveau root, généralement instance partagée.
- **Async pipe ?** S'abonne et gère la désinscription lorsque vue détruite/changement de source.
- **Un type `HttpClient.get<User>()` valide-t-il JSON ?** Non, c'est une assertion de type compile-time.

---

# 27. RXJS, REDUX, NGRX ET GESTION D'ÉTAT

## 27.1 Observable vs Promise
Promise : un résultat asynchrone unique, eager après création. Observable : zéro, une ou plusieurs valeurs dans le temps, souvent lazy, composition par operators, désinscription possible selon source.

## 27.2 Subject types
- Subject : multicast.
- BehaviorSubject : valeur courante initiale et dernière valeur aux nouveaux abonnés.
- ReplaySubject : rejoue un nombre/fenêtre de valeurs.
- AsyncSubject : émet dernière valeur à completion.
Ne pas utiliser Subject partout ; privilégier encapsulation.

## 27.3 Operators RxJS
- `map` transforme.
- `filter` filtre.
- `tap` effet secondaire.
- `switchMap` annule/désabonne l'inner précédent.
- `mergeMap` concurrence les inner streams.
- `concatMap` séquence.
- `exhaustMap` ignore nouvelles émissions tant que l'inner est actif.
- `debounceTime` attend une période de silence.
- `throttleTime` limite fréquence.
- `distinctUntilChanged` évite répétitions consécutives selon comparaison.
- `catchError` traite erreurs.
- `retry` retente.
- `combineLatest` combine dernières valeurs.
- `forkJoin` attend complétion de toutes les sources et prend leurs dernières valeurs.
- `withLatestFrom` combine source avec dernières valeurs d'autres flux.

## 27.4 Choisir le bon flattening operator
- Search/autocomplete : `switchMap` (résultat précédent devenu obsolète).
- Actions indépendantes concurrentes : `mergeMap`.
- Écriture à exécuter dans l'ordre : `concatMap`.
- Ignorer clics répétés pendant action : `exhaustMap`.
Toujours vérifier idempotence et effets réseau avant annulation.

## 27.5 Subscription leak
Une souscription longue non nettoyée peut retenir composants et ressources. Préférer `async` pipe, `takeUntilDestroyed` ou gestion explicite.

## 27.6 Redux
Flux unidirectionnel : action → reducer → nouvel état → UI. État centralisé et immuable, middleware pour effets selon architecture.

## 27.7 NgRx
Écosystème de state management Angular : Store, Actions, Reducers, Selectors, Effects, Entity, DevTools. Utile pour état global complexe, pas nécessaire à chaque application.

## 27.8 Local state vs global state
Garder local ce qui ne concerne qu'un composant ; partager globalement ce qui doit être cohérent entre plusieurs zones ou persister à l'échelle application. Server state mérite souvent une gestion distincte.

---

# 28. FRONTEND : SÉCURITÉ, PERFORMANCE, TESTS ET ARCHITECTURE

## 28.1 XSS
Ne pas injecter HTML non fiable ; échapper/sanitizer contextuel ; CSP ; éviter `innerHTML`/`dangerouslySetInnerHTML` sans contrôle. Angular et React échappent certaines interpolations par défaut mais les bypass dangereux restent possibles.

## 28.2 CSRF côté frontend
Comprendre cookies SameSite, token CSRF, credentials et origines. La protection doit être conçue avec backend.

## 28.3 CORS
Erreur CORS est une décision navigateur basée sur headers serveur, pas un problème que le frontend peut résoudre seul.

## 28.4 Performance Web
Core Web Vitals : LCP, INP, CLS. Optimiser images, fonts, bundle, code splitting, cache, compression, rendu et requêtes. Mesurer sur conditions réelles.

## 28.5 Bundle
Tree shaking, minification, code splitting, dynamic import, analyse bundle. Éviter dépendances lourdes inutiles.

## 28.6 Tests frontend
Unit/component tests, tests d'intégration, E2E. React Testing Library teste comportement utilisateur ; Angular TestBed et outils compatibles testent composants/services. Playwright/Cypress pour E2E.

## 28.7 Accessibilité
Clavier, lecteur d'écran, labels, erreurs annoncées, focus, contrastes, sémantique et tests. Ne pas utiliser ARIA pour remplacer un élément HTML natif approprié.

## 28.8 Architecture frontend
Séparer composants UI, logique métier, accès API, modèles, routing et état. Organiser par feature/domain plutôt que seulement par type de fichier si projet grand. Éviter composants géants et services fourre-tout.

---

# 29. COMMUNICATION FRONTEND / BACKEND

## 29.1 Cycle d'une requête
UI → service frontend → HTTP client → réseau → reverse proxy/API gateway → backend controller → service métier → repository/DB → réponse → état UI.

## 29.2 JSON et sérialisation
Contrat de données explicite ; gérer dates/timezones, nombres, enums, nullability, erreurs et compatibilité.

## 29.3 Auth côté navigateur
Choisir stockage selon modèle de menace. Cookies `HttpOnly`, `Secure`, `SameSite` peuvent réduire exposition JS du token mais exigent analyse CSRF et CORS credentials. Ne jamais considérer localStorage comme coffre sécurisé.

## 29.4 Upload
Multipart/form-data, limites taille/type, validation serveur réelle, stockage non exécutable, nom généré, antivirus selon risque, autorisation et accès contrôlé.

## 29.5 WebSocket
Handshake HTTP puis canal bidirectionnel. Authentifier connexion, autoriser chaque abonnement/action, gérer reconnexion, heartbeat, ordre et backpressure.

## 29.6 Erreurs réseau
Distinguer erreur transport, timeout, HTTP non-2xx, erreur métier et annulation. Afficher message utilisateur adapté, tracer l'identifiant de corrélation.

---

# 30. DESIGN PATTERNS

> Un pattern est une solution réutilisable à un problème récurrent, pas une recette à appliquer partout. Savoir expliquer **intention, problème, structure, exemple, avantages et coûts**.

## 30.1 Creational patterns

### Singleton
Une instance contrôlée.
- Usage : composant réellement unique dans un contexte.
- Risques : état global, tests difficiles, concurrence.
- Spring singleton : portée par défaut d'un bean dans un conteneur, pas le GoF Singleton strict.

### Factory Method
Délègue la création à une méthode redéfinissable/fabrique.
- Utile lorsque le type concret dépend du contexte.
- Exemple : `NotificationFactory.create(channel)`.

### Abstract Factory
Crée des familles d'objets compatibles sans exposer les classes concrètes.
- Exemple : composants UI d'un thème.

### Builder
Construit un objet complexe étape par étape.
- Utile pour nombreux paramètres optionnels et invariants.
- Exemple : `Order.builder().id(...).status(...).build()`.

### Prototype
Crée un nouvel objet en clonant un prototype. Attention aux copies superficielles/profondes et références partagées.

## 30.2 Structural patterns

### Adapter
Convertit l'interface d'un composant en interface attendue par le client. Utile pour intégrer API legacy.

### Bridge
Sépare abstraction et implémentation afin qu'elles évoluent indépendamment.

### Composite
Traite objets simples et compositions de façon uniforme (arbre).

### Decorator
Ajoute dynamiquement des responsabilités en enveloppant un objet, sans modifier sa classe.

### Facade
Fournit une interface simplifiée à un sous-système complexe.

### Flyweight
Partage un état intrinsèque pour économiser mémoire ; l'état extrinsèque est fourni à l'usage.

### Proxy
Objet intermédiaire contrôlant l'accès : lazy loading, sécurité, cache, remote proxy. Spring AOP utilise des proxies.

## 30.3 Behavioral patterns

### Chain of Responsibility
Passe une requête dans une chaîne de handlers. Exemple : filtres HTTP/Spring Security.

### Command
Encapsule une action en objet ; utile pour queue, undo, audit et exécution différée.

### Interpreter
Représente et interprète une grammaire simple. À éviter pour langages complexes où un parser dédié est préférable.

### Iterator
Parcourt une collection sans exposer sa représentation interne.

### Mediator
Centralise les interactions entre collègues pour réduire leurs dépendances directes.

### Memento
Capture et restaure un état sans exposer sa représentation interne.

### Observer
Un sujet notifie des observateurs lors d'un changement. Exemple : événements, listeners ; gérer désabonnement et erreurs.

### State
Change le comportement d'un objet selon son état interne. Évite de grands `if/switch` dispersés.

### Strategy
Encapsule des algorithmes interchangeables. Exemple : stratégies de calcul de livraison ou de paiement.

### Template Method
Définit le squelette d'un algorithme et laisse certaines étapes aux sous-classes.

### Visitor
Ajoute des opérations à une structure d'objets sans modifier chaque classe ; coûteux lorsque la structure change souvent.

## 30.4 Patterns souvent rencontrés en entreprise

### Repository
Abstrait l'accès aux données du domaine. Ne doit pas devenir une simple couche inutile de délégation.

### Unit of Work
Suit les changements d'objets et les synchronise dans une transaction. Le persistence context JPA joue un rôle proche.

### Data Mapper
Sépare objets métier et représentation relationnelle. ORM comme Hibernate implémente ce rôle.

### DTO
Transporte des données entre frontières sans exposer le modèle interne.

### Service Layer
Expose opérations métier applicatives et coordonne transactions/services.

### MVC
Sépare modèle, vue et contrôleur.

### Front Controller
Point d'entrée central qui route les requêtes. `DispatcherServlet` en est un exemple.

### Dependency Injection
Fournit les dépendances au lieu de les créer directement dans la classe.

### Specification
Encapsule une règle métier ou un critère combinable.

### CQRS
Sépare modèle de lecture et modèle d'écriture.

### Event Sourcing
Stocke les événements comme source de vérité et reconstruit l'état.

## 30.5 Patterns et Spring
- Proxy : AOP, transactions, sécurité.
- Factory : création/configuration de beans.
- Singleton : scope Spring par défaut.
- Template Method : `JdbcTemplate`, `RestTemplate` historique et autres templates.
- Front Controller : `DispatcherServlet`.
- Chain of Responsibility : filtres Spring Security.
- Observer : événements Spring.
- Adapter : adaptateurs MVC et intégrations.
Ne pas confondre un mécanisme framework et une implémentation pure GoF.

## 30.6 Anti-patterns
- God Object : classe qui fait tout.
- Spaghetti Code : flux difficile à suivre.
- Big Ball of Mud : architecture sans frontières.
- Golden Hammer : appliquer toujours le même outil.
- Premature Optimization : optimiser sans mesure.
- Shotgun Surgery : une évolution oblige à modifier beaucoup de classes.
- Feature Envy : classe trop dépendante des données d'une autre.
- Anemic Domain Model : domaine sans comportement, parfois inadapté à un domaine riche.
- Overengineering : complexité non justifiée.
- Distributed Monolith : microservices fortement couplés et déployés ensemble.

## 30.7 Questions d'entretien Design Patterns
1. Quelle différence entre Factory Method et Abstract Factory ?
2. Builder vs Factory : quand choisir ?
3. Strategy vs State : algorithme interchangeable vs comportement lié à état.
4. Decorator vs Proxy : ajout de responsabilité vs contrôle d'accès, même structure possible.
5. Adapter vs Facade : conversion d'interface vs simplification d'un sous-système.
6. Observer vs Pub/Sub : relation sujet-observateur souvent directe vs broker/découplage.
7. Singleton est-il toujours une bonne idée ? Non ; état global et tests.
8. Quel pattern pour ajouter logs/cache/sécurité sans modifier la classe ? Decorator ou Proxy selon intention.
9. Quel pattern pour construire des objets complexes ? Builder.
10. Quel pattern pour sélectionner algorithme de calcul ? Strategy.
11. Quel pattern pour traiter une requête par plusieurs filtres ? Chain of Responsibility.
12. Peut-on utiliser trop de patterns ? Oui : complexité et abstractions inutiles.

---

# 31. PRINCIPES DE CONCEPTION ET ARCHITECTURE LOGICIELLE

## 31.1 SOLID

### S — Single Responsibility Principle
Une classe/module doit avoir une seule raison principale de changer. Une responsabilité correspond à un acteur/axe de changement cohérent, pas nécessairement une seule méthode.

### O — Open/Closed Principle
Ouvert à l'extension, fermé à la modification : ajouter un comportement via abstraction/extension plutôt que modifier sans cesse le code stable.

### L — Liskov Substitution Principle
Les sous-types doivent respecter le contrat du type parent.

### I — Interface Segregation Principle
Plusieurs interfaces spécifiques valent mieux qu'une interface générale imposant des méthodes inutiles.

### D — Dependency Inversion Principle
Les modules de haut niveau et bas niveau dépendent d'abstractions ; les détails dépendent des politiques, pas l'inverse.

## 31.2 DRY, KISS, YAGNI
- DRY : éviter duplication de connaissance/règle.
- KISS : choisir la solution la plus simple qui répond au besoin.
- YAGNI : ne pas construire une fonctionnalité hypothétique.
Ne pas appliquer DRY au point de créer une abstraction artificielle.

## 31.3 Architecture en couches
Présentation → application/service → domaine/métier → infrastructure/données. Chaque couche a un rôle et des dépendances contrôlées.

## 31.4 Layered / N-tier
Sépare responsabilités logiques ou physiques. Simple et familier ; risque de dépendances traversantes et domaine anémique si mal conçu.

## 31.5 Monolithique
Une application déployée comme unité. Avantages : simplicité opérationnelle, transactions locales, debug facile. Limites : scaling et déploiement global, couplage si modularité faible.

## 31.6 Modular Monolith
Un seul déploiement avec modules métier aux frontières explicites, API internes et dépendances contrôlées. Souvent excellent compromis avant microservices.

## 31.7 Microservices
Services autonomes par capacité métier, déploiement et données indépendants. Avantages : autonomie et scaling ciblé. Coûts : réseau, observabilité, cohérence distribuée, sécurité, DevOps et complexité.

## 31.8 Clean Architecture
Le domaine et les règles métier au centre ; dépendances pointent vers l'intérieur. Les détails (DB, UI, frameworks) sont périphériques.

## 31.9 Hexagonal Architecture (Ports & Adapters)
Le cœur expose ports ; adapters connectent DB, HTTP, messaging et autres systèmes. Permet remplacer les détails externes et tester le domaine.

## 31.10 Onion Architecture
Domaine au centre, services de domaine/application autour, infrastructure en périphérie ; dépendances vers le centre.

## 31.11 Event-Driven Architecture
Composants communiquent via événements. Découplage et évolutivité possibles ; complexité d'ordre, doublons, cohérence et traçabilité.

## 31.12 Architecture orientée services
SOA organise des capacités via services et contrats ; peut utiliser un ESB central. Microservices est une approche plus fine et autonome, mais les frontières exactes varient.

## 31.13 Architecture client-serveur
Clients demandent des services à un serveur. Modèle fondamental des applications web.

## 31.14 Couplage / cohésion
Évaluer dépendances, stabilité des contrats, responsabilités, changements transverses. Une architecture de qualité facilite changements localisés.

## 31.15 ADR
Architecture Decision Record : contexte, décision, alternatives, conséquences. Sert à conserver pourquoi un choix a été fait.

## 31.16 Trade-offs
Toute décision a des coûts : latence vs cohérence, simplicité vs flexibilité, coût vs disponibilité, sécurité vs facilité d'usage. Un Senior explicite les hypothèses et compromis.

## 31.17 Questions architecture
- Pourquoi ne pas toujours choisir les microservices ? Coût opérationnel et complexité distribuée.
- Monolithe = mauvaise architecture ? Non ; un monolithe modulaire peut être excellent.
- Clean Architecture interdit-elle Spring ? Non ; elle évite que le domaine dépende directement du framework.
- Où mettre les règles métier ? Dans le domaine ou la couche applicative selon leur nature, pas dans le contrôleur ni uniquement dans la DB.
- Repository est-il obligatoire ? Non ; abstraction utile quand elle apporte une frontière réelle.
- Qu'est-ce qu'une frontière de module ? Contrat clair, responsabilité métier et dépendances contrôlées.

---

# 32. DDD, CQRS ET EVENT SOURCING

## 32.1 Domain-Driven Design
Approche qui place le domaine métier et son langage au centre de la conception. Collaboration avec experts métier et modèle évolutif.

## 32.2 Ubiquitous Language
Langage partagé entre développeurs et métier, utilisé dans code, documentation et discussions.

## 32.3 Bounded Context
Frontière dans laquelle un modèle et son vocabulaire ont un sens cohérent. Le même terme peut avoir un modèle différent dans deux contextes.

## 32.4 Entity vs Value Object
- Entity : identité continue malgré changement d'attributs.
- Value Object : défini par ses valeurs, idéalement immutable.
Exemple : Client = entité ; Money/Address peuvent être value objects selon domaine.

## 32.5 Aggregate et Aggregate Root
Grappe d'objets cohérente avec une racine contrôlant les invariants. Les modifications passent par la racine ; transaction souvent limitée à un aggregate.

## 32.6 Domain Service
Règle métier qui ne s'insère naturellement dans une entité/value object.

## 32.7 Application Service
Orchestre un cas d'usage : charge aggregate, appelle domaine, persiste, déclenche ports/événements. Évite d'y déplacer toute la logique métier.

## 32.8 Domain Event
Fait métier passé, nommé au passé (`OrderPlaced`). Peut déclencher réactions internes ou externes.

## 32.9 CQRS
Sépare commandes qui modifient l'état et requêtes qui lisent. Peut utiliser modèles différents ; n'implique pas obligatoirement microservices ni Event Sourcing.

## 32.10 Event Sourcing
Source de vérité = suite d'événements ; état reconstruit par replay. Avantages : historique et audit ; coûts : évolution schéma, snapshots, replay, projections et complexité.

## 32.11 Saga
Coordonne une transaction métier distribuée en étapes locales et compensations. Une compensation n'est pas toujours un rollback exact.

## 32.12 Anti-corruption layer
Traduit un modèle externe vers le modèle interne pour éviter que le domaine soit contaminé par un système legacy/tiers.

---

# 33. SYSTEM DESIGN ET SYSTÈMES DISTRIBUÉS

## 33.1 Comment commencer un exercice System Design ?
1. Clarifier les besoins fonctionnels.
2. Définir contraintes non fonctionnelles : trafic, latence, disponibilité, sécurité, cohérence, coût.
3. Estimer ordre de grandeur : utilisateurs, requêtes/s, stockage, bande passante.
4. Définir API et modèle de données.
5. Dessiner architecture haut niveau.
6. Identifier goulots d'étranglement et pannes.
7. Approfondir scaling, cache, partitionnement, sécurité et observabilité.
8. Expliquer compromis et alternatives.

## 33.2 Functional vs Non-Functional Requirements
Fonctionnel = ce que le système fait. Non fonctionnel = qualité/contraintes : performance, disponibilité, sécurité, scalabilité, maintenabilité, conformité.

## 33.3 Scalability
- Vertical scaling : machine plus puissante.
- Horizontal scaling : ajouter instances.
Horizontal demande statelessness, load balancing, partage/coordination d'état et gestion des sessions.

## 33.4 Load Balancer
Distribue trafic entre instances. Algorithmes : round robin, least connections, weighted, consistent hashing. Health checks et stratégie de retrait d'instance.

## 33.5 Stateless vs Stateful
Stateless : chaque requête contient le contexte nécessaire ou le récupère d'un store partagé. Stateful : état conservé localement. Stateless facilite scaling, mais l'état métier existe toujours quelque part.

## 33.6 Reverse Proxy vs API Gateway
Reverse proxy relaie les requêtes vers upstreams ; API Gateway ajoute souvent routage API, auth, rate limiting, agrégation, quotas et politiques. Un gateway peut devenir un point critique/monolithe de logique.

## 33.7 Caching
Niveaux : navigateur/CDN, reverse proxy, application, distributed cache, DB buffer. Définir TTL, invalidation, cohérence et stratégie de cache stampede.

## 33.8 Cache stampede
Beaucoup de requêtes recalculent simultanément une clé expirée. Solutions : single-flight/lock, refresh ahead, jitter TTL, stale-while-revalidate.

## 33.9 CDN
Réseau distribué qui sert contenu proche des utilisateurs. Idéal assets statiques et contenus cacheables ; invalider et sécuriser contenu privé.

## 33.10 Database replication
Primary/replica : écritures sur primary, lectures éventuellement répliquées. Réplication asynchrone peut entraîner lag et lecture stale ; failover demande stratégie.

## 33.11 Sharding
Partitionnement horizontal des données sur plusieurs nœuds. Choisir shard key équilibrée et adaptée aux requêtes ; gérer cross-shard queries, rebalancing et hot partitions.

## 33.12 Partitioning
Découpe logique/physique d'une table ou données selon clé (range, hash, list). Partitioning n'est pas automatiquement sharding distribué.

## 33.13 CAP theorem
Lors d'une partition réseau, un système distribué ne peut garantir simultanément disponibilité totale et cohérence forte au sens du théorème. En pratique, choisir comportements selon opérations et scénarios de panne. CAP ne signifie pas « choisir deux parmi trois » en permanence hors partition.

## 33.14 PACELC
En cas de partition, compromis disponibilité/cohérence ; sinon compromis latence/cohérence.

## 33.15 Consistency models
Strong/linearizable, sequential, causal, eventual consistency. Comprendre ce que le client observe après écriture et comment traiter lectures stale.

## 33.16 Availability vs Reliability
Availability : proportion du temps où service répond correctement. Reliability : probabilité de fonctionner sans panne sur une période/mission. Durabilité : conservation des données.

## 33.17 SLI, SLO, SLA
- SLI : mesure (latence, taux erreur).
- SLO : objectif interne (ex. 99,9 %).
- SLA : engagement contractuel, souvent avec conséquences.
Ne pas confondre.

## 33.18 Fault tolerance
Le système continue un service acceptable malgré panne partielle. Redondance, isolation, retries contrôlés, dégradation gracieuse, sauvegardes et tests de reprise.

## 33.19 Disaster Recovery
RPO = perte de données maximale acceptable exprimée en temps. RTO = délai maximal cible de reprise. Backups doivent être testés, isolés et restaurables.

## 33.20 Message broker
Découple producteurs/consommateurs, bufferise, permet asynchronisme. Gérer livraison, ordre, retry, dead-letter queue, idempotence et observabilité.

## 33.21 Kafka
Concepts : topic, partition, offset, producer, consumer, consumer group, replication factor, retention. Ordre garanti à l'intérieur d'une partition, pas globalement entre toutes les partitions. Un consumer group répartit les partitions entre consommateurs.

## 33.22 RabbitMQ
Concepts : exchange, queue, binding, routing key, ack/nack, prefetch, dead-letter. Choix exchange direct/topic/fanout/headers selon routage.

## 33.23 Saga
Orchestre ou chorégraphie plusieurs transactions locales ; compensation si étape échoue. Nécessite observabilité, idempotence, timeout et traitement des états intermédiaires.

## 33.24 Transactional Outbox
Écrit événement à publier dans une table outbox dans la même transaction que données métier ; un relay publie ensuite. Évite dual-write DB + broker non atomique. Consommateur reste idempotent.

## 33.25 Distributed Lock
Coordonne l'accès entre instances. Attention expiration, pause process, split brain, fencing tokens et dépendance au système de lock. Préférer contraintes DB/atomicité quand possible.

## 33.26 Rate limiting
Limite requêtes par utilisateur/IP/token. Algorithmes : fixed window, sliding window, token bucket, leaky bucket. Distribuer compteur et gérer identités/IP proxy.

## 33.27 Backpressure
Le consommateur signale ou limite la vitesse d'arrivée des données pour éviter saturation. Important en streaming et systèmes réactifs.

## 33.28 Observability
- Logs : événements détaillés.
- Metrics : mesures agrégées dans le temps.
- Traces : parcours d'une requête entre services.
Corrélation via trace ID ; éviter données personnelles/secrets dans logs.

## 33.29 System Design : concevoir un service de raccourcissement d'URL
Besoins : créer code court, rediriger, expiration, statistiques. API POST/GET ; stockage clé→URL ; génération collision-safe ; cache des lectures ; partitionnement ; anti-abus ; redirection 301/302 selon sémantique ; analytics asynchrones.

## 33.30 System Design : concevoir une messagerie
Comptes, conversations, messages, ordre par conversation, WebSocket, persistance, broker, notifications, présence, stockage médias, chiffrement selon exigences, offline delivery, idempotence et modération.

## 33.31 System Design : concevoir un e-commerce
Catalogue, recherche, panier, commandes, inventaire, paiement, livraison, notifications. Ne pas réserver stock/payer sans stratégie de cohérence ; saga/outbox ; idempotence paiement ; audit et sécurité.

## 33.32 System Design : concevoir un système de réservation
Disponibilité, réservation temporaire, expiration, concurrence, verrouillage/contrainte unique, paiement, confirmation, annulation, compensation et prévention double booking.

## 33.33 System Design : concevoir un service de notification
Canaux email/SMS/push, templates, préférences, queue, retry, DLQ, idempotence, tracking de livraison, limites fournisseurs et consentement.

## 33.34 System Design : concevoir un stockage de fichiers
Upload multipart, métadonnées DB, objet storage, URL signée, antivirus, quotas, versioning, réplication, CDN, contrôle d'accès et lifecycle.

## 33.35 Questions Senior System Design
- Comment éviter double paiement ? Idempotency key, état transactionnel, contraintes et réconciliation.
- Comment gérer un service lent ? Timeout, circuit breaker, bulkhead, fallback prudent.
- Comment éviter perte d'événement ? Outbox, ack, réplication, retry, monitoring.
- Comment garantir ordre ? Clé de partition/agrégat, séquencement et traitement des événements.
- Comment migrer sans downtime ? Expand-migrate-contract, compatibilité, dual-read/write temporaire avec contrôle.
- Comment éviter hot key ? Distribution de clé, cache local, sharding, partitionnement.
- Comment traiter une lecture après écriture sur replica ? Read-your-writes via primary/session consistency ou attente réplication.
- Pourquoi pas « exactly once » partout ? Coût et périmètre ; privilégier at-least-once + idempotence.

---

# 34. MICROSERVICES

## 34.1 Principes
Services alignés sur capacités métier, contrats explicites, autonomie de déploiement et ownership des données.

## 34.2 Service discovery
Permet aux services de trouver les instances disponibles : DNS, registry ou plateforme orchestratrice.

## 34.3 API Gateway
Entrée client, routage, politiques transverses. Éviter d'y placer toute la logique métier.

## 34.4 Communication synchrone vs asynchrone
HTTP/gRPC pour demande-réponse ; messaging/event pour découplage temporel. Le choix dépend latence, couplage et cohérence.

## 34.5 gRPC vs REST
gRPC utilise généralement Protocol Buffers et HTTP/2, contrats forts et streaming ; REST est largement interopérable et facile à explorer. Aucun n'est toujours supérieur.

## 34.6 Database per service
Chaque service possède son modèle de données ; les autres passent par contrat/API/événement. Éviter accès direct à la DB d'un autre service.

## 34.7 Distributed transaction
Pas de transaction ACID simple couvrant plusieurs DB/services indépendants. Utiliser saga, outbox, idempotence et cohérence éventuelle.

## 34.8 Versioning de contrats
Compatibilité ascendante/descendante, champs optionnels, consommateurs tolérants, dépréciation et tests de contrat.

## 34.9 Service mesh
Infrastructure dédiée à communication service-service (mTLS, retries, telemetry, traffic policies). Ajoute complexité ; pas nécessaire à tous les systèmes.

## 34.10 Observabilité distribuée
Correlation/trace IDs propagés ; logs structurés, métriques RED/USE, traces distribuées et alerting.

## 34.11 Microservices vs modular monolith
Choisir microservices si besoin réel d'autonomie, scaling/déploiement différenciés, frontières métier stables et capacité opérationnelle. Sinon modular monolith est souvent plus simple.

---

# 35. DEVOPS, DOCKER, CI/CD ET DÉPLOIEMENT

## 35.1 Docker
Plateforme de conteneurisation. Image = modèle immuable en couches ; container = instance isolée d'image.

## 35.2 Image vs container
Image contient filesystem/config ; container est processus isolé lancé depuis l'image.

## 35.3 Dockerfile
`FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, `EXPOSE`, `USER`, `ENTRYPOINT`, `CMD`. Utiliser multi-stage build, utilisateur non-root, images minimales et versions fixées.

## 35.4 Docker Compose
Décrit plusieurs services, réseaux, volumes et variables pour environnement local/test. Ne remplace pas nécessairement un orchestrateur de production.

## 35.5 Volume vs bind mount
Volume géré par Docker ; bind mount relie un chemin hôte. Persistance DB via volume et backups restent nécessaires.

## 35.6 Kubernetes
Orchestration de conteneurs : Pod, Deployment, Service, Ingress, ConfigMap, Secret, StatefulSet, Job, probes, requests/limits, HPA. Ne pas introduire Kubernetes sans besoin/capacité.

## 35.7 CI/CD
CI : build et tests automatiques à chaque changement. Continuous Delivery : artefact prêt à déployer ; Continuous Deployment : déploiement automatique après validation. Pipeline : lint → test → build → scan → package → deploy → smoke test.

## 35.8 Blue-green vs canary
Blue-green bascule entre deux environnements ; canary expose progressivement une partie du trafic à la nouvelle version. Prévoir rollback et compatibilité DB.

## 35.9 Configuration et secrets
Séparer configuration de l'image ; secrets dans secret manager ou mécanisme sécurisé, rotation et moindre privilège. Ne pas commiter secrets.

## 35.10 Health checks
Liveness : processus doit-il être redémarré ? Readiness : peut-il recevoir du trafic ? Startup : a-t-il terminé son initialisation ? Éviter checks qui provoquent cascade de redémarrages.

---

# 36. LINUX, SYSTÈMES D'EXPLOITATION ET RÉSEAUX

## 36.1 Processus et threads
Processus : instance d'un programme avec ressources ; thread : unité d'exécution au sein du processus.

## 36.2 Mémoire virtuelle
Chaque processus dispose d'un espace d'adressage virtuel traduit en mémoire physique via MMU et tables de pages. Isolation, pagination et protection.

## 36.3 User mode vs Kernel mode
Mode utilisateur limite accès matériel ; mode noyau exécute opérations privilégiées via appels système.

## 36.4 Context switch
Sauvegarde/restauration du contexte d'exécution lors du changement de thread/processus ; coût CPU/cache.

## 36.5 Scheduling
Ordonnanceur choisit tâches selon politique/priorité ; préemption et quantum selon OS.

## 36.6 Deadlock OS
Conditions classiques de Coffman : exclusion mutuelle, hold-and-wait, absence de préemption, attente circulaire. Rompre au moins une condition pour prévenir.

## 36.7 Mémoire : paging vs segmentation
Paging découpe mémoire en pages de taille fixe ; segmentation utilise unités logiques de taille variable (modèle historique/conceptuel).

## 36.8 Fichiers et permissions Linux
`rwx` pour user/group/others ; `chmod`, `chown`, `umask`. Permissions de répertoire contrôlent notamment traversée et listing.

## 36.9 Commandes Linux essentielles
`pwd`, `ls`, `cd`, `cat`, `less`, `grep`, `find`, `awk`, `sed`, `ps`, `top`, `htop`, `kill`, `df`, `du`, `free`, `ip`, `ss`, `curl`, `dig`, `systemctl`, `journalctl`, `chmod`, `chown`, `tar`, `ssh`.

## 36.10 OSI
1. Physique
2. Liaison de données
3. Réseau
4. Transport
5. Session
6. Présentation
7. Application

## 36.11 TCP/IP
Link, Internet, Transport, Application (modèle courant à quatre couches). Correspondance avec OSI approximative.

## 36.12 TCP vs UDP
| TCP | UDP |
|---|---|
| Connexion logique | Sans connexion |
| Fiable, ordonné | Pas de garantie livraison/ordre |
| Contrôle congestion/flux | Overhead faible |
| HTTP/1.1/2 généralement sur TCP | DNS, VoIP, QUIC sous-jacent UDP |

QUIC fonctionne sur UDP et fournit des fonctions de transport fiables pour HTTP/3.

## 36.13 TCP handshake
SYN → SYN-ACK → ACK. Fermeture TCP utilise un échange de FIN/ACK selon états. Comprendre retransmission, fenêtre et congestion.

## 36.14 IP et subnetting
Adresse IPv4 32 bits ; masque/prefixe sépare réseau et hôte. CIDR `/24` signifie 24 bits réseau. Calculer réseau, broadcast et plage hôtes selon masque ; exceptions pour `/31`, `/32` et usages spécifiques.

## 36.15 DNS
Résout noms vers enregistrements : A, AAAA, CNAME, MX, TXT, NS, PTR. Cache TTL et résolution récursive/itérative.

## 36.16 HTTP et HTTPS
HTTP protocole applicatif ; HTTPS = HTTP protégé par TLS. TLS apporte confidentialité, intégrité et authentification du serveur via certificats.

## 36.17 TLS
Handshake négocie paramètres/clefs et authentifie selon certificats ; chiffrement symétrique pour trafic. Vérification certificat/hostname essentielle.

## 36.18 Ports courants
- SSH 22
- DNS 53
- HTTP 80
- HTTPS 443
- SMTP 25/587/465 selon usage
- PostgreSQL 5432
- MySQL 3306
- Redis 6379
- RDP 3389
Ports configurables ; ce sont des conventions.

## 36.19 Questions réseau
- **Switch vs router ?** Switch relie des équipements dans un réseau local (couche 2 typiquement) ; routeur transfère entre réseaux IP (couche 3).
- **MAC vs IP ?** MAC identifie interface au niveau liaison ; IP adresse logique routable.
- **Hub vs switch ?** Hub répète vers tous ports ; switch apprend adresses MAC.
- **NAT ?** Traduction d'adresses/ports entre espaces réseau.
- **DHCP ?** Attribue configuration IP.
- **ARP ?** Résout IPv4 locale en adresse MAC.
- **Ping ?** Utilise ICMP echo ; ne teste pas directement un port TCP.
- **Firewall ?** Filtre trafic selon règles.
- **Proxy vs VPN ?** Proxy relaie certains flux ; VPN établit un tunnel réseau chiffré selon configuration.

---

# 37. SÉCURITÉ APPLICATIVE

## 37.1 Principes
Least privilege, defense in depth, secure defaults, fail securely, séparation des responsabilités, vérification côté serveur.

## 37.2 OWASP Top 10
Connaître les familles de risques : Broken Access Control, Cryptographic Failures, Injection, Insecure Design, Security Misconfiguration, Vulnerable/Outdated Components, Identification and Authentication Failures, Software/Data Integrity Failures, Security Logging and Monitoring Failures, SSRF. Vérifier la version courante de la liste OWASP.

## 37.3 SQL Injection
Paramétrer les requêtes, utiliser PreparedStatement/ORM correctement, valider allowlists pour noms de colonnes/tri qui ne peuvent pas être paramétrés.

## 37.4 XSS
Contextual output encoding, sanitization, CSP, éviter HTML non fiable.

## 37.5 CSRF
Token anti-CSRF, SameSite, contrôle origin et conception d'auth adaptée.

## 37.6 SSRF
Empêcher serveur de requêter des destinations internes non autorisées : allowlist, validation DNS/IP après résolution, blocage réseaux privés/métadonnées cloud, contrôle redirections et egress.

## 37.7 Broken Access Control
Vérifier chaque action et ressource côté serveur (ownership, tenant, rôle, permission). Masquer un bouton n'est pas une autorisation.

## 37.8 Cryptographie
Hashing ≠ chiffrement ≠ signature. Hash irréversible ; chiffrement réversible avec clé ; signature vérifie intégrité/authenticité. Utiliser bibliothèques standard, algorithmes et modes modernes, gestion des clés.

## 37.9 Secrets
Ne jamais hardcoder mot de passe, API key ou clé privée ; coffre de secrets, rotation, moindre privilège et audit.

## 37.10 Audit et logs
Journaliser actions sensibles, échecs, changements de droits ; protéger intégrité et confidentialité ; ne pas enregistrer mots de passe, tokens complets ou données sensibles inutiles.

---

# 38. ALGORITHMES ET STRUCTURES DE DONNÉES

## 38.1 Complexité Big O
Décrit croissance asymptotique du temps ou mémoire :
- O(1) constant
- O(log n) logarithmique
- O(n) linéaire
- O(n log n)
- O(n²) quadratique
- O(2^n), O(n!) exponentiel/factoriel
Ignorer constantes et termes dominés pour grandes tailles, mais mesurer pour petits workloads.

## 38.2 Structures essentielles
- Array : accès index O(1), insertion milieu O(n).
- Linked List : insertion locale O(1) si nœud connu, recherche O(n).
- Stack : LIFO.
- Queue : FIFO.
- Hash table : recherche moyenne O(1).
- Tree : structure hiérarchique.
- BST : recherche O(log n) si équilibré, O(n) pire cas.
- Heap : min/max efficace pour priorité.
- Trie : recherche préfixe.
- Graph : sommets et arêtes.

## 38.3 Algorithmes de tri
- Bubble/Selection/Insertion : O(n²), utiles pédagogiquement/petites données.
- Merge sort : O(n log n), mémoire auxiliaire.
- Quick sort : O(n log n) moyen, O(n²) pire cas selon pivot.
- Heap sort : O(n log n), mémoire additionnelle faible.
- Counting/Radix : selon domaine de clés.

## 38.4 Recherche
Linear search O(n). Binary search O(log n) sur données triées et accès adapté.

## 38.5 Recursion
Résout problème via sous-problèmes ; nécessite cas de base et progression. Risque stack overflow ; parfois remplacer par itération.

## 38.6 BFS vs DFS
BFS explore par niveaux avec queue ; trouve plus court chemin en graphe non pondéré. DFS explore profondeur avec stack/récursion ; utile parcours, détection cycles, topological sort selon graphe.

## 38.7 Dijkstra vs Bellman-Ford
Dijkstra pour poids non négatifs ; Bellman-Ford supporte poids négatifs et détecte cycles négatifs atteignables, plus coûteux.

## 38.8 Dynamic Programming
Résout sous-problèmes chevauchants avec optimal substructure ; memoization top-down ou tabulation bottom-up.

## 38.9 Questions coding classiques
- Inverser une chaîne.
- Vérifier palindrome.
- Trouver doublons.
- Compter occurrences.
- Anagrammes.
- Two Sum.
- Parenthèses équilibrées.
- Fusionner intervalles.
- Trouver élément manquant.
- Rotation tableau.
- Maximum sous-tableau (Kadane).
- Recherche binaire.
- Liste chaînée : cycle, inversion, milieu.
- Arbre : parcours, profondeur, ancêtre commun.
- Graph : BFS/DFS, composantes, cycle.
- LRU Cache.
- Producer-consumer.
- Thread-safe counter.
- Pagination et agrégation de données.

## 38.10 Méthode de résolution en entretien
Clarifier entrées/sorties, cas limites, contraintes, solution brute, optimisation, complexité temps/espace, tester exemples et expliquer compromis.

---

# 39. UML ET MODÉLISATION

## 39.1 Diagramme de classes
Classes, attributs, opérations, visibilité, associations, héritage, agrégation, composition, multiplicité.

## 39.2 Diagramme de séquence
Participants et messages dans l'ordre temporel. Utile pour API, cas d'usage et interactions.

## 39.3 Diagramme de cas d'utilisation
Acteurs et objectifs du système.

## 39.4 Diagramme d'activité
Workflow, décisions, parallélisme et flux.

## 39.5 Diagramme d'état
États d'un objet et transitions déclenchées par événements/conditions.

## 39.6 Multiplicités
`1`, `0..1`, `*`, `1..*`, `0..*`. Montrent nombre d'instances associées.

## 39.7 Composition vs agrégation
Composition : cycle de vie lié ; agrégation : relation partie-tout plus faible. La notation UML est un modèle conceptuel, pas une contrainte automatique du langage.

---

# 40. QUESTIONS PRATIQUES, DEBUGGING ET SCÉNARIOS D'ENTRETIEN

## 40.1 Une API est lente : comment diagnostiquer ?
1. Mesurer latence par étape.
2. Vérifier logs/traces et métriques.
3. Identifier DB, réseau, CPU, lock, GC ou dépendance externe.
4. Lire plan SQL et détecter N+1.
5. Vérifier pool de connexions/threads.
6. Appliquer optimisation ciblée.
7. Comparer mesures avant/après.

## 40.2 L'application consomme trop de mémoire
Prendre métriques, heap dump, analyser dominator tree et références retenues, vérifier caches, collections statiques, listeners, ThreadLocal, buffers et objets volumineux. Ne pas augmenter heap sans comprendre.

## 40.3 Deadlock en production
Prendre thread dump, identifier cycles d'attente et verrous, corréler avec code. Corriger ordre des locks, durée, granularité, timeout et tests.

## 40.4 Un endpoint crée des doublons
Identifier retries client/proxy, absence d'idempotence, concurrence. Ajouter idempotency key, contrainte unique et traitement transactionnel.

## 40.5 LazyInitializationException
Comprendre contexte de persistance fermé. Charger explicitement les données nécessaires dans transaction via fetch join/entity graph/projection ; ne pas simplement rendre toutes associations EAGER ou activer Open Session in View sans réflexion.

## 40.6 Tests passent localement mais échouent CI
Comparer versions JDK, timezone, locale, ordre tests, données, ports, ressources, concurrence, environnement et dépendances externes. Rendre tests déterministes.

## 40.7 Bug frontend intermittent
Reproduire, tracer état et requêtes, vérifier race conditions, cleanup subscriptions/effects, stale responses, keys, closures et timing. Ajouter tests de régression.

## 40.8 Fuite mémoire frontend
Vérifier listeners, timers, subscriptions, closures, caches, références DOM, composants non nettoyés. Utiliser profiler heap et snapshots.

## 40.9 Migration de monolithe vers microservices
Ne pas découper par couche technique. Identifier bounded contexts, commencer par frontières métier, extraire progressivement, définir ownership données, contrats, observabilité, sécurité et stratégie de cohérence. Éviter big-bang rewrite.

## 40.10 Revue de code : que vérifier ?
Correctness, lisibilité, sécurité, tests, gestion erreurs, performance mesurée, cohérence architecture, migrations, observabilité et compatibilité. La revue doit être constructive et proportionnée.

## 40.11 Choisir SQL ou NoSQL
Partir du modèle d'accès, relations, transactions, cohérence, volume, évolution schéma et opérations. SQL est souvent excellent choix par défaut pour données relationnelles ; NoSQL pour besoins spécifiques démontrés.

## 40.12 Choisir REST ou messaging
REST pour réponse immédiate et interaction synchrone ; messaging pour découplage, traitements différés et diffusion. Évaluer latence, disponibilité, cohérence et complexité.

## 40.13 Choisir monolithe ou microservices
Monolithe modulaire pour simplicité et domaine encore évolutif ; microservices lorsque autonomie de déploiement, scaling indépendant, ownership et capacité opérationnelle justifient les coûts.

## 40.14 Questions Senior transversales
- Quelle décision technique as-tu prise et quel compromis ? (préparer une explication technique, sans partie RH ici).
- Comment mesurer la performance ?
- Comment concevoir une API rétrocompatible ?
- Comment gérer une migration de schéma sans downtime ?
- Comment assurer observabilité d'un flux distribué ?
- Comment protéger une donnée multi-tenant ?
- Comment gérer une panne de fournisseur tiers ?
- Comment éviter qu'un retry aggrave une panne ?
- Comment limiter le blast radius ?
- Comment décider de créer une abstraction ?
- Comment identifier une frontière de domaine ?
- Comment maintenir une architecture modulaire dans le temps ?

---

# 41. CHECKLIST DE RÉVISION

## Java
- [ ] Types primitifs, wrappers, casting, pass-by-value
- [ ] String pool, immutabilité, equals/hashCode
- [ ] POO, interfaces, abstract, polymorphisme
- [ ] Exceptions, try-with-resources
- [ ] Generics, PECS, type erasure
- [ ] List/Set/Map, HashMap interne, complexité
- [ ] Lambda, Streams, Optional
- [ ] Date/Time, I/O, NIO
- [ ] JVM, heap/stack/metaspace, GC, JIT
- [ ] Threads, locks, volatile, atomics, CompletableFuture, virtual threads
- [ ] Reflection, annotations, classloaders, modules

## Spring / Backend
- [ ] IoC, DI, Bean lifecycle, scopes
- [ ] Auto-configuration, profiles, properties
- [ ] AOP et proxies
- [ ] MVC, REST, HTTP, DTO, validation, erreurs
- [ ] JPA/Hibernate, persistence context, N+1, fetch
- [ ] Transactions, propagation, isolation, rollback
- [ ] Spring Security, JWT, OAuth2/OIDC, CSRF, CORS
- [ ] Cache, messaging, idempotence, outbox, saga
- [ ] Tests unitaires, intégration, Testcontainers

## Frontend
- [ ] JavaScript scope, closure, this, event loop, Promise
- [ ] TypeScript types, narrowing, generics, utility types
- [ ] HTML sémantique, CSS, Flexbox, Grid, responsive
- [ ] React components, props/state, Hooks, effects, context, router
- [ ] React performance, SSR/CSR, hydration, testing
- [ ] Angular components, DI, lifecycle, change detection, signals
- [ ] Angular routing, forms, HttpClient, interceptors, guards
- [ ] RxJS operators et subscriptions
- [ ] Redux/NgRx et state management
- [ ] Accessibilité, sécurité, performance, tests

## Architecture / System Design
- [ ] SOLID, DRY, KISS, YAGNI
- [ ] Tous les GoF patterns et anti-patterns
- [ ] Layered, modular monolith, microservices
- [ ] Clean, Hexagonal, Onion, Event-driven
- [ ] DDD, bounded context, aggregate, CQRS, Event Sourcing
- [ ] Scaling, load balancing, caching, CDN
- [ ] Replication, partitioning, sharding
- [ ] CAP, PACELC, consistency, availability
- [ ] Kafka/RabbitMQ, saga, outbox, idempotence
- [ ] Rate limiting, circuit breaker, retries, bulkhead
- [ ] Observability, SLI/SLO/SLA, DR, RPO/RTO
- [ ] System design de plusieurs applications

## Informatique générale
- [ ] SQL, index, transactions, isolation, normalisation
- [ ] Git, Maven/Gradle
- [ ] Docker, CI/CD, Kubernetes bases
- [ ] Linux, processus, mémoire, commandes
- [ ] OSI, TCP/IP, DNS, HTTP/TLS, subnetting
- [ ] OWASP, cryptographie, sécurité API
- [ ] Structures de données, algorithmes, Big O
- [ ] UML et modélisation

---

# ANNEXE A — COMPARAISONS À SAVOIR PAR CŒUR

| Comparaison | Différence essentielle |
|---|---|
| JDK / JRE / JVM | Développer / exécuter / machine virtuelle |
| `==` / `equals` | Identité référence / égalité logique |
| `String` / `StringBuilder` | Immutable / mutable |
| Overloading / Overriding | Compilation / polymorphisme runtime |
| Abstract class / Interface | État partagé / contrat composable |
| Checked / Unchecked | Obligation compile-time / runtime |
| ArrayList / LinkedList | Tableau dynamique / liste chaînée |
| HashMap / TreeMap | Hachage / ordre trié |
| Comparable / Comparator | Ordre naturel / ordre externe |
| `map` / `flatMap` | Transformer / transformer et aplatir |
| `orElse` / `orElseGet` | Valeur évaluée / fournisseur paresseux |
| Stack / Heap | Frames par thread / objets partagés |
| `synchronized` / `volatile` | Exclusion mutuelle + visibilité / visibilité et ordre |
| Runnable / Callable | Sans résultat / avec résultat |
| Process / Thread | Espace isolé / unité d'exécution partagée |
| JDBC / JPA | API SQL bas niveau / persistance objet relationnel |
| JPA / Hibernate | Spécification / implémentation |
| `persist` / `merge` | Rendre nouveau managed / copier vers managed |
| flush / commit | Synchroniser SQL / valider transaction |
| LAZY / EAGER | Chargement différé / eager |
| Authentication / Authorization | Identité / permissions |
| Session / JWT | État serveur / token signé |
| OAuth2 / OIDC | Autorisation / identité au-dessus OAuth2 |
| REST / SOAP | Style architectural / protocole avec contrat XML typique |
| Monolith / Microservices | Déploiement unitaire / services autonomes |
| Sync / Async | Attente immédiate / traitement différé |
| Queue / PubSub | Travail réparti / diffusion |
| At-most / At-least once | Au plus une fois / une ou plusieurs fois |
| SQL / NoSQL | Relationnel / familles non relationnelles |
| Replication / Sharding | Copies / partitionnement |
| Vertical / Horizontal scaling | Machine plus puissante / plus d'instances |
| CAP / PACELC | Partition : disponibilité-cohérence / sinon latence-cohérence |
| React / Angular | Bibliothèque UI / framework intégré |
| Props / State | Entrées / état local |
| `useMemo` / `useCallback` | Mémoriser valeur / fonction |
| Promise / Observable | Résultat asynchrone unique / flux |
| `switchMap` / `mergeMap` | Remplace l'opération précédente / concurrence |
| Flexbox / Grid | Une dimension / deux dimensions |
| CSR / SSR / SSG | Client / serveur par requête / génération statique |
| Unit / Integration / E2E | Isolé / composants intégrés / parcours complet |
| Merge / Rebase | Fusion / rejouer commits |
| Image / Container | Modèle / instance d'exécution |

# ANNEXE B — FORMULES DE RÉPONSE COURTES

### Définir une technologie
« X est ... Son rôle principal est ... On l'utilise lorsque ... Son principal avantage est ... Sa limite est ... »

### Comparer deux notions
« A répond au besoin ... tandis que B répond au besoin ... Je choisis A si ... et B si ... »

### Expliquer une architecture
« Les composants sont ... Les responsabilités sont ... Les communications passent par ... Les données sont ... Le compromis principal est ... »

### Répondre à une question Senior
« Je commence par les contraintes et les métriques. Je propose une solution simple, j'identifie ses limites, puis j'explique les alternatives et les compromis. »

---

# ANNEXE C — CONSEILS DE PRÉPARATION

1. Ne mémorise pas uniquement une définition : comprends le problème que la notion résout.
2. Pour chaque sujet, prépare un exemple simple et un cas où la solution est inadaptée.
3. En Java, écris du code sans IDE : collections, streams, exceptions, concurrence et POO.
4. En Spring, sache suivre une requête du filtre HTTP jusqu'à la base de données.
5. En frontend, construis mentalement le cycle complet : événement utilisateur → état → rendu → requête → réponse.
6. En architecture, commence toujours par exigences et contraintes avant de dessiner une solution.
7. Pour les questions Senior, parle des compromis, modes de panne, observabilité, sécurité et migration.
8. Vérifie les détails dépendants de version dans la documentation officielle des technologies utilisées.

**Fin du guide.**
