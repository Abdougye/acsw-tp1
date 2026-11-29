# TP1 — Le modèle client-serveur



Applications Client-Serveur et Web (ACSW) — Licence 2 Réseaux et Télécommunications

Enseignant : Dr Keba GUEYE 

**Binôme : ABDOU SAMBA GUEYE — FATOU NDOYE 

Environnement :** VMware Workstation, 2 VM Ubuntu 24.04, hôte Windows

---

## Architecture réalisée

| Machine | Adresse | Rôle |
|---|---|---|
| Hôte Windows (VMnet1) | 192.168.56.1 | Client 1 : navigateur Chrome, HeidiSQL |
| VM1 (Ubuntu) | 192.168.56.11 (`ens33`) | Serveur : MariaDB 10.11.14 (port 3306) et Apache 2.4.58 (port 80) |
| VM2 (Ubuntu) | 192.168.56.12 (`ens33`) | Client 2 : client `mariadb`, `curl` |

Sous VMware, le réseau privé hôte est **VMnet1 (Host-only)** en 192.168.56.0/24, sans DHCP. Chaque VM a une seconde carte (`ens37`, NAT, VMnet8) pour accéder à Internet. Les interfaces ne s'appellent donc pas `enp0s8` : l'interface du TP est `ens33`.

### Préparation du réseau

![ip VM1](captures/01_ip_vm1.png)
![ip VM2](captures/02_ip_vm2.png)
![ping VM2 vers VM1](captures/03_ping_vm2_vers_vm1.png)
![ping Windows vers VM1](captures/04_ping_windows_vers_vm1.png)


---

## Partie 1 — Préparer le serveur (VM1)

Base `scolarite` créée avec `sudo mariadb < tp1/scolarite.sql`, puis requêtes en session locale.

![Comptages](captures/05_comptages.png)
![Étudiants RT et notes de ESP260001](captures/06_requetes_rt_et_notes.png)
![SHOW CREATE TABLE filiere et etudiant](captures/07_show_create_filiere_etudiant.png)
![SHOW CREATE TABLE ec et note](captures/08_show_create_ec_note.png)

### Q1 — Contenu de la base et schéma

| Table | Nombre de lignes |
|---|---|
| `filiere` | 2 |
| `etudiant` | **30** (18 en II, 12 en RT) |
| `ec` | **6** |
| `note` | **180** (30 étudiants × 6 EC) |

Schéma des quatre tables (clés primaires **PK**, clés étrangères **FK**) :

```mermaid
erDiagram
    filiere ||--o{ etudiant : "etudiant.filiere -> filiere.code"
    etudiant ||--o{ note : "note.matricule -> etudiant.matricule"
    ec ||--o{ note : "note.ec -> ec.code"

    filiere {
        varchar4 code PK
        varchar80 libelle
    }
    etudiant {
        varchar10 matricule PK
        varchar40 prenom
        varchar40 nom
        varchar4 filiere FK
        varchar80 email "UNIQUE"
    }
    ec {
        varchar6 code PK
        varchar80 intitule
        tinyint credits
    }
    note {
        int id PK "AUTO_INCREMENT"
        varchar10 matricule FK
        varchar6 ec FK
        decimal valeur
    }
```

La table `note` relie `etudiant` et `ec`. La contrainte `UNIQUE (matricule, ec)` interdit deux notes pour le même étudiant dans le même EC. `AUTO_INCREMENT=181` confirme les 180 notes.

### Q2 — Client et serveur sont-ils le même programme ?

![ps -ef | grep -i mariadb](captures/09_ps_mariadb.png)

Non. Avec `ps -ef | grep -i mariadb` on voit deux processus distincts :

- le **serveur** `/usr/sbin/mariadbd`, PID 28326, utilisateur `mysql`, parent PID 1 (systemd), sans terminal (`?`) : il tourne en arrière-plan ;
- le **client** `mariadb`, PID 28409, lancé via `sudo` depuis le terminal `pts/2`, avec son propre processus parent.

