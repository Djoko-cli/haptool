# Sonnette G4, phase 1 : la sonnette dans Maison et dans Surveillance Station

**Spec :** `docs/superpowers/specs/2026-12-13-sonnette-g4-design.md` (validée le 14/12/2026).
**Méthode :** voie accélérée (Djoko, 14/12/2026) : pas de banc comparatif, vérifications par gestes, relecture après coup.
**Copies de travail :** `.superpowers/wt-sonnette` dans `~/Dev/go2rtc-mouvement` (branche `doorbell/homekit-events`, reportée en avance rapide sur `motion/homekit-events`) et dans `~/Dev/scrypted-go2rtc-motion` (branche `doorbell`, reportée sur `main`).

## Faits vérifiés avant le plan

- Scrypted 0.150.0, `plugins/homekit/src/types/doorbell.ts` (lu le 14/12 par `gh api repos/koush/scrypted/contents/…?ref=v0.150.0`) : le plugin écoute `BinarySensor` sans `denoise`, et sonne quand `device.binaryState` est vrai au moment de l'événement.
- Même tag, `server/src/state.ts` : `setPluginDeviceState` notifie chaque écriture, même identique (`changed` n'est qu'un drapeau) ; une écriture d'une extension qui n'est pas l'implémenteur de l'interface est déroutée (`setPluginDeviceStateFromMixin`). Trois écritures vrai, faux, vrai donnent donc trois événements, lus dans l'ordre : deux sonneries, aucune fusion. Écrire vrai sur vrai sonnerait une seconde fois : l'extension ne le fait jamais.
- Fork : `hap.Client.ListenEvents` ne prend qu'un seul écouteur, appelé une fois. Le mouvement et l'appui partagent donc un seul aiguilleur d'événements.

## Tâches

### Tâche 1 : fork, `#doorbell=1`

- [x] Étape 1 : tests rouges (fausse caméra `EVENT/1.0`) : abonnement à `73` dans `121` sans lecture initiale, appuis 0, 1 et 2, valeurs étrangères ignorées, refus et absence de l'appui en état inconnu, perte de connexion en état inconnu, mouvement et appui sur la même connexion.
- [x] Étape 2 : code : aiguilleur commun, `startDoorbell`, registre et API SSE `GET /api/homekit/doorbell?src=`, journal au niveau info. `/api/homekit/motion` inchangé.
- [x] Étape 3 : suite complète verte, `go vet`, mutations des gardes (pas de lecture initiale, pas de fusion des appuis, état inconnu à la coupure).
- [x] Étape 4 : commit, report en avance rapide sur `motion/homekit-events`, push (garde `pre-push`).

### Tâche 2 : extension go2rtc Motion, `BinarySensor` sur une sonnette

- [x] Étape 1 : tests rouges (hors Scrypted) : `canMixin` d'une sonnette, impulsion d'environ 1 s, appui pendant l'impulsion (faux, environ 100 ms, vrai), appuis rapprochés tous rendus, faux à la coupure sans rejeu, client SSE de `/api/homekit/doorbell` (fausse API go2rtc).
- [x] Étape 2 : code : client d'événements partagé avec le mouvement, `CameraDoorbell`, mixin.
- [x] Étape 3 : tests, `tsc`, mutations (vrai sur vrai, pause retirée, coupure qui laisse vrai).
- [x] Étape 4 : commit, report sur `main`, push (garde `pre-push`).

### Tâche 3 : relecture après coup et passation à la pipeline

- [x] Étape 1 : relecture des deux diffs par un agent neuf (Sonnet, relecture de tâche), aucun constat important, deux mineurs corrigés (`b286caf3`), le troisième laissé (valeur hors 0, 1, 2 que HAP ne définit pas).
- [x] Étape 2 : fiche de passation à la pipeline (nouvelle image du fork, `#doorbell=1` nulle part, vérification 7 sur les Circle View), dans le dossier de notes partagé (`fiche-pipeline-g4-etape-3.md`).
- [x] Étape 3 (Djoko) : go de Djoko à la pipeline pour l'image et la vérification 7 (image `go2rtc:1.9.14-pr2551-doorbell` en production le 15/12 à 11 h 09 ; extension 0.2.0 déployée à 11 h 08, extensions des quatre caméras vérifiées, plugin HomeKit redémarré).

### Tâche 4 : bascule (étapes 4 à 11 de la spec)

