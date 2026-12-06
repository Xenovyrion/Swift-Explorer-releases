<p align="center">
  <img src="logo.svg" width="112" alt="Logo de Swift Explorer">
</p>

<h1 align="center">Swift Explorer</h1>

<p align="center">
  Un explorateur de fichiers pour Windows, pensé d'abord pour la <b>rapidité</b>,<br>
  ensuite pour la <b>beauté</b> et la <b>personnalisation</b>.
</p>

<p align="center">
  <a href="https://github.com/Xenovyrion/Swift-Explorer-releases/releases/latest"><b>⬇ Télécharger la dernière version</b></a>
</p>

---

## Pourquoi Swift Explorer ?

- **Instantané** : un dossier de 100 000 fichiers affiche ses premières lignes en moins de 10 ms. Le listage, le tri, les miniatures, la recherche et les copies tournent en arrière-plan : la fenêtre ne gèle jamais.
- **Moderne** : fenêtre en verre dépoli, onglets verticaux, fil d'Ariane, panneau d'aperçu avec les métadonnées des photos, des musiques et des documents.
- **Personnalisable** : cinq thèmes livrés (dont un thème « Contraste élevé »), thèmes en fichiers texte modifiables et appliqués en direct, densité des lignes réglable.
- **Compatible** : copier-coller et glisser-déposer avec l'Explorateur Windows, menu contextuel de Windows (Ouvrir avec, 7-Zip…), corbeille, Ctrl+Z.

## Installation

