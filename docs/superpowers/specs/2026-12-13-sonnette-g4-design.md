# Sonnette Aqara G4 par go2rtc et Scrypted : conception

**Statut :** validée par Djoko le 14/12/2026 (« Oui, je valide, commite et pousse », 21 h 13, UTC+4).
**Approche :** A, retenue par Djoko le 13/12/2026 (« A, on garde le même chemin que les Circle View », 22 h 51, UTC+4).
**Taille :** projet, en voie accélérée (Djoko, 14/12/2026 : « Je n'ai pas d'exigence particulière sur ce projet-là, s'agissant de cette sonnette. Donc je te propose qu'on accélère franchement. »). Trois dépôts (le fork de go2rtc, les extensions Scrypted go2rtc Motion et go2rtc Intercom), une bascule de la sonnette hors de Maison, des vérifications de fonctionnement sans banc comparatif.
**Spec sœur :** `2026-12-04-detection-mouvement-design.md` (mouvement et signe de vie des Circle View), dont celle-ci reprend les mécanismes.

## Intention

La G4 est la sonnette secondaire de la maison, sur secteur, à un escalier extérieur. La G410 l'a remplacée à la porte d'entrée. Aujourd'hui, la G4 est appairée directement à Maison. Elle n'a pas de RTSP : sa vidéo ne va nulle part ailleurs que dans Maison, et Home Assistant ne la voit pas.

Djoko veut la faire passer par le même chemin que les Circle View : go2rtc l'appaire, Scrypted la republie dans Maison. Elle doit y revenir **comme une sonnette**, au plus près de l'expérience d'origine. Les quatre usages voulus (Djoko, 13/12, dans cet ordre de priorité) :

1. **la sonnette dans Maison** : appui, notification avec image, carillon des HomePod, HKSV, direct, mouvement ;
2. **l'enregistrement dans Surveillance Station**, jour et nuit ;
3. **l'interphone** : parler à la personne depuis Maison, et l'entendre ;
4. **l'appui visible dans Home Assistant**, par le signal Matter que le hub de la G410 expose (choix de Djoko : « à défaut d'avoir une voie encore plus native »).

Le 21/10, Djoko demandait déjà « zéro compromis » sur ces quatre points (fiche `BRIEF-G4` de la session pipeline).

## Buts, non-buts, anti-buts

