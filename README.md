# AMAN · Last Access

Un jeu d'enquête en cybersécurité à la première personne, jouable dans le navigateur.

Un bureau de recherche abandonné. L'ingénierie sécurité a perdu son responsable : Y. Mansour est introuvable, des enregistrements ont été modifiés et vous disposez d'un accès temporaire. Fouillez la pièce, lisez ce qui a été laissé derrière et examinez les preuves au terminal.

> *« Quelqu'un est entré dans le système avec des identifiants qui n'auraient jamais dû exister. Les preuves sont toujours là. Trouvez-les avant que le dernier accès ne disparaisse. »*

Le jeu lui-même est en anglais.

## Fonctionnalités

- **Exploration en 3D** du Lab 214 : documents, serrures, tiroirs et objets cachés
- **Terminal intégré** avec un système de fichiers simulé en lecture seule et des commandes à compléter
- **Quatre missions** fondées sur de vraies techniques d'investigation
- **Une deuxième époque, 2006**, avec une salle d'archives, des vitrines technologiques et une porte blindée verrouillée par un quiz
- **Disques d'archives** cachés dans les boîtes à preuves
- **Carnet, inventaire et indices progressifs**
- **Sauvegarde automatique** dans votre navigateur

## Missions

| N° | Mission | Ce que vous pratiquez |
|---|---|---|
| 1 | Investigation numérique | Filtrer des journaux, récupérer des fichiers, vérifier des empreintes SHA-256 |
| 2 | Cryptographie | Base64, chiffre de César, phrases secrètes |
| 3 | Analyse réseau | Lire des captures, repérer une exfiltration de données |
| 4 | L'année perdue | Réparer des scripts de surveillance, puis enquêter dans les archives de 2006 |

## Comment jouer

1. Téléchargez `AMAN_Last_Access_v23.html`.
2. Ouvrez-le dans un navigateur sur ordinateur, comme Chrome ou Firefox.
3. Cliquez sur **Begin**.

Il n'y a rien à installer ni à compiler. Une connexion Internet est nécessaire, car le jeu charge [Three.js](https://threejs.org/) r128 depuis cdnjs et sa police depuis Google Fonts.

## Commandes

| Action | Touche |
|---|---|
| Regarder autour | Souris |
| Se déplacer | `Z` `Q` `S` `D` (`W` `A` `S` `D` en QWERTY) |
| Avancer et reculer / tourner | `↑` `↓` / `←` `→` |
| Examiner ou utiliser | Clic ou `E` |
| Choisir un objet de l'inventaire | `1` à `5` |
| Libérer la souris ou fermer un écran | `Échap` |

Les boutons en haut à droite ouvrent le carnet, donnent un indice, activent le plein écran et le son, et mettent le jeu en pause.

**Bloqué ?** Appuyez de nouveau sur **?** pour obtenir un indice plus précis.

## Technologies

- HTML, CSS et JavaScript dans un seul fichier
- Three.js pour la scène 3D
- Textures dessinées sur canvas et sons de synthèse

## Sécurité

Le terminal est une simulation. Il n'accepte qu'un ensemble fixe de commandes, n'exécute jamais de code réel et ne touche ni à votre ordinateur ni à votre réseau. Les personnes, comptes, adresses et incidents sont fictifs.

## État du projet

En cours de développement. La logique du jeu a été vérifiée dans un navigateur sans affichage, avec un substitut du moteur 3D. La scène 3D de la dernière version doit encore être testée visuellement.