1. Téléchargez **`SwiftExplorer-Setup.exe`** depuis la [dernière version](https://github.com/Xenovyrion/Swift-Explorer-releases/releases/latest).
2. Lancez-le et répondez **Oui** : Swift Explorer s'installe pour votre compte (dans `%LOCALAPPDATA%\Programs\Swift Explorer`), avec un raccourci dans le menu Démarrer, puis s'ouvre. Aucun droit administrateur.
3. Les mises à jour sont ensuite automatiques.

Version portable, sans installation : téléchargez plutôt `swift-explorer.exe` et lancez-le depuis le dossier de votre choix (modifiable, pour les mises à jour).

**Configuration requise** : Windows 10 ou 11, 64 bits. Sur Windows 10, installez la police [Segoe Fluent Icons](https://aka.ms/SegoeFluentIcons) pour afficher les icônes.

> **Avertissement SmartScreen** : l'exécutable n'est pas encore signé par un certificat de développeur, Windows peut donc afficher « Windows a protégé votre ordinateur » au premier lancement. Cliquez sur **Informations complémentaires**, puis **Exécuter quand même**. Vous pouvez vérifier l'authenticité du fichier (voir plus bas).

## Premiers pas

| Touche | Action |
|---|---|
| Entrée · double-clic | Ouvrir |
| Retour arrière · Alt+← | Dossier précédent |
| Alt+↑ | Dossier parent |
| Ctrl+L | Saisir un chemin (Tab complète) |
| Ctrl+F | Filtrer le dossier (Entrée : chercher aussi dans les sous-dossiers) |
| Ctrl+K | Rechercher sur tous les disques (à activer dans Réglages → Général) |
| Ctrl+T · Ctrl+W · Ctrl+Tab | Nouvel onglet · fermer l'onglet · onglet suivant |
| Ctrl+1 · Ctrl+2 · Ctrl+3 | Vue détails · grille · colonnes |
| Espace | Aperçu en grand (Quick Look) |
| Alt+P | Afficher / masquer le panneau d'aperçu |
| Ctrl+C · Ctrl+X · Ctrl+V | Copier, couper, coller |
| F2 | Renommer |
| Suppr · Maj+Suppr | Corbeille · supprimer définitivement |
| Ctrl+Z | Annuler la dernière opération |
| Ctrl+H | Afficher les fichiers cachés |
| Ctrl+, | Réglages |

La recherche ignore la casse et les accents (« ete » trouve « Été ») et tolère les lettres manquantes (« rppor » trouve « rapport ») ; `ext:pdf,docx` limite aux extensions données.

Les copies et déplacements affichent leur progression et peuvent être annulés. Si un fichier du même nom existe, Swift Explorer montre les deux versions et vous laisse choisir : garder les deux, remplacer ou ignorer.

## Fonctionnalités

- **Navigation** : onglets, historique, fil d'Ariane cliquable, saisie de chemin avec complétion (`%VAR%`, `~` et `shell:` acceptés), favoris, lecteurs avec jauge d'espace, éléments récents.
- **Recherche sur tous les disques** (Ctrl+K) : un service Windows indexe les noms des fichiers des disques NTFS et répond pendant la frappe. À activer une fois dans Réglages → Général (Windows demande les droits administrateur) ; chacun ne voit que les dossiers qu'il a le droit d'ouvrir.
- **Trois vues** : détails (colonnes triables, largeur réglable, colonne « Créé », regroupement par type, date ou taille), grille de miniatures, colonnes à la macOS.
- **Taille des dossiers**, calculée en arrière-plan et comptée dans la taille de la sélection.
- **Aperçu** : images, texte et code, métadonnées (dimensions, appareil photo, durée, artiste, auteur, pages) et mots-clés.
- **Fichiers** : copier, couper, coller, glisser-déposer (y compris depuis l'Explorateur Windows et le bureau), renommer, nouveau dossier, corbeille, annulation.
- **Thèmes** : Crépuscule (par défaut), Atelier, Studio, Papier et Contraste élevé. Réglages → Apparence → « Ouvrir le dossier des thèmes » pour les modifier : chaque enregistrement est appliqué dans la seconde.
- **Modules** : des commandes supplémentaires peuvent être ajoutées au menu « … » par de simples fichiers texte (Réglages → Modules). Un module n'est actif qu'une fois activé par vous.
- **Nouveautés** : Réglages → Nouveautés affiche les notes de chaque version.

## Remplacer l'Explorateur Windows

Réglages → Général → **Explorateur par défaut**. Les dossiers, les lecteurs et Win+E s'ouvrent alors dans Swift Explorer, pour votre compte uniquement. La Corbeille, Ce PC et le Panneau de configuration restent confiés à l'Explorateur Windows. Désactivez le même réglage pour revenir en arrière ; la désinstallation le fait aussi.

## Toujours prêt

Après la fermeture de sa dernière fenêtre, Swift Explorer reste en mémoire (environ 40 Mo) pour que la fenêtre suivante s'ouvre instantanément. Une icône dans la zone de notification le signale : clic pour ouvrir une fenêtre, clic droit → **Quitter Swift Explorer** pour l'arrêter. Le réglage **Rester prêt en arrière-plan** désactive ce comportement ; **Lancer avec Windows** le démarre dès l'ouverture de session.

## Mises à jour

Swift Explorer vérifie toutes les 6 heures environ si une nouvelle version est publiée ici. Elle est téléchargée en arrière-plan puis installée au lancement suivant, sans rien vous demander. Désactivable dans Réglages → Général.

Chaque version est **signée** : une mise à jour dont la signature ne correspond pas est rejetée. Aucune autre donnée n'est envoyée : pas de télémétrie, pas de compte.

### Vérifier un téléchargement

Chaque version contient `swift-explorer.exe.minisig`. Avec [minisign](https://jedisct1.github.io/minisign/) :

```powershell
minisign -Vm swift-explorer.exe -P RWS13hkkjm7Z1vNTLqpTodIbgbYLUKCGqJosuX+cFYa2AgEVQSy9VoMg
```

Le message « Signature and comment signature verified » et le commentaire `swift-explorer x.y.z` confirment que le fichier est authentique et de quelle version il s'agit.

## Désinstaller

**Paramètres de Windows → Applications → Applications installées → Swift Explorer → Désinstaller.** Tout est défait : l'Explorateur Windows redevient l'explorateur par défaut, le lancement avec Windows et le service de recherche sont retirés, ainsi que le raccourci et le programme. Vos réglages sont gardés ou supprimés, au choix.

Version portable : désactivez **Explorateur par défaut** et **Lancer avec Windows** dans les réglages, quittez Swift Explorer (icône de notification → Quitter), puis supprimez `swift-explorer.exe` et les dossiers `%APPDATA%\SwiftExplorer` (réglages, thèmes, modules) et `%LOCALAPPDATA%\SwiftExplorer` (mises à jour).

## Signaler un problème

Ouvrez une [issue](https://github.com/Xenovyrion/Swift-Explorer-releases/issues) en indiquant votre version (Réglages → Nouveautés) et ce qui s'est passé. Ce dépôt ne contient que les versions publiées ; le code source est privé.
