<p align="center">
  <img src="logo.svg" width="112" alt="Logo de Swift Explorer">
</p>

<h1 align="center">Swift Explorer</h1>

<p align="center">
  Un explorateur de fichiers pour Windows, pensé d'abord pour la <b>rapidité</b>,<br>
  ensuite pour la <b>beauté</b> et la <b>personnalisation</b>.
</p>

<p align="center">
  <a href="https://github.com/Xenovyrion/Swift-Explorer-releases/releases/latest"><img src="https://img.shields.io/github/v/release/Xenovyrion/Swift-Explorer-releases?label=version&color=7cc4ff" alt="Dernière version"></a>
  <a href="https://github.com/Xenovyrion/Swift-Explorer-releases/releases"><img src="https://img.shields.io/github/downloads/Xenovyrion/Swift-Explorer-releases/total?label=t%C3%A9l%C3%A9chargements&color=3fb6e3" alt="Téléchargements"></a>
  <a href="https://github.com/Xenovyrion/Swift-Explorer-releases/releases/latest"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FXenovyrion%2FSwift-Explorer-releases%2Fbadges%2Fvirustotal.json" alt="Analyse VirusTotal"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?logo=windows11&logoColor=white" alt="Windows 10 et 11">
  <img src="https://img.shields.io/badge/Rust-1.94-b7410e?logo=rust&logoColor=white" alt="Rust 1.94">
  <img src="https://img.shields.io/badge/GPUI-0.2-8c8fff" alt="GPUI 0.2">
  <img src="https://img.shields.io/badge/t%C3%A9l%C3%A9m%C3%A9trie-aucune-2ea44f" alt="Aucune télémétrie">
</p>

<p align="center">
  <a href="https://github.com/Xenovyrion/Swift-Explorer-releases/releases/latest"><b>⬇ Télécharger la dernière version</b></a>
  &nbsp;·&nbsp; <a href="#fonctionnalités">Fonctionnalités</a>
  &nbsp;·&nbsp; <a href="#premiers-pas">Raccourcis</a>
  &nbsp;·&nbsp; <a href="#signaler-un-problème">Signaler un problème</a>
</p>

<p align="center"><img src="assets/demos/01-apercu-general.gif" width="760" alt="Swift Explorer en action : page d'accueil, navigation et aperçu"><br><sub>Swift Explorer en action : page d'accueil, navigation et aperçu</sub></p>

---

## Pourquoi Swift Explorer ?

| | |
|---|---|
| ⚡ **Instantané** | 100 000 fichiers affichés en moins de 10 ms ; listage, tri, miniatures, recherche et copies en arrière-plan : la fenêtre ne gèle jamais. |
| 🪟 **Moderne** | Verre dépoli, onglets et espaces de travail, double volet, aperçu de presque tout sans ouvrir de programme. |
| 🎨 **Personnalisable** | Thèmes, couleurs, polices, fond, raccourcis, barre d'outils ; chaque fonction se désactive. |
| 🧰 **Outillé** | Archives et serveurs SFTP/FTP comme des dossiers, renommage par lot, espace disque, doublons, synchronisation. |
| 🔒 **Respectueux** | Aucune télémétrie, aucun compte ; versions signées, journaux de diagnostic anonymisés. |

<details>
<summary><b>En détail</b></summary>

- **Instantané** : un dossier de 100 000 fichiers affiche ses premières lignes en moins de 10 ms. Le listage, le tri, les miniatures, la recherche et les copies tournent en arrière-plan : la fenêtre ne gèle jamais.
- **Moderne** : fenêtre en verre dépoli, onglets en haut (ou dans la barre latérale), double volet, aperçu de presque tout (photos, PDF, documents Office, code, musique et vidéo) sans ouvrir de programme.
- **Personnalisable** : thèmes, couleurs, polices, fond de fenêtre, raccourcis, barre d'outils, réglages par dossier ; chaque fonctionnalité peut être désactivée.
- **Compatible** : copier-coller et glisser-déposer avec l'Explorateur Windows, menu contextuel de Windows (Ouvrir avec, 7-Zip…), corbeille, Ctrl+Z.
- **Outillé** : archives comme des dossiers, serveurs SFTP et FTP comme des dossiers, renommage par lot, analyse de l'espace disque, doublons, comparaison et synchronisation de dossiers, « Qui utilise ce fichier ? », redimensionnement d'images, texte des images.
- **Respectueux** : aucune télémétrie, aucun compte ; en dehors des serveurs que vous ouvrez, seule la recherche de mises à jour contacte Internet.

