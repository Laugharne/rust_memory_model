Cette vidéo de la chaîne *Let's Get Rusty*, intitulée [[**« The genius of Rust’s memory model »**](http://www.youtube.com/watch?v=XGtWsfnnvh0)] (Le génie du modèle de mémoire de Rust), explique comment le langage de programmation Rust élimine complètement les bugs de gestion de la mémoire sans sacrifier les performances [[00:22](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=22)].

Pour ce faire, la vidéo simule la conception d'un langage idéal en répondant à trois questions fondamentales :


### 1. Qui alloue et libère la mémoire ? [[00:48](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=48)]

- **Les approches traditionnelles :** Soit le développeur le fait manuellement (comme en C, ce qui crée des risques de fuites de mémoire ou de plantages) [[01:24](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=84)], soit un « ramasse-miettes » (Garbage Collector) s'en charge en arrière-plan (comme en Java ou Go), mais cela ralentit les performances du programme [[01:49](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=109)].
- **La solution de Rust (L'Origine de la propriété / *Ownership*) :** La gestion est déplacée au moment de la **compilation**. Le compilateur applique une règle stricte : chaque valeur possède un seul et unique « propriétaire » (*owner*) [[02:39](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=159)]. Dès que ce propriétaire sort du champ d'application (*scope*), le compilateur insère automatiquement le code pour libérer la mémoire, garantissant une performance maximale sans processus en arrière-plan [[02:53](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=173)].

  ```rust
  // Problem 1: Who allocates and deallocates memory?
  // Option C:  Every value has exactly ONE owner.

  let data  = [1, 2, 3];  // data is the owner
  let moved = data;       // ownership MOVES - data unusable
                          // scope ends -> freed once, automatically
  ```


### 2. Comment partager la mémoire entre plusieurs parties d'un programme ? [[00:57](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=57)]

- **Le problème :** Si une seule variable possède la donnée, comment faire pour que d'autres fonctions l'utilisent en même temps sans causer de conflits [[03:43](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=223)] ?
- **La solution de Rust (L'Emprunt / *Borrowing*) :** Au lieu de transférer la propriété, le langage permet d'« _emprunter_ » temporairement la donnée via des références [[04:16](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=256)].
  ```rust
  // Problem 2: How do you share memory?
  // The Borrowing Rule: many readers OR one writer, never both.

  let data  = [1, 2, 3];  // data is the owner
  let a = &data;          // READER - just looks, never change data
  let b = &data;          // READER - also fine, many readers allowed
  let c = &mut data;      // WRITER - would change data -> rejected
  ```
  Le compilateur impose une règle de sécurité : vous pouvez avoir **soit plusieurs lecteurs simultanés, soit un seul écrivain**, mais jamais les deux en même temps [[05:08](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=308)]. De plus, un emprunt ne peut jamais durer plus longtemps que la donnée elle-même, ce qui élimine les références invalides (*dangling pointers*) [[05:21](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=321)].
  ![](/img/2026-06-23-14-09-18.png)
  ____
  ```rust
  // Problem 2: How do you share memory?

  let data  = [1, 2, 3];  // data is the owner
  drop(data);
  let a = &data;          // INVALID
  let b = &data;          // INVALID
  let c = &mut data;      // INVALID
  ```
  ![](/img/2026-06-23-14-18-09.png)

### 3. Comment empêcher totalement la mémoire invalide ? [[01:01](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=61)]

- **L'absence de pointeurs nuls (*Null*) :** Le concept du pointeur nul (le fameux « bug à un milliard de dollars ») est banni [[06:43](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=403)]. Si une valeur peut être absente, Rust force l'utilisation d'un type spécial (`Option` : soit une valeur, soit rien) [[07:17](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=437)]. Le compilateur oblige le développeur à traiter le cas où la donnée est absente avant même que le programme ne s'exécute [[07:30](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=450)].
  ```rust
  // (1) Null - a reference that points to nothing.

  let data  = [1, 2, 3];     // data is the owner
  let found = data.find(9);  // -> null, 9 not found
  print(found);              // Error: null pointer
  ```
  ----
  ```rust
  // (1) Null - a reference that points to nothing.

  // null example in some language
  let data  = [1, 2, 3];     // data is the owner
  let found = data.find(9);  // -> null, 9 not found
  print(found);              // Error: null pointer

  // Our fix: don't have null. Make a "missing" value its own type.
  let found = data.find(9);  // Some(value) or None
  match found {
    Some(value) => use(value),
    None        => { /* force to hanlde the empty case */ }
  }
  ```
- **L'élimination des *Data Races* :** Les accès concurrents conflictuels (lorsque deux threads tentent d'accéder à la même mémoire en même temps dont un en écriture) sont impossibles [[08:09](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=489)]. La règle de l'emprunt (plusieurs lecteurs OU un seul écrivain) s'applique aussi entre les threads, permettant ce que l'on appelle une « concurrence sans crainte » (*fearless concurrency*) [[08:35](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=515)].
  1. allocate / deallocate -> one owner, freed at end of the scope
  2. share memory          -> borrow: many readers OR oen writer
  1. invalid memory        -> no null, and races impossible by the same rule


### Conclusion [[09:00](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=540)]

Le génie du modèle de mémoire de Rust ne réside pas dans une seule fonctionnalité isolée, mais dans le fait qu'un ensemble de règles simples et cohérentes appliquées **à la compilation** permet de résoudre simultanément des problèmes massifs de sécurité et de concurrence, tout en conservant les performances du C ou du C++ [[10:12](http://www.youtube.com/watch?v=XGtWsfnnvh0&t=612)].

