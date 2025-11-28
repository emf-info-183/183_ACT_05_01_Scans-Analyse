# Scans et analyse

|Temps à disposition|90'|
|---|:---|
|**Objectifs**|A la fin de l'activité, l'apprenti est en mesure de :|
|**Modalité**|Travail individuel|

## Introduction

Dans cette activité **“Scans et analyse”**, vous allez découvrir comment analyser une application Web à l’aide d’outils professionnels utilisés dans le domaine de la cybersécurité. L’application sur laquelle vous travaillerez est **OWASP Juice Shop**, une application Web moderne développée en Node.js et Angular. Elle sert de support pédagogique pour apprendre à observer le comportement d’un site, analyser son architecture et comprendre les échanges entre le navigateur et le serveur. Il s'agit d'un site de commerce de jus de fruits. Pour faciliter le démarrage, elle vous est fournie dans le projet sous forme de **container Docker déjà prêt à l’emploi**, ce qui vous permet de la lancer rapidement et de travailler dans un environnement isolé.

Une fois l’application en place, vous allez prendre en main trois outils essentiels : **OWASP ZAP**, **Burp Suite Community** et **Nikto**. Chacun de ces outils vous permettra d’aborder l’analyse sous un angle différent. L’objectif est de vous familiariser avec leurs interfaces, leurs fonctionnalités et leur rôle dans un processus complet d’audit d’application Web.

Voici ce que vous pourrez, entre autres, faire avec ces outils :

### OWASP ZAP

- Intercepter et analyser le trafic HTTP/HTTPS via un proxy.
- Explorer automatiquement l’application (spider, ajax spider).
- Lancer un scan actif pour identifier des comportements suspects.
- Fuzzer des paramètres pour observer les réactions de l’application.
- Examiner chaque requête et réponse dans un historique clair et structuré.

### Burp Suite Community

- Intercepter, modifier et rejouer les requêtes envoyées à l’application.
- Observer les échanges précis entre le frontend et les API du backend.
- Tester manuellement des variations de paramètres dans les endpoints.
- Utiliser “Repeater” pour analyser en profondeur le fonctionnement d’un service.
- Comprendre comment un attaquant construit et manipule des requêtes.

### Nikto

- Scanner rapidement la surface HTTP de l’application.
- Identifier les en-têtes serveur et configurations faibles.
- Détecter des fichiers et ressources potentiellement exposés.
- Obtenir une vue d’ensemble simple mais efficace sur les composants accessibles.

Cette activité vous permettra de comprendre comment ces outils sont utilisés dans un audit de sécurité, de développer votre capacité d’analyse et de préparer les étapes suivantes, où vous investiguerez plus en profondeur le comportement d’une application Web.

## Travail à réaliser

L'objectif général de cette activité est de vous amenez à explorer une application Web vulnérable, à intercepter le trafic, à cartographier l’application, puis à identifier des défauts de configuration et vulnérabilités simples via trois approches différentes :

- Proxy interactif (ZAP / Burp)
- Scan automatisé (Nikto)

### OWASP Juice Shop

- Vérifiez que Docker est installé et en cours d'exécution sur votre poste de travail.
- Lancez l'application `OWASP Juice Shop` en démarrant le service correspondant dans `docker-compose`, fourni dans ce repository. L'application est lancée, par défaut, sur le port **3000**.
- Vérifier, à travers un navigateur, que l'application est fonctionnelle.

### Utilisation OWASP ZAP

**Objectif :** Apprendre à intercepter, analyser et cartographier une application Web via OWASP ZAP.Comprendre la logique “proxy → exploration → scan → analyse”.
Petit rappel : proxy → intercepte et analyse les échanges HTTP/HTTPS entre un navigateur et le serveur Web.

#### Installation