</details>

<p align="center"><img src="assets/demos/02-vitesse.gif" width="760" alt="Un dossier de 100 000 fichiers ouvert et parcouru instantanément"><br><sub>Un dossier de 100 000 fichiers ouvert et parcouru instantanément</sub></p>

## Installation

1. Téléchargez **`SwiftExplorer-Setup.exe`** depuis la [dernière version](https://github.com/Xenovyrion/Swift-Explorer-releases/releases/latest).
2. Lancez-le et suivez l'assistant (droits administrateur demandés). Choisissez si Swift Explorer remplace l'Explorateur Windows, active la recherche sur tous les disques et se lance avec Windows.
3. Épinglez-le à la barre des tâches : menu Démarrer → clic droit sur Swift Explorer → **Épingler à la barre des tâches** (Windows ne permet à aucun programme de le faire lui-même ; Réglages → Général → **Ouvrir la liste des applications** y mène aussi). Pour retirer l'Explorateur : clic droit sur son icône → Détacher.
4. Les mises à jour sont ensuite automatiques.

Swift Explorer s'installe dans Program Files, pour tous les comptes de l'ordinateur. Si la version 1.1.0 était installée pour votre compte seulement, l'installateur la remplace.

**Configuration requise** : Windows 10 ou 11, 64 bits. Sur Windows 10, installez la police [Segoe Fluent Icons](https://aka.ms/SegoeFluentIcons) pour afficher les icônes.

> **Avertissement SmartScreen** : l'exécutable n'est pas encore signé par un certificat de développeur, Windows peut donc afficher « Windows a protégé votre ordinateur » au premier lancement. Cliquez sur **Informations complémentaires**, puis **Exécuter quand même**. Vous pouvez vérifier l'authenticité du fichier (voir plus bas).

## Premiers pas

<details open>
<summary><b>Raccourcis essentiels</b> (tous modifiables)</summary>

| Touche | Action |
|---|---|
| Entrée · double-clic | Ouvrir |
| Retour arrière · Alt+← | Dossier précédent |
| Alt+↑ | Dossier parent |
| Ctrl+L | Saisir un chemin (Tab complète) |
| Ctrl+F | Filtrer le dossier (Entrée : chercher aussi dans les sous-dossiers) |
| Ctrl+K | Rechercher sur tous les disques (option de l'installateur ou Réglages → Recherche et index) |
| Ctrl+T · Ctrl+W · Ctrl+Tab | Nouvel onglet · fermer l'onglet · onglet suivant |
| Ctrl+Maj+T · Ctrl+N | Rouvrir l'onglet ou l'espace fermé · nouvelle fenêtre |
| Ctrl+Maj+N · Ctrl+Alt+N | Nouveau dossier · nouveau dossier avec la sélection |
| Ctrl+Alt+Pg. suiv. · Pg. préc. | Espace de travail suivant · précédent |
| Ctrl+1 · Ctrl+2 · Ctrl+3 | Vue détails · grille · colonnes |
| Ctrl+Maj+S (ou Ctrl+\) · Tab | Double volet · passer à l'autre volet |
| Maj+F5 · F6 | Copier · déplacer vers l'autre volet |
| Espace | Aperçu en grand (Quick Look) |
| Alt+P | Afficher / masquer le panneau d'aperçu |
| Ctrl+C · Ctrl+X · Ctrl+V | Copier, couper, coller |
| Ctrl+Maj+V | Coller comme fichier (texte ou image du presse-papiers) |
| F2 | Renommer (plusieurs éléments : renommage par lot) |
| Ctrl+Maj+C · Alt+Entrée | Copier le chemin · Propriétés |
| Suppr · Maj+Suppr | Corbeille · supprimer définitivement |
| Ctrl+A · Ctrl+Maj+A · Ctrl+I | Tout sélectionner · sélectionner par motif (`*.jpg; *.png`) · inverser la sélection |
| Ctrl+Z · Ctrl+Y | Annuler · rétablir (50 opérations, historique dans la palette) |
| Ctrl+H | Afficher les fichiers cachés |
| Ctrl+molette · Ctrl+plus / moins · Ctrl+0 | Zoom : vue détails compacte → confortable, puis vignettes de plus en plus grandes |
| Ctrl+Maj+B | Ajouter au panier |
| Ctrl+Maj+P | Palette de commandes |
| Ctrl+, | Réglages |

</details>

Tous les raccourcis se modifient dans Réglages → Raccourcis clavier.

<p align="center"><img src="assets/demos/22-decouvrir.gif" width="760" alt="Réglages → Découvrir : chaque fonction avec sa mini-démo"><br><sub>Réglages → Découvrir : chaque fonction avec sa mini-démo</sub></p>

Pour ouvrir un serveur, tapez son adresse dans la barre d'adresse (Ctrl+L) : `sftp://utilisateur@serveur`, `ftp://…` ou `ftps://…`.

La recherche ignore la casse et les accents (« ete » trouve « Été ») et tolère les lettres manquantes (« rppor » trouve « rapport ») ; `ext:pdf,docx` limite aux extensions données.

Les copies et déplacements affichent leur progression et peuvent être annulés. Si un fichier du même nom existe, Swift Explorer montre les deux versions et vous laisse choisir : garder les deux, remplacer ou ignorer.

## Fonctionnalités

### Navigation
- **Onglets** en haut de la fenêtre comme dans un navigateur (ou à gauche, au choix), avec un titre personnalisé (double-clic) ; clic du milieu sur un dossier pour l'ouvrir dans un nouvel onglet.
- **Double volet** (Ctrl+Maj+S) : deux dossiers côte à côte, chacun avec son adresse, sa recherche et son historique ; glissez de l'un à l'autre, ou Maj+F5 (copier) et F6 (déplacer) ; l'aperçu suit le volet actif ; la séparation se déplace à la souris.
- **Onglets** réordonnés en les glissant, dupliqués, **épinglés** (en tête, protégés de Ctrl+W), rouverts après fermeture (Ctrl+Maj+T) et au lancement, regroupés en **espaces de travail** nommés et colorés, qu'on **enregistre** pour les rouvrir plus tard (menu, palette ou barre des tâches) ; la fenêtre rouvre à sa place et à sa taille.
- **Fil d'Ariane** cliquable (la flèche › liste les sous-dossiers, on peut y déposer des fichiers) et **saisie de chemin** avec complétion (Tab), `%VAR%`, `~` et `shell:` acceptés.
- **Historique** précédent / suivant, boutons latéraux de la souris compris, liste au clic droit, clic du milieu → nouvel onglet ; en revenant, la sélection et le défilement sont retrouvés ; Alt+↑ remonte au parent et resélectionne le dossier quitté.
- **Barre latérale** redimensionnable, sections repliables d'un clic sur leur titre : favoris (glissez-y un dossier pour l'épingler), éléments récents, recherches enregistrées, serveurs, lecteurs avec jauge d'espace libre, réseau, et **arborescence des dossiers** qui suit le dossier ouvert.
- **Navigation synchronisée** du double volet (bouton en forme de maillon) : l'autre volet entre dans les mêmes sous-dossiers et remonte avec le premier.

<p align="center"><img src="assets/demos/06-onglets-espaces.gif" width="760" alt="Onglets, onglets épinglés et espaces de travail enregistrés"><br><sub>Onglets, onglets épinglés et espaces de travail enregistrés</sub></p>

<details><summary>Plus de démos</summary>

<p align="center"><img src="assets/demos/05-palette.gif" width="760" alt="Palette de commandes (Ctrl+Maj+P)"><br><sub>Palette de commandes (Ctrl+Maj+P)</sub></p>

</details>
<!-- demo: 21-onglet-detache.gif | Un onglet glissé hors de la fenêtre devient une nouvelle fenêtre -->

### Affichage
- **Trois vues** : détails, grille de vignettes et colonnes à la macOS ; Ctrl+molette zoome de la vue détails jusqu'aux grandes vignettes, comme dans l'Explorateur.
- **Colonnes** triables et redimensionnables (Modifié, Créé, Type, Taille) ; **regroupement** par type, date ou taille.
- **Taille des dossiers**, calculée en arrière-plan et comptée dans la taille de la sélection.
- **Miniatures** des images, vidéos et documents (au choix : aucune, images et vidéos, tous les types), chargées seulement pour ce qui est à l'écran ; textures et images HDR (TGA, DDS, EXR, HDR) comprises.
- **Réglages par dossier** : chaque dossier retient sa vue et son tri, et peut avoir sa propre couleur d'accent.
- Densité des lignes (compacte, standard, confortable), fichiers cachés (Ctrl+H), éléments coupés grisés jusqu'au collage.

<p align="center"><img src="assets/demos/09-zoom.gif" width="760" alt="Ctrl+molette (ou Ctrl+plus / moins) : des grandes vignettes à la vue détails compacte"><br><sub>Ctrl+molette (ou Ctrl+plus / moins) : des grandes vignettes à la vue détails compacte</sub></p>

<details><summary>Plus de démos</summary>

<p align="center"><img src="assets/demos/10-colonnes-lasso.gif" width="760" alt="Vue colonnes et sélection au lasso"><br><sub>Vue colonnes et sélection au lasso</sub></p>

</details>

### Recherche
- **Filtre instantané** du dossier (Ctrl+F, ou tapez simplement des lettres) ; Entrée cherche aussi dans les sous-dossiers.
- **Recherche sur tous les disques** (Ctrl+K) : un service Windows indexe les noms de fichiers des disques NTFS et répond pendant la frappe ; chacun ne voit que ce qu'il a le droit d'ouvrir.
- Casse et accents ignorés (« ete » trouve « Été »), lettres manquantes tolérées (« rppor » trouve « rapport »), `ext:pdf,docx` pour filtrer par extension.
- **Recherche avancée** : `type:image`, `taille:>10mo`, `modifié:semaine`, `tag:rouge`, `-mot` pour exclure, `"deux mots"` pour une phrase exacte ; **recherches enregistrées** dans la barre latérale.
- **Dans le contenu** : `contient:facture` lit le texte des fichiers, y compris Word, Excel, PowerPoint, OpenDocument et PDF.

<p align="center"><img src="assets/demos/04-filtre.gif" width="760" alt="Filtrer le dossier en tapant"><br><sub>Filtrer le dossier en tapant</sub></p>
<!-- demo: 03-recherche.gif | Recherche sur tous les disques (Ctrl+K), résultats pendant la frappe -->

### Aperçu
- **Panneau d'aperçu** à droite (Alt+P) et **aperçu en grand** (Espace, ← → pour passer au voisin) :
  - images (SVG compris), vidéos avec leur miniature ;
  - **PDF** : première page dans le panneau, toutes les pages dans l'aperçu en grand ;
  - **Word, Excel, PowerPoint, Outlook…** montrés par le programme qui les gère, comme dans l'Explorateur Windows ;
  - **Markdown** mis en forme, **code coloré** (Rust, Python, JavaScript, C#, PowerShell, JSON, TOML, YAML…), texte ;
  - **lecture audio et vidéo** (MP3, FLAC, WAV, AAC, MP4, MOV, MKV…) avec barre de progression ;
  - **texte d'une image** lu par la reconnaissance de caractères de Windows, prêt à copier ;
  - contenu d'un fichier situé dans une archive.
- **Métadonnées** : dimensions, appareil photo et réglages de prise de vue, durée, artiste, album, auteur, nombre de pages ; mots-clés, modifiables directement dans l'aperçu.

<p align="center"><img src="assets/demos/11-apercu-grand.gif" width="760" alt="Aperçu en grand (Espace), flèches pour passer d'une photo à l'autre"><br><sub>Aperçu en grand (Espace), flèches pour passer d'une photo à l'autre</sub></p>

<details><summary>Plus de démos</summary>

<p align="center"><img src="assets/demos/12-metadonnees.gif" width="760" alt="Volet d'aperçu : métadonnées et mots-clés modifiables"><br><sub>Volet d'aperçu : métadonnées et mots-clés modifiables</sub></p>

</details>
<!-- demo: 13-survol.gif | Aperçu au survol en vue détails -->

### Fichiers
- **Verrouiller** un fichier ou un dossier : Swift Explorer refuse de le supprimer, de le déplacer ou de le renommer par erreur.
- Copier, couper, coller, **glisser-déposer** (y compris avec l'Explorateur Windows et le bureau), sélection au **lasso** ; pendant un glisser, un dossier ou un onglet survolé s'ouvre et la liste défile près de son bord ; Alt en lâchant propose déplacer, copier, créer des raccourcis ou des liens symboliques ; **Copier vers… / Déplacer vers…** vers un dossier récent, un favori, un onglet ouvert ou l'autre volet.
- **Panier** : rassemblez des fichiers de plusieurs dossiers, puis copiez-les ou déplacez-les d'un coup.
- **Icônes personnalisées** (votre dossier d'images), **barre latérale réordonnable**, favoris de Windows retirables.
- **Page d'accueil** (favoris, disques, fichiers récents en vignettes), **onglets détachables** en nouvelle fenêtre, **aperçu au survol** des images et vidéos, **liste de raccourcis** et notifications Windows dans la barre des tâches.
- Copies et déplacements en arrière-plan, avec progression (aussi sur le bouton de la barre des tâches) et annulation ; en cas de conflit, les deux versions sont comparées et vous choisissez (garder les deux, remplacer, ignorer).
- Corbeille, suppression définitive (Maj+Suppr), **annuler sur 50 niveaux** (Ctrl+Z), rétablir (Ctrl+Y) et historique des opérations.
- **Dossiers surveillés** : ce qu'un autre programme crée, renomme ou supprime apparaît aussitôt, sans perdre la sélection.
- **Étiquettes de couleur** rangées avec le fichier (disques NTFS), posées au clavier (Alt+1 à Alt+7), visibles dans les résultats de recherche, et filtre par étiquette ; **sélection par motif** (Ctrl+Maj+A, `*.jpg; *.png`) et inversion (Ctrl+I).
- Opération refusée faute de droits : relancée en administrateur d'un clic. Fichier ouvert dans un autre programme : le message nomme ce programme (« ouvert dans Microsoft Word ») et propose de le fermer puis de réessayer.
- Renommer (F2, ou clic lent sur le nom) ; **renommage par lot** : modèle numéroté, date de prise de vue des photos, nom du dossier, rechercher / remplacer (expressions régulières comprises), casse, numérotation par dossier, aperçu des nouveaux noms, annulable.
- **Nouveau** : dossier, document texte, fichier au nom libre (`notes.md`, `.gitignore`), les types de vos programmes comme dans l'Explorateur (Word, Excel, PowerPoint, dossier compressé…), et vos propres **modèles** (fichiers ou arborescences complètes déposés dans le dossier des modèles).
- **Coller comme fichier** (Ctrl+Maj+V) : le texte ou l'image du presse-papiers (une capture d'écran par exemple) devient un fichier.
- Copier le chemin (Ctrl+Maj+C, ou entre guillemets, `file://`, `\\?\`…), Propriétés de Windows (Alt+Entrée), ouvrir un Terminal, **VS Code** (ou Cursor, Windsurf, VSCodium) ou l'Explorateur Windows ici.
- **Partager** : la feuille de partage de Windows (courriel, Teams, Partage de proximité…).
- **Glisser vers d'autres programmes** : bureau, Explorateur, courriel, éditeur.

<p align="center"><img src="assets/demos/07-double-volet.gif" width="760" alt="Double volet : copier vers l'autre volet (Maj+F5)"><br><sub>Double volet : copier vers l'autre volet (Maj+F5)</sub></p>
<!-- demo: 08-panier.gif | Panier : rassembler des fichiers de plusieurs dossiers -->
<!-- demo: 14-etiquettes.gif | Étiquettes de couleur au clavier et recherche par étiquette -->
<!-- demo: 16-renommage.gif | Renommage par lot, puis Ctrl+Z -->

### Archives
- **.zip, .7z, .rar, .tar, .tar.gz, .cab** et archives découpées s'ouvrent comme des dossiers, avec aperçu, tri et filtre.
- Extraction par glisser-déposer, Ctrl+C ou au clic droit, comme 7-Zip : « Extraire ici », « Extraire dans « nom » », « Extraire vers… » ; archives en plusieurs parties (`.part1.rar`, `.7z.001`) et protégées par mot de passe.
- Les .zip (et les .7z et .tar avec [7-Zip](https://7-zip.org)) se **modifient comme des dossiers** : ajouter, renommer, supprimer.
- **Compresser** : format (.zip, .7z, .tar, .tar.gz), niveau, mot de passe (AES-256), noms chiffrés (.7z), découpage en volumes.

<p align="center"><img src="assets/demos/15-archives.gif" width="760" alt="Une archive .zip ouverte comme un dossier"><br><sub>Une archive .zip ouverte comme un dossier</sub></p>

### Serveurs
- **SFTP, FTP et FTPS** : tapez `sftp://utilisateur@serveur/dossier` (ou `ftp://`, `ftps://`) dans la barre d'adresse et le serveur se parcourt comme un dossier : ouvrir, copier, coller, glisser-déposer, renommer, supprimer, avec la file de copie.
- **Section « Serveurs »** dans la barre latérale : serveurs récents et épinglés, hôtes de `~/.ssh/config`, sites de **FileZilla** et **WinSCP** repris d'office ; clic droit → **Envoyer vers** un serveur.
- Sécurité : clés SSH, agent SSH de Windows et Pageant ; empreinte du serveur à confirmer à la première connexion ; mots de passe retenus seulement sur demande, chiffrés dans le Gestionnaire d'identification de Windows ; avertissement quand un serveur FTP ne chiffre pas la connexion.

<!-- demo: 20-sftp.gif | Un serveur SFTP parcouru comme un dossier -->

### Outils
- **Qui utilise ce fichier ?** : les programmes qui gardent un fichier ou un dossier ouvert, avec « Fermer le programme » (il peut proposer d'enregistrer) ou « Forcer l'arrêt ».
- **Redimensionner des images** : petite, moyenne, grande, 4K ou taille libre ; JPEG, PNG ou format d'origine ; copies à côté ou remplacement ; photos redressées.
- **Copier le texte d'une image** (reconnaissance de caractères de Windows).
- **Analyser l'espace** : taille de chaque dossier en barres ou en **carte**, plus gros fichiers ; un disque entier en une à deux secondes grâce à la table des fichiers NTFS.
- **Doublons** : groupes de fichiers identiques (contenu vérifié), « Sélectionner les copies ».
- **Comparer et synchroniser deux dossiers** (sens au choix, miroir, contenu), **comparer deux fichiers** octet par octet.
- **Empreintes** SHA-256, SHA-1, MD5, SHA-512, CRC32, vérification d'une empreinte collée, fichier `.sha256` compatible avec `sha256sum`.

### Personnalisation
- **Style Windows 11** : couleurs, icônes et volet de navigation de l'Explorateur, en un clic, clair ou sombre selon Windows.
- **Thèmes** : Crépuscule (par défaut), Atelier, Studio, Papier, Windows clair, Windows sombre et Contraste élevé ; thèmes en fichiers texte, appliqués dans la seconde à chaque enregistrement.
- **Apparence** par-dessus le thème : couleur d'accent, polices, taille du texte, arrondis, opacité des panneaux ; **fond de fenêtre** en verre dépoli, dégradé, image de votre choix ou fond d'écran de Windows, flou réglable, et une image propre à chaque dossier si vous le souhaitez.
- **Raccourcis clavier** tous modifiables, y compris à deux touches (Ctrl+K puis Ctrl+T) ; **palette de commandes** (Ctrl+Maj+P).
- **Barre d'outils** personnalisable : ajouter, ordonner, retirer les boutons.
- **Menu du clic droit** de Swift Explorer, rapide et clair ; le menu complet de Windows (Ouvrir avec, Envoyer vers, 7-Zip…) reste à un clic, ou Maj+clic droit.
- **Fonctionnalités activables une à une** (Réglages → Fonctions), rangées par catégorie et expliquées :
  - *Navigation et onglets* : double volet, onglets rouverts au lancement, archives comme des dossiers, éléments récents, état Git ;
  - *Affichage* : extensions des noms, animations, notifications, taille des dossiers ;
  - *Sélection et saisie* : cases à cocher, lasso, renommer d'un clic ;
  - et des pages dédiées : *Recherche et index*, *Aperçu* (miniatures, aperçu en grand ou au survol), *Réseau*, *Avancé* ;
  - *Glisser-déposer* : ouverture au survol, menu Alt au dépôt, glisser vers d'autres programmes.
- **Modules** : des commandes supplémentaires ajoutées au clic droit par de simples fichiers texte, rangées au besoin dans un sous-menu, avec leur raccourci clavier si vous le souhaitez ; un module n'est actif qu'une fois activé par vous.
- **Vos logiciels dans le clic droit** : les commandes de Git Bash, 7-Zip, Visual Studio, Dropbox… sont détectées toutes seules et réunies dans un sous-menu « Applications » ; chacun se masque dans les réglages, et une extension qui plante ne ferme pas Swift Explorer.
- **Menu du clic droit à votre goût** : masquez les entrées dont vous ne vous servez pas et changez leur ordre (Réglages → Disposition).

<p align="center"><img src="assets/demos/17-personnalisation.gif" width="760" alt="Thèmes changés en direct"><br><sub>Thèmes changés en direct</sub></p>
<!-- demo: 18-par-dossier.gif | Image de fond et couleur propres à un dossier -->

### Intégration à Windows
- **Explorateur par défaut** (option) : dossiers, lecteurs et Win+E s'ouvrent dans Swift Explorer.
- **Toujours prêt** : reste en mémoire après la dernière fenêtre pour que la suivante s'ouvre instantanément ; icône dans la zone de notification ; lancement avec Windows en option.
- **Réseau** : connecter un lecteur réseau, parcourir les partages d'un serveur (`\\serveur`).
- **OneDrive, Dropbox, iCloud** : état de chaque fichier (en ligne, sur l'appareil, toujours conservé), « Toujours conserver » et « Libérer de l'espace ».
- **Git** : branche dans le fil d'Ariane, état des fichiers modifiés.
- **Lecteurs** : éjecter une clé ou un disque, monter une image ISO ou VHD.
- **Mises à jour automatiques** et signées ; **Nouveautés** dans les réglages.

<p align="center"><img src="assets/demos/19-git.gif" width="760" alt="État Git : branche et fichiers modifiés"><br><sub>État Git : branche et fichiers modifiés</sub></p>
<!-- demo: 23-windows.gif | Win+E, liste de raccourcis et progression dans la barre des tâches -->

## Remplacer l'Explorateur Windows

Option de l'installateur, ou Réglages → Général → **Explorateur par défaut**. Les dossiers, les lecteurs et Win+E s'ouvrent alors dans Swift Explorer, pour votre compte uniquement. Sur les versions de Windows 11 qui ignorent ce réglage pour Win+E, Swift Explorer intercepte lui-même le raccourci tant qu'il est prêt en arrière-plan. Restent à l'Explorateur Windows : son icône dans la barre des tâches (épinglez Swift Explorer à la place), « Afficher dans le dossier » des autres programmes, la Corbeille, Ce PC et le Panneau de configuration. Désactivez le même réglage pour revenir en arrière ; la désinstallation le fait aussi.

## Toujours prêt

Après la fermeture de sa dernière fenêtre, Swift Explorer reste en mémoire (environ 40 Mo) pour que la fenêtre suivante s'ouvre instantanément. Une icône dans la zone de notification le signale : clic pour ouvrir une fenêtre, clic droit → **Quitter Swift Explorer** pour l'arrêter. Le réglage **Rester prêt en arrière-plan** désactive ce comportement ; **Lancer avec Windows** le démarre dès l'ouverture de session.

## Mises à jour

Le service Swift Explorer, installé avec le programme, vérifie toutes les 6 heures environ si une nouvelle version est publiée ici, puis télécharge son installateur et le lance, sans rien vous demander : Swift Explorer se ferme quelques secondes (vos onglets sont enregistrés), se met à jour, puis se rouvre tout seul, avec ses fenêtres s'il en avait d'ouvertes. Désactivable dans Réglages → Mises à jour (droits administrateur demandés).

Pour l'avoir tout de suite : Réglages → Mises à jour → **Rechercher une mise à jour**, puis **Installer** (Windows demande l'autorisation).

Chaque version est **signée** : une mise à jour dont la signature ne correspond pas est rejetée. Aucune autre donnée n'est envoyée : pas de télémétrie, pas de compte.

### Vérifier un téléchargement

Chaque version contient `SwiftExplorer-Setup.exe.minisig`. Avec [minisign](https://jedisct1.github.io/minisign/) :

```powershell
minisign -Vm SwiftExplorer-Setup.exe -P RWS13hkkjm7Z1vNTLqpTodIbgbYLUKCGqJosuX+cFYa2AgEVQSy9VoMg
```

Le message « Signature and comment signature verified » et le commentaire `swift-explorer x.y.z` confirment que le fichier est authentique et de quelle version il s'agit.

## Désinstaller

**Paramètres de Windows → Applications → Applications installées → Swift Explorer → Désinstaller.** Tout est défait : l'Explorateur Windows redevient l'explorateur par défaut, le lancement avec Windows et le service sont retirés, ainsi que les raccourcis et le programme. Vos réglages (`%APPDATA%\SwiftExplorer`) sont gardés.

## Vos données

Tout reste sur votre ordinateur :

| Emplacement | Contenu |
|---|---|
| `%APPDATA%\SwiftExplorer` | Réglages, raccourcis, thèmes et modules personnels, modèles « Nouveau », empreintes des serveurs acceptés |
| Gestionnaire d'identification de Windows | Mots de passe des serveurs, seulement si vous avez coché « Se souvenir du mot de passe » ; retirer le serveur de la barre latérale les efface |
| Le fichier lui-même (disques NTFS) | Étiquettes de couleur, qui suivent le fichier quand il est copié ou déplacé |
| `%LOCALAPPDATA%\SwiftExplorer` | Journaux de diagnostic anonymisés (`logs`), caches, installateur téléchargé par « Installer » (`update`) |

## Signaler un problème

Le plus simple : **Réglages → Mises à jour → Signaler un problème → Signaler**. Une page GitHub s'ouvre, préremplie avec votre version et la fin du journal de diagnostic ; complétez ce qui s'est passé, relisez, envoyez. « Copier le diagnostic » le met dans le presse-papiers pour un courriel ; « Journaux » ouvre le dossier.

**Après un plantage**, Swift Explorer le signale au lancement suivant et propose **Signaler sur GitHub** avec le rapport.

**Rien de personnel n'y figure** : le journal (`%LOCALAPPDATA%\SwiftExplorer\logs`, 2 Mo au plus) remplace à l'écriture les chemins, noms de fichiers et de dossiers, adresses de serveurs, nom d'utilisateur et nom de l'ordinateur par des marques neutres :

```
INFO dossier chargé path=<masqué> entries=19 first_paint_ms=17.9
WARN lecture de C:\<chemin>: accès refusé
```

Rien n'est envoyé sans vous : c'est vous qui relisez et validez la page GitHub. Vous pouvez aussi ouvrir une [issue](https://github.com/Xenovyrion/Swift-Explorer-releases/issues) vous-même. Ce dépôt ne contient que les versions publiées ; le code source est privé.