Ce sont deux exécutables et deux processus, même sur la même machine. Ils communiquent par une socket locale (`/run/mysqld/mysqld.sock`). Si le client se ferme, le serveur continue de tourner.

---

## Partie 2 — Ouvrir le service au réseau

### État de départ : MariaDB n'écoute qu'en local

![ss avec 127.0.0.1](captures/10_ss_127.png)

### Première tentative depuis Windows (HeidiSQL)

![Erreur 10061](captures/11_erreur_10061_windows.png)

### Après `bind-address = 0.0.0.0` et redémarrage

![ss avec 0.0.0.0](captures/12_ss_0000.png)

Les comptes ont été créés avec `sudo mariadb < tp1/utilisateurs_tp1.sql`. Le pare-feu de VM1 est **inactif** (`ufw status` : `inactive`), donc aucune règle `ufw allow` n'était nécessaire.

### Connexion réussie avec le compte `etudiant`

![USER() et CURRENT_USER()](captures/13_user_current_user.png)

### Tentative avec `root` depuis Windows

![root refusé](captures/14_root_refuse.png)

### Q3 — Erreur 10061

10061 est le code Windows (`WSAECONNREFUSED`) pour « connexion refusée ». **VM1 était joignable** : le ping fonctionnait et sa pile TCP a répondu par un refus. **Le serveur MariaDB fonctionnait**, mais il n'écoutait que sur `127.0.0.1:3306`. Personne n'écoutait sur `192.168.56.11:3306`, donc la connexion a été refusée.

### Q4 — `127.0.0.1` contre `0.0.0.0`

`127.0.0.1` est l'adresse de boucle locale : le serveur n'accepte que les connexions venant de la machine elle-même. `0.0.0.0` signifie « toutes les interfaces IPv4 » : le service devient joignable depuis le réseau par `192.168.56.11`. La configuration par défaut d'Ubuntu choisit `127.0.0.1` pour ne pas exposer la base de données au réseau tant que l'administrateur ne l'a pas décidé (surface d'attaque minimale).

### Q5 — `USER()` et `CURRENT_USER()`

| `USER()` | `CURRENT_USER()` |
|---|---|
| `etudiant@192.168.56.1` | `etudiant@192.168.56.%` |

`USER()` est l'identité **annoncée par le client**, avec son adresse réelle. `CURRENT_USER()` est le **compte du serveur retenu** pour vérifier le mot de passe et les droits. Un compte MariaDB est un couple (utilisateur, machine d'origine) : ici le compte est défini avec le joker `%` (`192.168.56.%`), et l'adresse réelle du client (`192.168.56.1`) correspond à ce motif.

### Q6 — Connexion en `root` depuis le réseau

Il n'existe aucun compte `root` pour une machine distante : le seul `root` est `root@localhost`, avec authentification `unix_socket` (il faut être `root` du système sur le serveur). Depuis Windows, on obtient `Access denied for user 'root'@'192.168.56.1'`. C'est une bonne chose : un compte tout-puissant ne doit pas être utilisable depuis le réseau, sinon il devient la cible privilégiée des attaques (force brute, vol de mot de passe). L'administration se fait en local.

---

## Partie 3 — Plusieurs clients, un seul serveur

`SELECT SLEEP(20);` lancé en même temps depuis Windows (`etudiant`) et depuis VM2 (`secretariat`), puis observation sur VM1.

![PROCESSLIST pendant les SLEEP](captures/15_processlist_sleep.png)
![ss des connexions établies](captures/16_ss_connexions_etablies.png)

### Q7 — Connexions simultanées

| Client | ID | IP source | Port source |
|---|---|---|---|
| Windows (`etudiant`) | 40 | 192.168.56.1 | 54970 |
| VM2 (`secretariat`) | 39 | 192.168.56.12 | 46444 |

