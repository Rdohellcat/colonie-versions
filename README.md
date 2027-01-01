# Colonie

Versions jouables de Colonie, un jeu de gestion de colonie pour Windows et Android.

Tu guides quelques familles installées au bord d'une rivière. Il faut les nourrir, les loger et les chauffer avant l'hiver, puis faire grandir le village, génération après génération. Chaque habitant a un nom, un âge, une famille et un métier.

![Un village en été, au bord de la rivière](images/guide/village.jpg)

Le jeu est solo et se joue sans connexion. Ce guide décrit la version 0.19.0, sur Windows et Android.

## Sommaire

- [Installer le jeu](#installer-le-jeu)
- [Commencer une partie](#commencer-une-partie)
- [Ta première année](#ta-première-année)
- [L'écran de jeu](#lécran-de-jeu)
- [Commandes](#commandes)
- [Les ressources](#les-ressources)
- [Les bâtiments](#les-bâtiments)
- [Chemins et ponts](#chemins-et-ponts)
- [Maîtriser l'eau](#maîtriser-leau)
- [Les habitants](#les-habitants)
- [Les métiers](#les-métiers)
- [Les saisons](#les-saisons)
- [Les dangers](#les-dangers)
- [Fortifications et pillards](#fortifications-et-pillards)
- [Statistiques](#statistiques)
- [Sauvegardes et mises à jour](#sauvegardes-et-mises-à-jour)
- [Conseils](#conseils)

## Installer le jeu

**Sur Windows** : télécharger [`Colonie-Windows.zip`](Colonie-Windows.zip?raw=true), l'extraire, puis lancer `Colonie.exe`, en laissant `Colonie.pck` à côté.
Ensuite, le jeu se met à jour tout seul au lancement.

Si Windows affiche « Windows a protégé votre ordinateur », c'est parce que le programme n'est pas signé : clique sur « Informations complémentaires », puis « Exécuter quand même ».

**Sur Android** (7 ou plus) : ouvrir [`Colonie-Android.apk`](Colonie-Android.apk?raw=true) sur le téléphone et autoriser l'installation.
Sur Android, pas de mise à jour automatique : installer le nouvel APK par-dessus l'ancien, sans désinstaller. Désinstaller le jeu effacerait tes parties.

## Commencer une partie

<img src="images/guide/menu.jpg" width="560" alt="Le menu, avec les trois niveaux et les options">

| | Facile | Moyen | Dur |
|---|---|---|---|
| Familles | 6, déjà logées | 5, à loger | 4, à loger |
| Stockage de départ | Entrepôt | Entrepôt | Chariot, plus petit |
| Nourriture au départ | 12 mois | 6 mois | 5 mois |
| Récoltes, pêche et chasse | +20 % | -10 % | -25 % |
| Gel | environ 2 mois | environ 3 mois | un peu plus de 3 mois |
| Maladies et accidents | rares | normaux | fréquents |

Trois options s'ajoutent au niveau choisi :

- **Saisons rudes** : tempêtes, gels précoces, sécheresses et vagues de grand froid.
- **Attaques de pillards** : elles ne commencent qu'une fois les [fortifications](#fortifications-et-pillards) débloquées. Cette option se change aussi en cours de partie, dans le menu.
- **Épidémies** : activée au départ. Plus il y a d'habitants logés au même endroit, plus le risque est grand. Elle se change aussi en cours de partie.

Pour une première partie, prends Facile, sans saisons rudes ni attaques.

## Ta première année

La partie commence au printemps. Une année dure 15 minutes à la vitesse ×1, et l'hiver arrive au bout de 11 minutes environ.

**1. Donne du travail aux manœuvres.** Avec *Couper* et *Ramasser*, en bas à droite, glisse sur les arbres et les rochers. Les cases marquées passent en jaune et les manœuvres s'en occupent.

![Des arbres et des rochers marqués en jaune](images/guide/ordres.jpg)

**2. Construis une cabane de cueillette** en pleine forêt, puis affecte des cueilleurs avec le bouton **+** du panneau des métiers. Ne coupe pas les arbres autour : c'est là que l'on cueille.

**3. Construis des maisons**, une par famille. La case jaune montre l'entrée, à laisser libre. **R** fait tourner le bâtiment.

![Une maison en vert, prête à être posée, avec son entrée en jaune](images/guide/poser.jpg)

**4. Avant l'hiver, construis l'abri du bûcheron** et affecte quelqu'un. Passe la souris sur la flamme, en haut, pour voir combien de bois de chauffage un hiver demande.

**5. Dans les deux premières années, trouve du fer et construis une forge** : les outils du départ s'usent en deux ans environ.

**6. Ensuite**, ajoute des champs, un puits, un hôpital, une école et une église, avec quelqu'un dans chacun.

## L'écran de jeu

![L'écran de jeu, avec des repères numérotés](images/guide/ecran.jpg)

1. **La date et la température.** La barre avance avec la saison.
2. **Les ressources** en stock. Un nombre passe en doré quand le stockage est plein. Un clic ouvre les courbes.
3. **La population et le bien-être** moyen.
4. **La vitesse du jeu**, les statistiques et le menu.
5. **Les métiers** : personnes en poste et postes ouverts. **−** et **+** en retirent ou en ajoutent. Un métier apparaît quand son bâtiment est construit.
6. **Les constructions**, rangées en sous-menus : maison et stock, nourriture, bois, pierre et fer, ateliers, services, terrain (chemins, pont, canal et barrage) et fortifications.
7. **Les ordres** : couper, ramasser, effacer. Ils restent affichés dans tous les sous-menus.

Les alertes s'affichent sous les métiers, les plus graves en premier : nourriture qui manque, habitants sans maison, bâtiment sans personne.

Clique sur un bâtiment ou un habitant pour ouvrir sa fiche, à droite.

## Commandes

| Action | Clavier et souris | Écran tactile |
|---|---|---|
| Déplacer la vue | ZQSD, flèches ou clic droit glissé | Glisser un doigt |
| Zoomer | Molette | Écarter ou rapprocher deux doigts |
| Voir une fiche | Clic | Toucher |
| Utiliser un outil | Clic ou glisser | Un doigt ; deux doigts bougent la vue |
| Poser un bâtiment | Clic | Glisser l'aperçu, puis *Poser* ; glisser à côté bouge la vue |
| Tourner un bâtiment | R | Bouton Tourner |
| Quitter l'outil | Clic droit ou Échap | Bouton Terminer |
| Garder le même bâtiment en main | Maj en cliquant (automatique pour les maisons et les champs) | |
| Pause | Espace | Bouton Pause |
| Vitesse ×1, ×2, ×5 | 1, 2, 3 | Boutons en haut |
| Statistiques | T | Bouton Stats |
| Sauvegarder | F5 | Menu |
| Diagnostic des lenteurs | F3 ou Menu | |
| Couper le son | M | Volume dans le menu |
| Menu | Échap | Bouton Menu |

Sur téléphone, le panneau des métiers s'ouvre avec le bouton *Métiers*, et démolir un bâtiment demande de le toucher deux fois.

![Le jeu sur téléphone, avec ses boutons Fermer, Tourner et Poser](images/guide/android.jpg)

## Les ressources

| | Ressource | D'où elle vient | À quoi elle sert |
|---|---|---|---|
| <img src="images/guide/icones/ico_nourriture.png" width="28" alt=""> | **Nourriture** | Cueillette, pêche, champs, moulin, chasse | Un adulte mange environ 90 par an, un enfant 54 |
| <img src="images/guide/icones/ico_chauffage.png" width="28" alt=""> | **Bois de chauffage** | Abri du bûcheron | Chauffer les maisons quand il gèle |
| <img src="images/guide/icones/ico_bois.png" width="28" alt=""> | **Bois** | Arbres marqués, maison forestière | Construire, fendre, forger |
| <img src="images/guide/icones/ico_pierre.png" width="28" alt=""> | **Pierre** | Rochers gris, carrière | Construire, paver |
| <img src="images/guide/icones/ico_fer.png" width="28" alt=""> | **Fer** | Rochers roux, mine de fer | Outils, portes, donjon |
| <img src="images/guide/icones/ico_outils.png" width="28" alt=""> | **Outils** | Forge | Sans outil, on travaille 40 % moins vite |
| <img src="images/guide/icones/ico_fourrures.png" width="28" alt=""> | **Fourrures** | Cabane de chasse | Manteaux |
| <img src="images/guide/icones/ico_manteaux.png" width="28" alt=""> | **Manteaux** | Atelier du tisserand | Dehors, on perd 30 % de chaleur en moins |

Tout passe par l'entrepôt le plus proche. Un deuxième entrepôt près des lieux de travail raccourcit beaucoup les trajets.

Le minerai de fer se ramasse à la main sur les rochers roux, mais la mine est bien plus rapide.

## Les bâtiments

Les manœuvres apportent les matériaux, puis les bâtisseurs construisent. Dans la fiche d'un chantier, tu peux le rendre prioritaire ou le mettre en pause. Démolir un bâtiment terminé rend la moitié de ses matériaux.

### Se loger et vivre

| | Bâtiment | Coût | Postes | À quoi il sert |
|---|---|---|---|---|
| <img src="images/guide/icones/maison.png" width="64" alt=""> | **Maison en bois** | 16 bois |  | Loge 5 personnes. Se transforme ensuite en maison en pierre. |
| <img src="images/guide/icones/entrepot.png" width="64" alt=""> | **Entrepôt** | 30 bois, 20 pierre |  | Range 4 000 de nourriture, 500 de chaque matériau et 100 outils, fourrures et manteaux. |
| <img src="images/guide/icones/puits.png" width="64" alt=""> | **Puits** | 4 bois, 20 pierre |  | Donne de l'eau propre à 30 personnes : elles tombent deux fois moins souvent malades. |

<img src="images/guide/fiche-maison.jpg" align="right" width="260" alt="La fiche d'une maison en bois">

<img src="images/guide/icones/maison_pierre.png" width="64" align="left" alt=""> **La maison en pierre.** Clique sur une maison en bois, puis sur *Transformer en maison en pierre* : 70 pierre et 8 bois. Elle brûle 40 % de bois de chauffage en moins, et la famille reste logée pendant les travaux.

Une maison habitée fume. S'il gèle et qu'elle ne fume plus, elle n'a plus de bois.

**Le puits.** Il sert les maisons dans son cercle. Il suffit à 30 personnes, mais à 12 pendant une sécheresse. Quand deux cercles se chevauchent, les puits se partagent les habitants. Sans puits, on boit l'eau de la rivière et on tombe plus souvent malade.

<br clear="right">

![Un puits et son cercle](images/guide/puits.jpg)

### Se nourrir

| | Bâtiment | Coût | Postes | À quoi il sert |
|---|---|---|---|---|
| <img src="images/guide/icones/cueillette.png" width="64" alt=""> | **Cabane de cueillette** | 12 bois, 2 pierre | 4 cueilleurs | Cueille en forêt du printemps à l'automne, rien en hiver. Rendement complet avec 70 arbres autour. |
| <img src="images/guide/icones/peche.png" width="64" alt=""> | **Cabane de pêche** | 14 bois, 4 pierre | 3 pêcheurs | À poser au bord de l'eau. Produit toute l'année, un peu moins en hiver. |
| <img src="images/guide/icones/champ_4.png" width="64" alt=""> | **Champ** | du travail seulement | 2 fermiers | Semé au printemps, récolté à l'automne. Deux fermiers suffisent à un champ. |
| <img src="images/guide/icones/moulin.png" width="64" alt=""> | **Moulin à eau** | 45 bois, 40 pierre, 10 fer | 1 meunier | Moud la récolte des champs : 30 % de nourriture en plus. Sa roue doit toucher l'eau. |
| <img src="images/guide/icones/chasse.png" width="64" alt=""> | **Cabane de chasse** | 14 bois, 4 pierre | 2 chasseurs | De la viande et des fourrures toute l'année. Rendement complet avec 90 arbres autour. |

Un champ entièrement semé et moissonné donne 640 de nourriture par an en Facile, 480 en Moyen et 400 en Dur. Ce qui reste sur pied en hiver est perdu. Un [canal](#maîtriser-leau) tout près donne 25 % de plus.

Pour choisir où mettre du monde, voici ce qu'une personne a rapporté par an, en moyenne, dans une vraie partie en Moyen : cueilleur 940, pêcheur 560, chasseur 300 (plus les fourrures), fermier 300. Ces chiffres changent avec les trajets et la forêt.

![Les champs mûrs en automne](images/guide/automne.jpg)

### Produire

| | Bâtiment | Coût | Postes | À quoi il sert |
|---|---|---|---|---|
| <img src="images/guide/icones/forestiere.png" width="64" alt=""> | **Maison forestière** | 14 bois, 4 pierre | 3 forestiers | Coupe les arbres adultes et en replante, sans vider la forêt. |
| <img src="images/guide/icones/bucheron.png" width="64" alt=""> | **Abri du bûcheron** | 12 bois, 4 pierre | 2 bûcherons | Transforme 5 bois en 10 bois de chauffage. |
| <img src="images/guide/icones/carriere.png" width="64" alt=""> | **Carrière** | 30 bois, 10 pierre | 4 carriers | De la pierre, sans jamais s'épuiser. Travail dangereux. |
| <img src="images/guide/icones/mine.png" width="64" alt=""> | **Mine de fer** | 40 bois, 25 pierre | 4 mineurs | Du fer, sans jamais s'épuiser. Travail dangereux. |
| <img src="images/guide/icones/forge.png" width="64" alt=""> | **Forge** | 25 bois, 30 pierre | 2 forgerons | Fait un outil avec 2 bois et 2 fer. |
| <img src="images/guide/icones/atelier.png" width="64" alt=""> | **Atelier du tisserand** | 25 bois, 15 pierre | 2 tisserands | Fait un manteau avec 2 fourrures. |

**La maison forestière** a trois consignes : *Équilibré*, *Couper* et *Replanter*. Le cercle montre la zone où elle travaille.

![La maison forestière, son cercle et ses trois consignes](images/guide/forestiere.jpg)

### Prendre soin des habitants

| | Bâtiment | Coût | Postes | À quoi il sert |
|---|---|---|---|---|
| <img src="images/guide/icones/ecole.png" width="64" alt=""> | **École** | 40 bois, 50 pierre | 1 instituteur | Instruit 20 enfants à la fois, dès 6 ans. Devenus adultes, ils travaillent jusqu'à 25 % mieux. |
| <img src="images/guide/icones/eglise.png" width="64" alt=""> | **Église** | 45 bois, 110 pierre | 1 prêtre | Chaque visite rend 35 points de bien-être. |
| <img src="images/guide/icones/hopital.png" width="64" alt=""> | **Hôpital** | 45 bois, 80 pierre | 1 médecin | Soigne 6 malades à la fois. |

Ces trois bâtiments ne servent à rien sans leur instituteur, leur prêtre ou leur médecin.

## Chemins et ponts

| | Chemin | On marche | Coût par case |
|---|---|---|---|
| <img src="images/guide/icones/chemin_terre.png" width="56" alt=""> | **Chemin de terre** | 25 % plus vite | du travail seulement |
| <img src="images/guide/icones/chemin_pierre.png" width="56" alt=""> | **Chemin de pierre** | 50 % plus vite | 2 pierre |
| <img src="images/guide/icones/chemin_pave.png" width="56" alt=""> | **Route pavée** | 100 % plus vite | 6 pierre |
| <img src="images/guide/icones/pont_x.png" width="56" alt=""> | **Pont en bois** | 25 % plus vite | 5 bois |

Glisse pour tracer un chemin. Un meilleur chemin se trace par-dessus l'ancien. Commence par relier l'entrepôt aux lieux de travail.

Pour un pont, clique sur la rivière : le jeu choisit la traversée la plus courte. Tu peux aussi glisser d'une rive à l'autre. Un pont mesure 16 cases au plus et ouvre toute l'autre rive.

![Un pont en bois au-dessus de la rivière](images/guide/pont.jpg)

## Maîtriser l'eau

<img src="images/guide/icones/ico_canal.png" width="40" align="left" alt=""> **Creuser un canal.** Dans le sous-menu *Terrain*, glisse depuis la rivière ou depuis un autre canal. Les bâtisseurs creusent en partant de l'eau. Chaque case coûte 2 bois et 3 pierre. Si le tracé croise un chemin, ils y posent un pont en bois (5 bois de plus). Pour reboucher un canal, utilise *Effacer*, en commençant par le bout.

![Un canal tiré de la rivière jusqu'à un champ, et un moulin sur la berge](images/guide/canal.jpg)

**Irriguer.** Un champ à deux cases au plus d'un canal donne 25 % de plus, et la sécheresse lui prend deux fois moins de semis. Être au bord de la rivière ne suffit pas : il faut un canal.

**Moudre le grain.** Le moulin à eau transforme la récolte des champs en farine, soit 30 % de nourriture en plus. Sa roue doit toucher la rivière ou un canal : pendant la pose, son côté est en bleu, et **R** le fait tourner. La cueillette, la pêche et la chasse ne passent pas au moulin. Le meunier porte 150 de grain par voyage : place le moulin du même côté de la rivière que ton entrepôt, le plus près possible à pied.

<img src="images/guide/icones/ico_barrage.png" width="40" align="left" alt=""> **Construire un barrage.** Dans le sous-menu *Terrain*, montre la rivière : le barrage va tout seul d'une rive à l'autre, et **R** change son sens. Il coûte 60 bois, 80 pierre et 30 fer, plus 10 bois et 30 pierre par case de rivière, sur 12 cases au plus. Il se pose dès le début du jeu et ne compte pas pour débloquer les fortifications.

![Un barrage, sa retenue et un moulin à son pied](images/guide/barrage.jpg)

- **Réserve.** Les canaux qui partent de la retenue irriguent à quatre cases au lieu de deux, et la sécheresse ne prend rien à leurs champs.
- **Moulin.** Si sa roue touche l'eau sous le barrage, à six cases au plus, il donne 50 % de nourriture en plus au lieu de 30 %.
- **Passage.** On traverse la rivière sur sa crête. Les pillards aussi.

En échange, l'eau noie les terres basses en amont, sur 12 cases de rivière environ. Pendant la pose, elles sont en bleu : arbres, rochers et chemins y seront perdus. Le jeu refuse de noyer un bâtiment, un mur ou l'accès d'un pont, et le montre en rouge. Si tu démolis le barrage, les terres réapparaissent, nues. Rebouche d'abord les canaux qui partent de la retenue.

**Entourer le village de douves.** Les pillards ne traversent pas l'eau.

1. Pose d'abord un pont-levis (sous-menu *Fortifications*) là où tu veux passer.
2. Trace le canal autour du village, en passant par le pont-levis. La rivière peut compléter le tour.
3. N'y laisse pas de pont en bois : les pillards l'empruntent.

Le pont-levis se lève seul quand des pillards approchent, et se baisse après l'attaque. Sa fiche permet aussi de le garder levé ou baissé. **Levé, il bloque aussi tes habitants** : ceux qui sont dehors y restent, et ceux qui sont dedans ne sortent plus. Garde donc de la nourriture et un entrepôt à l'intérieur. Devant l'eau, les pillards attendent un moment, puis repartent. Un entrepôt resté dehors peut toujours être pillé. Si une tour, une muraille ou une palissade le touche, il devient une arche de pierre qui s'y raccorde.

![Un village entouré de douves](images/guide/douves.jpg)

## Les habitants

<img src="images/guide/fiche-habitant.jpg" align="right" width="280" alt="La fiche d'une habitante">

**Le temps passe vite pour eux** : ils vieillissent de 5 ans par année de jeu. Un enfant travaille à 14 ans, et on peut mourir de vieillesse après 60 ans.

**Les familles.** Deux jeunes adultes de familles différentes s'installent ensemble dès qu'une maison est **vide**. Les enfants naissent dans une maison où il reste une **place libre**, si le village a au moins deux mois de nourriture. Pour grandir, construis donc régulièrement des maisons.

**Leurs besoins.** Satiété, chaleur et santé se lisent sur leur fiche. Ils mangent, se réchauffent et se soignent seuls, si le village a de quoi.

**Le bien-être** tourne autour de 50 %. Au-dessus, on travaille jusqu'à 15 % mieux ; en dessous, jusqu'à 20 % moins bien. La faim, le froid, la maladie et le manque de maison le font baisser. L'église le remonte.

**Le talent.** On apprend son métier en travaillant : après 4 ans, on le maîtrise et on y est 30 % plus efficace. Changer quelqu'un de métier ne lui fait pas perdre ce qu'il a appris.

**Les outils et les manteaux** s'usent. Un outil dure deux ans et demi, moitié moins à la mine et à la carrière. Un manteau dure trois ans.

Quand quelqu'un meurt, un manœuvre reprend son poste. Garde toujours quelques manœuvres.

<br clear="right">

## Les métiers

| | Métier | Travail |
|---|---|---|
| <img src="images/guide/icones/hab_manoeuvre.png" width="30" alt=""> | **Manœuvre** | Livre les chantiers, coupe les arbres marqués, ramasse les pierres. Toute personne sans métier est manœuvre. |
| <img src="images/guide/icones/hab_batisseur.png" width="30" alt=""> | **Bâtisseur** | Construit bâtiments, chemins, ponts, canaux, barrages et murs, et répare les murs. |
| <img src="images/guide/icones/hab_cueilleur.png" width="30" alt=""> | **Cueilleur** | Rapporte à manger de la forêt. |
| <img src="images/guide/icones/hab_fermier.png" width="30" alt=""> | **Fermier** | Sème et moissonne, puis aide les manœuvres le reste de l'année. |
| <img src="images/guide/icones/hab_meunier.png" width="30" alt=""> | **Meunier** | Moud le grain des champs en farine. |
| <img src="images/guide/icones/hab_pecheur.png" width="30" alt=""> | **Pêcheur** | Pêche toute l'année. |
| <img src="images/guide/icones/hab_chasseur.png" width="30" alt=""> | **Chasseur** | Rapporte viande et fourrures. |
| <img src="images/guide/icones/hab_forestier.png" width="30" alt=""> | **Forestier** | Coupe et replante. |
| <img src="images/guide/icones/hab_bucheron.png" width="30" alt=""> | **Bûcheron** | Fend le bois de chauffage. |
| <img src="images/guide/icones/hab_carrier.png" width="30" alt=""> | **Carrier** | Extrait la pierre. Use son outil deux fois plus vite. |
| <img src="images/guide/icones/hab_mineur.png" width="30" alt=""> | **Mineur** | Extrait le fer. Use son outil deux fois plus vite. |
| <img src="images/guide/icones/hab_forgeron.png" width="30" alt=""> | **Forgeron** | Fait les outils. Un seul suffit à une quarantaine d'adultes. |
| <img src="images/guide/icones/hab_tisserand.png" width="30" alt=""> | **Tisserand** | Coud les manteaux. |
| <img src="images/guide/icones/hab_instituteur.png" width="30" alt=""> | **Instituteur** | Fait la classe. |
| <img src="images/guide/icones/hab_pretre.png" width="30" alt=""> | **Prêtre** | Tient l'église. Sans lui, personne n'y va. |
| <img src="images/guide/icones/hab_medecin.png" width="30" alt=""> | **Médecin** | Soigne les malades. |
| <img src="images/guide/icones/hab_garde.png" width="30" alt=""> | **Garde** | Tire sur les pillards depuis une tour ou le donjon. Pendant une attaque, il y reste. |

Change les métiers avec **−** et **+**, ou choisis une personne précise depuis sa fiche.

## Les saisons

| Saison | Ce qui change |
|---|---|
| **Printemps** | On sème les champs. |
| **Été** | Meilleure saison pour la cueillette. Une maladie peut toucher un champ. |
| **Automne** | On moissonne, avant la première neige. C'est aussi la meilleure saison pour la chasse. |
| **Hiver** | Plus de cueillette, moins de pêche, deux fois plus de malades. Les maisons brûlent du bois de chauffage. |

![Le même village sous la neige](images/guide/hiver.jpg)

Bois de chauffage à prévoir pour un hiver, par maison habitée :

| | Facile | Moyen | Dur |
|---|---|---|---|
| Maison en bois | 14 | 27 | 38 |
| Maison en pierre | 8 | 16 | 23 |

### Avec l'option Saisons rudes

- **Tempête** : on se déplace bien plus lentement, et des arbres sont abattus.
- **Sécheresse**, en été : un tiers des semis est perdu (deux fois moins près d'un canal, rien si un barrage l'alimente), et la cueillette et les puits donnent moins.
- **Gel précoce**, en automne : la moitié de ce qui n'est pas encore moissonné est perdue.
- **Grand froid**, en hiver : les maisons brûlent plus de bois.

![Une tempête sur le village](images/guide/tempete.jpg)

## Les dangers

- **La faim et le froid** tuent vite. Ce sont les deux premiers dangers d'une partie.
- **La maladie** se transmet surtout dans une même maison. On peut guérir seul, mais un médecin à l'hôpital est bien plus sûr. Un puits réduit le risque de moitié.
- **Les épidémies** partent des quartiers très peuplés. Le risque est nul jusqu'à 25 habitants logés à moins de 8 cases les uns des autres, puis il monte avec chaque habitant de plus. Clique sur une maison pour voir combien de monde vit autour et le risque du quartier. Une fois déclarée, l'épidémie passe de voisin en voisin.
  - **L'éviter** : bâtis plusieurs quartiers espacés plutôt qu'un seul très serré.
  - **L'arrêter** : garde un médecin à l'hôpital. Sans lui, elle peut toucher presque tout le village et tuer une personne sur dix. L'eau du puits réduit la contagion de 40 %.
  - Un habitant guéri est protégé jusqu'à la fin, puis le village a un an de répit.
- **Les maladies des champs** détruisent, certains étés, de 25 à 60 % d'un champ. Ne compte pas seulement sur les champs.
- **Les accidents** à la mine et à la carrière peuvent être mortels. N'y laisse pas du monde sans raison quand le stock est bon.

## Fortifications et pillards

Les fortifications se débloquent quand chacun des 17 bâtiments du village a été construit au moins une fois. L'onglet indique où tu en es.

![Un village fermé par une muraille, avec ses tours et son donjon](images/guide/village-fortifie.jpg)

| | Ouvrage | Coût | À quoi il sert |
|---|---|---|---|
| <img src="images/guide/icones/palissade_5.png" width="64" alt=""> | **Palissade** | 3 bois par case | Un mur rapide à dresser. |
| <img src="images/guide/icones/muraille_5.png" width="64" alt=""> | **Muraille** | 10 pierre par case | Quatre fois plus solide. Se trace par-dessus une palissade pour la remplacer. |
| <img src="images/guide/icones/porte_x.png" width="64" alt=""> | **Porte** | 8 bois, 4 fer | Le seul passage pour les habitants. Les pillards la visent. |
| <img src="images/guide/icones/pont_levis.png" width="64" alt=""> | **Pont-levis** | 80 bois, 100 pierre, 50 fer | Le passage d'un village entouré d'un canal. Levé, il ne laisse passer personne, tes habitants non plus. |
| <img src="images/guide/icones/tour.png" width="64" alt=""> | **Tour de guet** | 20 bois, 60 pierre | 2 gardes, qui tirent jusqu'à 9 cases. Se pose aussi sur un mur ou contre une porte. |
| <img src="images/guide/icones/donjon.png" width="64" alt=""> | **Donjon** | 400 pierre, 60 fer | 4 gardes, qui tirent jusqu'à 11 cases. Chaque pillard emporte deux fois moins. |

**Construire une enceinte :**

1. Pose d'abord une porte.
2. Trace le mur en glissant, en passant par la porte. La rivière, les canaux et les bâtiments peuvent compléter l'enceinte.
3. Place une tour à côté de chaque porte, et affecte des gardes.

Avec un donjon et une enceinte fermée, ta colonie devient un village fortifié.

![L'onglet Fortifications](images/guide/fortifications.jpg)

**Les pillards**, si l'option est active, viennent une première fois environ 8 mois après le déblocage, puis tous les 9 à 15 mois. La bande grossit avec ton village et à chaque attaque. Ils ne blessent personne : ils volent dans les réserves ce que tu as en plus grande quantité, puis s'enfuient. Avec des gardes en poste, tu es prévenu plus tôt. Juste avant l'attaque, tous les gardes rejoignent leur tour et y restent : ils y mangent et s'y réchauffent sur les réserves du village. Une bande qui perd trop de monde renonce, et les bâtisseurs relèvent les murs tombés.

![Des pillards devant une porte défendue par une tour](images/guide/attaque.jpg)

## Statistiques

La touche **T** ouvre quatre onglets. Les trois premiers se lisent sur 3 mois à 10 ans.

**Ressources** : le stock, ce qui entre et ce qui sort chaque mois.

![Les courbes des ressources](images/guide/stats-ressources.jpg)

**Population** : adultes, enfants, logements, et combien d'enfants seront bientôt en âge de travailler.

![Les courbes de la population](images/guide/stats-population.jpg)

**Bien-être** : ce qui pèse sur le moral, et des conseils pour l'améliorer.

![Le bien-être et ses conseils](images/guide/stats-bien-etre.jpg)

**Bâtiments** : ce que chaque bâtiment a produit cette année et l'an dernier, et sa part dans la production du village. Un clic sur un bâtiment le montre sur la carte. Sa fiche donne les mêmes chiffres.

![La production de chaque bâtiment](images/guide/stats-batiments.jpg)

## Sauvegardes et mises à jour

Le jeu sauvegarde seul à chaque saison et en quittant, sans toucher à ta sauvegarde manuelle (F5). Les parties se rechargent depuis le menu.

Sous Windows, elles sont dans `%APPDATA%\Godot\app_userdata\Colonie\sauvegardes`. Une partie ne passe pas d'un PC à un téléphone.

Au lancement, la version Windows regarde ici si une version plus récente existe, puis l'installe. C'est son seul accès à Internet, et tes parties ne sont pas touchées. En cas de souci, la version d'avant est gardée dans `Colonie.pck.ancien`. La version Android n'accède jamais à Internet.

`version.json` et `Colonie-<version>.pck` servent à cette mise à jour sous Windows.

## Conseils

- **Regarde la nourriture sur un an**, pas sur le stock du jour. En la survolant, tu vois ce que le village mange par an.
- **Varie les sources de nourriture** : la cueillette s'arrête en hiver, un champ peut tomber malade, la pêche continue toute l'année.
- **Rapproche tout** : maisons, entrepôt et lieux de travail. Le temps passé à marcher est perdu pour le travail.
- **N'agrandis pas trop vite** : des maisons vides amènent vite des enfants, qui mangent avant de travailler.
- **Garde des manœuvres libres** : sans eux, aucun matériau n'arrive aux chantiers.
- **Mets en pause** (Espace) pour réfléchir : tu peux donner tous tes ordres pendant la pause.

Le jeu rame ? Le jeu écrit tout seul un fichier de relevés à chaque lancement : FPS, temps de calcul, à-coups, erreurs, état du village et matériel du PC, sans ton nom. Joue quelques minutes, appuie sur **F3** (ou *Diagnostic FPS* dans le menu), puis *Fichier à envoyer* : le dossier s'ouvre. Glisse le fichier le plus récent dans une issue. Rien n'est envoyé tout seul. L'affichage F3 peut rester ouvert pendant que tu joues.

Une idée ou un problème ? Ouvre une [issue](https://github.com/Rdohellcat/colonie-versions/issues).
