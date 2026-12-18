# Sonnette G4, phase 2 : l'interphone AAC-ELD

> **Exécution :** dans cette session, par le contrôleur lui-même (superpowers:executing-plans, voie accélérée), avec `plans-djoko`, `tests-djoko` et `verification-djoko`. Un agent neuf relit le code avant le banc. Chaque case se coche avec sa ligne de registre (« Tâche T, étape N : … »).

**But :** depuis Maison, Djoko parle à la personne qui est devant la G4 et l'entend, sans régression des Circle View.

**Architecture :**
- Maison envoie la parole en Opus à Scrypted (plugin HomeKit, `FORCE_OPUS`).
- L'extension go2rtc Intercom la réencode selon un réglage par caméra :
  - en Opus, avec le ffmpeg de Scrypted, comme aujourd'hui ;
  - en AAC-ELD 16 kHz mono, avec notre ffmpeg statique.
- Elle l'envoie en RTP au retour `?backchannel=1` du flux go2rtc.
- Le fork offre ce retour en AAC-ELD quand la caméra n'annonce que ce codec et qu'elle a un haut-parleur. Il redécoupe les paquets, une trame par paquet, et les envoie dans la session audio HomeKit de la caméra.

**Technologies :**
- Go 1.27.1, pour le fork de go2rtc 1.9.14 ;
- TypeScript sous Node 24, avec le SDK Scrypted 0.5.59 ;
- ffmpeg 7.1.1 statique, avec `libfdk_aac` 2.0.3 et `libopus` 1.5.2.

**Spec :** `docs/superpowers/specs/2026-12-13-sonnette-g4-design.md`, sections « Interphone AAC-ELD », « Vérifications de fonctionnement » (6 et 7), « Phases » et « Retours arrière ».

