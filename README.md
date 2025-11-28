<!-- markdownlint-disable no-emphasis-as-heading -->
# Scans et analyse

|Temps à disposition|90'|
|---|:---|
|**Objectifs**|A la fin de l'activité, l'apprenti est en mesure de :|
|**Modalité**|Travail individuel|

## Introduction

Dans cette activité **“Scans et analyse”**, vous allez découvrir comment analyser une application Web à l’aide d’un outil professionnel utilisés dans le domaine de la cybersécurité. L’application sur laquelle vous travaillerez est **OWASP Juice Shop**, une application Web moderne développée en Node.js et Angular. Elle sert de support pédagogique pour apprendre à observer le comportement d’un site, analyser son architecture et comprendre les échanges entre le navigateur et le serveur. Il s'agit d'un site de commerce de jus de fruits. Pour faciliter le démarrage, elle vous est fournie dans le projet sous forme de **container Docker déjà prêt à l’emploi**, ce qui vous permet de la lancer rapidement et de travailler dans un environnement isolé.

Une fois l’application en place, vous allez prendre en main un outil essentiel : **OWASP ZAP** . Cet outil outils vous permettra d’aborder l’analyse sous un angle différent.

Voici ce que vous pourrez, entre autres, faire avec ces outils :

### OWASP ZAP

- Intercepter et analyser le trafic HTTP/HTTPS via un proxy.
- Explorer automatiquement l’application (spider, ajax spider).
- Lancer un scan actif pour identifier des comportements suspects.
- Fuzzer des paramètres pour observer les réactions de l’application.
- Examiner chaque requête et réponse dans un historique clair et structuré.

L’objectif de cet activité est de vous familiariser avec l'interfaces, les fonctionnalités et le rôle dans un processus complet d’audit d’application Web de l'application OWASP ZAP.

Cette activité vous permettra de comprendre comment cet outil est utilisé, **de manière générale**, dans un audit de sécurité et de développer votre capacité d’analyse.

## Travail à réaliser

L'objectif général de cette activité est de vous amenez à explorer une application Web vulnérable, à intercepter le trafic, à cartographier l’application, puis à identifier des défauts de configuration et vulnérabilités simples.

### OWASP Juice Shop

- Vérifiez que Docker est installé et en cours d'exécution sur votre poste de travail.
- Lancez l'application `OWASP Juice Shop` en démarrant le service correspondant dans `docker-compose`, fourni dans ce repository. L'application est lancée, par défaut, sur le port **3000**.
- Vérifier, à travers un navigateur, que l'application est fonctionnelle.
- Partie admin : `admin@juice-sh.op / admin123`

### Utilisation OWASP ZAP

**Objectif :** Apprendre à intercepter, analyser et cartographier une application Web via OWASP ZAP. Comprendre la logique “proxy → exploration → scan → analyse”.
Petit rappel : proxy → intercepte et analyse les échanges HTTP/HTTPS entre un navigateur et le serveur Web.

#### Installation