- Télécharger et installer le logiciel **OWASP ZAP** ([Téléchargement](https://www.zaproxy.org/download/)).
- Lancer l'application.

#### Démarrage et configuration (proxy)

<!-- markdownlint-disable no-emphasis-as-heading -->
**Actions**

- Lancer ZAP.
- Aller dans Démarrage rapide → Manuel Explore.
- Entrer l’URL de l’application : `http://localhost:3000`.
- Ouvrir le navigateur contrôlé par ZAP.
- Naviguer librement dans l’application (home, produits, login, register…).

<!-- markdownlint-disable no-emphasis-as-heading -->
**Points à observer**

- La fenêtre History se remplit avec chaque requête.
- ZAP affiche les méthodes HTTP, les URLs, les statuts, la taille des réponses, etc.

<!-- markdownlint-disable no-emphasis-as-heading -->
**Questions**

- Quelles sont les méthodes HTTP observées ?
- Quels paramètres sont envoyés dans une requête de login ou lorsque vous ajoutez un jus dans votre panier ?
- Y a-t-il des cookies ? Si oui, que contiennent-ils ?
- Quels en-têtes HTTP repères-tu ? A quoi servent-ils ?

#### Exploration automatique — Spider

<!-- markdownlint-disable no-emphasis-as-heading -->
**Actions**

- Choisir une requête sensible :
  - /login, /register, /cart, /api/orders, /api/products, etc.
- Ouvrir l’onglet Request puis Response.
  - Inspecter :
  - Paramètres transmis
  - Format du body (JSON, form-data…)
  - Cookies (session, JWT…)
  - Headers côté client et serveur
  - Données retournées (fuite de données, métadonnées inutiles…)

<!-- markdownlint-disable no-emphasis-as-heading -->
**Questions**

Sécurité des données transmises:

- Les données sensibles (mot de passe, identifiant, token…) sont-elles chiffrées ou envoyées en clair ? Si oui, expliquer le risque.
- Le contenu de la requête donne-t-il des indications sur une faille d'injection possible ? (Ex : paramètres concaténés dans une query SQL, absence de filtres visibles…)

Analyse des cookies et sessions:

- Le cookie de session contient-il une valeur prévisible (ex. 123 ou GUID non sécurisé) ? Si oui, quel risque de détournement de session ?
- Le serveur renvoie-t-il un cookie avec les attributs HttpOnly, Secure, SameSite ? Quels attributs manquent ? Quels risques associés ?

Analyse de la réponse retour

- La réponse contient-elle des informations internes non nécessaires ? (ex : stack trace, version du serveur, id interne, debug info)
- La réponse JSON ou HTML expose-t-elle des données inutiles qui ne devraient pas être publiques ? (ex : email d’un utilisateur, ID interne, token, infos de commande d’un autre client…)

Contrôles côté serveur

- Le serveur semble-t-il valider les paramètres ?
- Les codes HTTP retournés sont-ils cohérents ? (ex : 200 pour une erreur → fuite d’informations)

#### Exploration automatique - Spider

<!-- markdownlint-disable no-emphasis-as-heading -->
**Actions**

- Dans l’arborescence Sites, repérez l’URL du site → clic droit → Attaque → Client Spider → validez les réglages → Démarrer.
- Surveillez en direct les URL découvertes, les paramètres trouvés et l’évolution de l’arborescence.
- À la fin, comparez l’arborescence avant/après et identifiez les pages que vous n’aviez pas visitées manuellement.

<!-- markdownlint-disable no-emphasis-as-heading -->
**Questions**

- Combien d’URL nouvelles ont été découvertes ?
- Quelles pages/ressources n’étaient pas visibles dans l’interface mais ont été trouvées automatiquement ?
- Le Spider détecte-t-il des endpoints d’API ou des paramètres GET ? Lesquels ?
- Des ressources semblent-elles sensibles (admin, backup, config…) ? Pourquoi est-ce un problème ?
- Pourquoi un attaquant tire-t-il avantage d’un mapping complet du site ? Donnez deux exemples.

#### Exploration avancée — Ajax Spider

**Actions**

- Dans Sites, sélectionnez l’URL → clic droit → Attaque → Ajax Spider… → lancez l’exploration.
- Observez la navigation automatique dans le navigateur intégré : clics simulés, chargements dynamiques, requêtes Ajax interceptées.
- Comparez ensuite les URL trouvées avec celles du Spider classique.

**Questions**

- L’Ajax Spider a-t-il découvert des URL supplémentaires par rapport au Spider classique ? Lesquelles ?
- Quels endpoints ou actions dynamiques (JS, XHR, API) ont été repérés uniquement via l’Ajax Spider ?
- Pourquoi un site fortement dépendant du JavaScript nécessite-t-il ce type d’exploration ?
- Quelles zones de l’application semblent difficiles à explorer pour l’un ou l’autre des deux spiders ?
- Quel intérêt un attaquant retire-t-il de découvrir des endpoints dynamiques non exposés dans l’UI ?

#### Scan actif — Active Scan

**Actions**

- Dans Sites, sélectionnez l’URL → clic droit → Include in Context (Default Context).
- Ensuite → clic droit → Attaque → Analyse/Balayage active… → lancez le scan.
- Surveillez les tests exécutés (injections, XSS, vérifications de headers, fuzzing automatique) et observez les alertes générées dans le panneau dédié.

**Questions**

- Quelle est la première alerte détectée ? Quel niveau de risque lui est associé ?
- Le scan signale-t-il des headers de sécurité manquants (CSP, X-Frame-Options, HSTS…) ? Lesquels ?
- ZAP identifie-t-il des points d’injection potentiels (SQLi, XSS, paramètres non filtrés) ? Sur quelles URL ?
- Des pages semblent-elles particulièrement sensibles (login, API, admin) selon les alertes obtenues ?
- Quelle amélioration de sécurité simple recommanderiez-vous en priorité au développeur, sur la base des résultats ?