**Copies de travail :**
- **Fork** : `~/Dev/go2rtc-mouvement/.superpowers/wt-interphone`, branche `intercom/eld-backchannel`.
  - Elle part de `motion/homekit-events` (`508bef21`, l'image « tache5 » en production).
  - Après le banc, `motion/homekit-events` la rejoint en avance rapide.
- **Extension** : branche `eld` dans `~/Dev/scrypted-go2rtc-intercom`, depuis `main` (`980e6db`).
  - Pas de copie de travail : personne d'autre n'y travaille, et le déploiement part de ce dossier, qui a ses `node_modules`.
  - Après le banc, la branche est reportée sur `main`.

**Espace du plan :** `.superpowers/sdd/2026-12-18-sonnette-g4-phase-2-interphone-aac-eld/` dans haptool, ignoré par git. Il contient :
- le registre `progress.md` ;
- les références de tests ;
- dans `sources/` : les diffs de #2743 et de #1981, et les sources lues de ffmpeg et du plugin HomeKit.

## Faits vérifiés avant le plan (18/12/2026)

| # | Fait | Source |
|---|---|---|
| F1 | La G4 n'annonce que l'AAC-ELD 16 kHz mono, sur ses deux services `110`. Elle a un haut-parleur (`113`). | Inventaire du 15/12 : plan de la phase 1, tâche 4, étape 3. |
| F2 | Le fork offre le retour par défaut (`client.Backchannel = true`). Seul `#backchannel=0` l'ôte : il n'y a rien à ajouter à la source `g4`. | `internal/homekit/homekit.go:152` et `:189`. |
| F3 | Le serveur RTSP de go2rtc n'accepte en retour qu'une liste fixe : Opus, PCM, PCMA, PCMU et AAC, sans ELD. `Codec.Match` compare les noms : un retour `ELD` ne s'apparie jamais à `MPEG4-GENERIC`. La 1.10.0 a la même liste : l'ELD de #2743 vient du transcodeur de #2744, pas de ce chemin. | `internal/rtsp/rtsp.go:189-204`, `pkg/core/codec.go:126`, `sources/rtsp-v1.10.0.go`. |
| F4 | Le SDP de DESCRIBE reprend le codec de cette liste, avec le type de charge 0 et sans `fmtp`. Il écrit l'ELD sous le nom `MPEG4-GENERIC`. L'extension verra donc `a=rtpmap:0 MPEG4-GENERIC/16000/1` et `a=sendonly`, comme elle voit aujourd'hui `a=rtpmap:0 OPUS/48000/2`. | `pkg/rtsp/server.go:138-147`, `pkg/core/media.go` (`MarshalSDP`), `test/session.test.ts:121` de l'extension. |
| F5 | Le muxeur RTP de ffmpeg 7.1.1 regroupe jusqu'à 50 trames AAC par paquet. Il n'envoie le paquet qu'au bout de `max_delay`. Le ffmpeg en ligne de commande règle ce délai par `-muxdelay`, 0,7 s par défaut. Avec `-muxdelay 0`, chaque trame part seule. | `sources/ff-rtpenc.c:275`, `ff-rtpenc_aac.c:43-48`, `ff-ffmpeg_opt.c:130`, `ff-ffmpeg_mux_init.c:3341` (tag n7.1.1). |
| F6 | `aac.RTPDepay` et `aac.RTPPay` comptent 1 024 échantillons par trame (`AUTime`). Une trame AAC-ELD de HomeKit en compte 480. | `pkg/aac/rtp.go`, `pkg/aac/aac.go:18`. |
| F7 | Le plugin HomeKit de Scrypted (1.2.71) donne à l'interphone ces arguments : `-rtsp_transport tcp -acodec libopus -i rtsp://127.0.0.1:<port>`. Le ffmpeg statique doit donc avoir le démuxeur `rtsp`, le protocole `tcp` et le décodeur `libopus`. Le bouton de test a besoin de `lavfi`, `sine` et `volume`. | `sources/hk-camera-streaming.ts:383-390` (tag v0.150.0), `src/ffmpeg.ts` de l'extension. |
| F8 | HAP impose 30 ms par paquet pour l'AAC-ELD à 16 kHz (`RTPTimeAACELD16`). Le fork en demande 20 pour tous les codecs. La G4 envoie déjà une trame de 480 échantillons par paquet. | `pkg/hap/camera/ch115_supported_audio.go`, `pkg/homekit/helpers.go` (`trackToAudio`), `timekeeperELD` (`42d46f12`). |
| F9 | Deux PR amont servent de référence. #2743, essayée sur une G410, envoie une trame par paquet, horodatage +480, à 30 ms. #1981, essayée sur une G4, passe les paquets de ffmpeg tels quels, à 20 ms, avec environ 3 s de retard. | `sources/pr2743.diff`, `sources/pr1981.diff`. |
| F10 | La session SRTP ne lit que les rapports d'émission de la caméra. Elle ignore les rapports de réception, qui diraient si la caméra reçoit notre retour. | `pkg/srtp/session.go` (`ReadRTCP`). |
| F11 | Référence des tests sur `508bef21`, sous `-race` : `pkg/homekit`, `internal/homekit`, `pkg/srtp`, `pkg/rtsp` et `pkg/core` sont verts ; `internal/rtsp` n'a pas de test. `pkg/aac` échoue (`TestConfigToCodec`, `TestADTS`) **de la même façon sur la base `9317deb7`** : c'est un échec amont de plus. L'extension passe 32 tests sur 33, le dernier est sauté faute de `GO2RTC_BIN`, et `tsc --noEmit` rend le code 0. | `reference-fork-508bef21.log`, `reference-extension-980e6db.log`. |
| F12 | `.superpowers` est ignoré dans le fork (`.git/info/exclude`), mais pas dans l'extension. | `git check-ignore -v`. |
| F13 | Après une coupure, `streams.Producer` crée un nouveau client. Il lui rend chaque piste de retour avant `Start`. | `internal/streams/producer.go:225-232`. |

## Inconnus, et où ils se lèvent

- **La G4 décode-t-elle notre flux ?**
  - Le banc le dira : d'abord les bips (E1), puis la vérification 6.
- **La G4 envoie-t-elle des rapports de réception pour le retour ?**
  - L'instrument de la tâche 3 le dira, avec les Circle View pour témoin.
  - Un zéro sur la G4 ne vaudra « rien reçu » que si les Circle View en montrent.
- **Le ffmpeg statique a-t-il tous les composants de F7 ? `-muxdelay 0` donne-t-il une trame par paquet ?**
  - La tâche 1 le contrôle dans le conteneur Scrypted.
- **Quel codec audio les Circle View négocient-elles en réception ?**
  - Tout indique l'Opus : #2550, et le commentaire « as sent by Logitech Circle View » de `backchannel_test.go:16`.
  - La photo avant de la tâche 6 le lit dans leurs lignes `started:`.
  - Si c'était l'AAC-ELD, le passage à 30 ms les toucherait aussi, et la vérification 7 écouterait le son de leurs clips.

## Contraintes globales

Le plan de la phase 1 n'avait pas de section de contraintes. Celles-ci viennent de la spec, du brief du 18/12 et de CLAUDE.md.

- **Version** : le fork reste sur go2rtc 1.9.14. Pas de montée en 1.10, pas de rapprochement de l'amont (Djoko, 18/12).
- **Le chemin Opus des Circle View ne change pas** :
  - aucune ligne modifiée dans `backchannelMedia`, `opusConfig` et `backchannelHandler`, ni dans la branche Opus de `startBackchannel` ;
  - `pkg/homekit/backchannel_test.go` reste inchangé et vert ;
  - dans l'extension, sans réglage, l'encodeur est l'Opus et le ffmpeg est celui de Scrypted.
- **Rien de non libre dans go2rtc ni dans le paquet npm** : le ffmpeg statique (`libfdk_aac`) n'entre dans aucun dépôt ni dans aucun paquet. Le README dit qu'il n'est pas fourni.
- **NAS** :
  - tout geste passe par la session « go2rtc + Scrypted NAS », sur le go de Djoko cité mot pour mot ;
  - cette session-ci ne lit jamais le NAS ;
  - les fiches vont dans `~/Library/Application Support/Claude/side-session-notes/local_c04f09c4-8d45-4478-b797-6837686ba067/`, que la session NAS lit.
- **Une seule session HAP par caméra** : aucun essai `haptool` n'est prévu. S'il en fallait un, Djoko et la session NAS seraient prévenus avant.
- **Anonymat dès le commit** :
  - « Djoko » dans les dépôts ;
  - des valeurs inventées dans les tests et le README (`camera_1`, `127.0.0.1`) ;
  - aucun chemin `/Users/<nom>`, aucune adresse réelle ;
  - garde `pre-push`, jamais `--no-verify`.
- **Pousser** : un commit vérifié est poussé aussitôt. Un commit de tests rouges part avec son code, une fois vert.
- **Textes de l'extension** : ce qu'elle montre (réglages, erreurs) vouvoie ou reste impersonnel. Ses journaux restent en français, comme aujourd'hui.
- **Tests Go** : toujours `-race` et `-timeout`. Ces échecs amont ne comptent pas :
  - `pkg/hap/camera` et `pkg/hap/hds`, qui ne compilent pas ;
  - `pkg/hap/tlv8` (`TestVideoCodecParams`) ;
  - `internal/ffmpeg` (`TestParseArgs*`) ;
  - `internal/streams` (`TestRecursion`, `TestTempate`) ;
  - `pkg/aac` (`TestConfigToCodec`, `TestADTS`).
- **Construction de l'extension** : elle refuse une erreur de type, avec `tsc --noEmit` en barrière de `npm run build` (observation 0336).
- **Déploiement de l'extension** :
  - Djoko fait `npx scrypted login` ;
  - le contrôleur prévient la session NAS, puis lance `npm run scrypted-deploy` depuis le Mac ;
  - ensuite, les extensions des quatre caméras sont revérifiées et le plugin HomeKit redémarré.
- **Heures** : en UTC+4.

## Points de relecture

1. **Circle View après la mise à jour.** Leur stockage n'a pas de clé d'encodeur : elles gardent l'Opus et le ffmpeg de Scrypted, comme avant.
   - Test : `parseEncoder(undefined)` et `parseEncoder('inconnu')` rendent `opus` (tâche 4).
2. **Retour qui rejoint le flux déjà ouvert de la G4.** C'est le cas courant : `g4_nvr` tient la session, avec un lecteur audio ELD. La parole part sur la session en cours.
   - Test : `TestELDBackchannelJoinsRunningStream` (tâche 2).
3. **Plusieurs trames dans un paquet.** Cela arrive avec un ffmpeg sans `-muxdelay 0`, ou avec un autre producteur. Chaque trame doit partir dans son propre paquet, horodatage +480.
   - Test : `TestELDBackchannelHandler` (tâche 2).
4. **Prises de parole hachées** (bouton du micro relâché, silences de l'iPhone). La séquence reste continue, et l'horodatage avance du temps réel écoulé.
   - Test : `TestELDBackchannelHandler` (tâche 2).
5. **Flux relancé pendant une prise de parole** (`#audiowatch`, `#timeout`). Le nouveau client reçoit la piste avant `Start` (F13), et la parole reprend sur la nouvelle session.
   - Test : `TestELDBackchannelTrackBeforeStart` (tâche 2).

---

## Tâches

### Tâche 1 : ffmpeg statique dans Scrypted, contrôlé avant le code

Cette tâche passe en premier, en parallèle du code : elle ne dépend pas du fork. Les gestes sur le NAS reviennent à la session NAS.

- [x] Étape 1 : écrire `capture-rtp-eld.mjs` dans le dossier de notes de la session NAS. C'est un script Node, sans dépendance.
  - Il écoute un port UDP.
  - Pour chaque paquet RTP, il note le type de charge, le marqueur, les écarts de séquence et d'horodatage, le nombre de trames (longueur des en-têtes AU divisée par 16) et leurs tailles. Il finit par un résumé.
  - Essai à blanc sur le Mac, avec le ffmpeg de Homebrew en AAC-LC (`-c:a aac`, 1 024 échantillons par trame) :
    - avec `-muxdelay 0`, attendu : une trame par paquet, écart de 1 024 ;
    - sans, attendu : plusieurs trames par paquet. C'est le témoin : il prouve que l'instrument voit le regroupement.
- [x] Étape 2 : écrire la fiche `fiche-pipeline-g4-phase-2-ffmpeg.md`, dans le même dossier. Elle demande :
  - **Le montage** : copier le binaire dans le dossier de la pile Scrypted, le monter en lecture seule sur `/opt/ffmpeg-fdk` (chemin proposé) et recréer le conteneur.
  - **Les contrôles dans le conteneur** :
    - `-version` : 7.1.1 ;
    - `-encoders` : `libfdk_aac` ;
    - `-decoders` : `libopus` ;
    - `-demuxers` : `rtsp` et `lavfi` ;
    - `-muxers` : `rtp` ;
    - `-protocols` : `tcp`, `udp` et `rtp` ;
    - `-filters` : `sine` et `volume` ;
    - la lecture seule, prouvée.
  - **L'essai de paquets** : la commande AAC-ELD exacte de l'extension (`eldRtpArgs`, tâche 4), avec la tonalité de test, vers `capture-rtp-eld.mjs`.
    - Attendu : environ 66 paquets en 2 s, une trame chacun, écart d'horodatage de 480, type de charge 0.
    - Témoin : la même commande sans `-muxdelay 0`.
  - **Le retour arrière** : retirer le montage.
- [x] Étape 3 : envoyer un message court à la session NAS (`SendMessage`), qui renvoie à la fiche.
- [x] Étape 4 (Djoko) : la session NAS recueille le go de Djoko, puis fait les gestes. Le registre note un verdict par contrôle : tenu, pas tenu ou pas vu.
  - S'il manque un composant, ou si `-muxdelay 0` laisse plusieurs trames par paquet : arrêt, et décision avant la tâche 4.
  - Fait le 18/12 (accord de Djoko relayé par la session NAS : « Oui, monte le ffmpeg et fais les contrôles ») : binaire `/opt/ffmpeg-fdk/ffmpeg` en lecture seule ; C1 à C9 et le témoin tenus ; essai A : 66 paquets d'une trame, écart 480 ; témoin B : 11 trames par paquet.
  - Constat de la session NAS : à 24 kbit/s, libfdk active le LD-SBR sous-échantillonné (`config=F8F0312C00BC00`, `ldSbrPresentFlag=1`), et `-eld_sbr 0` n'y change rien. La table `eldSbrAutoConfigTab` de fdk-aac 2.0.3 coupe le SBR en mono 16 kHz dès 28 kbit/s ; ffmpeg 7.1.1 ne pose le mode SBR que pour `-eld_sbr 1`. Décision du contrôleur (registre) : l'extension part à 32 kbit/s, un ELD simple, et le débit devient un réglage par caméra pour essayer le SBR au banc sans redéployer.

### Tâche 2 : fork, retour audio en AAC-ELD

**Fichiers :**
- À créer : `pkg/homekit/eldback.go`, `pkg/homekit/eldback_test.go` et `internal/rtsp/rtsp_test.go`.
- À modifier :
  - `pkg/homekit/producer.go` : `GetMedias`, `Start`, `startBackchannel`, `AddTrack`, et un nouveau champ `backchannelCodec` ;
  - `pkg/homekit/helpers.go` (`trackToAudio`) et `helpers_test.go` ;
  - `internal/rtsp/rtsp.go` : la liste du retour sort dans une fonction.
- Inchangé, et c'est la preuve : `pkg/homekit/backchannel_test.go`.

**Interfaces produites :**
- **`offerBackchannel(acc *hap.Accessory, codecs []camera.AudioCodecConfiguration) (*core.Media, string)`**
  - Essaie d'abord `backchannelMedia(codecs)` (l'Opus, inchangé), sinon `eldBackchannelMedia(acc, codecs)`.
  - Rend le média et le nom du codec : `core.CodecOpus`, `core.CodecELD` ou `""`.
  - `GetMedias` l'appelle et range le nom dans `c.backchannelCodec`.
- **`eldBackchannelMedia(acc, codecs) *core.Media`**
  - Rend nil si l'accessoire n'a pas de service `113` (haut-parleur) ou pas d'entrée AAC-ELD.
  - Sinon, rend un média `sendonly`, avec un codec `{Name: core.CodecELD, ClockRate: <taux>, Channels: <canaux>}` par taux de l'entrée AAC-ELD. Pour la G4 : `ELD/16000/1`.
- **`eldConfig(codecs) *camera.AudioCodecConfiguration`**
  - Rend une copie de l'entrée AAC-ELD de la caméra, avec 16 kHz en tête s'il est offert. Nil sans AAC-ELD.
  - `Start` la prend quand le retour seul décide du codec, comme il prend `opusConfig`.
- **`rtpTime(codecType, sampleRate byte) uint8`**
  - AAC-ELD : 60 à 8 kHz, 30 à 16 kHz, 20 à 24 kHz (`camera.RTPTimeAACELD8/16/24`).
  - Tous les autres codecs : 20. `audioRTPTime` reste la durée de l'Opus.
- **`startBackchannel`**
  - La branche Opus ne change pas.
  - La branche AAC-ELD s'applique si `c.backchannelCodec == core.CodecELD` et que la session est en AAC-ELD. Mêmes contrôles que l'Opus (taux connu, session ajoutée au serveur), puis `txClockRate` et `txSession`.
- **`AddTrack`**
  - Opus : comme avant.
  - AAC-ELD : accepté seulement si le retour offert est l'AAC-ELD, sinon l'erreur `homekit: unsupported backchannel codec`.
  - Un seul émetteur pour tous les consommateurs. Une piste d'un autre codec que l'émetteur existant est refusée.
- **`(c *Client) eldBackchannelHandler(now func() time.Time, inClockRate uint32) core.HandlerFunc`**
  - **Découpe** chaque paquet MPEG4-GENERIC en mode AAC-hbr (RFC 3640) : longueur des en-têtes AU sur 16 bits, puis des en-têtes AU de 16 bits, dont la taille occupe les 13 premiers.
  - **Envoie** une trame par paquet à la caméra :
    - charge : `00 10`, puis la taille décalée de 3 bits sur 16 bits, puis la trame ;
    - marqueur à 1 sur chaque paquet (RFC 3640) ;
    - séquence continue sur toute la session.
  - **Horodatage** :
    - l'horodatage d'entrée de la trame i vaut celui du paquet plus i × 480 ;
    - une nouvelle prise de parole commence comme pour l'Opus : après un silence de plus de `backchannelSpurtGap`, ou après un saut de plus d'1 s ou en arrière ;
    - à chaque nouvelle prise, le temps réel écoulé s'ajoute à l'horodatage.
  - **Ignore entier** un paquet mal formé :
    - moins de 4 octets ;
    - longueur d'en-têtes nulle, ou qui n'est pas un multiple de 16 bits ;
    - trame qui déborde, ou trame vide.
  - **N'envoie rien** si `inClockRate` diffère de `txClockRate`.
- **`internal/rtsp` : `backchannelConsumerMedia() *core.Media`**, recréée à chaque appel : les neuf codecs d'aujourd'hui, dans le même ordre, puis `{Name: core.CodecELD, ClockRate: 16000, Channels: 1}`.

- [x] Étape 1 : créer la copie `.superpowers/wt-interphone` (branche `intercom/eld-backchannel` depuis `508bef21`), puis relancer la référence dans la copie.
  - Commande : `go test -race -count=1 -timeout 300s ./pkg/homekit/ ./internal/homekit/ ./pkg/srtp/ ./pkg/rtsp/ ./pkg/core/`.
  - Attendu : 5 `ok`.
- [x] Étape 2 : écrire les tests rouges, avec les signatures vides qui les font compiler. Le commit des tests compile seul, et chaque test échoue sans planter.
  - **`TestOfferBackchannel`** :
    - G4 (ELD 16 kHz et `113`) : `[ELD/16000/1]` en `sendonly`, et `"ELD"` ;
    - ELD sans `113` : nil ;
    - Opus, ELD et `113` (le cas des Circle View) : `[OPUS/48000/2]`, et `"OPUS"` ;
    - ELD à 8 et 16 kHz : deux codecs, dans l'ordre de la caméra.
  - **`TestRTPTime` et `TestTrackToAudioRTPTime`** :
    - ELD à 8, 16 et 24 kHz : 60, 30 et 20 ;
    - Opus : 20 ;
    - `trackToAudio(nil, eld16)` : `[30]` ;
    - `trackToAudio(piste Opus, eld16)` : `[20]`.
  - **`TestEldConfig`** : 16 kHz en tête quand la caméra offre 8 et 16 kHz, et sa liste reste intacte ; nil sans AAC-ELD.
  - **`TestStartBackchannelELD`** :
    - un client qui offre l'ELD, avec la session ajoutée et une configuration ELD 16 kHz : `txSession` posé, `txClockRate` à 16 000 ;
    - un client qui offre l'Opus, avec une session ELD : `txSession` reste nil.
  - **`TestELDBackchannelAddTrack`** :
    - une piste ELD sur un client ELD : un émetteur, et toujours un seul avec un deuxième consommateur ;
    - une piste Opus sur un client ELD : erreur ;
    - une piste ELD sur un client Opus, ou sur un client sans offre : erreur.
  - **`TestELDBackchannelHandler`**, avec la fausse caméra SRTP de `backchannel_test.go`.
    - Entrées :
      - deux paquets d'une trame, horodatés 1 000 et 1 480, envoyés à t0 et t0 + 30 ms ;
      - un paquet de deux trames, horodaté 1 960, à t0 + 60 ms ;
      - 2 s de silence ;
      - une reprise, avec des paquets horodatés 5 000 et 5 480.
    - Attendu à la caméra :
      - type 110 et SSRC local ;
      - séquence continue sur les six paquets ;
      - marqueur à 1 partout ;
      - horodatages `0, 480, 960, 1440, 33440, 33920` ;
      - charges : `00 10`, la taille, puis la trame.
    - Une fois le flux arrêté, plus rien n'arrive.
  - **`TestELDBackchannelMalformed`** : aucun de ces cas n'envoie rien à la caméra, et aucun ne fait paniquer :
    - une charge d'un octet ;
    - des en-têtes tronqués ;
    - une longueur d'en-têtes de 0 ou de 8 bits ;
    - une trame qui déborde, ou vide ;
    - une session à 24 kHz pour une piste à 16 kHz.
  - **`TestELDBackchannelJoinsRunningStream`** : une session démarrée par un lecteur audio ELD (le cas de `g4_nvr`), puis `AddTrack` en ELD. Les paquets partent sur cette session.
  - **`TestELDBackchannelTrackBeforeStart`** : `AddTrack`, puis `startBackchannel` (la reprise de F13). Les paquets partent.
  - **`TestBackchannelConsumerMedia`**, dans `internal/rtsp` :
    - l'Opus 48000/2 reste en tête ;
    - un média producteur `sendonly [ELD/16000/1]` s'apparie en ELD, et un `[OPUS/48000/2]` en Opus ;
    - le SDP de DESCRIBE pour la piste ELD contient `a=rtpmap:0 MPEG4-GENERIC/16000/1` et `a=sendonly`.
  - Lancer `go test -count=1 -timeout 120s ./pkg/homekit/ ./internal/rtsp/`.
    - Attendu : FAIL, sans `build failed` ni `panic`.
  - Commit des tests, en local.
- [x] Étape 3 : écrire le code, aux signatures ci-dessus.
- [x] Étape 4 : passer au vert.
  - Relancer la commande de l'étape 1, avec `./internal/rtsp/` en plus. Attendu : 6 `ok`.
  - `go vet ./pkg/homekit/ ./internal/rtsp/` : aucune sortie.
  - `git diff 508bef21 -- pkg/homekit/backchannel_test.go` : vide.
  - Relire `git diff 508bef21 -- pkg/homekit/producer.go` : aucune ligne changée dans `backchannelMedia`, `opusConfig` et `backchannelHandler`, ni dans la branche Opus.
- [x] Étape 5 : lancer les mutations, une par exigence.
  - Script : `.superpowers/interphone/mutations-retour-eld.py`, sur le modèle de `mutations-eld.py`, avec `go test -timeout 60s`. Le travail est commité avant.
  - Les douze mutants :
    - M1 : l'ELD est offert sans haut-parleur ;
    - M2 : l'ELD est offert devant l'Opus ;
    - M3 : 30 ms est remplacé par 20 ;
    - M4 : la branche ELD de `startBackchannel` ne contrôle plus l'offre ;
    - M5 : la taille de l'en-tête AU est mal décalée ;
    - M6 : le marqueur n'est posé qu'en début de prise ;
    - M7 : les trames d'un même paquet partent au même horodatage ;
    - M8 : la reprise n'ajoute pas le temps réel écoulé ;
    - M9 : le contrôle de débordement est retiré ;
    - M10 : l'ELD est retiré de la liste RTSP ;
    - M11 : une piste Opus est acceptée sur un client ELD ;
    - M12 : la séquence repart de zéro à chaque prise.
  - Attendu : les douze mutants tués.
- [x] Étape 6 : commit `homekit: two-way audio in AAC-ELD for cameras without Opus`, puis push (`git push -u fork intercom/eld-backchannel`, garde `pre-push`).

### Tâche 3 : fork, instruments du banc

**Fichiers :**
- `pkg/srtp/session.go` et `session_test.go` ;
- dans `pkg/homekit` : `producer.go` (`OnBackchannel`), un nouveau fichier `backtalk.go` et son test ;
- dans `internal/homekit` : `streamend.go`, `homekit.go` et `streamend_test.go`.

**Interfaces produites :**
- **`srtp.Session`** :
  - `SentRTP atomic.Int64` : les paquets envoyés par `WriteRTP` ;
  - `PeerReports atomic.Int64` : les blocs de rapport de réception de l'autre côté qui portent sur notre SSRC, dans un SR ou un RR ;
  - `PeerHighestSeq` et `PeerLost atomic.Uint32` : les derniers « highest sequence number received » et « cumulative lost ».
  - Comme aujourd'hui, la réponse RR ne part que sur un SR.
- **`homekit.BackchannelReport{Codec *core.Codec; Attached bool; Sent, SessionSent, CameraReports int64; HighestSeq, Lost uint32}`**.
- **`Client.OnBackchannel func(BackchannelReport)`**. Il est appelé à chaque piste de retour acceptée (`Attached`), puis à la fin de chaque prise de parole.
  - La fin d'une prise : `backchannelIdle` sans paquet envoyé. C'est une variable, 6 s par défaut, plus que l'intervalle RTCP de 5 s de la caméra.
  - L'enveloppe qui compte enveloppe le gestionnaire de l'émetteur, sans modifier son corps.
  - `Stop` l'arrête.
- **Journal, niveau info** (les lignes `started:`, de fin et `#stats` d'aujourd'hui ne changent pas) :
  - `[homekit] stream <id>: backchannel ELD/16000 attached` ;
  - `[homekit] stream <id>: backchannel ELD/16000 talk ended: sent <n> packets (session <n>), camera receiver reports <n> (highest seq <n>, lost <n>)`.

- [x] Étape 1 : écrire les tests rouges. Attendu : FAIL.
  - un SR composé avec un bloc sur notre SSRC : compteurs mis à jour ;
  - un RR seul : compteurs mis à jour, aucune réponse ;
  - un bloc sur un autre SSRC : rien ;
  - un RTCP mal formé : rien, aucune panique ;
  - `WriteRTP` compte ses envois ;
  - une prise, puis le silence : un rapport, avec le compte de la prise ;
  - deux prises : deux rapports ;
  - `Stop` pendant une prise : aucun rapport après ;
  - les lignes de journal.
- [x] Étape 2 : écrire le code.
- [x] Étape 3 : passer au vert.
  - La commande de la tâche 2, étape 4, et `go vet`.
  - Quatre mutants, attendus tués :
    - une réponse envoyée sur un RR ;
    - un autre SSRC compté ;
    - des compteurs non rangés ;
    - un rapport après `Stop`.
- [x] Étape 4 : commit `homekit: backchannel talk reports with the camera receiver reports`, puis push.

### Tâche 4 : extension go2rtc Intercom, encodeur par caméra

**Fichiers :**
- À créer :
  - `src/encoder.ts` et `test/encoder.test.ts` ;
  - `test/fake-ffmpeg.mjs`, un exécutable : il répond à `-encoders`, note ses arguments, et envoie quelques paquets RTP vers le `rtp://` de ses arguments.
- À modifier : `src/ffmpeg.ts`, `src/session.ts`, `src/main.ts`, `test/ffmpeg.test.ts`, `test/session.test.ts`, `package.json` et `README.md`.

**Interfaces produites :**
- **`type Encoder = 'opus' | 'aac-eld'`** et **`parseEncoder(value: unknown): Encoder`** : `'AAC-ELD'` ou `'aac-eld'` donnent `'aac-eld'` ; toute autre valeur, `'opus'`.
- **`parseEldBitrate(value: unknown): number`** : un entier de 16 à 64 (kbit/s) est gardé ; toute autre valeur donne 32.
- **`eldRtpArgs(inputArguments: string[], payloadType: number, ssrc: number, port: number): string[]`**
  - En entrée, les mêmes options que `opusRtpArgs`.
  - En sortie : `-vn -sn -dn -acodec libfdk_aac -profile:a aac_eld -ar 16000 -ac 1 -frame_length 480 -flags +global_header -b:a <débit>k -payload_type <pt> -ssrc <ssrc> -muxdelay 0 -f rtp rtp://127.0.0.1:<port>?pkt_size=1200`.
  - Signature : `eldRtpArgs(inputArguments, payloadType, ssrc, port, bitrateKbps)`.
- **`ffmpegHasEncoder(ffmpegPath: string, encoder: string): Promise<boolean>`**
  - Lance `-hide_banner -encoders`, 5 s au plus.
  - Seul un « oui » est gardé en cache, par chemin.
- **`startBackchannel(options)`**, avec `options.encoder` :
  - Opus : la piste `opus`, comme aujourd'hui ;
  - AAC-ELD : la piste `mpeg4-generic` à 16 000 Hz. Sinon, l'erreur `le retour audio ne propose pas l'AAC-ELD 16 kHz (MPEG4-GENERIC/16000) : <codecs proposés>` ;
  - journal : `intercom: canal <c>, PT <pt>, <OPUS|AAC-ELD>, lancement de ffmpeg`.
- **Réglages**, dans le groupe « Interphone go2rtc » :
  - « Encodeur » : `Opus` ou `AAC-ELD`, Opus par défaut ;
  - « ffmpeg AAC-ELD » : un chemin absolu dans le conteneur Scrypted, montré seulement quand l'encodeur est AAC-ELD. Exemple : `/opt/ffmpeg-fdk/ffmpeg`.
  - « Débit AAC-ELD (kbit/s) » : 32 par défaut, de 16 à 64, montré seulement quand l'encodeur est AAC-ELD. Sa description dit qu'en dessous de 28 kbit/s libfdk ajoute le SBR, que certaines caméras ne décodent pas.
- **Au démarrage** :
  - Opus : `getFFmpegPath()` ;
  - AAC-ELD : le chemin réglé. Il est refusé s'il est vide, ou si `ffmpegHasEncoder(chemin, 'libfdk_aac')` répond non ;
  - une cible `udp://` ignore l'encodeur.
- **`package.json`** : version `0.2.0`. `build` et `prepublishOnly` passent d'abord par `tsc --noEmit`.

- [x] Étape 1 : créer la branche `eld` depuis `main`, puis lancer `npm test`. Attendu : 32 verts, 1 sauté.
- [x] Étape 2 : écrire les tests rouges. Attendu : FAIL.
  - `parseEncoder` : valeur absente, `'Opus'`, `'AAC-ELD'` et valeur inconnue ;
  - `eldRtpArgs` : chaque option ci-dessus est présente, les options d'entrée avant celles de sortie, dont `-muxdelay 0`, `-frame_length 480`, `+global_header` et `-b:a 32k` pour 32 ;
  - `parseEldBitrate` : absent ou hors de 16 à 64 → 32 ;
  - `ffmpegHasEncoder`, avec le faux ffmpeg : oui, non, chemin absent ;
  - une session AAC-ELD contre le faux go2rtc, avec `a=rtpmap:0 MPEG4-GENERIC/16000/1` : le PT 0 arrive à ffmpeg, et les paquets sont relayés ;
  - un SDP sans AAC-ELD : refus, avec la liste des codecs proposés ;
  - la session Opus, inchangée.
- [x] Étape 3 : écrire le code.
- [x] Étape 4 : passer au vert.
  - `npm test`.
  - `npm run build` : code 0.
  - Prouver la barrière : une erreur de type posée dans `src/encoder.ts` fait échouer `npm run build`. Elle est retirée ensuite, et `git diff --stat` revient vide.
- [x] Étape 5 : lancer les mutations. Cinq mutants, attendus tués :
  - l'AAC-ELD par défaut ;
  - `-muxdelay 0` retiré ;
  - une piste choisie sans contrôle du taux ;
  - le contrôle de `libfdk_aac` contourné ;
  - un chemin vide accepté.
- [x] Étape 6 : mettre à jour le README, en anglais puis en français, avec le même contenu :
  - le réglage d'encodeur ;
  - le ffmpeg AAC-ELD, non fourni à cause de la licence de `libfdk_aac`, et monté en lecture seule ;
  - les composants nécessaires (F7).
  - Puis commit et push (`git push -u origin eld`, garde `pre-push`).

### Tâche 5 : relecture avant le banc

- [x] Étape 1 : écrire la fiche de relecture, `task-5-fiche.md`, dans l'espace du plan. Les skills `verification-djoko` et `tests-djoko` sont chargées avant.
  - Elle nomme les révisions figées du fork et de l'extension, et joint leurs diffs et les points de relecture.
  - Les contrôles nommés :
    - le chemin Opus : diff vide sur les fonctions Opus ;
    - la concurrence de `txSession`, de l'émetteur et de la minuterie de fin de prise face à `Stop` ;
    - la lecture RTCP sur des paquets composés mal formés ;
    - les réglages des Circle View après la mise à jour.
- [x] Étape 2 : lancer un agent neuf (Opus), avec un plafond d'environ 15 tours.
  - Coût estimé : 1,2 à 1,8 M de jetons, annoncé à Djoko au lancement.
  - Rapport dans `task-5-revue.md`.
- [x] Étape 3 : corriger les constats importants.
  - Le contrôleur les corrige, ou un agent neuf pour une correction bornée.
  - Les correctifs passent aux mutations, puis sont poussés.
  - Les constats mineurs sont notés pour le report.
  - Fait le 18/12 : prêt pour le banc (critique 0, important 1, mineur 6). L'important, un test manquant sur le saut d'horodatage, est fermé dans `57e414b6`, prouvé par un mutant. Mesuré : 2,82 M de jetons pour 1,88 à 2,12 M estimés. Mineurs différés : m1, m4, m5 et m6 au registre ; m2 et m3 dans la fiche du banc.

### Tâche 6 : image du fork, extension et réglages de la G4

- [x] Étape 1 : écrire la fiche `fiche-pipeline-g4-phase-2-image.md`.
  - **L'image** : construite depuis la tête poussée d'`intercom/eld-backchannel`, nom proposé `go2rtc:1.9.14-pr2551-eld`, contrôlée par la ligne `revision=`.
  - **La photo avant** :
    - la dernière ligne `started:` des deux Circle View et de la G4 ;
    - les médias du producteur `g4` dans `/api/streams` ;
    - aucune source avec `#backchannel=0`.
  - **Les attendus après** :
    - le producteur `g4` offre un média `sendonly` ELD/16000 ;
    - les producteurs des Circle View n'offrent toujours que l'Opus.
  - **Le son de la G4** : la ligne `started:` reste en `ELD/16000`, et l'AAC de `g4_nvr` monte.
  - **Le retour arrière** : `go2rtc:1.9.14-pr2551-tache5`.
- [x] Étape 2 (Djoko) : go de Djoko à la session NAS pour l'image. Verdicts au registre.
  - Fait le 18/12 (accord de Djoko relayé par la session NAS : « Oui, déploie l'image eld de go2rtc ») : `revision=57e414b` ; la G4 offre `ELD/16000/1` en `sendonly` ; les Circle View, inchangées, négocient l'Opus à 8 kHz en réception (le passage à 30 ms ne les touche pas) ; le son propre de la G4 passe.
- [x] Étape 3 (Djoko) : déployer l'extension.
  - Prévenir la session NAS.
  - Djoko lance `npx scrypted login <hôte>`.
  - Le contrôleur lance ensuite `npm run build && npm run scrypted-deploy <hôte>` depuis `~/Dev/scrypted-go2rtc-intercom`, sur la branche `eld`.
  - Fait le 18/12 par la session NAS, sur le go de Djoko relayé (« Ok, déploie l'extension d'interphone 0.2.0 »), depuis `16c3e52` : `deployed`, signature de redémarrage connue, plugin rechargé.
- [x] Étape 4 (Djoko) : vérifier les extensions et régler la G4.
  - Revérifier les extensions des quatre caméras.
  - Sur les Circle View, « Encodeur » doit être à Opus.
  - Redémarrer le plugin HomeKit.
  - Sur la G4 :
    - activer go2rtc Intercom ;
    - URL : `rtsp://127.0.0.1:8554/g4?backchannel=1` ;
    - encodeur : AAC-ELD ;
    - ffmpeg : `/opt/ffmpeg-fdk/ffmpeg`.

### Tâche 7 : banc, vérifications 6 et 7

Les instruments sont prêts avant le premier geste. La session NAS suit le journal de go2rtc et la console de go2rtc Intercom dans Scrypted, et relève les compteurs avant chaque passage.

- [x] Étape 1 (Djoko) : E1, les bips. Djoko, seul près de la caméra, appuie sur « Tester le haut-parleur » dans Scrypted. Question en alternatives : trois bips nets, des bips hachés, ou rien.
  - Issues :
    - **bips nets** : on passe à l'étape 2 ;
    - **rien, et les rapports de réception de la G4 montent** : la G4 reçoit sans décoder, c'est le format (temps RTP, débit). Diagnostic avec `debogage-djoko` ;
    - **rien, avec des paquets envoyés mais sans rapport** : on compare au témoin ;
    - **aucun paquet envoyé** : la panne est en amont. On lit les journaux de l'extension et de go2rtc.
  - [x] Passage 1 : le témoin, sur une Circle View. Attendu : les bips, et la ligne `talk ended` avec des rapports de réception de la caméra. Il prouve que l'instrument est sain. Fait le 18/12 vers 16 h 29 (heure relayée par la session NAS) : 646 paquets Opus, 4 rapports de réception, perte 0 ; le son entendu se confirme à l'étape 3.
  - [x] Passage 2 : la G4. Tenu le 18/12 : deux appuis vers 16 h 28 (heures relayées par la session NAS), 132 paquets envoyés, 2 rapports de réception de la G4, perte 0 ; Djoko : « Oui, j'ai entendu les trois bips sur la sonnette ».
- [x] Étape 2 (Djoko) : vérification 6. Djoko parle depuis Maison devant la sonnette, la seconde personne entend et répond, et Djoko l'entend.
  - Questions, dans chaque sens : clair, haché ou rien ? Et le délai ressenti.
  - Tenue le 18/12. Djoko : « tout marche comme prévu », avec « un petit retard d'1 secondes ou légèrement moins ». Journaux : une prise de parole vers 16 h 32 (heure relayée par la session NAS), 568 paquets joués par la G4, 8 rapports de réception, perte 0.
- [x] Étape 3 (Djoko) : vérification 7, et le son propre de la G4.
  - Sur chaque Circle View : un passage donne un clip HKSV, et l'interphone marche.
  - Sur la G4 : un passage donne un clip HKSV avec du son.
  - Tenue le 18/12. Djoko : « Clips présents sur les trois, interphone des Circle View clair », puis « le son du clip de la G4 est normal ».
- [x] Étape 4 : annoncer la fin des bancs, avec ce qui reste au contrôleur.

### Tâche 8 : report et clôture

- [x] Étape 1 : faire avancer `motion/homekit-events` sur la révision du banc, et le `main` de l'extension sur celle de `eld`, en avance rapide. Ces révisions doivent être celles du banc, à l'identique (diff vide). Pousser.
  - Fait le 18/12 : fork `508bef21..57e414b6`, extension `980e6db..16c3e52`, diffs vides avec le banc, poussés.
- [x] Étape 2 (Djoko) : publier `@djoko/scrypted-go2rtc-intercom` 0.2.0 sur npm. Djoko la lance, ou donne son accord pour que le contrôleur la lance.
  - Fait le 18/12 : publiée par le contrôleur depuis `16c3e52`, sur l'accord de Djoko, après sa connexion à npm et sa confirmation sur le site. Paquet contrôlé avant l'envoi : tests du clone de publication (42 tests, 41 réussis, 0 échec, 1 sauté), 4 fichiers, aucun ffmpeg, garde anti-fuite du dépôt sur les 8 fichiers (zip ouvert) : aucun fautif. Registre npm relu : empreinte et intégrité identiques au paquet contrôlé, `latest` = 0.2.0.
  - Décision de Djoko le 18/12 : « Je la publie ». La session npm du Mac a expiré (`E401`) : Djoko se reconnecte, puis le contrôleur lance `npm publish`. Le paquet contient quatre fichiers : `LICENSE`, `README.md`, `dist/plugin.zip` et `package.json`.
- [x] Étape 3 : mettre à jour la spec (constats de la phase 2, case Phase 2 cochée), cocher les cases du plan, contrôler dans Jalons, et mettre à jour la mémoire du projet si besoin.
- [ ] Étape 4 : clôturer, selon la règle 20 de plans-djoko.
  - Décision de Djoko le 18/12 : retirer la copie du fork et garder l'espace du plan. Le retrait se fait après la tâche 9, qui a besoin de la copie.
  - Inventorier l'arbre ignoré des copies, et ranger les outils de banc.
  - Soumettre à Djoko, dans une même question, la suppression de la copie et celle de l'espace du plan. Les faire ensuite, dans un appel à part.
  - Vérifier qu'aucun processus de banc ne tourne encore.
- [ ] Étape 5 : remettre le rapport final à la session qui a lancé celle-ci : ce qui est fait, et ce qui reste (É5 et É6 de la phase 1, vérification 5).

### Tâche 9 : mineurs de la relecture, corrigés sur décision de Djoko

Décision de Djoko le 18/12 : « Les corriger maintenant ». Les trois mineurs que la relecture laissait ouverts (m1, m4, m6) sont corrigés, avec une nouvelle image et l'extension 0.2.1.

**Fichiers :**
- Fork, m1 : `pkg/homekit/eldback.go` et `eldback_test.go`.
- Extension, m4 et m6 : `src/encoder.ts`, `src/main.ts`, `test/encoder.test.ts`, `test/fake-ffmpeg.mjs` et `package.json` (version 0.2.1).

**Interfaces :**
- **m1, `eldBackchannelHandler`** :
  - le silence avant un paquet vaut l'écart d'arrivée moins la durée de ses trames (n × 30 ms), et il ne descend pas sous 0 ;
  - une nouvelle prise commence si ce silence dépasse `backchannelSpurtGap` ;
  - la reprise se fait à `outLast + 480 + silence × taux`.
  - Rien ne change pour une trame par paquet : les horodatages attendus de `TestELDBackchannelHandler` restent les mêmes.
- **m4, `parseBitrateSetting(value: unknown): string | null`** :
  - une valeur vide, nulle ou absente rend `null` : la clé s'efface, et le débit revient à 32 ;
  - un entier de 16 à 64 rend sa chaîne ;
  - toute autre valeur lève l'erreur `Débit attendu de 16 à 64 kbit/s`.
- **m6, `startPlan(target: Target, stored: StoredEncoder, scryptedFfmpeg, hasEncoder): Promise<{ ffmpegPath: string; encoder?: Encoder; eldBitrateKbps?: number }>`** :
  - pour une cible `udp://` : le ffmpeg de Scrypted, sans sonde ni encodeur ;
  - pour une cible `rtsp://` : `resolveEncoder`.
  - `main.ts` s'en sert. La borne de 5 s de la sonde se teste avec un faux ffmpeg qui dort.

- [x] Étape 1 : écrire les tests rouges (fork m1 ; extension m4 et m6), commités en local.
- [x] Étape 2 : écrire le code et passer au vert : 6 `ok` sous `-race` dans le fork, `npm test` et `npm run build` dans l'extension, version 0.2.1.
- [x] Étape 3 : lancer une mutation par correction, chaque journal rangé à côté des campagnes.
- [x] Étape 4 : faire relire les diffs par un agent neuf (Sonnet), coût annoncé au lancement.
  - Fait le 18/12 : prêt pour la production, aucun constat critique ni important. Le test de la borne, qui pouvait échouer à tort sur une machine lente, est corrigé (`99957e8`). Mesuré : 689 K de jetons pour 678 à 806 K estimés.
- [ ] Étape 5 (Djoko) : nouvelle image du fork et extension 0.2.1, par la session NAS sur le go de Djoko. Contre-essai : les bips de la G4 et l'interphone d'une Circle View.
- [ ] Étape 6 : reporter en avance rapide (`motion/homekit-events`, `main`) et pousser ; puis poser la question de la publication de la 0.2.1. Avant l'avance rapide de `main` : monter la racine de `package-lock.json` à la version de `package.json` (arbitrage de la tâche 8, étape 2).

## Retours arrière (phase 2)

1. **Le fork** : redéployer l'image précédente, `go2rtc:1.9.14-pr2551-tache5` (`508bef21`), sans changer la configuration. Le média de retour ELD disparaît.
2. **L'extension** : redéployer la version 0.1.0 (`980e6db`). Les Circle View gardent l'Opus. Sur la G4, l'interphone échoue avec un message, sans effet sur la sonnette.
3. **Le ffmpeg statique** : au besoin, la session NAS retire son montage.
