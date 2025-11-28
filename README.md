# Scans et analyse

|Temps à disposition|90'|
|---|:---|
|**Objectifs**|A la fin de l'activité, l'apprenti est en mesure de :|
|**Modalité**|Travail individuel|

## Introduction

Dans cette activité **“Scans et analyse”**, vous allez découvrir comment analyser une application Web à l’aide d’outils professionnels utilisés dans le domaine de la cybersécurité. L’application sur laquelle vous travaillerez est **OWASP Juice Shop**, une application Web moderne développée en Node.js et Angular. Elle sert de support pédagogique pour apprendre à observer le comportement d’un site, analyser son architecture et comprendre les échanges entre le navigateur et le serveur. Pour faciliter le démarrage, elle vous est fournie dans le projet sous forme de **container Docker déjà prêt à l’emploi**, ce qui vous permet de la lancer rapidement et de travailler dans un environnement isolé.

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

### OWASP Juice Shop

- Vérifiez que Docker est installé et en cours d'exécution sur votre poste de travail.
- Lancez l'application `OWASP Juice Shop` en démarrant le service correspondant dans `docker-compose`, fourni dans ce repository. L'application est lancée, par défaut, sur le port **3000**.

### Utilisation OWASP ZAP

#### Installation

- Télécharger et installer le logiciel **OWASP ZAP** ([Téléchargement](https://www.zaproxy.org/download/)).
- Lancer l'application.

#### Interception et analyse du trafic HTTP/HTTPS

**Objectif :** Lancer un navigateur configuré automatiquement par ZAP via Manual Explore, accéder à <http://localhost:3000>, et analyser ce que ZAP capture.

**Consigne :**

1. Ouvrir OWASP ZAP et créer une session temporaire.
2. Dans le panneau principal, aller dans Démarrage rapide.
3. Cliquer sur Manual Explore. Dans le champ d’URL, saisir : `http://localhost:3000`
4. Choisir un navigateur proposé par ZAP (Chrome ou Firefox, selon ce qui est disponible).
5. Valider → ZAP lance automatiquement un navigateur configuré avec le proxy.
6. Naviguer dans l’application : pages, formulaires, actions simples.
   1. Utiliser le compte `admin@juice-sh.op` / `admin123`.
   2. Charger la page d’accueil → observer les premières requêtes.
   3. Cliquer sur un produit → repérer les endpoints utilisés.
   4. Ajouter un élément au panier → analyser la requête POST.
   5. Inspecter les cookies et la session.
7. Dans ZAP : analyser History, Sites, et les vues Request/Response.
8. Trouver le moyen d'ajouter le site `http://localhost:3000` dans un contexte et de n'afficher que le contexte lié à ce site.

**Questions :**

- Identifier au moins trois éléments utiles pour un audit (ex. : cookies, endpoints, paramètres, requêtes POST).
- Expliquer brièvement ce que ces informations permettraient à un attaquant ou un auditeur de comprendre.

**Réponses possibles :**

- Les endpoints exposés :
ex. /api/products, /api/login, /api/cart, /api/orders
→ permet de comprendre la structure interne de l’application.

- Les paramètres transmis :
ex. GET /api/product?id=4 ou JSON d’un formulaire
→ utile pour repérer les surfaces d’attaque (IDOR, injections…).

- Les cookies et la session :
ex. un cookie de session non marqué HttpOnly, Secure ou SameSite.
→ indication d’une gestion de session potentiellement vulnérable.

- Les méthodes HTTP utilisées :
ex. GET, POST, PUT, DELETE
→ permet d’analyser les actions sensibles (suppression, modification…).

- Les réponses du serveur :
ex. codes 200, 401, 403, 500
→ indique comment l'application gère erreurs et autorisations.

- Les headers manquants ou faibles :
ex. X-Frame-Options, Content-Security-Policy, Strict-Transport-Security.
→ points faibles dans la sécurité globale.

- Les ressources accessibles sans authentification :
→ possible problème d’autorisation.
  
#### Exploration automatiquement

**Objectif :** Comprendre comment OWASP ZAP peut cartographier automatiquement une application web via Spider et Ajax Spider, et analyser les ressources découvertes.

**C’est quoi un spider ?** Un spider (crawler) est un robot d’exploration : il parcourt automatiquement une appli web en suivant les liens classiques trouvés dans le HTML (href, src, formulaires simples), pour construire l’arborescence du site. Limite : il voit mal ce qui est généré par JavaScript (SPA, contenus chargés en AJAX).

**C’est quoi un AJAX spider ?**  AJAX Spider sert à explorer les applis modernes où le contenu apparaît dynamiquement via JavaScript/AJAX (SPA, React/Vue/Angular). Il ouvre un vrai navigateur (piloté automatiquement), clique, remplit des champs, observe les changements du DOM et découvre des pages invisibles pour le spider classique. Plus lent et plus lourd.

**Consigne :**

1. Dans ZAP, vérifier que l’application <http://localhost:3000> est dans le Scope.
2. Clic droit sur l’URL → Attack → Spider… 
   1. Lancer le Spider classique.
3. Une fois terminé, refaire : Attack → Ajax Spider…
   1. Lancer le scanner dynamique basé sur un navigateur.
4. Observer dans Sites toutes les URLs découvertes automatiquement.
5. Analyser dans History les requêtes générées par les spiders.

**Questions :**

- Identifier au moins trois éléments utiles découverts grâce à ces outils.
- Expliquer ce qu’un auditeur peut en déduire concernant la structure ou les surfaces d’attaque de l’application.

**Réponses possibles :**

- Des endpoints non visibles depuis le site
- La structure complète de l’arborescence. Toutes les pages accessibles directement ou indirectement.
- Des ressources oubliées ou non protégées
- Des appels AJAX invisibles
- Des formulaires ou paramètres exploitables

#### Scan actif

**Objectif :** Exécuter un scan actif dans OWASP ZAP afin de détecter automatiquement des comportements potentiellement dangereux (injections, XSS, IDOR, mauvaise configuration, etc.), puis analyser les résultats.

**C'est quoi un scan actif ?** Un scan actif dans OWASP ZAP est une analyse offensive et automatisée où ZAP envoie volontairement des requêtes modifiées, malformées ou malveillantes à l’application pour tester sa résistance. En clair → ZAP attaque l’application (de façon contrôlée) pour détecter des vulnérabilités.

**Consigne :**

1. Vérifier que l’URL de l’application <http://localhost:3000> est dans le Scope.
2. Naviguer rapidement dans l’application via Manual Explore (Démarrage rapide) pour que ZAP connaisse quelques endpoints.
3. Dans le panneau Sites, clic droit sur la racine de l’application.
4. Sélectionner Attack → Active Scan…
5. Paramétrer : laisser par défaut
6. Lancer le scan actif.
7. Observer en direct l’analyse dans l’onglet Active Scan.
8. Une fois terminé, aller dans l’onglet Alerts.

**Questions :**

- Identifier au moins trois alertes détectées automatiquement (ou potentiellement détectables) et expliquer leur signification.
- Décrire ce qu’un auditeur ou un attaquant pourrait déduire de ces alertes et pourquoi elles sont importantes.

**Réponses possibles :**

- XSS potentiel (Reflected ou Stored)
- Injection SQL potentielle
- Directory Browsing activé
- Headers de sécurité manquants
- Cookie non sécurisé
- Endpoints sensibles accessibles sans authentification
- Possible IDOR

#### Fuzzer des paramètres

**Objectif :** Utiliser le Fuzzer de ZAP pour envoyer automatiquement des variations de paramètres à l’application, afin d’observer comment elle réagit aux entrées inattendues : erreurs, comportements anormaux, messages internes, etc.

Fuzzer = envoyer une série de valeurs différentes dans un paramètre pour tester :

- comment l’application les traite,
- si elle valide correctement ses entrées,
- si elle renvoie des erreurs, des fuites d’informations, ou des comportements inattendu
  
**Consigne :**

1. Ouvrir OWASP ZAP et naviguer une fois dans l’application via Manual Explore pour capturer quelques requêtes
2. Dans l’onglet History, choisir une requête contenant un paramètre intéressant :
   - URL query param (?id=4)
   - Paramètre POST
   - Champ JSON ({"productId":4})
3. Clic droit sur cette requête → Attack → Fuzz… (Générer du bruit)
4. Sélectionner le paramètre à fuzzer dans la zone “Payloads”.
5. Choisir un jeu de valeurs (payloads), par exemple :
    - Numbers (1–100),
    - Injection Strings,
    - Special Characters,
    - File inclusion payloads,
    - etc.
6. Lancer le Fuzzer.
7. Observer les colonnes :
    - Code HTTP
    - Taille de réponse
    - Temps de réponse

**Questions :**

- Identifier au moins trois réactions anormales ou intéressantes de l’application.
- Expliquer ce que ces réactions révèlent sur la robustesse (ou non) de l’application.

**Réponses possibles :**

- Codes d’erreur anormaux : 500, 400, 404 pour certains inputs → mauvaise gestion des entrées.
- Messages internes du serveur (stack traces, SQL errors) → fuite d’informations.
- Variation soudaine de la taille de la réponse → indice d’un traitement particulier (possible injection).
- Modifications du contenu retourné (ex : afficher un autre produit en changeant un ID) → IDOR.
- Temps de réponse anormalement long sur certains payloads → risque d’injection ou de boucle lourde.


- Absence ou faiblesse de validation des entrées
→ L’application accepte n’importe quoi sans contrôle.
- Possibilité d’injections XSS ou SQLi
→ Si certains payloads donnent une réponse différente.
- IDOR (Insecure Direct Object Reference)
→ En modifiant un ID, l’utilisateur peut accéder à des données d’un autre.
- Fuite d’informations techniques
→ Messages SQL, erreurs JavaScript, traces serveur.
- Manque de robustesse
→ Crashes, comportements inattendus → application instable face à des inputs contrôlés.