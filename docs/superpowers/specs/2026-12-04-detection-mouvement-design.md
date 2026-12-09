# Détection de mouvement de la caméra pour HomeKit Secure Video : conception

**Statut :** validée par Djoko le 04/12/2026 (message de 21 h 32, horodatage de l'app, UTC+4).
**Taille :** changement borné, voie courte : deux dépôts (le fork de go2rtc, une extension Scrypted neuve), trois bancs.

## Intention

Les enregistrements HomeKit Secure Video (HKSV) de Maison se déclenchent aujourd'hui sur la détection de mouvement OpenCV de Scrypted, qui analyse l'image sur le NAS. Le firmware des Circle View détecte déjà le mouvement lui-même. Le but est de se servir de cette détection :

- pour décharger le NAS ;
- pour retrouver le comportement d'origine de la caméra, celui qu'elle avait appairée directement à Maison.

L'analyse OpenCV a déjà coûté cher au NAS. Le 31/10, une analyse bloquée a laissé environ 600 processus python-codecs et rempli la mémoire (koush/scrypted#2138), selon le journal de la session pipeline.

## Buts, non-buts, anti-buts

- **But** : un passage dans le champ de cam1 ou de cam2 déclenche un enregistrement HKSV dans Maison, sans OpenCV.
- **Non-buts** :
  - la reconnaissance des personnes, animaux et véhicules, que le concentrateur Apple fait sur les clips ;
  - la détection propre de Surveillance Station ;
  - le réglage de sensibilité de la caméra, un levier pour plus tard.
- **Anti-buts**, qui rendraient la solution mauvaise même si elle « marche » :
  - un mouvement figé à vrai, donc un enregistrement sans fin ;
  - une caméra rendue moins stable par l'abonnement ;
  - une clé d'appairage ou un mot de passe hors de son lieu ;
  - une régression de l'interphone go2rtc.

## Ce qui est constaté

| Fait | Source |
|---|---|
| Motion Detected (type `22`, service Motion Sensor `85`, droits `pr,ev`) suit le mouvement et revient à 0 environ 10 à 13 s après le dernier mouvement. | Sondage `haptool get`, 03/12 ; essai du 04/12. |
| La caméra accepte l'abonnement `PUT /characteristics` avec `ev: true` (HTTP 204), sur une connexion de l'identité de go2rtc. | Essai d'abonnement, 04/12. |
| Elle pousse une notification `EVENT/1.0`, au JSON valide, à chaque changement : 4 pour 4 transitions d'un témoin relu toutes les 2 s. Les notifications ne sont pas provoquées par les lectures, et précèdent la valeur lue au début d'un mouvement (jusqu'à 2,7 s). | Même essai. |
| Le défaut JSON du firmware (`GET /characteristics` avec `meta`, `perms` ou `ev`) ne touche pas l'abonnement. | Même essai. |
| Chaque caméra quitte le réseau environ toutes les 5 h (14 et 13 épisodes en 70 h), souvent toutes les deux à quelques minutes d'écart. Une coupure de cam1 est tombée pendant l'essai, 6 min après une coupure de cam2. | Journal de go2rtc, du 01/12 au 04/12. |
| Le producteur HomeKit de go2rtc garde sa connexion HAP. Après la négociation du flux (`camera.NewStream`), il ne la lit plus. Seul le mode MJPEG y envoie encore des requêtes (`GetImage`). | `pkg/homekit/producer.go` du fork, lu le 04/12. |
| Un lecteur d'événements (`eventsReader`, `OnEvent`) existe dans `pkg/hap/client.go`, mais rien ne l'appelle ni ne s'abonne. | go2rtc v1.9.14 et fork, lus. |
| Les options d'une source `homekit://` se lisent dans le fragment de son URL (`#bitrate`, `#backchannel`). | `internal/homekit/homekit.go`, `streamHandler`. |
| L'API de go2rtc exige une authentification, même en local (`local_auth: true`). | Noms des clés et valeur booléenne lus dans la configuration, 04/12. |

## Approches

- **A, retenue par Djoko le 03/12.** go2rtc s'abonne au mouvement sur la session HomeKit qu'il tient déjà, et le publie par son API. Une extension Scrypted ajoute un capteur de mouvement aux caméras et suit cette publication.
  - Atouts : aucune connexion de plus vers la caméra ; les clés restent dans go2rtc ; un délai minimal.
  - Limites acceptées par Djoko : le fork, qui tourne déjà en production ; aucun mouvement pendant une coupure du flux, mais alors rien ne s'enregistre non plus.
- **B.** Un service `haptool watch` permanent sur le NAS, avec une seconde session permanente par caméra. Écartée : plus lourde, sous la même identité que go2rtc, jamais essayée en longue durée.
- **Écartées aussi** :
  - un plugin Scrypted qui parlerait HomeKit lui-même, parce que les clés quitteraient go2rtc ;
  - l'interrogation régulière de la caméra ;
  - MQTT ou un capteur lié (« Linked Motion Sensor »), moins intégrés ;
  - un serveur ONVIF à événements dans go2rtc, beaucoup plus lourd.

## Conception

```mermaid
flowchart LR
  C[Circle View] -- "HAP : abonnement ev et notifications" --> G[go2rtc, fork]
  G -- "RTSP, flux _nvr" --> S[Scrypted : caméra RTSP]
  G -- "API authentifiée : flux d'événements" --> M[Extension go2rtc Motion]
  M -- "MotionSensor" --> S
  S -- "plugin HomeKit, HKSV" --> H[Maison]
```

### go2rtc, dans le fork

- **Activation par source**, à la manière de `#backchannel` : `#motion=1` dans l'URL `homekit://` (choix de Claude). Le banc commence par cam1 seule, cam2 servant de témoin.
- **Abonnement.** Après `camera.NewStream`, le producteur :
  1. cherche Motion Detected par son type (`22` dans le service `85`) dans l'accessoire déjà lu, sans numéro figé ;
  2. démarre le lecteur d'événements, avec le canal des réponses créé avant la goroutine ;
  3. envoie `PUT /characteristics` avec `ev: true` et attend 204.

  Le mode MJPEG ne s'abonne pas.
- **État par flux.** Le producteur publie la valeur du mouvement (vrai, faux ou inconnu), dans un registre indexé par le nom du flux, pour que l'état suive le producteur courant à chaque reconnexion. L'état est « inconnu » tant que l'abonnement n'est pas confirmé, et dès que la connexion HAP se ferme.
- **API.** `GET /api/homekit/motion?src=<flux>` renvoie un flux d'événements serveur (choix de Claude) :
  - à l'ouverture, l'état courant ;
  - puis un message par changement ;
  - un message de vie toutes les 15 s environ, pour qu'un client détecte une connexion morte.

  L'API garde l'authentification de go2rtc.
- **Journal** : une ligne par abonnement (réussi ou refusé), une par changement au niveau de détail, une par fermeture.
- **Signe de vie** (ajout du 07/12/2026, validé par Djoko le 07/12 à 11 h 52, horodatage de l'app, UTC+4).
  - **Constaté** pendant la mesure des 48 h : sur 19 pertes de session HAP de cam1 (du 06/12 17:32 au 07/12 11:40), 15 tombent exactement 1 410 s après le dernier message de la caméra. La caméra ferme une connexion HAP restée muette 23 min 30 s, le flux redémarre, et l'enregistrement continu de Surveillance Station a un trou de 6 à 7 s. Ces pertes ne laissent aucun avertissement dans le journal de go2rtc. Même rythme que la série de coupures « toutes les 23,8 min » du 21/11, avant le fork ; le cycle de 118 min des bancs de novembre en vaut 5 (supposé lié).
  - **Conception** : option de source `#keepalive=<secondes>`, désactivée par défaut, refusée sous 10 s avec un avertissement (choix de Claude). Le producteur relit le nom de l'accessoire (`23` dans le service `3E`, présent sur tout accessoire HAP) sur sa propre connexion, dans la même tâche de fond que l'abonnement et après lui : deux requêtes ne se croisent jamais, et aucune seconde session n'est ouverte. L'arrêt du flux termine le signe de vie sans bruit ; une lecture qui échoue s'inscrit au journal comme connexion perdue.
  - **Réglage prévu** : `#keepalive=600` sur les deux caméras, soit une lecture toutes les 10 min, moins de la moitié du délai de fermeture.

### Extension Scrypted « go2rtc Motion », dans un dépôt neuf

- **Forme** : un `MixinProvider`, frère de « go2rtc Intercom », qui ajoute `MotionSensor` et `Settings` aux caméras où on l'active.
- **Pourquoi une extension séparée** (choix de Claude) : l'interphone sert aussi à la Webcam d'un Mac (mode UDP), où un capteur de mouvement serait faux. Les interfaces d'une extension ne dépendent pas des réglages de la caméra. Une extension séparée se déploie aussi sans toucher l'interphone, qui marche.
- **Réglages** :
  - par caméra, le nom du flux go2rtc ;
  - au niveau de l'extension, l'adresse de l'API, l'identifiant et le mot de passe. Djoko les saisit dans Scrypted, en champ mot de passe. Ils partent dans l'en-tête `Authorization`, jamais dans une URL ni dans un journal.
- **Comportement** :
  - une connexion d'événements par caméra, rouverte avec une attente croissante ;
  - `motionDetected` à faux dès que l'état est inconnu, que la connexion tombe ou que les messages de vie cessent (choix de Claude).

## Exigences perçues, et leur mesure

1. **Un passage dans le champ produit un clip HKSV dans Maison qui montre l'entrée de la personne.** Mesure : passages de Djoko, puis lecture du clip dans Maison.
2. **Scrypted voit le mouvement moins d'1 s après la notification de la caméra.** Mesure : heures du journal de go2rtc et de celui de Scrypted.
3. **Le mouvement retombe moins de 30 s après le dernier mouvement**, et dès toute coupure. Mesure : banc à la main, puis une coupure provoquée en arrêtant le flux.
4. **La caméra abonnée n'est pas moins stable.** Sur 48 h, son taux de coupures reste comparable à sa ligne de base (environ une toutes les 5 h) et à celui de cam2, non abonnée, sur la même période. Un doublement arrête la bascule. Mesure : journal de go2rtc.
5. **Le NAS est déchargé.** Mesure : processeur et mémoire du conteneur Scrypted sur 24 h, avant et après la coupure d'OpenCV sur les deux caméras.
6. **L'enregistrement continu ne perd plus 7 s toutes les 23 min 36 s.** Avec le signe de vie, plus aucune perte de session de cam1 n'arrive 1 410 s après le dernier message, sur 24 h. Mesure : flux de mouvement de cam1 (pertes de session), journal de go2rtc, et, avec l'accord de Djoko, les sauts d'horodatage dans les fichiers de Surveillance Station des deux caméras (métadonnées seulement).

### Résultats mesurés (au 09/12/2026)

- **Exigence 1** : tenue. Banc HKSV du 08/12 à 19 h 32, passage de Djoko devant cam1, clip dans Maison. Le 09/12 au matin, 51 mouvements de cam1 arrivés jusqu'à HKSV, et aucun clip vide gardé.
- **Exigence 2** : tenue. L'extension écrit le mouvement 0 à 4 ms après la caméra, et Scrypted le publie 2 à 18 ms après, sur 51 mouvements réels.
- **Exigence 3** : tenue pour la retombée normale. Le 09/12 au matin, 51 fins de mouvement écrites par l'extension 0 à 9 ms après la caméra ; la caméra retombe elle-même une dizaine de secondes après le dernier mouvement (constaté le 04/12). Le passage à faux sur une vraie coupure n'a été vu qu'en test, pas en production.
- **Exigence 4** : tenue. Sur 48 h, 10 épisodes de coupure pour cam1 abonnée et 8 pour cam2, pour une ligne de base de 14 et 13 sur 70 h : pas de doublement.
- **Exigence 5** : tenue. Même sonde, 24 h avant et 24 h après la coupure d'OpenCV (288 relevés par fenêtre, aucun trou) : le conteneur Scrypted passe de 43,62 % à 8,50 % d'un cœur (−80,5 %). La chaîne d'analyse (opencv, python-codecs, objectdetector) passe de 32,93 % à 0, l'extension go2rtc Motion pèse 0,03 %. Mémoire de Scrypted : 1 384 → 718 Mio (réserve : redémarré le 08/12 à 20 h 49). Conteneur go2rtc : 15,29 → 14,74 %, l'abonnement et le signe de vie ne coûtent rien de visible.
- **Exigence 6** : tenue. Sur 24 h avec `#keepalive=600` et `#motion=1` sur les deux caméras, aucune perte de session après 1 410 s de silence (le plus long silence avant une perte vaut 455 s). Pertes de connexion : 2 pour cam1 et 5 pour cam2, contre 31 et 76 avant (sur 28,8 h). Celles qui restent sont des coupures réseau de 10 à 50 s (« no route to host », « i/o timeout »), surtout sur cam2, dont le signal Wi-Fi est plus faible (45 contre 58 le 06/10).

## Risques

| Risque | État | Mesure ou parade |
|---|---|---|
| L'abonnement rend la caméra moins stable. | Supposé : une coupure est tombée pendant l'essai, mais le même schéma existe sans essai. | Exigence 4, en phase 1. |
| Une seconde session HAP, en parallèle de celle de go2rtc, fait perdre le flux. | Supposé : signalé par la session pipeline le 04/12, dont la règle écrite interdit deux producteurs `homekit://` pour une caméra. L'essai du 04/12, une seconde session de 3 min 30, a coïncidé avec une coupure. | A n'ouvre aucune seconde session. Le banc lit l'état par l'API de go2rtc, jamais par haptool. |
| Le plugin HomeKit de Scrypted déclenche HKSV sur le `MotionSensor` ajouté par une extension. | Supposé : documentation de Scrypted lue le 03/12. | Exigence 1, en phase 2. |
| OpenCV ne sert qu'à HKSV. | Supposé : d'après Djoko (« La détection OpenCV sert à activer HKSV »). | Au début de la phase 2, relevé des extensions actives sur les deux caméras et de ce qui lit leur mouvement. |
| La notification de fin se perd et le mouvement reste à vrai. | Supposé, rare. | Faux à toute coupure. Pas de plafond de durée : une présence longue garde le mouvement à vrai. |
| Le mot de passe de l'API fuit par une URL, un journal ou une erreur. | Risque de conception. | En-tête seulement, et un test qui provoque une erreur réseau puis cherche le secret dans le journal. |
| Les pertes de session qui restent viennent d'autre chose que l'inactivité (Wi-Fi, vérification de firmware). | Supposé : le 06/10, deux coupures sur deux tombaient à l'heure de vérification du firmware de leur caméra. | Exigence 6, puis le test de lecture des heures de vérification (fiche locale du 08/12). |
| Le lever du soleil, qui entre directement par des briques de verre placées en plein champ de cam1, fait déclencher la caméra. Ce mouvement ne fait que réveiller l'analyse HKSV du concentrateur : il ne produit un clip sans personne que si l'enregistrement est réglé sur « tout mouvement », pas sur « personnes, animaux, véhicules » (Djoko, 08/12). | Constaté en partie : les 07/12 et 08/12, la caméra répète « pas de mouvement » toutes les 1,27 s environ, seulement le matin (6 h 41 → 9 h 25 par ciel dégagé, 7 h 29 → 7 h 54 par ciel nuageux, d'après Djoko). Le 07/12 entre 6 h 40 et 7 h 29, 22 débuts de mouvement de la caméra contre 4 pour OpenCV : passages réels ou lumière, non tranché (supposé). | Banc HKSV de la phase 2 : vérifier le réglage d'enregistrement de cam1 dans Maison et regarder s'il reste des clips du matin. Réglages natifs seulement si c'est le cas, à trancher avec Djoko : la sensibilité du détecteur de la caméra (« Motion Detector Sensitivity », `1.1043`, à 60 sur 100, écriture), ou une zone d'activité dans Maison qui exclut les briques de verre (effet sur le déclenchement par Scrypted supposé, à vérifier). |
| Le déploiement de l'extension désactive une autre extension. | Constaté avec l'interphone. | Revérifier les extensions des deux caméras après chaque déploiement, puis redémarrer le plugin HomeKit. |

## Qui fait quoi

- **Fork de go2rtc** : prototype par cette session, dans une copie de travail hors d'iCloud. Le fork vit sous `~/Documents/Dev`, que macOS synchronise avec iCloud : son déménagement se propose à la session pipeline. Cette session pipeline construit et déploie l'image, et ajoute `#motion=1` à la source de cam1.
- **Extension Scrypted** : un dépôt neuf sous `~/Dev`, anonyme dès son premier commit, avec son garde dans `.git/hooks`. Le déploiement suit la procédure de l'interphone : `npx scrypted login` par Djoko, puis `npm run scrypted-deploy`.
- **Proposition amont** à go2rtc : seulement avec l'accord de Djoko, après lecture des règles de contribution du projet.

## Retours arrière, dans l'ordre inverse des phases

1. Phase 3 : réactiver OpenCV sur les caméras, puis désactiver l'extension.
2. Phase 2 : retirer l'extension et réactiver OpenCV sur cam1, puis redémarrer le plugin HomeKit.
3. Phase 1 : retirer `#motion=1` de la source, ou redéployer l'image précédente (session pipeline).

## Feuille de route

- [x] Phase 1 : go2rtc s'abonne au mouvement et le publie (fork, banc sur cam1, stabilité mesurée sur 48 h, signe de vie contre la fermeture des connexions inactives)
- [x] Phase 2 : extension Scrypted go2rtc Motion et banc HKSV sur cam1
- [x] Phase 3 : bascule de cam2, OpenCV coupé sur les deux caméras, charge du NAS mesurée
- [ ] Phase 4 : proposition amont à go2rtc (facultative)

La mesure de 48 h de la phase 1 court pendant le développement de la phase 2. La phase 2 dépend de l'API de la phase 1, et la phase 3 du banc de la phase 2.

## Laissé au constructeur

- Les noms internes et le format exact des messages d'événements.
- Les délais de reconnexion et les niveaux de journal.
- Les tests : une fausse caméra qui envoie `EVENT/1.0`, et des mutations sur l'abonnement, sur l'état inconnu et sur la remise à faux.