- [x] Étape 1 (Djoko) : note des réglages de la sonnette dans Maison et du code HomeKit, puis la G4 quitte Maison (15/12, 11 h 22).
- [x] Étape 2 : appairage (par Djoko, dans l'interface de go2rtc) et flux sans options d'événements, le 15/12 ; vidéo h264 1920×1080, audio AAC-ELD 16 kHz mono (ffprobe de la pipeline).
- [x] Étape 3 : inventaire par une seule lecture de `/api/homekit/accessories` (pipeline, 15/12 à 12 h 52, au lieu d'un `./haptool dump` : les clés restent sur le NAS) : service `121`, `73` en `[pr, ev]` ; haut-parleur `113` ; audio des deux `110` : AAC-ELD seul, 16 kHz mono, pas d'Opus (décodé depuis le JSON).
- [x] Étape 4 : plafond de débit par paliers (pipeline, 15/12) : la G4 plafonne vers 4 Mbit/s ; Djoko retient `#bitrate=2048K` (environ 2,3 Mbit/s) pour le disque ; flux renommé `g4`.
- [x] Étape 5 : critères d'arrêt lus (15/12, pipeline) : abonnement « subscribed » à 13 h 24 ; 10 min de vidéo sans trou (écart max 0,05 s) ; 6 appuis de Djoko, 6 lignes « single press », 6 événements SSE, dont deux à 0,85 s d'écart vus séparément. Options finales posées en même temps (`#bitrate=2048K#motion=1#doorbell=1#keepalive=600`). Constat : sans lecteur de `g4`, pas de session HAP, donc pas d'abonnement.
- [ ] Étape 6 (Djoko) : options `#motion=1#doorbell=1#keepalive=600`, flux `_nvr` et Surveillance Station (pipeline) ; caméra RTSP de type `Doorbell`, extension activée, plugin HomeKit redémarré, sonnette ajoutée à Maison, réglages refaits (Djoko). Déploiement de l'extension après `npx scrypted login`.
  - Fait le 15/12 : options et `g4_nvr` (pipeline) ; caméra RTSP `Doorbell`, prébuffer et extension (Djoko). Surveillance Station reportée (licence, Djoko : « Plus tard »). Démarrage lent de la G4 traité par `#timeout=30` (fork `3f2d1122`, avec l'instrumentation `fca29b23`), gabarit `rtsp_g4` et préchargement de `g4_nvr` (banc de 20 min tenu, 20 h 13-20 h 33).
  - Sonnette dans Maison le 15/12 à 22 h 11 (go2rtc Motion réactivée pour que `canMixin` donne `BinarySensor`, puis HomeKit, mode accessoire). Appui de bout en bout jusqu'à Scrypted constaté à 22 h 18 (impulsion vrai puis faux 1 s plus tard).
  - Correctifs du soir, fork poussé jusqu'à `42d46f12` : `#endsession=1` (`0faab8f6`, sans effet sur la G4, non utilisé), rapports d'émission (`fca29b23`), table des SSRC inconnus et `#stats` (`6b4912bb`), horodatage AAC-ELD recalé sur le temps réel après un silence (`42d46f12`). Configuration (pipeline, accord de Djoko) : vidéo de `g4_nvr` sans ffmpeg avec `#timeout=30`, audio par ffmpeg seul, 720p (`#maxwidth=1280#maxheight=720`). Direct instantané et stable dans Maison (Djoko, 23 h 30).
  - Long banc figé jusqu'au 16/12 au soir (pipeline). Relevé du 16/12 : une seule session HAP de 19 h 50, vidéo sans perte. Le son de `g4_nvr` se perdait chez les lecteurs de longue durée : `#async` horodate à l'arrivée (`-use_wallclock_as_timestamps 1 -async 1`) sans combler les pauses de la G4, donc l'audio prenait du retard sur la vidéo à chaque pause. La G4 a aussi coupé sa piste audio après une dégradation de son lien (14 h 10-14 h 20), sans la rouvrir.
  - Correctif du son (pipeline, accord de Djoko, 17/12 à 11 h 39) : 2e source de `g4_nvr` = `ffmpeg:g4#audio=aac#input=rtsp_g4a#raw=-af aresample=async=1:min_hard_comp=0.1:first_pts=0`, sans `#async`. Banc parallèle avec `g4_nvr_test` : 81,4 s de son sur 120 s pendant les pauses, contre 2,3 s avec `#async`. Une coupure totale de plus de 30 s n'est pas comblée (les producteurs ffmpeg repartent).
  - Constaté les 16 et 17/12 : le lien de la G4 se dégrade de jour, dès 9 h 30-10 h. Piste de Djoko : la chaleur (soleil direct jusqu'à 11 h environ). L'essai au carton est au backlog de Djoko.
- [-] Étape 7 (Djoko) : interphone Opus si l'inventaire le permet. Sans objet : la G4 n'annonce que l'AAC-ELD (étape 3) ; l'interphone passe à la phase 2.
- [ ] Étape 8 (Djoko) : vérifications 1 à 5, après la Tâche 5. Pour la 5, il faut la décision de Djoko sur la licence de Surveillance Station.
- [x] Étape 9 : session Home Assistant prévenue pour le signal Matter (vérification 8), le 15/12 à 23 h 36 ; à lancer quand Djoko le voudra.
- [ ] Étape 10 : case Phase 1 cochée dans la spec. La phase 2 reste : la G4 n'accepte pas l'Opus.

### Tâche 5 : correctifs restants (ajoutée le 17/12)

- [x] Étape 1 : course audio dans le fork (fait le 18/12 : `7e0dcd76`, 7 mutations sur 7 tuées ; le branchement dans `Start()` sera prouvé au banc de l'étape 3, faute de fausse caméra). Quand le lecteur vidéo de `g4_nvr` ouvre seul la session, la piste audio ajoutée après `Start()` n'est pas alimentée. Correctif : l'alimenter, avec le timekeeper choisi selon le codec négocié. Tests d'abord, puis mutation.
- [x] Étape 2 : relecture après coup des commits `3f2d1122` à `42d46f12` et du correctif de l'étape 1, par un agent neuf (Sonnet, 18/12, sur `7f3a763b`, rapport dans `.superpowers/sonnette/relecture-e2.md` du fork). Concurrence jugée saine. Deux constats importants (journal des ouvertures en liste noire ; chien de garde qui bouclerait sur une caméra sans audio) et un mineur (`Start()` qui attendait le délai après un arrêt) corrigés dans `5acf6bc2` et `508bef21`, 7 mutations sur 7 tuées. Branche `motion/homekit-events` en avance rapide jusqu'à `508bef21`, poussée.
- [ ] Étape 3 (Djoko) : nouvelle image du fork (`508bef21`, fiche `fiche-pipeline-g4-tache-5.md` du dossier de notes partagé, avec `#audiowatch=300` et le module `debug`) déployée par la pipeline sur le go de Djoko. Déployée le 18/12 (accord de Djoko : « Oui, déploie la nouvelle image et fais le banc », heure relayée par la pipeline : 12 h 13) ; banc de la pipeline : course audio tenue deux fois (`audio reader: no`, puis `audio reader joined` 70 à 230 ms plus tard, son dans `g4_nvr`) ; fermeture à +60 s absente après le second redémarrage, mais non discriminante (absente aussi au premier, avec l'ancien binaire), témoin à lire dans la ligne `#stats` de la session suivante ; Circle View : sessions et `_nvr` sains, clip HKSV et interphone à vérifier par Djoko. Vérification 7 sur les Circle View. Témoin de la course : session de `g4` ouverte par la vidéo seule, son présent.
- [x] Étape 4 (Djoko) : décision sur la piste audio coupée par la G4. Djoko, 18/12 à 1 h 29 : « Applique le chien de garde. Comme ça, on redémarre une seule fois. » Le chien de garde ferme proprement la session HAP puis la rouvre quand la vidéo arrive sans paquet ni rapport audio depuis N minutes ; N proposé à 5 min, réglable par une option du flux. Codé le 18/12 (`2425e6c4` et suivant, option `#audiowatch=300`, 8 mutations sur 8 tuées). Il part dans la même image que l'étape 1 (cas du 17/12 : audio figé de 15 h 56 à 0 h 36 et G4 absente de Maison).
- [ ] Étape 6 : `g4_nvr` ne doit pas perdre l'image quand sa source audio ne démarre pas (constaté le 17/12 : un nouveau lecteur n'obtenait plus rien, Scrypted et Maison non plus). Le lecteur attend le ffmpeg audio jusqu'au `starttimeout` d'exec (30 s par défaut, impossible à régler sur une source `ffmpeg:`). Les relevés du 18/12 ont réfuté la piste des 30 s : `g4_nvr` n'a rien rendu en 120 s, et un ffmpeg restait branché sur `g4?audio` sans données. Sans pile des goroutines (module `debug` absent), pas de correctif à l'aveugle : journal des ouvertures lentes ou en échec (`51b20904`, `5acf6bc2`), module `debug` et script de pile de la pipeline pour la prochaine occurrence. Le chien de garde supprime le déclencheur connu.
- [ ] Étape 5 : démarrage à froid d'environ 60 s sans vidéo après un redémarrage de go2rtc. Diagnostic d'après les journaux de la pipeline (lecture seule), puis correctif ou constat. Lu le 18/12 : la vidéo arrive en moins d'une seconde, c'est la G4 qui ferme la connexion HAP 60 s après l'ouverture. Piste : go2rtc sortait sans fermer ses sessions, et la G4 purgeait ces sessions fantômes (deux SSRC vidéo inconnus dès +4 s) en fermant aussi la connexion neuve. Correctif `4cda03ea` (fin des sessions à SIGTERM), à prouver au banc de l'étape 3.