Les deux requêtes sont en cours en même temps (`COMMAND = Query`, `INFO = SELECT SLEEP(20)`). Les ports sources sont **choisis par le système d'exploitation de chaque client** (ports éphémères), et pas par MariaDB. Ils diffèrent de 3306 parce que 3306 est le port d'écoute du serveur, un port connu que les clients doivent viser. Chaque connexion est identifiée par le quadruplet (IP source, port source, IP destination, port destination), ce qui permet au serveur de distinguer les clients. La ligne `root@localhost` du PROCESSLIST est ma propre session d'administration sur VM1.

### Droits d'accès

![UPDATE refusé pour etudiant](captures/17_update_etudiant_refuse.png)
![secretariat : UPDATE réussi, DELETE refusé](captures/18_secretariat_update_delete.png)
![Relecture sur Windows](captures/19_lecture_note_12.png)


### Q8 — Messages d'erreur et rôle du serveur

- `secretariat`, `DELETE` : `ERROR 1142 (42000): DELETE command denied to user 'secretariat'@'192.168.56.12' for table scolarite.note`.
- `etudiant`, `UPDATE` : refus du même type (`UPDATE command denied`, erreur 1142), voir la capture 17.
- `secretariat`, `UPDATE` : réussi (`Rows matched: 1  Changed: 1`).

Ces droits sont définis dans `utilisateurs_tp1.sql` : `etudiant` n'a que `SELECT` sur `scolarite` ; `secretariat` a `SELECT` sur toute la base, plus `INSERT` et `UPDATE` sur `note`, mais pas `DELETE`. Ils sont **enregistrés côté serveur**, dans les tables de privilèges de la base système `mysql`, et c'est **le serveur** qui les vérifie à chaque requête, pas le client. **Conclusion pour la sécurité :** on ne peut pas faire confiance au client, car un client modifié ou piraté pourrait prétendre avoir n'importe quel droit. La sécurité doit être appliquée sur le serveur, selon le principe du moindre privilège.

### Q9 — Cohérence des données

Oui. Après l'`UPDATE` de `secretariat` depuis VM2, `etudiant` lit immédiatement la valeur `12` sur Windows (HeidiSQL affiche `12,0`, avec le format français), alors que la valeur d'origine était 9.25 et que son propre `UPDATE` avait été refusé. Il n'existe qu'**une seule copie des données**, sur le serveur, lue par tous les clients : aucun client n'a de copie locale qui pourrait devenir périmée. La centralisation garantit donc la cohérence.

---

## Partie 4 — Un deuxième service : le serveur web

Apache installé sur VM1, avec `tp1/index.html` copié dans `/var/www/html/`.

![Page vue depuis Windows](captures/20_page_web.png)
![curl -v depuis VM2 (début)](captures/21_curl_verbose_1.png)
![curl -v depuis VM2 (fin)](captures/22_curl_verbose_2.png)
![access.log](captures/23_access_log.png)

### Q10 — Requête et réponse HTTP

**Requête (lignes `>`) :**
- première ligne : `GET / HTTP/1.1` = méthode, ressource demandée, version du protocole ;
- en-têtes : `Host: 192.168.56.11`, `User-Agent: curl/8.5.0`, `Accept: */*` ;
- une ligne vide marque la fin des en-têtes.

**Réponse (lignes `<`) :**
- première ligne : `HTTP/1.1 200 OK` = version, code de statut, message ;
- en-têtes : `Date`, `Server: Apache/2.4.58 (Ubuntu)`, `Last-Modified`, `ETag`, `Accept-Ranges: bytes`, `Content-Length: 1145`, `Vary: Accept-Encoding`, `Content-Type: text/html` ;
- une ligne vide, puis le corps : la page HTML (1145 octets).

### Q11 — Ce que le serveur enregistre dans `access.log`

