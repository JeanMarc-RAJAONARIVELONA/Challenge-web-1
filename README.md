# WEB1 — Défis HTML et CSS

> Cinq défis à réaliser à partir d'une maquette, du plus simple au plus difficile.

Chaque maquette montre le résultat attendu ; les couleurs, les polices et les tailles sont précisées dans le guide de style qui l'accompagne.

## 🎯 Objectif final

Reproduire fidèlement les cinq maquettes **en HTML et CSS uniquement** (pas de JavaScript, pas de framework), en soignant :

- la **mise en page** (centrage, colonnes, alignements) avec Flexbox et Grid ;
- l'**accessibilité** (textes alternatifs, états `:hover` et `:focus` visibles, navigation au clavier) ;
- la **démarche** : pour chaque défi, le CSS contient en commentaire ce qui a résisté, et comment ça a été contourné.

**Images et icônes :** les photos, les icônes et les illustrations sont libres (images de votre choix ou icônes gratuites).

## 📋 Vue d'ensemble

| Défi | Niveau | Ce qu'il faut réaliser | Résultat | Code source |
| :--- | :---: | :--- | :---: | :---: |
| **1 — Carte QR code** | ⭐ | Une carte centrée au milieu de la page | [▶️ Afficher le résultat](https://jeanmarc-rajaonarivelona.github.io/Challenge-web-1/Challenge1/) | [📂 Voir le code](./Challenge1) |
| **2 — Profil et liens** | ⭐ | Une carte de profil avec cinq liens empilés | [▶️ Afficher le résultat](https://jeanmarc-rajaonarivelona.github.io/Challenge-web-1/Challenge2/) | [📂 Voir le code](./Challenge2) |
| **3 — En-tête et bannière** | ⭐⭐ | Un en-tête avec logo et menu, puis une bannière | [▶️ Afficher le résultat](https://jeanmarc-rajaonarivelona.github.io/Challenge-web-1/Challenge3/) | [📂 Voir le code](./Challenge3) |
| **4 — Page recette** | ⭐⭐⭐ | Une fiche recette en deux colonnes | [▶️ Afficher le résultat](https://jeanmarc-rajaonarivelona.github.io/Challenge-web-1/Challenge4/) | [📂 Voir le code](./Challenge4) |
| **5 — Grille de tarifs** | ⭐⭐⭐ | Trois offres côte à côte, dont une mise en avant | [▶️ Afficher le résultat](https://jeanmarc-rajaonarivelona.github.io/Challenge-web-1/Challenge5/) | [📂 Voir le code](./Challenge5) |

---

## Défi 1 — Carte QR code

**Niveau 1** · [▶️ Afficher le résultat](https://jeanmarc-rajaonarivelona.github.io/Challenge-web-1/Challenge1/) · [📂 Voir le code](./Challenge1)

**Le défi.** Une petite carte qui invite à scanner un QR code, posée au centre exact de la page.

<p align="center"><img src="./maquettes/defi-1.png" alt="Maquette du défi 1" width="500"></p>

### Vos utilisateurs doivent pouvoir

- voir la carte au centre de la fenêtre, horizontalement et verticalement, quelle que soit la taille de la fenêtre ;
- lire le titre et le texte sans effort ;
- reconnaître le logo de HEI en bas de la carte.

### Contenu

- **QR code :** un QR code qui mène à https://hei.school, créé avec un générateur gratuit.
- **Titre :** « Scannez pour découvrir les formations de HEI »
- **Texte :** « Scannez ce QR code pour accéder au site de HEI et découvrir ses formations en informatique. »
- Un filet de séparation, puis le logo « HEI » précédé d'un chevron bleu.

---

## Défi 2 — Profil et liens

**Niveau 1** · [▶️ Afficher le résultat](https://jeanmarc-rajaonarivelona.github.io/Challenge-web-1/Challenge2/) · [📂 Voir le code](./Challenge2)

**Le défi.** Une carte de profil qui rassemble vos liens, comme celles que l'on partage dans la bio d'un réseau social.

<p align="center"><img src="./maquettes/defi-2.png" alt="Maquette du défi 2" width="500"></p>

### Vos utilisateurs doivent pouvoir

- voir la carte centrée horizontalement dans la page ;
- voir les cinq liens les uns sous les autres, chacun sur toute la largeur de la carte ;
- reconnaître chaque lien à son icône, à gauche, et à sa flèche, à droite ;
- voir un changement de couleurs au survol et au focus de chaque lien, y compris au clavier avec la touche Tab.

### Contenu

- **Photo :** la vôtre ou un avatar, avec son texte alternatif.
- **Nom :** le vôtre (sur la maquette, « Andry Rakotomalala »).
- **Ville :** « Antananarivo, Madagascar », précédée d'une icône de repère.
- **Présentation :** « Étudiant en L1 à HEI, passionné de web. »
- **Cinq liens :** GitHub, LinkedIn, Portfolio, Instagram, E-mail, vers `#` ou vers vos vrais profils. Chacun a son icône à gauche et une flèche « → » à droite.

---

## Défi 3 — En-tête et bannière

**Niveau 2** · [▶️ Afficher le résultat](https://jeanmarc-rajaonarivelona.github.io/Challenge-web-1/Challenge3/) · [📂 Voir le code](./Challenge3)

**Le défi.** Le haut d'une page d'accueil : un en-tête avec un logo et un menu, puis une grande bannière qui invite à l'action.

<p align="center"><img src="./maquettes/defi-3.png" alt="Maquette du défi 3" width="500"></p>

### Vos utilisateurs doivent pouvoir

- voir le logo et le nom du club à gauche, et le menu à droite, sur la même ligne ;
- reconnaître la page en cours dans le menu : « Accueil » est surligné ;
- voir l'icône, le titre, le texte et les deux boutons centrés dans la bannière ;
- voir les deux boutons côte à côte, chacun avec son icône ;
- repérer au clavier le lien ou le bouton sur lequel ils se trouvent.

### Contenu

- Logo « HEI » et nom « Club Photo HEI », séparés par un trait vertical.
- **Menu :** Accueil (page en cours), Galerie, À propos, Contact.
- Icône d'appareil photo au-dessus du titre, entre deux filets.
- **Titre :** « Le club photo de HEI », avec le mot « HEI » en bleu.
- **Texte :** « Une sortie photo chaque samedi, ouverte à tous les étudiants. »
- **Boutons :** « Rejoindre le club » (principal) et « Voir la galerie » (secondaire).
- **Slogan** sous les boutons : « Partager • Apprendre • Capturer »
- Illustration d'appareil photo à droite de la bannière : une image de votre choix.

---

## Défi 4 — Page recette

**Niveau 3** *(le plus exigeant)* · [▶️ Afficher le résultat](https://jeanmarc-rajaonarivelona.github.io/Challenge-web-1/Challenge4/) · [📂 Voir le code](./Challenge4)

**Le défi.** Une fiche recette soignée, en deux colonnes. La difficulté est dans la mise en page : la photo et la présentation côte à côte, puis les ingrédients et les étapes côte à côte.

<p align="center"><img src="./maquettes/defi-4.png" alt="Maquette du défi 4" width="450"></p>

### Vos utilisateurs doivent pouvoir

- voir la photo à gauche et la présentation à droite ;
- voir les trois informations (préparation, cuisson, portions) alignées côte à côte, séparées par des filets ;
- voir les ingrédients et les étapes en deux colonnes ;
- suivre les étapes grâce à leurs numéros placés dans des pastilles.

### Contenu

- **Photo du plat :** une image de votre choix, avec son texte alternatif.
- **Étiquette :** « Recette »
- **Titre :** « Riz au lait »
- **Présentation :** « Un dessert classique, simple et réconfortant, parfait pour toutes les occasions. »
- **Informations**, chacune avec son icône : « 15 min » (Préparation), « 35 min » (Cuisson), « 4 pers. »
- **Ingrédients :** 200 g de riz rond ; 1 L de lait entier ; 100 g de sucre ; 1 gousse de vanille ; une pincée de sel.
- **Étapes :**
  1. Faites cuire le riz dans le lait avec la gousse de vanille.
  2. Ajoutez le sucre et laissez mijoter à feu doux.
  3. Servez tiède ou froid.

---

## Défi 5 — Grille de tarifs

**Niveau 3** · [▶️ Afficher le résultat](https://jeanmarc-rajaonarivelona.github.io/Challenge-web-1/Challenge5/) · [📂 Voir le code](./Challenge5)

**Le défi.** Trois offres sont présentées côte à côte, dont l'offre centrale est mise en avant. C'est le défi le plus difficile de la série : allez aussi loin que possible, et notez précisément ce qui vous bloque.

<p align="center"><img src="./maquettes/defi-5.png" alt="Maquette du défi 5" width="450"></p>

### Vos utilisateurs doivent pouvoir

- lire le badge et le titre, centrés au-dessus des offres ;
- voir les trois offres côte à côte ;
- reconnaître l'offre « Étudiant » mise en avant : fond sombre, carte un peu plus haute que les autres ;
- voir les trois boutons alignés en bas des cartes ;
- voir un changement au survol et au focus des boutons.

### Contenu

- **Badge :** « Nos offres »
- **Titre :** « Choisissez la formule qui vous correspond »
- **Offre « Découverte » :** icône de pousse, prix « Gratuit », avantages « Accès aux ressources » et « Communauté », bouton « Commencer ».
- **Offre « Étudiant » :** icône d'étoile, prix « 49 €/an », avantages « Cours en ligne », « Projets pratiques » et « Support dédié », bouton « Choisir cette offre ».
- **Offre « Premium » :** icône de diamant, prix « 99 €/an », avantages « Toute l'offre Étudiant », « Mentorat personnalisé » et « Accès anticipé », bouton « Choisir cette offre ».

---

## 📁 Structure du dépôt

```
.
├── README.md
├── maquettes/          # Maquettes de référence (defi-1.png … defi-5.png)
├── Challenge1/         # Défi 1 — Carte QR code
│   ├── index.html
│   └── assets/css/style.css
├── Challenge2/         # Défi 2 — Profil et liens
├── Challenge3/         # Défi 3 — En-tête et bannière
├── Challenge4/         # Défi 4 — Page recette
└── Challenge5/         # Défi 5 — Grille de tarifs
```

## 🚀 Voir les résultats en ligne

Les liens **« Afficher le résultat »** pointent vers GitHub Pages. Pour les activer :

1. Sur GitHub, ouvrir **Settings → Pages**.
2. Dans **Source**, choisir **Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. Enregistrer : le site est publié sur `https://jeanmarc-rajaonarivelona.github.io/Challenge-web-1/`.

En local, il suffit d'ouvrir le fichier `ChallengeN/index.html` dans un navigateur.