- Télécharger et installer le logiciel **OWASP ZAP** ([Téléchargement](https://www.zaproxy.org/download/)).
- Lancer l'application.

#### Démarrage et configuration (proxy)

Le démarrage et la configuration du proxy dans OWASP ZAP consistent à lancer l’outil, diriger le navigateur à travers son proxy interne et ainsi intercepter tout le trafic HTTP/HTTPS généré par l’application afin d’en analyser chaque requête et réponse.

*Actions*

- Lancer ZAP.
- Aller dans Démarrage rapide → Manuel Explore.
- Entrer l’URL de l’application : `http://localhost:3000`.
- Ouvrir le navigateur contrôlé par ZAP.
- Naviguer librement dans l’application (home, produits, login, register…).

*Points à observer*

- La fenêtre History se remplit avec chaque requête.
- ZAP affiche les méthodes HTTP, les URLs, les statuts, la taille des réponses, etc.

*Questions*

- Quelles sont les méthodes HTTP observées ?
- Quels paramètres sont envoyés dans une requête de login ou lorsque vous ajoutez un jus dans votre panier ?
- Y a-t-il des cookies ? Si oui, que contiennent-ils ?
- Quels en-têtes HTTP repères-vous ? A quoi servent-ils ?
- Où trouvez-vous les éventuelles alertes relevées durant cette exploration manuelle ? De quel type sont-elles ?

#### Analyse d’une requête individuelle

L’analyse d’une requête individuelle consiste à examiner en détail les paramètres, headers, cookies et réponses d’une requête HTTP afin d’identifier des comportements, données ou faiblesses révélant une vulnérabilité potentielle.

*Actions*

- Choisir une requête sensible :
  - /login, /register, /cart, /api/orders, /api/products, etc.
- Ouvrir l’onglet Request puis Response.
  - Inspecter :
  - Paramètres transmis
  - Format du body (JSON, form-data…)
  - Cookies (session, JWT…)
  - Headers côté client et serveur
  - Données retournées (fuite de données, métadonnées inutiles…)

*Questions*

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

Le Spider analyse automatiquement les liens et formulaires d’un site pour découvrir l’arborescence complète de ses pages et ressources accessibles sans exécuter de JavaScript.

*Actions*

- Dans l’arborescence Sites, repérez l’URL du site → clic droit → Attaque → Client Spider → validez les réglages → Démarrer.
- Surveillez en direct les URL découvertes, les paramètres trouvés et l’évolution de l’arborescence.
- À la fin, comparez l’arborescence avant/après et identifiez les pages que vous n’aviez pas visitées manuellement.

*Questions*

- Combien d’URL nouvelles ont été découvertes ?
- Quelles pages/ressources n’étaient pas visibles dans l’interface mais ont été trouvées automatiquement ?
- Le Spider détecte-t-il des endpoints d’API ou des paramètres GET ? Lesquels ?
- Des ressources semblent-elles sensibles (admin, backup, config…) ? Pourquoi est-ce un problème ?
- Pourquoi un attaquant tire-t-il avantage d’un mapping complet du site ? Donnez deux exemples.

#### Exploration avancée — Ajax Spider

L’Ajax Spider explore automatiquement une application en exécutant son JavaScript et en simulant des actions utilisateur afin de découvrir les pages et endpoints dynamiques non détectés par un spider classique.

*Actions*

- Dans Sites, sélectionnez l’URL → clic droit → Attaque → Ajax Spider… → lancez l’exploration.
- Observez la navigation automatique dans le navigateur intégré : clics simulés, chargements dynamiques, requêtes Ajax interceptées.
- Comparez ensuite les URL trouvées avec celles du Spider classique.

*Questions*

- L’Ajax Spider a-t-il découvert des URL supplémentaires par rapport au Spider classique ? Lesquelles ?
- Quels endpoints ou actions dynamiques (JS, XHR, API) ont été repérés uniquement via l’Ajax Spider ?
- Pourquoi un site fortement dépendant du JavaScript nécessite-t-il ce type d’exploration ?
- Quelles zones de l’application semblent difficiles à explorer pour l’un ou l’autre des deux spiders ?
- Quel intérêt un attaquant retire-t-il de découvrir des endpoints dynamiques non exposés dans l’UI ?

#### Scan actif — Active Scan

Le scan actif consiste à envoyer automatiquement une série de tests d’attaque (injections, manipulations de requêtes, vérifications de sécurité) afin d’identifier des vulnérabilités potentielles dans l’application.

*Actions*

- Dans Sites, sélectionnez l’URL → clic droit → Include in Context (Default Context).
- Ensuite → clic droit → Attaque → Analyse/Balayage active… → lancez le scan.
- Surveillez les tests exécutés (injections, XSS, vérifications de headers, fuzzing automatique) et observez les alertes générées dans le panneau dédié.

*Questions*

- Quelle est la première alerte détectée ? Quel niveau de risque lui est associé ?
- Le scan signale-t-il des headers de sécurité manquants (CSP, X-Frame-Options, HSTS…) ? Lesquels ?
- ZAP identifie-t-il des points d’injection potentiels (SQLi, XSS, paramètres non filtrés) ? Sur quelles URL ?
- Des pages semblent-elles particulièrement sensibles (login, API, admin) selon les alertes obtenues ?
- Quelle amélioration de sécurité simple recommanderiez-vous en priorité au développeur, sur la base des résultats ?

#### Fuzzing — Fuzzer

Le fuzzing consiste à envoyer automatiquement une grande variété de valeurs anormales ou malveillantes à un paramètre pour observer comment l’application réagit et détecter d’éventuelles vulnérabilités.

*Actions*

- Dans History, choisissez une requête qui contient un paramètre (ex :<http://localhost:3000/rest/products/1/reviews>).
- Clic droit sur le paramètre → Attaque → Fuzzer (Générateur de bruit)….
- Sélectionnez le paramètre à fuzzzer → ajoutez une liste de charges (injections simples, valeurs numériques, chaînes invalides) → lancez le fuzzing.
- Observez les variations : codes HTTP, tailles de réponse, messages d’erreur, comportements anormaux.

*Questions*

- Quels types de valeurs ont provoqué une réponse différente (code HTTP, contenu, taille) ?
- Le serveur semble-t-il valider correctement les paramètres fuzzés ?

#### Rejouer une requête — Request Replay

*Actions*

- Dans History, sélectionnez une requête intéressante (ex. <http://localhost:3000/rest/user/login>).
- Clic droit → Rejouer la requête (ou Open/Resend with Request Editor) → modifiez un paramètre (id, body JSON, cookie…) → envoyez la requête à nouveau.
- Comparez la réponse obtenue avec la réponse originale.

*Questions*

- La réponse change-t-elle lorsque vous modifiez un paramètre clé ?
- Le serveur renvoie-t-il une erreur prévisible ou un comportement inattendu ?

## Ressources

[Tutoriel OWASP ZAP : Guide Complet pour Débutants](youtube.com/watch?v=7ABK_nI5Lrs)
<!-- [OWASP ZAP :: Attaquer un service Web (Piratage éthique)](https://www.youtube.com/watch?v=xJYUvEvpeTE) -->
