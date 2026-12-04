# Journal de haptool

Version publique et condensée. Le journal détaillé reste chez le propriétaire. Les identifiants (IP, device_id, adresses MAC, numéros de série) sont remplacés par des valeurs de documentation.

## Étape 1 : mise en place

- **Environnement vérifié** : Go installé, go2rtc v1.9.14 lu (`pkg/hap`, `pkg/mdns`).
- **Conception validée** : voie courte, en deux phases, lecture puis écriture. Voir [`CONCEPTION.md`](CONCEPTION.md).
- **Garde-fous du dépôt** : hook pre-commit anti-fuite (clés, URL homekit://, IP privées, MAC réelles) et `.gitignore`.
- **Décision : ni `hap.Client.Dial()` ni mDNS dans le processus**, parce que le pare-feu applicatif de macOS est actif. L'adresse est résolue par `dns-sd`, et la séquence pair-verify est reprise de go2rtc.

## Étape 2 : inventaire

- **Deux `dump` en lecture seule**, l'un après l'autre. go2rtc n'a pas été perturbé : son journal ne montre rien de nouveau, et le flux livre ses paquets avant comme après.
- **Inventaire** : [`inventaire.md`](inventaire.md).
  - Firmware 8.2.64 sur les deux caméras.
  - Réglages HomeKit identiques. Seuls diffèrent les noms, les numéros de série, l'état du Wi-Fi et les adresses MAC.
- **Défaut du firmware** : `GET /characteristics` sert un JSON invalide avec `meta`, `perms` ou `ev`. L'outil ne demande plus que `type=1`.

## Étape 3 : diagnostic du micro

- **Symptôme mesuré** : une caméra n'émet que du silence, des trames Opus de 6 octets, alors que l'autre capte le son.
- **Aucun réglage HomeKit ne distingue les deux caméras** : Mute (`11A`), Volume (`119`), formats audio (`115`), enregistrement (`204`, `226`), firmware.
- **Conclusion du moment** : les causes logicielles visibles en HAP sont exclues, ce qui oriente vers le matériel. Cette conclusion s'est révélée inexacte : voir la mise à jour du 2026-10-07.

## Étape 4 : voyant

- **Phase B** : la commande `set` a été relue par Opus, et ses remarques corrigées avant la première écriture. Il y a désormais une liste blanche limitée à `21D`, `--expect`, et une relecture après toute erreur.
- **Écriture `21D = 1`** (Camera Operating Mode Indicator), avec l'accord explicite du propriétaire.
  - HTTP 204, valeur relue 1, flux de go2rtc intact.
  - Le voyant s'allume en **rouge pulsé**.
- **Pourquoi pulsé.** D'après la documentation de Logitech, le rouge respirant signale une vue en direct. Le rouge fixe signale « diffusion et enregistrement autorisés ». C'est une hypothèse : go2rtc gardant un flux ouvert en permanence, la caméra se croit toujours regardée.
- **Retour à `21D = 0`**, à la demande du propriétaire. HTTP 204, valeur relue 0.

## Étape 6 : compte rendu

- Toutes les étapes sont faites ; la 5 est sans objet.
- Deux relectures sécurité par Opus, une par phase, puis une relecture finale avant publication. Tous les points relevés sont corrigés et testés.
- Les constats qui concernent le pipeline (adresses, coupures de flux) ont été transmis à son responsable.

## Mise à jour du 2026-10-07

- **Micro.** La conclusion « piste matérielle » était inexacte. Le sous-système audio du firmware s'était figé ; un redémarrage électrique l'a rétabli. Aucun réglage HAP n'était en cause. Leçon : redémarrer avant de conclure à une panne matérielle.
- **Audio vers le haut-parleur.** Il est rendu possible par un correctif de go2rtc (AlexxIT/go2rtc#2551), sans écriture HAP : la parole passe par la session de streaming déjà négociée.
- **Horodatage audio.** Corrigé dans go2rtc (AlexxIT/go2rtc#2550). La caméra envoie de l'Opus à 8 kHz, en trames de 20 ms.

## Mise à jour du 2026-10-13 : vision nocturne

- **Night Vision (`11B`) devient inscriptible** à la demande du propriétaire. La liste blanche lie désormais chaque type au service qui le porte : `21D` et `11B`, tous deux dans `21A`. L'ajout a été relu, et vérifié en cassant exprès chaque contrôle pour voir un test échouer.
- **Défaut corrigé au passage** : la caméra renvoie ses booléens sous forme de nombre (`1`), alors que l'outil écrit `true`. La ligne de commande emploie désormais `0` ou `1` ; sans cela, le retour arrière affiché aurait été refusé.
- **Essai de nuit sur une caméra** (`11B` de 1 à 0, puis retour à 1 ; HTTP 204 et relecture conforme à chaque fois, flux de go2rtc intact) :
  - les diodes infrarouges s'éteignent ;
  - l'image reste en noir et blanc dans le noir, et repasse en couleur quand on allume la lumière.
- **Conclusion** : `11B` (« Night Vision LED ») ne commande que l'éclairage infrarouge. Le passage entre couleur et noir et blanc est automatique, réglé par la luminosité, et aucune caractéristique HAP ne le commande.

## Mise à jour du 2026-12-04 : détection de mouvement de la caméra

- **But** : se servir de la détection de mouvement de la caméra, au lieu d'une analyse d'image sur le serveur, pour déclencher les enregistrements HomeKit Secure Video par l'extension HomeKit de Scrypted.
- **Lecture seule** (vérifié, `haptool get cam1 1.41` en boucle) : Motion Detected (`22`, service Motion Sensor `85`, droits `pr,ev`) passe à 1 au passage de quelqu'un, puis revient à 0 une dizaine de secondes après le dernier mouvement.
- **Essai d'abonnement**, jetable et hors dépôt : sur une connexion de contrôle, `PUT /characteristics` avec `ev: true` sur cette seule caractéristique, sans écrire de valeur. L'abonnement disparaît avec la connexion.
  - Vérifié : réponse HTTP 204, puis une notification `EVENT/1.0` à chaque changement, au JSON valide (4 notifications pour les 4 transitions d'un témoin relu toutes les 2 s).
  - Les notifications ne sont pas provoquées par les lectures. Au début d'un mouvement, elles précèdent la valeur lue.
  - Le défaut JSON de `GET /characteristics` avec `ev` ne touche pas l'abonnement.
- **Coupure pendant l'essai** : la caméra a quitté le réseau au bout de 3 min 30. Le journal de go2rtc montre une quinzaine de coupures en 70 h pour chaque caméra, souvent les deux ensemble. Cause non établie : une coupure habituelle, ou la seconde session HAP de l'essai, que le pipeline juge risquée en parallèle de go2rtc. La voie retenue n'ouvre aucune seconde session : l'abonnement passe par celle de go2rtc.
- **Suite** : go2rtc s'abonnera sur sa propre session, et une extension Scrypted exposera le capteur de mouvement. La conception est à venir.