Pour chaque requête : l'adresse IP du client, la date et l'heure, la ligne de requête, le code de statut, la taille envoyée, le référent et le `User-Agent`.

| Client | IP | Heure | Requête | Statut | User-Agent |
|---|---|---|---|---|---|
| Windows | 192.168.56.1 | 19:58:05 | `GET / HTTP/1.1` | 200 | Chrome sous Windows NT 10.0 |
| Windows | 192.168.56.1 | 19:58:06 | `GET /favicon.ico` | 404 | Chrome (le navigateur réclame seul l'icône) |
| VM2 | 192.168.56.12 | 19:59:03 | `GET / HTTP/1.1` | 200 | `curl/8.5.0` |

Les deux clients se distinguent par l'adresse IP et le `User-Agent`. La taille (1398 octets pour curl) est la taille totale envoyée, en-têtes compris : 1398 − 1145 (corps) ≈ 253 octets d'en-têtes. Chrome reçoit moins d'octets (1000) car il accepte la compression. La ligne du 28/11 (192.168.57.132) vient d'une séance précédente, et la ligne `408` de 19:58:57 est une connexion supplémentaire ouverte par Chrome sans requête, fermée par Apache après un délai.

### Q12 — Deux serveurs sur VM1

VM1 n'a qu'une adresse IP, mais deux services y écoutent, chacun sur son port : Apache sur le 80, MariaDB sur le 3306. Quand un segment TCP arrive, le noyau lit le **port de destination** et le remet au processus qui écoute sur ce port. Ensuite, une connexion établie est reconnue par son quadruplet (IP et port source, IP et port destination). Le client doit connaître **l'adresse** (pour trouver la bonne machine) **et le port** (pour atteindre le bon service sur cette machine) à l'avance, car c'est lui qui prend l'initiative : le serveur ne peut pas le contacter en premier.

![ss : Apache sur :80, MariaDB sur :3306](captures/24_ss_80_et_3306.png)


### Q13 — Connexion persistante et requête-réponse

| | Avantage | Inconvénient |
|---|---|---|
| **MariaDB** (connexion persistante) | Le contexte est conservé : authentification faite une fois, base courante, transactions. Pas de reconnexion à chaque requête. | Le serveur garde des ressources pour chaque client connecté, même inactif (visible dans le PROCESSLIST, état `Sleep`). |
| **HTTP** (requête-réponse indépendante) | Serveur plus simple et plus scalable : il ne garde rien entre deux requêtes. | Il ne se souvient de rien : l'identité doit être renvoyée à chaque requête. |

Un site web « se souvient » d'un utilisateur connecté grâce aux **cookies de session** : après l'authentification, le serveur remet au navigateur un identifiant de session, que le navigateur renvoie à chaque requête, et le serveur retrouve l'état associé. Le journal le montre : `GET /` et `GET /favicon.ico` sont deux requêtes indépendantes.

---

## Partie 5 — Les limites du modèle

### 5.1 Le serveur s'arrête

`sudo systemctl stop mariadb`, puis une nouvelle connexion depuis chaque client.

![Windows : serveur arrêté](captures/25_arret_windows_10061.png)
![VM2 : serveur arrêté](captures/26_arret_vm2_erreur_115.png)

### Q14 — Messages d'erreur et point unique de défaillance

- Windows (HeidiSQL) : `Can't connect to server on '192.168.56.11' (10061)`.
- VM2 (client `mariadb`) : `ERROR 2002 (HY000): Can't connect to server on '192.168.56.11' (115)`. Le code 115 est celui que cette version du client remonte quand la connexion n'a pas pu s'établir ; d'autres versions affichent `(111) Connection refused`. La cause est la même que sur Windows : le service est arrêté.

**Les deux clients sont affectés**, et tous les autres le seraient aussi : un seul serveur tombe en panne et plus personne n'accède aux données. Ce défaut d'architecture s'appelle un **point unique de défaillance** (*Single Point Of Failure*, SPOF). On le réduit par la réplication des données et la haute disponibilité (plusieurs serveurs).

### 5.2 Ce qui circule sur le réseau

Capture sur VM1 : `sudo tcpdump -i ens33 -A -s0 'tcp port 3306'`, pendant que VM2 exécute la requête avec le compte `etudiant`.

![Résultat de la requête chez le client (VM2)](captures/27_requete_vm2_etudiant.png)
![tcpdump : requête et réponse](captures/28_tcpdump_requete_reponse.png)
![tcpdump : nom du compte](captures/29_tcpdump_compte.png)



### Q15 — Analyse de la capture

- **Le texte de la requête** est lisible en clair : `SELECT nom, valeur FROM note JOIN etudiant USING(matricule) WHERE matricule = 'ESP260011'`.
- **Les données de la réponse** sont lisibles en clair : `SECK` avec les valeurs `9.50`, `16.50`, `15.50`, `7.50`, `11.75`, `14.75`, ainsi que les noms de base, de tables et de colonnes (`scolarite.note.note.valeur`).
- **Le nom du compte** (`etudiant`) figure dans le paquet d'ouverture de connexion (capture 29).
- **Le mot de passe** : MariaDB ne l'envoie pas tel quel, mais un condensé calculé à partir d'un défi du serveur. Le mot de passe `Etudiant@2026` n'apparaît donc pas en clair dans la capture. Mais tout le reste circule lisible, et le condensé peut être attaqué hors ligne.

**Solution :** chiffrer les échanges avec **TLS/SSL** (MariaDB le permet avec des certificats et l'option `--ssl` côté client), ou faire passer la connexion par un **tunnel SSH** ou un **VPN**.

---

## Synthèse

| Caractéristique | MariaDB | Apache (HTTP) |
|---|---|---|
| Machine et port du serveur | VM1, 192.168.56.11 : 3306 | VM1, 192.168.56.11 : 80 |
| Logiciel client utilisé | HeidiSQL (Windows), `mariadb` (VM2) | Chrome (Windows), `curl` (VM2) |
| Qui prend l'initiative de la connexion ? | Le client | Le client |
| Durée de vie d'une connexion | Persistante, toute la session (visible dans le PROCESSLIST) | Courte, une requête-réponse (`GET /` puis `GET /favicon.ico`) |
| Où sont vérifiés les droits ? | Côté serveur (comptes `etudiant`, `secretariat`) | Côté serveur (configuration d'Apache et applications) |
| Effet d'un arrêt du serveur | Plus aucune connexion possible (10061 / 115), tous les clients touchés | Plus de réponse HTTP, tous les clients touchés |

### Q16 — Définition du modèle client-serveur

Le modèle client-serveur repose sur un **serveur**, programme qui écoute sur une adresse et un port connus (ici VM1, ports 3306 et 80), et sur des **clients** qui prennent l'initiative de se connecter, envoient une requête et attendent la réponse. Dans ce TP, Windows et VM2 se sont connectés à VM1 sans jamais communiquer entre eux. Le serveur détient les données et décide des droits : `etudiant` ne peut que lire, `secretariat` ne peut pas supprimer. Il sert plusieurs clients en même temps, distingués par leur couple adresse IP et port source. Deux protocoles ont été comparés : MariaDB garde une connexion ouverte pendant toute la session, alors qu'HTTP traite chaque requête de façon indépendante.

**Avantages :**
1. Données centralisées et cohérentes : le client Windows voit immédiatement la note modifiée depuis VM2.
2. Sécurité contrôlée à un seul endroit : le serveur applique les droits, quel que soit le client.

**Inconvénients :**
1. Point unique de défaillance : serveur arrêté, tous les clients sont privés de service.
2. Trafic lisible en clair sans chiffrement (requête et données visibles dans `tcpdump`) : il faut TLS, un tunnel SSH ou un VPN.
