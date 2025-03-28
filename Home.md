#Discovery – The evolution of peer production

Bienvenue sur le Wiki de *Discovery*, un jeu inspiré du clone "Discovery" centré sur l'évolution de la **production pair-à-pair** et des **paradigmes du logiciel libre et open source**.

---

## 🧩 À propos du projet

Ce jeu simule les grandes étapes et **ruptures paradigmatiques** dans l'histoire du logiciel libre, telles que décrites dans le document "History of Free and Open-Source Software".

Chaque carte représente :
- un concept (paradigme, outil, technique…)
- une figure historique
- un événement clé

Objectifs :
- Comprendre les enjeux historiques du libre
- Découvrir l’impact des licences, communautés, conflits
- Stimuler l’apprentissage par le jeu

---

## 🎮 Comment jouer

### En ligne
1. Rendez-vous sur [PlayingCards.io](https://playingcards.io)
2. Créez une salle personnalisée
3. Chargez le fichier `cards.csv` en tant que deck personnalisé
4. Jouez en équipe !

### Hors ligne
1. Ouvrez `cards.tex` sur [Overleaf](https://overleaf.com)
2. Utilisez les packages LaTeX `flashcards` et `datatool`
3. Compilez et imprimez le deck

Chaque carte contient :
- Un élément historique
- Un type (personnage, outil, technique, paradigme…)
- Une description et un effet dans le jeu

---

## 🧠 Paradigmes expliqués

Les **paradigmes** sont au cœur du jeu : ils représentent les grandes **visions du monde** qui ont influencé la production de logiciels.

### 🌐 Liste des paradigmes représentés :
- **Copyleft** : garantir la liberté des logiciels par la licence
- **Open Source vs Free Software** : pragmatisme business contre idéal éthique
- **Modding communautaire** : culture du remix et de l’amélioration collective
- **Développement décentralisé** : Git, DVCS, GitHub, collaboration globale
- **Fermeture du code** : passage à des licences propriétaires
- **Standardisation** : efforts pour garantir l’interopérabilité
- **Décentralisation des décisions** : forks, gouvernance ouverte
- **Commercialisation du logiciel** : logiciel comme bien marchand

Chaque paradigme est illustré dans une ou plusieurs cartes du jeu.

---

## 🃏 Le deck de cartes

Le fichier `cards.csv` contient toutes les cartes du jeu. Il peut être :
- Importé dans PlayingCards.io pour jouer en ligne
- Transformé en cartes papier via LaTeX avec `cards.tex`

### Structure d’une carte :
- **Nom**
- **Type** (ex : personne, événement, paradigme…)
- **Effet / description**
- **Impact historique**

### Génération PDF (LaTeX) :
- Utilise `flashcards` + `datatool`
- À ouvrir sur Overleaf pour édition facile
- Export en `.pdf` pour impression

---

## 🖥️ Mise en place du jeu

### Mode en ligne :
- Site recommandé : [PlayingCards.io](https://playingcards.io)
- Interface drag & drop du CSV
- Recommandé pour des parties rapides

### Mode hors ligne :
- Overleaf : ouverture de `cards.tex`
- Ajout automatique des cartes depuis le fichier `.csv`
- Personnalisation possible via LaTeX

---

## 📚 Sources et remerciements

Ce jeu s’appuie sur le document :
**"History of Free and Open-Source Software"**

### Personnalités clés représentées :
- Richard Stallman (GNU, FSF)
- Linus Torvalds (Linux, Git)
- Eric Raymond (OSI, open source)
- Donald Knuth (TeX)
- Ian Murdock (Debian)
- Christine Peterson (terme "open source")
- Darl McBride (procès SCO vs IBM)
- Jonathan I. Schwartz (Sun & Java OpenJDK)
- Andrew Tridgell (reverse engineering BitKeeper)

### Ressources utilisées :
- Articles Wikipédia
- Packages LaTeX : `flashcards`, `datatool`
- Plateforme : [PlayingCards.io](https://playingcards.io)
