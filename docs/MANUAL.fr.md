# SINDEN Nesting Optimizer — Manuel d'utilisation

> Guide complet d'imbrication de pièces DXF de forme libre sur tôles pour découpe laser et plasma

SINDEN Nesting Optimizer est une application de bureau dédiée à l'imbrication de pièces DXF de forme libre sur des tôles métalliques pour la découpe CNC laser ou plasma. Elle fonctionne 100 % hors ligne, sans connexion ni télémétrie, et génère des fichiers DXF prêts pour la machine, des rapports PDF d'atelier, des listes de pièces avec miniatures, des images PNG/SVG et des étiquettes QR.

## Sommaire

1. [Premiers pas et organisation de l'espace de travail](#getting-started)
2. [Importer et gérer les pièces DXF](#dxf-parts)
3. [Tôles, unités et pouces en fractions](#sheets-units)
4. [Panneau Options d'imbrication (colonne de gauche)](#nesting-options)
5. [Fenêtre Paramètres — Onglets Général et Performances](#settings-general)
6. [Fenêtre Paramètres — Onglet Optimisation (règles et stock)](#settings-optimization)
7. [Micro-attaches et coupe commune automatique](#microjoints-common-line)
8. [Plan interactif, verrous de tôle et résumé des résultats](#diagram-summary)
9. [Exporter en DXF, rapports PDF, images et étiquettes QR](#export-labels)
10. [Projets, barre supérieure, diagnostic, À propos, mises à jour et soutien](#projects-settings)
11. [Raccourcis clavier et dépannage](#shortcuts-troubleshooting)

---

<a id="getting-started"></a>
## 1. Premiers pas et organisation de l'espace de travail

Découvrez l'espace de travail en trois colonnes, les commandes de la barre supérieure et le flux complet du DXF jusqu'à la découpe CNC.

### Espace de travail en trois colonnes

La fenêtre principale est organisée en trois colonnes redimensionnables. Vous pouvez réduire l'un ou l'autre des panneaux latéraux à tout moment afin d'offrir un espace maximal au plan des tôles.

Faites glisser les séparateurs verticaux pour ajuster la largeur des colonnes, ou double-cliquez sur un séparateur pour rétablir sa largeur par défaut.

- Colonne de gauche (Entrées) : panneaux repliables pour les pièces DXF, les tôles disponibles et les options d'imbrication.
- Colonne centrale (Plan) : aperçu à l'échelle montrant les contours réels, les trous, les pièces imbriquées dans les trous, les chutes réutilisables, les marges, les cotes, les bandeaux d'état, l'inspecteur en direct, la légende des couleurs et la barre d'outils.
- Colonne de droite (Résumé) : barre graphique d'utilisation, onglets Total et Paramètres, ainsi que la liste des Pièces non placées avec liens cliquables vers le tableau des pièces.

### Indicateur de modifications non enregistrées et flux de travail rapide

À côté du nom du projet en haut à gauche, un petit point indicateur apparaît dès que vous avez des modifications non enregistrées, et disparaît aussitôt après l'enregistrement. Un travail d'atelier typique se déroule en quatre étapes :

- Chargez des fichiers DXF ou un dossier complet de fichiers DXF (ou cliquez sur « Charger un cas d'exemple » pour explorer l'application avec des pièces de démonstration).
- Vérifiez les quantités, les dimensions des tôles, l'espacement, la marge au bord et les règles de rotation.
- Cliquez sur Calculer. Pendant la recherche du moteur, des placements intermédiaires s'affichent en direct ; si un plan répond déjà à votre besoin, cliquez sur « Utiliser celui-ci » pour arrêter plus tôt et le conserver.
- Exportez des fichiers DXF prêts pour la machine, ainsi que des rapports PDF d'atelier, des listes de pièces avec miniatures, des images PNG/SVG ou des étiquettes QR.

> **Conseil:** Chaque projet correspond à une seule épaisseur de matière. Utilisez l'étiquette facultative de la tôle (p. ex. HR 3.0 mm) pour identifier la matière et l'épaisseur à l'écran et dans les rapports PDF.

---

<a id="dxf-parts"></a>
## 2. Importer et gérer les pièces DXF

Chargez des fichiers DXF, des dossiers ou des quantités depuis un tableur, comprenez les avertissements du lecteur et utilisez les menus de tableau et de ligne.

### Ajouter des fichiers DXF, des dossiers et piezas.json

Cliquez sur « Ajouter DXF » pour sélectionner un ou plusieurs fichiers DXF, ou sur l'icône de dossier juste à côté pour importer tout un dossier en une seule fois. Lors de la lecture d'un grand nombre de fichiers, les boutons affichent un indicateur d'activité et une barre d'annulation pour interrompre proprement l'opération. Le lecteur prend en charge LINE, ARC, CIRCLE, LWPOLYLINE, POLYLINE, ELLIPSE, SPLINE, INSERT (blocs) et HATCH.

Si le tableau contient déjà des pièces, la boîte de dialogue « Fusionner ou remplacer » vous demande si vous souhaitez ajouter les nouvelles pièces (en renumérotant automatiquement les identifiants sans conflit) ou remplacer la liste actuelle. Un remplacement peut toujours être annulé avec Ctrl+Z.

- Case Miniatures : affiche une silhouette réelle en miniature à côté du nom de chaque pièce pour les reconnaître visuellement.
- Filtre de recherche : filtre les lignes par nom au fil de la saisie, en indiquant le nombre de pièces correspondantes avec un bouton d'effacement rapide.
- Avertissements du lecteur (icône ambre) : pièces valides dont le DXF comportait des marques isolées, des lignes internes ouvertes ou plusieurs formes séparées traitées comme une seule pièce rigide. Survolez l'icône pour lire le message exact.
- Badges de géométrie spéciaux : les fichiers DXF contenant plusieurs formes séparées qui se déplacent ensemble affichent le badge « Formes séparées » ; les fichiers DXF qui arrivent déjà avec des traits internes de coupe commune affichent le badge « Coupe commune ».
- Pièces invalides (icône rouge) : dessins dont le contour extérieur ne se ferme pas ou se croise lui-même ; elles restent visibles avec le motif exact et sont exclues du calcul.
- Couleurs d'état de placement (vert / ambre / rouge) et indicateur n/total : après le calcul, chaque ligne active affiche un badge d'état — vert lorsque tous les exemplaires demandés ont été placés, ambre lorsqu'une partie seulement a trouvé place (n/total) et rouge lorsqu'aucun n'a pu être placé. Ces couleurs s'effacent automatiquement dès que vous modifiez une donnée afin de ne jamais confondre d'anciens résultats avec de nouvelles entrées. Les pièces désactivées apparaissent estompées et sont ignorées lors du calcul.

### Menu du tableau (⋮) et commandes par ligne

Chaque pièce tient sur une seule ligne compacte dotée de commandes directes et de son propre menu :

- Menu du tableau (⋮) : Importer depuis Excel / CSV / coller, Activer toutes les lignes, Désactiver toutes les lignes, Supprimer les lignes désactivées et Vider le tableau (avec confirmation).
- Commandes par ligne : case actif/inactif, quantité modifiable, étiquette facultative (visible lorsque « Étiquettes de pièces » est activé), priorité 1–99 (visible lorsque « Priorité par pièce » est activé), rotation individuelle, miroir individuel, micro-attaches individuelles et coupe commune individuelle.
- Menu de ligne (⋮) : Dupliquer la ligne (crée une copie propre juste dessous), Monter / Descendre la ligne et Supprimer la pièce.

### Quantité automatique depuis le nom du fichier

Lors de l'ajout de fichiers DXF, si le nom se termine par votre code de quantité suivi d'un nombre (par exemple Bride_C4.dxf, Plaque_C.20.dxf ou Support C 2.dxf), l'application charge cette quantité exacte au lieu de 1.

Les nombres au milieu du nom — tels que les dates, dimensions (32x120) ou épaisseurs — sont ignorés. Vous pouvez personnaliser le code (1 à 3 lettres, C par défaut) dans Paramètres → Général → Quantité dans le nom de fichier.

### Fenêtre Importer des données (Excel, CSV ou lignes collées)

Utilisez la fenêtre Importer pour mettre à jour des pièces DXF déjà chargées ou créer des lignes de tôles à partir de données tabulaires :

- Destination : Pièces (associe les pièces DXF déjà chargées par nom de fichier, sans tenir compte des majuscules, des chemins ni de l'extension .dxf) ou Tôles (crée de nouvelles lignes de tôles).
- Unité des données (Tôles) : Millimètres (mm), Centimètres (cm) ou Pouces (in, avec prise en charge des fractions).
- Source : Charger un fichier Excel (.xlsx) ou CSV — avec sélecteur de feuille si le classeur Excel comporte plusieurs onglets — ou Coller directement des lignes depuis un tableur.
- En-têtes et correspondance des colonnes : les en-têtes sont reconnus automatiquement dans les 6 langues (EN, ES, PT, FR, DE, IT) ; vous pouvez réattribuer ou ignorer manuellement n'importe quelle colonne.
- Aperçu et validation : affiche ligne par ligne les erreurs, les lignes non associées et les pièces sans ligne avant validation. En mode Pièces, les cellules vides laissent les valeurs existantes inchangées.

---

<a id="sheets-units"></a>
## 3. Tôles, unités et pouces en fractions

Configurez votre stock de tôles, passez librement entre mm, cm et pouces, et saisissez ou importez des mesures en fractions de pouce.

### Commandes et menus du tableau des tôles

Chaque ligne du tableau des tôles définit un format disponible (longueur × largeur), la quantité de tôles en stock et une étiquette libre facultative (p. ex. HR 3.0 mm) affichée dans la visionneuse et les rapports PDF.

- Ajouter une tôle : ajoute une ligne avec les dimensions initiales définies dans Paramètres → Optimisation → Tôle initiale.
- Commandes de ligne : case actif/inactif, longueur et largeur modifiables, quantité et étiquette facultative.
- Menu de ligne (⋮) : Dupliquer, Inverser longueur et largeur, Insérer une ligne dessous, Monter / Descendre et Supprimer.
- Menu du tableau (⋮) : Importer depuis Excel / CSV / coller, Activer toutes, Désactiver toutes, Supprimer les lignes désactivées et Vider le tableau.

### Unités, ordre des dimensions, décimales et mémorisation

Dans Paramètres → Général → Unités et format, choisissez entre Millimètres (mm), Centimètres (cm) et Pouces (in). En interne, toutes les coordonnées et tous les calculs du moteur restent en millimètres exacts afin qu'un changement d'unité n'introduise jamais d'erreur d'arrondi.

La dernière unité choisie est mémorisée lors de l'ouverture suivante de l'application (les nouvelles installations démarrent en mm). Vous pouvez également choisir l'Ordre des dimensions (Longueur × Largeur ou Largeur × Longueur) et les Décimales affichées (0, 1, 2 ou 3). Les champs modifiables conservent toujours toute la précision saisie.

### Saisir et importer des fractions en pouces

Lorsque Pouces (in) est sélectionné, les champs de longueur (tôles, marges, espacement, délignage, chutes) ainsi que l'import de tôles acceptent aussi bien les valeurs décimales que les fractions standard :

- Fractions mixtes avec espace ou tiret : 24 1/2, 24-1/2, 96 3/16.
- Fractions simples : 3/8, 5/16, 1/4.
- Symbole ou suffixe de pouce facultatif : 5/16" ou 24 1/2 in.
- Les totaux de surface dans le panneau Résumé, le rapport PDF et la liste des pièces PDF s'affichent en in² accompagnés de leur équivalent en ft² (pieds carrés).

---

<a id="nesting-options"></a>
## 4. Panneau Options d'imbrication (colonne de gauche)

Guide détaillé de chaque jeu, case à cocher, mode de rotation et durée de calcul dans le panneau Options d'imbrication.

### Espacements et remplissage des trous

Ces réglages définissent la distance minimale entre les pièces et par rapport aux bords de la tôle. Les dernières valeurs saisies sont mémorisées automatiquement pour les nouveaux projets :

- Espacement entre pièces : distance minimale entre deux pièces voisines (3 mm par défaut).
- Marge au bord : bande de sécurité conservée tout autour de chaque tôle (5 mm par défaut). Si un délignage est également défini dans Paramètres → Optimisation, la marge au bord s'ajoute au délignage.
- Remplir les trous : lorsque cette case est cochée, le moteur imbrique les petites pièces à l'intérieur des grands évidements d'autres pièces. Deux sous-champs apparaissent : Marge au trou (jeu par rapport à la paroi du trou) et Surface minimale du trou (les trous plus petits sont ignorés).

### Cases à cocher générales du projet

Cochez ou décochez ces options pour activer des fonctions à l'échelle de tout le projet :

- Autoriser le miroir sur toutes les pièces : permet de retourner horizontalement les pièces lorsque la géométrie et l'état de surface le permettent. Chaque pièce peut toujours être exclue individuellement dans le tableau des pièces.
- Étiquettes de pièces : affiche ou masque la colonne modifiable Étiquette dans les tableaux des pièces et des tôles.
- Priorité par pièce : affiche la colonne Priorité (1 = la plus haute, jusqu'à 99) afin que le moteur place les pièces urgentes en premier lorsque le stock est limité.
- Micro-attaches : active ou désactive les micro-attaches pour toutes les pièces éligibles. Si vous définissez des exceptions individuelles dans le tableau, la case affiche un état partiel (pointillé).
- Coupe commune : active ou désactive globalement les blocs rectangulaires automatiques à coupe commune (avec exceptions par pièce).
- Tenir sur une seule tôle : limite le calcul à une seule tôle en plaçant le maximum de pièces possible selon leur priorité. Les pièces restantes apparaissent dans Pièces non placées avec le motif « Ne tient pas sur une seule tôle ».

### Quatre modes de rotation, Retirer les rotations individuelles et limite de temps

Choisissez comment les pièces peuvent pivoter pendant l'imbrication et combien de temps le moteur recherche :

- Sans rotation (0°) : conserve strictement l'orientation d'origine du fichier DXF.
- 0° / 180° (sens du grain) : idéal pour l'inox brossé, le fil du bois ou les textures directionnelles.
- Tous les 90° (recommandé) : meilleur compromis entre vitesse et taux d'utilisation pour la plupart des travaux.
- Rotation libre : autorise le moteur à tester des angles quelconques — très utile pour les pièces inclinées, triangulaires ou courbes. Le moteur teste aussi une recherche tous les 90° et conserve automatiquement le meilleur résultat.
- Bouton « Retirer les rotations individuelles » : efface les réglages individuels de rotation afin que toutes les pièces suivent le mode général.
- Temps de calcul (s) : durée maximale de recherche (60 s est recommandé pour les travaux moyens et grands). Vous n'êtes pas obligé d'attendre la fin : cliquez sur « Garder la meilleure » (ou « Utiliser celui-ci » si les dispositions sont masquées) dès qu'une disposition vous convient.

---

<a id="settings-general"></a>
## 5. Fenêtre Paramètres — Onglets Général et Performances

Toutes les options de Paramètres → Général (unités, langue, thème, quantité dans le nom de fichier, micro-attaches, trait de coupe) et Paramètres → Performances (cœurs CPU).

### Onglet Général : préférences de ce poste

Les préférences de l'onglet Général sont enregistrées sur cet ordinateur et ne modifient pas les projets déjà ouverts, sauf pour l'affichage en direct :

- Unités et format : sélectionnez Millimètres (mm), Centimètres (cm) ou Pouces (in) ; Ordre des dimensions (Longueur × Largeur ou Largeur × Longueur) ; et Décimales affichées (0 à 3).
- Langue : sélecteur déroulant compact regroupant les 6 langues (EN, ES, PT, FR, DE, IT). Le changement s'applique immédiatement.
- Apparence : Clair, Sombre ou Suivre Windows (indique le thème actuellement actif en mode Suivre Windows).
- Quantité dans le nom de fichier : saisissez un code de 1 à 3 lettres (C par défaut). Les séparateurs acceptés avant le code sont le tiret bas (_), l'espace, le tiret ou le point, sans distinction de casse. Des exemples en direct sous le champ confirment la lecture des noms de fichiers.
- Micro-attaches : réglez la longueur du pont non découpé de 0,05 à 10 mm (0,5 mm par défaut) et le nombre par pièce : 2 (aux extrémités) ou 4 (une par côté). Toute modification met à jour les repères immédiatement sans recalculer.
- Coupe commune : réglez la largeur du trait de coupe laser (kerf) de 0,01 à 5 mm (0,2 mm par défaut). C'est l'espacement exact maintenu entre deux rectangles voisins dans un bloc à coupe commune.

### Onglet Performances et boutons Réinitialiser / Fermer

Ouvrez l'onglet Performances pour contrôler l'intensité avec laquelle le moteur sollicite votre processeur :

- Processeur et cœurs : affiche le nombre total de cœurs logiques disponibles sur votre PC et la valeur recommandée, avec un curseur pour choisir combien de cœurs le moteur peut utiliser. Si vous sélectionnez tous les cœurs physiques, un avertissement conseille d'en retirer un afin que Windows reste fluide pendant le calcul. Pour les petits travaux, 1 ou 2 cœurs suffisent généralement.
- Afficher les dispositions pendant le calcul (activé par défaut) : à la place du plan, on voit chaque disposition que le moteur termine, marquée « Essai du moteur » ou « Nouvelle meilleure disposition », avec le meilleur résultat obtenu jusque-là. Le calcul n'est pas modifié. Le moteur peut mettre plusieurs secondes entre deux essais, et avec un seul cœur on ne voit que les améliorations. Avec « Par rangée », en haut de cette vue, on choisit combien de tôles s'affichent en largeur (de 1 à 10) ; les autres sont en dessous, avec une barre de défilement. Le choix est mémorisé séparément pour les tôles horizontales et verticales.
- Afficher Octavio, la mascotte, pendant le calcul (activé par défaut) : une pieuvre animée apparaît en bas à droite et réagit à ce que signale le moteur : une meilleure disposition, toutes les pièces placées ou certaines restantes. C'est juste pour le plaisir et le calcul n'est pas modifié. On peut aussi la masquer avec le × qui apparaît au survol.
- Bouton Réinitialiser (en bas à gauche) : rétablit toutes les préférences aux valeurs d'usine (mm, Longueur × Largeur, 2 décimales, 60 s, tôle initiale 2400 × 1200 mm, etc.).
- Bouton Fermer (ou Esc) : ferme la fenêtre ; chaque modification est enregistrée automatiquement dès que vous la faites.

---

<a id="settings-optimization"></a>
## 6. Fenêtre Paramètres — Onglet Optimisation (règles et stock)

Explication détaillée de Grouper les tôles identiques (Auto / Oui / Non), Disposition des pièces, Dimension minimale de chute, Délignage par côté et Tôle initiale.

### Grouper les tôles ayant le même plan (Auto / Oui / Non)

Lorsqu'une grande commande produit plusieurs tôles ayant exactement les mêmes positions, rotations et états miroir des pièces (à 0,01 mm près), ce réglage contrôle la manière dont ces tôles répétées sont affichées :

- Auto (par défaut) et Oui : regroupent les tôles identiques en un seul plan marqué d'un multiplicateur tel que ×3 dans le sélecteur du plan et dans le rapport PDF, évitant ainsi les pages répétitives.
- Non : affiche chaque tôle physique séparément (Tôle 1, Tôle 2, Tôle 3…) même lorsque leurs plans sont identiques — utile pour inspecter ou annoter chaque tôle physique une par une.
- Ce qui ne change jamais : les totaux du Résumé, le nombre total de tôles, les étiquettes QR et les fichiers DXF physiques exportés comptent toujours toutes les tôles réelles. Verrouiller un plan groupé (×3) verrouille les 3 exemplaires de ce groupe.

### Disposition des pièces (Petit côté / Grand côté)

Contrôle la façon dont les pièces sont regroupées sur la tôle comportant le plus de matière restante, sans augmenter le nombre total de tôles utilisées. Le survol de chaque bouton affiche un schéma d'aperçu interactif :

- Regrouper contre le petit côté (par défaut) : pousse les pièces contre un petit côté afin que la matière restante forme un grand bloc rectangulaire à l'extrémité opposée.
- Regrouper contre le grand côté : pousse les pièces contre un grand côté de la tôle afin que la matière restante forme une bande continue le long du grand côté opposé.

### Dimension minimale de chute, Délignage et Tôle initiale

Ces paramètres sont enregistrés dans chaque fichier de projet afin que la réouverture du projet sur un autre PC produise exactement le même résultat :

- Dimension minimale de chute : toute bande ou bloc restant inférieur à cette cote est compté comme Perte plutôt que Chute réutilisable (0 = sans minimum, max 5000 mm).
- Délignage des bords par côté (Haut, Bas, Gauche, Droite) : bandes découpées et mises au rebut le long de chaque bord de la tôle (jusqu'à 500 mm par côté) pour les bords abîmés ou irréguliers. La marge au bord s'ajoute à ce délignage.
- Tôle initiale (nouveaux projets) : Longueur initiale et Largeur initiale utilisées lorsque vous créez un nouveau projet ou cliquez sur Ajouter une tôle (enregistré sur cet ordinateur ; ne modifie pas le projet ouvert).

---

<a id="microjoints-common-line"></a>
## 7. Micro-attaches et coupe commune automatique

Fonctionnement des micro-attaches et de la coupe commune, pièces éligibles et points à vérifier avant la découpe sur machine.

### Micro-attaches (ponts)

Les micro-attaches laissent de minuscules ponts non découpés sur le contour afin que les pièces petites ou étroites restent maintenues au squelette au lieu de basculer ou de tomber entre les grilles de la table laser.

Activez les Micro-attaches dans Options d'imbrication et ajoutez des exceptions par pièce dans le tableau des pièces. Comme il s'agit d'un post-traitement sur les contours, les activer/désactiver ou modifier leur longueur (0,05–10 mm) ou leur nombre (2 ou 4) met immédiatement à jour l'aperçu et le DXF sans recalculer l'imbrication.

Règles de placement : les attaches sont réparties de façon équilibrée autour du centre de la pièce sur des segments droits, en évitant les angles et les pattes fines. Lorsqu'une petite pièce est imbriquée dans un trou, le contour du trou reçoit également des attaches. Les micro-attaches ne s'appliquent pas aux pièces invalides, aux formes séparées, aux pièces avec lignes internes ni aux pièces regroupées dans un bloc de coupe commune.

### Coupe commune automatique

Lorsque l'option « Coupe commune » est activée dans Options d'imbrication, les pièces rectangulaires identiques sont regroupées en rangées ou grilles compactes avant l'imbrication (jusqu'à 25 % de la surface de la tôle par bloc), réduisant ainsi le nombre d'amorçages et la longueur de coupe.

Éligibilité : pièces rectangulaires valides à côtés horizontaux et verticaux, y compris avec de petits congés ou chanfreins d'angle jusqu'à 5 mm (ou 20 % du plus petit côté). Les pièces comportant de longues courbes, des formes séparées ou des lignes internes restent des pièces séparées classiques.

Autres formes : les pièces dont le côté en vis-à-vis est droit à au moins 70 % sont aussi réunies côte à côte (là où elles ne se touchent pas, un petit vide est découpé à part), et celles qui ont un côté droit sur leur bord extérieur forment des paires avec leur copie tournée de 180° (la rotation de 180° doit être permise). Avec des micro-attaches, chaque bloc est une seule rangée et chaque pièce porte ses attaches sur son propre bord libre ; les cotes ne changent jamais. Dans Paramètres, on peut limiter le nombre de pièces par bloc.

Géométrie : deux pièces voisines dans un bloc sont espacées exactement de la largeur du trait de coupe laser configurée dans Paramètres → Général (0,01–5 mm, 0,2 mm par défaut), avec un seul trait de coupe partagé au milieu afin que chaque pièce conserve ses dimensions finales exactes.

> **Conseil:** Avant de lancer une grande série en coupe commune, découpez une tôle d'essai et vérifiez au pied à coulisse que le trait de coupe réel (kerf) de votre machine correspond bien à la valeur saisie dans Paramètres.

---

<a id="diagram-summary"></a>
## 8. Plan interactif, verrous de tôle et résumé des résultats

Exploitez chaque outil de la barre du plan, figez les tôles validées avec les verrous et interprétez chaque indicateur du panneau Résumé.

### Inspecteur en direct, surlignage croisé et légende des couleurs

Pointer ou cliquer sur les éléments de la tôle imbriquée fournit un retour instantané relié directement au tableau de gauche :

- Inspecter une pièce imbriquée : la barre d'inspection affiche l'étiquette/le nom du fichier, l'identifiant et le numéro d'exemplaire (p. ex. [P1 #2]), les dimensions hors tout dans l'unité active, la surface nette, l'angle de rotation (et l'état miroir), ainsi que — si elle est imbriquée dans un trou — la pièce hôte, l'exemplaire et le numéro du trou.
- Synchronisation automatique avec la liste des pièces : lorsque vous pointez une pièce sur le plan, sa ligne correspondante dans le tableau des pièces à gauche se surligne et défile automatiquement à l'écran pour que vous puissiez la repérer ou la modifier immédiatement.
- Inspecter une chute réutilisable : pointer n'importe quelle zone de chute verte en pointillés affiche « Chute » ainsi que sa longueur × largeur exacte dans l'unité active.
- Légende des couleurs sous le plan : identifie les pièces normales, les pièces imbriquées dans les trous, les traits de coupe commune, les chutes réutilisables et la marge au bord de la tôle.
- Boutons Précédent / Suivant : situés sous le plan pour passer rapidement d'une tôle ou d'un plan groupé (×N) à l'autre. Lorsque le plan est vide, le bouton « Charger un cas d'exemple » permet de tester l'application immédiatement.

### Barre d'outils du plan, progression en direct et bandeaux d'état

Au-dessus du dessin de la tôle, la barre d'outils et les bandeaux d'état gardent les commandes et avertissements essentiels visibles à tout moment :

- Sélecteur de tôle, indicateur de zoom (%) et badge d'unité active (mm / cm / in) : affichent d'un coup d'œil l'état actuel de la vue.
- Verrouiller la tôle (cadenas) : fige la tôle active (ou le groupe empilé). Lorsque vous modifiez les pièces restantes ou les options puis cliquez sur Recalculer, les tôles verrouillées restent intactes et seules les tôles libres sont recalculées.
- Verrouiller la vue, Tout voir, Justifier et Pivoter la vue (pas de 90°) : contrôlent le zoom, le défilement et l'orientation de l'aperçu sans modifier l'angle réel de découpe.
- Taille du texte, Palette de couleurs, Cotes et Étiquettes : ajustent la lisibilité et affichent ou masquent les cotes extérieures — y compris la troisième cote indiquant la longueur ou la hauteur utilisée de la dernière tôle.
- Exporter… et Étiquettes QR… : ouvrent directement les fenêtres d'export (sur les écrans plus étroits, les boutons supplémentaires se regroupent automatiquement dans un menu « Plus » visible). Maintenez Ctrl + molette de la souris pour zoomer, faites défiler ou glissez pour vous déplacer.
- Bandeau des micro-attaches : bande d'information au-dessus du dessin indiquant si les micro-attaches sont actives sur toutes les pièces ou seulement sur certaines, ainsi que la longueur du pont (mm) et le nombre par pièce.
- Barre de calcul en direct : pendant le calcul, affiche l'avancement et les cœurs CPU actifs. Si « Afficher les dispositions pendant le calcul » est activé, cliquez sur « Garder la meilleure » pour arrêter plus tôt et conserver la meilleure disposition, même si un autre essai est à l'écran ; sinon, le bouton s'appelle « Utiliser celui-ci ». « Annuler » interrompt et écarte le calcul.
- Bandeaux de calcul obsolète et de pièces non placées : si vous modifiez une donnée après le calcul, un bandeau vous avertit que le résultat est obsolète et désactive le verrouillage des tôles jusqu'au prochain calcul ; si des pièces n'ont pas trouvé place, un bandeau indique leur nombre exact.

### Lire le panneau Résumé (Barre graphique, Total, Paramètres, Pièces non placées)

La colonne de droite synthétise à la fois la performance chiffrée de l'imbrication et les réglages exacts qui l'ont produite :

- Barre graphique d'utilisation : en haut de l'onglet Total, une barre horizontale en couleur montre d'un coup d'œil la proportion de pièces placées, de chutes réutilisables et de perte.
- Onglet Total : Tôles utilisées, Taux d'utilisation global (surface nette des pièces ÷ surface totale des tôles utilisées), Utilisation utile (calculée sur la portion réellement utilisée de la dernière tôle), Longueur ou hauteur utilisée de la dernière tôle, Chutes réutilisables, Perte, Surface équivalente (m² en métrique ou ft² en pouces), Pièces placées (placées / demandées), Pièces dans les trous, Temps de calcul, Essais (et nombre de processeurs) et Rotations de l'imbrication (si Tous les 90° ou Rotation libre l'a emporté).
- Onglet Paramètres : récapitulatif en lecture seule des options actives utilisées pour calculer le résultat affiché.
- Pièces non placées : liste chaque pièce n'ayant pas pu être placée avec son motif exact (Plus grande que la tôle disponible, Plus aucune tôle disponible ou Ne tient pas sur une seule tôle). Cliquer sur un élément fait défiler directement le tableau des pièces à gauche jusqu'à cette ligne et déclenche un surlignage visuel.

---

<a id="export-labels"></a>
## 9. Exporter en DXF, rapports PDF, images et étiquettes QR

Chaque onglet, option et réglage de calibration d'imprimante des fenêtres Exporter et Étiquettes QR.

### Fenêtre Exporter : DXF, Rapport PDF, Liste des pièces, PNG et SVG

Ouvrez Exporter depuis la barre d'outils du plan ou le menu principal (⋮). Vos préférences d'export sont mémorisées automatiquement d'une session à l'autre :

- Exporter en DXF (application de bureau) : écrit les contours de découpe sur le calque 0 et le contour de la tôle sur un calque de référence non découpé. Cases à cocher : « Un seul fichier DXF » (place toutes les tôles côte à côte dans un seul fichier au lieu d'un DXF par tôle) et « Avec étiquettes de pièces » (ajoute le calque non découpé ETIQUETAS). Les fichiers existants dans le dossier ne sont jamais écrasés — les nouveaux exports sont numérotés automatiquement (_2, _3…).
- Rapport PDF des tôles : page de garde récapitulative suivie d'une page par tôle (ou plan groupé ×N). Options : nom de fichier avec date, taille de police (petite/normale/grande), en-tête modifiable et texte complémentaire, afficher le résumé, tableaux par tôle, tôles par page, orientation (automatique/paysage/portrait), alignement du dessin, date, cotes, étiquettes, palette et logo d'entreprise facultatif (PNG/JPG, avec Retirer le logo).
- Liste des pièces PDF : catalogue tabulaire avec miniatures vectorielles réelles de chaque pièce (fonctionne même avant de lancer un calcul). Options : taille de miniature (petite/moyenne/grande), ordre des lignes (tableau/nom/quantité/surface), pièces actives uniquement et cases de choix des colonnes.
- Image PNG : tôle active ou toutes les tôles, résolution Normale (1600 px) ou Haute (2400 px), palette, cotes et étiquettes.
- Graphique SVG : vecteur proportionnel éditable pour la tôle active ou toutes les tôles, avec palette, cotes et étiquettes.

### Fenêtre Étiquettes QR et calibration d'imprimante

Ouvrez Étiquettes QR pour imprimer des étiquettes adhésives d'identification avec codes QR, noms des pièces, dimensions et numéros de tôles :

- Format de planche ou géométrie personnalisée : choisissez un format commercial standard (Avery) ou définissez un format de papier, des colonnes, des lignes, des marges et des espacements personnalisés.
- Ordre et « Commencer à l'étiquette n° » : triez les étiquettes par tôle ou par pièce, et sautez les cases déjà utilisées sur une planche partiellement imprimée.
- Contenu de l'étiquette : ligne de texte facultative, numéro d'ordre de fabrication, case Inclure un code QR et case Tracer un cadre guide.
- Alignement de l'imprimante : réglages fins de décalage horizontal et vertical en millimètres (de −30 mm à +30 mm), ainsi que le bouton « Page de test (100 %) » pour vérifier l'alignement exact sur papier ordinaire avant d'imprimer sur vos planches adhésives.

---

<a id="projects-settings"></a>
## 10. Projets, barre supérieure, diagnostic, À propos, mises à jour et soutien

Enregistrez et rouvrez vos projets en toute sécurité, vérifiez les mises à jour, exportez les journaux anonymes et soutenez le développement.

### Enregistrement de projets et protection contre la perte de modifications

Cliquez sur Enregistrer (ou ouvrez son menu déroulant pour Enregistrer sous…) afin de sauvegarder votre projet dans un fichier .json compact contenant toutes les pièces, les tôles et les options du projet (y compris le délignage, la disposition des pièces et la chute minimale). Cochez « Inclure le résultat lors de l'enregistrement » si vous souhaitez également sauvegarder le dernier plan calculé dans le fichier.

Chaque modification des pièces, des tôles ou des options peut être annulée (Ctrl+Z) ou rétablie (Ctrl+Y). Dès que vous créez un nouveau projet, ouvrez un autre fichier ou fermez la fenêtre avec des modifications non enregistrées, une boîte de confirmation protège votre travail.

### Journal de diagnostic, À propos, mises à jour et soutien volontaire

Accessibles depuis le menu principal (⋮) en haut à droite :

- Journal de diagnostic : enregistre des événements techniques anonymes pour aider à diagnostiquer les anomalies, avec boutons Copier et Exporter. Les chemins et noms de fichiers ne sont jamais inclus.
- Fenêtre À propos : affiche la version de l'application, les licences open source tierces, un lien pour soutenir le projet et « Rechercher des mises à jour » (se connecte à Internet uniquement lorsque vous cliquez sur le bouton, affiche la progression du téléchargement et rappelle d'enregistrer avant l'installation).
- Soutenir le projet (PayPal) : fenêtre de don volontaire accessible depuis le menu et À propos, accompagnée d'un rappel cordial toutes les 100 ouvertures. Elle n'ouvre jamais le navigateur automatiquement et ne bloque jamais votre travail.

---

<a id="shortcuts-troubleshooting"></a>
## 11. Raccourcis clavier et dépannage

Travaillez plus vite grâce aux raccourcis clavier et résolvez les problèmes les plus fréquents liés aux DXF, à l'imbrication, aux unités ou à l'impression.

### Raccourcis clavier

Disponibles dans toute l'application :

- F1 : ouvrir ce Manuel d'utilisation.
- Ctrl + S / Ctrl + Shift + S : enregistrer le projet / enregistrer le projet sous…
- Ctrl + O : ouvrir un projet existant.
- Ctrl + Z / Ctrl + Y : annuler ou rétablir les modifications sur les pièces, les tôles et les options.
- Esc : fermer la fenêtre, le menu ou le manuel actif.
- Ctrl + molette de la souris : zoomer ou dézoomer sur le plan des tôles.
- Double-clic sur l'en-tête du manuel : agrandir ou restaurer la fenêtre du manuel.

### Problèmes courants et solutions

Vérifiez ces pistes rapides en cas de comportement inattendu :

- Pièce marquée comme invalide : ouvrez le DXF dans votre logiciel CAO et vérifiez que le contour extérieur est bien fermé, sans auto-intersection ni micro-ouverture.
- Avertissement de pièce trop grande : vérifiez que la pièce tient dans la tôle après déduction du délignage (Paramètres → Optimisation) et de la marge au bord (Options d'imbrication), ou activez Tous les 90° / Rotation libre.
- Calcul lent en Rotation libre : testez d'abord Tous les 90°, ou n'attribuez Rotation libre qu'aux pièces inclinées ou courbes plutôt qu'à l'ensemble des pièces.
- Fractions refusées : vérifiez que Pouces (in) est bien activé dans Paramètres → Général (ou dans la fenêtre Importer lors de l'import de tôles).
- Étiquettes QR décalées : imprimez la « Page de test (100 %) » depuis Étiquettes QR et ajustez les décalages horizontal/vertical en millimètres jusqu'à ce que les cadres guides coïncident avec votre planche d'étiquettes.