- **But** : un appui sur la G4 sonne dans Maison comme une sonnette, et sa vidéo est enregistrée par Surveillance Station.
- **Non-buts** :
  - les réglages propres à Aqara (visages d'Aqara, alarme anti-arrachement, sensibilité), qui restent dans l'app Aqara Home ;
  - le chien de garde de la G4 (backlog de maison-ha) : cette conception lui fournit un signe de décrochage, sans le construire ;
  - la montée de go2rtc en 1.10.
- **Anti-buts**, qui rendraient la solution mauvaise même si elle « marche » :
  - un appui perdu sans que rien ne le signale, ou un appui qui sonne deux fois ;
  - une régression des Circle View : leur mouvement, leur signe de vie ou leur interphone ;
  - une seconde session HAP sur une caméra (règle de la pipeline, invariant 5) ;
  - une clé d'appairage ou un mot de passe hors de son lieu, dans une URL ou un journal ;

## Ce qui est constaté

| Fait | Source |
|---|---|
| La G4 (Aqara SVD-C02, micrologiciel 4.0.6) publie dans Maison : informations, détecteur de mouvement, batterie, flux caméra RTP, micro, haut-parleur, sonnette, flux de données, enregistrement HKSV, mode de fonctionnement de la caméra, deux services Aqara et deux types non décodés (`22A`, `239`). Son carillon n'est pas un accessoire HomeKit à part. | Base de Maison lue par `usages-accessoire.sh` (maison-ha), 13/12. |
| Aucune scène, aucune automatisation et aucun raccourci de Maison n'utilise la G4. | Même outil, 13/12 : « 0 usage(s) en tout ». |
| Home Assistant n'a aucun appareil ni aucune entité pour la G4. Seuls deux suivis réseau de son carillon existent ; rien ne s'en sert, et ils ne dépendent pas de HomeKit. ha-aqara-devices a été essayée puis retirée le 11/12. | Session Home Assistant, 13/12. |
| La G4 n'est ni dans `go2rtc.yaml`, ni dans Scrypted. Le NAS tourne Scrypted 0.150.0 et `@scrypted/homekit` 1.2.71. | Session pipeline, 13/12. |
| Le plugin HomeKit de Scrypted publie un appareil de type `Doorbell` qui porte `BinarySensor` comme une caméra (HKSV et interphone compris) plus un service Doorbell, primaire. **Chaque** événement `BinarySensor` reçu pendant que `binaryState` vaut vrai envoie un `ProgrammableSwitchEvent` `SINGLE_PRESS`. La lecture de l'appui rend toujours `null`, comme l'exige HAP. | `plugins/homekit/src/types/doorbell.ts`, tag v0.150.0, lu le 13/12. |
| Un type d'appareil changé par `setType` (ou par l'interface) est gardé : le fournisseur RTSP ne le réécrit que si le type est encore celui par défaut. | `server/src/runtime.ts` et `plugin-device.ts`, tag v0.150.0, lus le 13/12. |
| L'extension go2rtc Motion accepte déjà les appareils de type `Doorbell` (`canMixin`), et reçoit le type en argument. | `src/interfaces.ts` et `src/main.ts` du dépôt, 13/12. |
| Le producteur HomeKit du fork lit déjà les notifications `EVENT/1.0` de sa connexion, s'abonne à Motion Detected (`#motion=1`) et entretient la connexion (`#keepalive=600`). Chaque notification qui ne vise pas la caractéristique suivie est ignorée. | `pkg/homekit/motion.go`, `keepalive.go`, branche `motion/homekit-events`. |
| Le retour audio du fork (AlexxIT/go2rtc#2551) n'offre la piste d'envoi que si la caméra annonce l'Opus. L'extension go2rtc Intercom encode en Opus. | Fiche `BRIEF-G4`, `src/ffmpeg.ts` de l'extension. |
| Ni le ffmpeg du conteneur Scrypted (celui d'Ubuntu noble, `SCRYPTED_FFMPEG_PATH=/usr/bin/ffmpeg`) ni celui de go2rtc n'ont `libfdk_aac` : aucun des deux n'encode l'AAC-ELD. Le ffmpeg8 de DSM, sur l'hôte et hors conteneur, l'aurait (fiche du 21/10, non relu). | Session pipeline, options de compilation lues dans les bibliothèques, 13/12. |
| Le plugin HomeKit de Scrypted n'offre que l'Opus à Maison pour l'audio (`FORCE_OPUS = true`, constante du code). La voix de Maison arrive donc toujours en Opus à l'extension d'interphone : aucun AAC-ELD d'Apple à recopier tel quel vers la caméra. | `camera-utils.ts`, `camera.ts` et `camera-streaming.ts`, tag v0.150.0, lus le 13/12. |
| Aucun plafond de débit vidéo n'est publié pour la G4. Les tests la donnent en 1080p. | Recherche du 13/12 : fil de la communauté HA, tests de MacRumors et TechRadar. |
| Une seconde session HAP courte (4 s) à côté de go2rtc n'a rien perturbé sur une Circle View. | Session pipeline, 11/12 et 13/12. |

## Ce qui est publié, pas encore vu sur cette G4

Ces lignes restent **supposées** jusqu'à leur lecture sur la G4 de Djoko (inventaire de la phase 1) :

- **La G4 envoie l'appui par abonnement HAP** à un contrôleur qui n'est pas Apple (caractéristique `73` dans le service `121`). Publié : AlexxIT/go2rtc#2149, « Tested with Aqara G4 doorbell — button press events received ». Cette PR ouvre une seconde connexion, ce que cette conception évite.
- **L'audio HomeKit de la G4 est de l'AAC-ELD seulement, sans Opus.** Publié : AlexxIT/go2rtc#1981, essayée sur une G4 ; #2743 l'a constaté sur une G410.
- **La vidéo de la G4 passe par go2rtc jusqu'à Scrypted et HKSV.** Retours d'utilisateurs (fil de la communauté HA sur la G4) ; un ticket fait état d'un écran noir (AlexxIT/go2rtc#1675).
- **Un retour audio AAC-ELD fonctionne** en envoyant, dans le codec de la caméra, des trames de 480 échantillons, à 30 ms par paquet RTP en 16 kHz. Publié : AlexxIT/go2rtc#2743, essayée sur une G410, ouverte (base v1.10.0).

## Approches

- **A, retenue par Djoko le 13/12 : le chemin des Circle View, étendu à la sonnette.** go2rtc appaire la G4, s'abonne à l'appui en plus du mouvement sur la session qu'il tient déjà, et publie les deux par son API. L'extension Scrypted ajoute la sonnette ; Scrypted la publie dans Maison. Le flux `_nvr` sert aussi Surveillance Station. L'interphone passe en AAC-ELD.
  - Atouts : aucune seconde session HAP ; des briques déjà en production ; un appui local de bout en bout ; l'interphone possible.
  - Limites acceptées : le fork grossit encore ; l'interphone reste incertain tant que la G4 n'est pas lue.
- **B, écartée : le pont HomeKit de Home Assistant 2026.12**, qui sait faire HKSV. Il demande la mise à jour de HA, que Djoko a repoussée après la refonte par pièce (décision du 03/12). Il n'a pas d'interphone. La lecture des flux go2rtc par HA a échoué le 31/10 (« Error muxing first keyframe »). Et les Circle View resteraient sur Scrypted : deux chemins à entretenir.
- **Écartées d'office** :
  - la G4 native dans Maison avec go2rtc en second contrôleur : ajouter un contrôleur passe par `/pairings`, avec une clé d'administrateur que seul Apple tient, et haptool ne touche jamais `/pairings` ;
  - la PR #2149 telle quelle : une seconde connexion HAP permanente ;
  - l'appui pour Maison relayé par HA : le cloud d'Aqara et HA seraient sur le chemin critique de la sonnette.

## Conception

```mermaid
flowchart LR
  G[G4] -- "HAP : vidéo, abonnement appui et mouvement, retour audio" --> R[go2rtc, fork]
  R -- "RTSP, flux _nvr" --> S[Scrypted : caméra RTSP, type Doorbell]
  R -- "RTSP, flux _nvr" --> V[Surveillance Station]
  R -- "API : appui et mouvement" --> M[Extension go2rtc Motion]
  M -- "BinarySensor, MotionSensor" --> S
  I[Extension go2rtc Intercom] -- "AAC-ELD, retour audio" --> R
  S -- "plugin HomeKit, sonnette et HKSV" --> H[Maison]
  G -. "voie Aqara" .-> B[Hub de la G410] -. "signal Matter" .-> A[Home Assistant]
```

### go2rtc, dans le fork (`~/Dev/go2rtc-mouvement`, branche `motion/homekit-events`)

- **Activation par source**, comme le mouvement : `#doorbell=1` dans l'URL `homekit://` (choix de Claude). La G4 aura `#motion=1#doorbell=1#keepalive=600`.
- **Abonnement.** Sur la même connexion, dans la même tâche de fond que le mouvement et le signe de vie, le producteur :
  1. cherche l'appui par son type : `73` dans le service `121`, sans numéro figé (choix de Claude : pas de repli sur un interrupteur sans état `89` tant que l'inventaire de la G4 ne le demande pas) ;
  2. s'abonne (`ev: true`) dans la même requête que Motion Detected, ou dans une seconde, au choix du constructeur ;
  3. ne lit pas la valeur initiale : l'appui est un événement seul, sa lecture rend `null`.

  Une caméra sans `73` dans `121`, ou qui refuse l'abonnement : aucun appui n'est suivi, l'API publie l'état « inconnu » et le journal le dit en une ligne d'avertissement, comme pour le mouvement (choix de Claude).
- **Événement, pas état.** Chaque notification de l'appui est un appui : valeur `0` simple, `1` double, `2` long. Le producteur le publie au registre du flux, avec son heure de réception. Aucun état « sonne » ne reste à vrai.
- **API** (choix de Claude) : `GET /api/homekit/doorbell?src=<flux>`, un flux d'événements serveur de même forme que celui du mouvement :
  - à l'ouverture, l'état de l'abonnement (abonné, ou inconnu) ;
  - un message par appui, avec son type et son heure ;
  - un message de vie toutes les 15 s environ ;
  - l'authentification de go2rtc, comme le reste de l'API.

  `/api/homekit/motion` ne change pas : l'extension en production le lit.
- **Journal** : une ligne par abonnement (réussi ou refusé) et une par appui, au niveau info (un appui est rare et précieux à retrouver).

### Interphone AAC-ELD, dans le fork et dans go2rtc Intercom

- **go2rtc** : la piste d'envoi s'offre aussi pour l'AAC-ELD quand la caméra a un haut-parleur (service `113`). Les trames AAC-ELD arrivent par RTSP (`?backchannel=1`), et le producteur les renvoie dans l'horloge et le format de la caméra (trames de 480 échantillons). Le travail de #2743 sert de référence ; il est **porté sur le fork 1.9.14**, sans montée en 1.10 (choix de Claude). Le chemin Opus des Circle View ne change pas.
- **go2rtc Intercom** : l'extension lit le codec annoncé par go2rtc dans la réponse RTSP (elle le lit déjà, `rtsp.ts`) et encode en conséquence : Opus comme aujourd'hui, ou AAC-ELD avec `libfdk_aac` (profil `aac_eld`, 16 kHz, trames de 480). Elle ne propose l'interphone que si son encodeur sait faire le codec demandé, et le dit dans son journal sinon.
- **L'encodeur manque** (constaté le 13/12) : ni Scrypted ni go2rtc n'ont `libfdk_aac`, et Maison parle toujours Opus à Scrypted. Si l'inventaire confirme que la G4 n'accepte que l'AAC-ELD, la phase 2 commence par une décision de Djoko, parmi :
  1. un ffmpeg avec `libfdk_aac`, construit en local pour l'extension (non libre : il ne part jamais dans le paquet npm public, et Djoko l'installe sur le NAS) ;
  2. le ffmpeg8 de DSM, à rendre visible du conteneur Scrypted (fragile : ses bibliothèques sont celles de l'hôte) ;
  3. pas d'interphone sur la G4.
- Si l'inventaire montre que la G4 accepte aussi l'Opus, aucun encodeur n'est à ajouter : le chemin des Circle View suffit.
- **Décisions de Djoko du 18/12/2026** (relayées par la session pipeline) :
  - l'encodeur : voie 1, sous forme d'un ffmpeg statique construit par un Dockerfile, avec `libfdk_aac` et `libopus` ; il vit dans le dossier de la pile Scrypted, est monté en lecture seule et n'est jamais publié. Ses mots : « Oui, part sur notre propre ffmpeg statique par Dockerfile ». La voie 2 (le ffmpeg8 de DSM) est écartée : elle lie le conteneur à un paquet DSM qui peut changer sans prévenir. Mesures faites avant : le ffmpeg8 de DSM encodait bien l'AAC-ELD 16 kHz mono en trames de 480 avec `-frame_length 480`, option indispensable (512 sans elle) ;
  - l'extension : une seule go2rtc Intercom pour les Circle View et la G4, avec un réglage d'encodeur par caméra (Opus par le ffmpeg de Scrypted, ou AAC-ELD par le ffmpeg statique). Ses mots : « je propose d'en garder qu'un seul pour la circle view et la G4, avec juste la mise à jour du plugin qui offre un choix de l'encodeur en fonction de sur quelle caméra on va l'activer dans Scripted. Comme ça, on garde un plugin unifié. » Ce réglage remplace le choix automatique d'après le SDP décrit plus haut ; l'extension vérifie quand même que le SDP du retour propose le codec choisi, et le dit dans son journal sinon.
- **Constaté le 18/12/2026 sur le ffmpeg statique** (banc de la session pipeline, dans `ubuntu:24.04` amd64, binaire monté en lecture seule) :
  - le binaire : ffmpeg et ffprobe 7.1.1, musl, linux/amd64, `libfdk_aac` 2.0.3 et `libopus` 1.5.2. Il est rangé avec son Dockerfile dans le dossier de construction `ffmpeg-fdk` du NAS, hors de tout dépôt ;
  - l'encodage : AAC-ELD 16 kHz mono en trames de 480 ;
  - l'aller-retour RTP passe dans un seul binaire, avec `a=rtpmap:97 MPEG4-GENERIC/16000/1` et `mode=AAC-hbr;sizelength=13;indexlength=3;indexdeltalength=3`, puis un relu audible ;
  - **piège 1** : l'encodage AAC-ELD vers RTP exige `-flags +global_header`. Sans lui, `libfdk_aac` refuse de s'initialiser (« Transport library initialization error ») ;
  - **piège 2** : le décodeur AAC interne de ffmpeg 7.1.1 échoue sur cet ELD 480 (« Internal bug »), même depuis un mp4. Pour relire au banc, il faut `-c:a libfdk_aac` avant `-i`. Que la G4 sache le décoder reste à prouver au banc de la phase 2.
- **Forme du portage, arrêtée à l'écriture du plan de la phase 2 (18/12/2026, choix de Claude dans le cadre laissé au constructeur)** ; faits et sources dans le plan `2026-12-18-sonnette-g4-phase-2-interphone-aac-eld.md` :
  - le serveur RTSP de go2rtc n'acceptait pas l'AAC-ELD en retour (`?backchannel=1`, liste fixe sans ELD, la même en 1.10.0) : le fork l'y ajoute à 16 kHz mono, et l'extension verra `a=rtpmap:0 MPEG4-GENERIC/16000/1` ;
  - le fork n'offre l'AAC-ELD qu'aux caméras sans Opus qui ont un haut-parleur (`113`) ; les Circle View, qui ont l'Opus, gardent leur offre et leur code ;
  - le fork redécoupe les paquets reçus en une trame par paquet (en-tête AU de 16 bits, marqueur à 1, horodatage +480 par trame, continu d'une prise de parole à l'autre). L'extension demande aussi une trame par paquet à ffmpeg (`-muxdelay 0`), qui sinon en regroupe jusqu'à 0,7 s ;
  - le temps RTP de l'AAC-ELD suit HAP : 30 ms à 16 kHz au lieu de 20 ; il touche aussi la réception du son de la G4, revérifiée au banc ;
  - le chemin du ffmpeg statique est un réglage par caméra, comme l'encodeur ;
  - le plugin HomeKit 1.2.71 donne la parole à l'extension par `-rtsp_transport tcp -acodec libopus -i rtsp://127.0.0.1:<port>` : le ffmpeg statique doit lire le RTSP et décoder l'Opus ;
  - un instrument de banc compte les paquets du retour et lit les rapports de réception de la caméra, avec les Circle View pour témoin.
- **Constaté le 18/12/2026 dans le conteneur Scrypted** (tâche 1 du plan de la phase 2, session pipeline) : le ffmpeg statique est monté en lecture seule sur `/opt/ffmpeg-fdk/ffmpeg` et a tous les composants de l'extension ; avec `-muxdelay 0`, une trame AAC-ELD de 480 échantillons par paquet RTP. À 24 kbit/s, libfdk ajoute de lui-même le LD-SBR sous-échantillonné (`config=F8F0312C00BC00`), qu'aucun réglage de ffmpeg ne coupe ; la table d'auto-configuration de fdk-aac 2.0.3 le retire en mono 16 kHz dès 28 kbit/s. L'extension part donc à 32 kbit/s, un AAC-ELD simple (`config=F8F03000`, relu à 32 kbit/s par la session pipeline), avec un réglage de débit par caméra pour essayer le SBR au banc : on ne sait pas encore lequel la G4 décode.
- **Constaté au banc de la phase 2 (18/12/2026)** :
  - la G4 joue l'AAC-ELD simple à 32 kbit/s, une trame de 480 échantillons par paquet, temps RTP de 30 ms : trois bips entendus par Djoko, puis l'échange de voix depuis Maison ;
  - la G4 envoie des rapports de réception RTCP sur notre retour (perte 0) ; les Circle View aussi : l'instrument du fork distingue « pas reçu » de « reçu sans être joué » ;
  - les Circle View négocient l'Opus à 8 kHz en réception : le temps RTP de l'AAC-ELD ne les touche pas ; le son des clips de la G4 reste normal à 30 ms ;
  - retard ressenti de la parole vers la sonnette : environ une seconde ou un peu moins (Djoko), pour environ 3 s publiés par #1981 ;
  - les `SrtpAuthenticationError` du plugin HomeKit de Scrypted, sur le retour de l'iPhone, apparaissent aussi avec les Circle View : elles précèdent la G4.

### Extension Scrypted « go2rtc Motion »

- **Même extension, pas une sœur** (choix de Claude) : elle a déjà le réglage du flux, l'adresse de l'API et ses identifiants, et elle accepte le type `Doorbell`. Une seconde extension doublerait les identifiants et les connexions.
- **`canMixin`** : sur un appareil de type `Doorbell`, l'extension ajoute `BinarySensor` à `MotionSensor` et `Settings`. Sur une caméra, rien ne change.
- **Comportement** :
  - une seconde connexion d'événements par sonnette, vers `/api/homekit/doorbell`, rouverte avec une attente croissante, comme celle du mouvement ;
  - à chaque appui, `binaryState` passe à vrai, puis revient à faux au bout d'environ 1 s (choix de Claude) ;
  - un appui reçu pendant que `binaryState` est encore vrai le fait d'abord repasser à faux, puis à vrai après une courte pause (environ 100 ms, choix de Claude), jamais dans le même tour de boucle : deux appuis réels donnent deux sonneries. Le plugin HomeKit sonne à chaque événement vu à vrai, donc l'extension ne réécrit jamais vrai sur vrai. Le constructeur vérifie dans le code de Scrypted que deux écritures rapprochées ne se fondent pas en une ;
  - `binaryState` est faux dès que la connexion tombe : un appui ne se rejoue jamais au retour de la connexion.
- **Type `Doorbell`** : Djoko le règle une fois sur la caméra RTSP de la G4, dans Scrypted. Si l'interface de Scrypted ne le propose pas, l'extension offre un réglage « Sonnette » qui appelle `setType` (choix laissé au constructeur, après lecture de l'interface).
- **Version et déploiement** : comme pour les Circle View. Djoko fait `npx scrypted login`, la session d'implémentation lance `npm run scrypted-deploy` depuis le Mac après avoir prévenu la pipeline, puis on revérifie les extensions des quatre caméras. Djoko publie la version mineure de `@djoko/scrypted-go2rtc-motion` sur npm après le banc.

### Surveillance Station

- Un flux `<g4>_nvr`, comme les Circle View, avec le gabarit `rtsp_nvr`. L'audio AAC-ELD est transcodé en AAC pour Surveillance Station (`ffmpeg:` de go2rtc) ; la sortie vers Scrypted garde ce que Scrypted accepte. Le détail des flux revient à la session pipeline.
- **Le plafond de débit vidéo de la G4 se mesure** (`#bitrate=`). Rien n'est publié pour elle, et rien ne dit qu'elle s'arrête, comme les Circle View, entre 1920 et 2176 kbit/s. Méthode reprise des Circle View : des paliers au-dessus de 1920 kbit/s (2048, 2500, 3000, 4000…), chacun gardé quelques minutes avec des clients qui abandonnent ; au-delà du plafond, la caméra n'envoie rien, sans erreur visible. Le réglage retenu est le plus haut palier stable, moins une marge.

### Home Assistant

- Voie de Djoko : le signal Matter de l'appui, exposé par le hub de la G410 (« Scene and Signal Sync » de l'app Aqara), lu par l'intégration Matter de HA. **Supposé** : retours d'utilisateurs ; chaque signal se vérifie un par un. La session Home Assistant le porte.
- Secours, seulement si le signal Matter ne se crée pas : l'intégration HA go2rtc_mouvement (en construction) lit `/api/homekit/doorbell`. Ce secours se décide avec Djoko, il n'est pas prévu d'office.
- Gain pour le chien de garde : l'état de l'abonnement dans go2rtc (« inconnu ») donnera enfin à HA un signe de décrochage, si Djoko le veut plus tard.

## Vérifications de fonctionnement

Pas de banc comparatif avec la G4 native, ni de seuil chiffré : décision de Djoko du 14/12/2026 (citée en tête). Chaque point se vérifie par quelques gestes, à l'étape que la phase lui donne.

1. **Un appui sonne dans Maison** : notification avec image sur l'iPhone et carillon des HomePod, une seule fois par appui. Quelques appuis de Djoko, dont deux rapprochés ; journaux de go2rtc et de Scrypted pour situer un manque.
2. **Un passage devant la sonnette laisse un clip HKSV** dans Maison.
3. **Le direct s'ouvre** depuis la notification.
4. **Le mouvement arrive dans Scrypted** : heures des journaux, comme pour les Circle View.
5. **Surveillance Station enregistre la G4** : un enregistrement relu dans Surveillance Station. *Reportée le 18/12/2026 par Djoko : pas de licence pour l'instant. La phase 1 est close sans elle.*
6. **L'interphone marche dans les deux sens** : Djoko parle depuis Maison devant la sonnette, une seconde personne répond. *Tenue le 18/12/2026 (phase 2) : « tout marche comme prévu », retard d'environ une seconde ou un peu moins.*
7. **Les Circle View ne régressent pas** après chaque nouvelle image du fork : un passage donne un clip HKSV, et l'interphone marche, sur chacune. Banc court de la session pipeline. *Tenue le 18/12/2026 avec l'image de la phase 2 et l'extension 0.2.0 : clips présents, interphone clair.*
8. **L'appui arrive dans Home Assistant** : quelques appuis, vus dans l'historique de l'entité Matter.

## Risques

| Risque | État | Mesure ou parade |
|---|---|---|
| La G4 n'envoie pas l'appui par abonnement à go2rtc. | Supposé (publié par #2149 pour une G4, pas vu ici). | Critère d'arrêt de la phase 1 : un appui vu dans le journal de go2rtc avant de continuer, sinon retour au natif. |
| La G4 ferme les connexions HAP muettes, comme les Circle View. | Supposé. | `#keepalive=600` dès le premier jour (sans coût mesuré sur les Circle View). |
| L'audio de la G4 est AAC-ELD seulement. | Supposé (#1981, #2743). | Lu à l'inventaire de la phase 1 ; phase 2 seulement si besoin, le reste vaut sans interphone AAC-ELD. |
| Le portage de l'AAC-ELD casse l'interphone Opus des Circle View. | Risque de conception. | Vérification 7 ; tests du chemin Opus gardés tels quels. |
| La vidéo de la G4 ne passe pas (écran noir, #1675). | Supposé. | Critère d'arrêt de la phase 1 : 10 min de flux sans trou avant la mise en sonnette. |
| La bascule laisse la sonnette muette dans Maison pendant le chantier. | Constaté par construction : la G4 quitte Maison dès l'appairage par go2rtc. | Le code est prêt et essayé avant la bascule ; la bascule se fait d'une traite, retour au natif possible le jour même. |
| La G4 ne revient pas dans Maison en natif lors d'un retour arrière (code d'appairage, réinitialisation par l'app Aqara). | Supposé. | Avant la bascule (phase 1, étape 4), Djoko note où se trouve le code HomeKit de la G4 et la procédure de réinitialisation HomeKit dans Aqara Home. |
| Les réglages de la sonnette dans Maison (carillon des HomePod, notifications, HKSV, accès des autres membres) sont perdus au changement d'identité. | Constaté par construction (nouvel accessoire). | Note de Djoko avant la bascule, réglages refaits après (phase 1, étape 9). |
| Le carillon Aqara ne sonne plus une fois la G4 hors de Maison. | Supposé : il dépend d'Aqara, pas de HomeKit. | Vérifié au premier appui après la bascule. |
| Deux appuis rapprochés se fondent en une sonnerie, ou un appui sonne deux fois. | Risque de conception. | Comportement de l'extension ci-dessus ; tests ; vérification 1. |
| Le signal Matter de l'appui ne se crée pas pour la G4, ou passe par le cloud d'Aqara. | Supposé. | Session Home Assistant, vérifié signal par signal ; secours local à décider avec Djoko. |
| Aucun encodeur AAC-ELD n'est disponible pour l'interphone. | Constaté le 13/12 (Scrypted et go2rtc) ; ne pèse que si la G4 n'accepte pas l'Opus (supposé). | Décision de Djoko au début de la phase 2, parmi les trois voies de la section Interphone. |
| Le transcodage AAC-ELD → AAC pour Surveillance Station charge le NAS. | Supposé. | Sonde de consommation de la pipeline, avant et après l'ajout de la G4 à Surveillance Station. |
| Sans lecteur du flux `g4`, go2rtc n'ouvre pas la session HAP : l'abonnement retombe à « inconnu » et un appui est perdu. | Constaté le 15/12 (étape 8, pipeline). | Décision de Djoko (15/12, 13 h 48, rapportée par la pipeline) : pas de session de contrôle permanente dans go2rtc pour l'instant ; le prébuffer permanent de Scrypted sur `g4_nvr` tient la session, comme pour les Circle View. Une session sans vidéo, à la manière de l'Apple TV, reste une voie non retenue. Mis à jour le 15/12 à 20 h 07 (go de Djoko) : la G4 démarre sa vidéo lentement (6,5 s en moyenne dans Aqara Home, jusqu'à 13 s pour `g4_nvr`) puis tient le flux ; le prébuffer de Scrypted, qui abandonne à 10 s, ne s'accrochait pas. Retenu : `#timeout=30` sur `g4` (fork `3f2d1122`), gabarit ffmpeg `rtsp_g4` à 30 s pour `g4_nvr`, et préchargement permanent de `g4_nvr` dans go2rtc ; banc de 20 min tenu (une seule session HAP, abonnement tenu, prébuffer sans expiration). Architecture confirmée par Djoko le 15/12 à 22 h 34 (« notre objectif converge vers Surveillance Station. Donc, il n'y a pas de choix à faire. ») : flux vidéo continu, et non contrôle permanent avec vidéo à la demande. |
| Une connexion haptool pendant l'inventaire perturbe le flux de go2rtc. | Supposé faible (session courte sans effet, 11/12 et 13/12). | Un seul `dump`, annoncé à Djoko et à la pipeline, avant la mise en service. |
| Le déploiement de l'extension désactive une autre extension. | Constaté avec l'interphone. | Revérifier les extensions des quatre caméras après chaque déploiement, puis redémarrer le plugin HomeKit. |

## Phases

Deux phases seulement (Djoko, 14/12/2026 : « avoir un nombre de phases minimum »). Une seule session d'implémentation les mène, avec une relecture après coup. La phase 2 n'existe que si l'inventaire de la phase 1 montre que la G4 n'accepte pas l'Opus.

### Phase 1 : la sonnette dans Maison et dans Surveillance Station

**Le code, sans matériel, d'abord :**

1. Fork : `#doorbell=1`, abonnement, registre, API `/api/homekit/doorbell`, journal. Tests avec une fausse caméra qui envoie `EVENT/1.0` pour `73`, sur l'abonnement, l'événement seul (pas de lecture initiale) et la perte de connexion.
2. Extension go2rtc Motion : `BinarySensor` sur une sonnette, impulsion, réécriture faux-vrai, faux à la coupure. Tests hors Scrypted, comme aujourd'hui.
3. (pipeline) Nouvelle image du fork, déployée sur le go de Djoko. `#doorbell=1` ne s'active nulle part ; vérification 7 sur les Circle View, par la pipeline. Si son banc court existant ne couvre pas un passage et un échange d'interphone par caméra, l'écrire en fait partie.

**Puis la bascule.** Chaque étape porte son acteur. La session d'implémentation n'a aucun accès au NAS : ses étapes y sont des fiches de passation à la pipeline, qui n'agit que sur le go de Djoko, en citant ses mots.

4. (Djoko) Il note ses réglages de la sonnette dans Maison (carillon des HomePod, notifications, HKSV, accès des autres membres) et où trouver son code HomeKit, puis la G4 quitte Maison.
5. (pipeline) Appairage de la G4 à go2rtc et création de ses flux, sans les options d'événements d'abord.
6. (implémentation, haptool) Inventaire : un seul `./haptool dump`, annoncé à Djoko et à la pipeline. Il donne aussi le codec audio, qui décide de la phase 2.
7. (pipeline) Plafond de débit, par paliers (section Surveillance Station).
8. (pipeline, lu par l'implémentation) **Critères d'arrêt**, avant d'aller plus loin : le service sonnette présent avec `ev` ; 10 min de vidéo sans trou ; puis, avec `#doorbell=1`, un appui vu dans le journal de go2rtc. Un critère manqué : retour au natif, le jour même.
9. (pipeline) Options `#motion=1#doorbell=1#keepalive=600`, flux `_nvr`, caméra dans Surveillance Station ; (Djoko) caméra RTSP dans Scrypted, type `Doorbell`, extension go2rtc Motion activée, plugin HomeKit redémarré, puis ajout de la sonnette à Maison et réglages refaits d'après sa note.
10. Si la G4 accepte l'Opus : (pipeline) `#backchannel` sur la source, (Djoko) go2rtc Intercom activée sur la sonnette, comme sur les Circle View.
11. (Djoko) Vérifications 1 à 5, et 6 si l'étape 10 a eu lieu.

**En parallèle, à tout moment** : (session Home Assistant) le signal Matter de l'appui via le hub de la G410, vérifié signal par signal, vérification 8.

### Phase 2 : l'interphone AAC-ELD, seulement si la G4 n'accepte pas l'Opus

Son plan s'écrit après l'inventaire (choix de Claude) ; ici, seulement le cadre. Décision de Djoko sur l'encodeur (section Interphone), puis portage du retour AAC-ELD dans le fork, encodeur AAC-ELD dans go2rtc Intercom et nouvelle image. Vérifications 6 et 7. Si la G4 accepte l'Opus, la phase se marque sans objet (`- [-]`).

La proposition amont à go2rtc ne fait pas partie de cette feuille de route : elle rejoint la phase 4 de la spec du mouvement (AlexxIT/go2rtc#2734), avec l'accord de Djoko.

## Qui fait quoi

- **Cette session de conception, puis une session d'implémentation** : le fork et les deux extensions (code, tests, relectures), l'interprétation des vérifications.
- **Session pipeline « go2rtc + Scrypted NAS »** : tout ce qui touche le NAS (appairage de go2rtc, `go2rtc.yaml`, images, déploiements, Surveillance Station, journaux, sondes), sur le go de Djoko, en citant ses mots.
- **Session Home Assistant** : le signal Matter, en parallèle de la phase 1.
- **Djoko** : les gestes dans Maison, Scrypted et l'app Aqara, les appuis et les échanges des vérifications, la saisie des identifiants dans Scrypted.

## Retours arrière, dans l'ordre inverse des phases

1. Phase 2 : redéployer l'image précédente du fork et la version précédente de go2rtc Intercom.
2. Phase 1, dans cet ordre : supprimer le signal Matter dans l'app Aqara et l'entité dans HA ; retirer la caméra de Surveillance Station et son flux `_nvr` ; retirer la sonnette de Maison et de Scrypted ; désappairer la G4 de go2rtc (session pipeline), puis (Djoko) la réappairer en natif dans Maison et refaire les réglages de sa note ; enfin, au besoin, redéployer l'image précédente du fork et la version précédente de go2rtc Motion.

## Feuille de route

- [x] Phase 1 : la sonnette dans Maison et dans Surveillance Station (code, bascule, Home Assistant en parallèle)
- [x] Phase 2 : interphone AAC-ELD (la G4 n'accepte pas l'Opus, inventaire du 15/12) ; commence par la décision de Djoko sur l'encodeur

## Laissé au constructeur

- Les noms internes, le format exact des messages de l'API et des journaux.
- Une ou deux requêtes d'abonnement ; les délais de reconnexion.
- Le réglage du type `Doorbell` : interface de Scrypted ou réglage de l'extension, après lecture de l'interface.
- La forme du portage AAC-ELD, avec ces contraintes : fork 1.9.14, chemin Opus inchangé, rien de non libre dans go2rtc.
