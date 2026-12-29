# Blocs et plans éprouvés

Ces cotes et ces lots ont passé le contrôle du configurateur sans avertissement.
Pars d'eux pour une demande ouverte, puis adapte-les à l'enveloppe lue : la porte, les
fenêtres et les longueurs de mur changent d'un projet à l'autre. Ne les recopie pas en
aveugle, et ne les impose pas si le programme appelle autre chose.

Longueurs intérieures courantes : 5,19 m de long ; 2,14, 2,75 ou 3,36 m de profond.
La lecture donne les vraies.

## Porte coulissante (`pocket`)

Le panneau se range dans la cloison, il lui faut donc sa place. Avec L la longueur de
la cloison et w la largeur de la porte, `position` (le centre) doit être :

- charniere debut : entre 1,5 × w + 0,10 et L − w/2 − 0,10
- charniere fin : entre w/2 + 0,10 et L − 1,5 × w − 0,10

La cloison mesure donc au moins 2 × w + 0,20. Exemple : L 2,14 et w 0,66 donnent 1,09 à
1,71 (debut) ou 0,43 à 1,05 (fin).

## Salle de bain

| Bloc | Intérieur | Composition |
|---|---|---|
| En travers, module de 2,14 | 0,95 de large × 2,14 | douche `corner-32-round` au coin d'un bout ; toilette au coin de l'autre bout ; lavabo `narrow` à côté de la toilette, sur le même mur, à 0,48 du coin ; porte 0,66 au milieu |
| En L, module de 2,75 ou plus | 1,40 × 1,75 | douche au coin ; lavabo `narrow` à côté d'elle ; toilette sur l'autre mur extérieur, à 1,13 du coin ; porte 0,61 dans la cloison de 1,40 |
| Avec buanderie | 2,05 × 2,05 | douche et laveuse-sécheuse au même mur, un passage entre les deux ; lavabo `std` et toilette face à face, plus près de la porte ; porte 0,71 |

Le lavabo placé en face de la porte ou de la douche, dans un bain en travers, bloque
la toilette : garde-le à côté d'elle.

## Chambre fermée pour deux

Le lit contre le mur du bout, centré, un chevet de chaque côté : chacun se lève de son
côté.

| Profondeur du module | Lit | Cloison à partir du bout |
|---|---|---|
| 2,14 | un seul côté accessible, le dire | 2,75 (grand), 2,65 (double) |
| 2,75 et plus | grand ou double, deux côtés | 2,65 |
| 2,75 et plus, rangement de 0,45 au pied | grand | 3,10 |

Dans un seul module de 5,19, cette chambre laisse environ 2,4 m pour tout le reste :
propose d'abord mezzanine, lit escamotable ou deuxième module.

## Plan A : un module peu profond (2,14), couple, court séjour

Bain au bout droit, cuisine au mur bas contre lui avec un comptoir entre évier et
cuisinière, séjour à gauche sous la mezzanine, table à la fenêtre, crochets à l'entrée.
Les quatre premières retouches ne servent que sur une coquille sans ouvertures.

```json
[
{"ajouter_galerie":{"module":"h1","mur":"front","longueur":3.0}},
{"ajouter_ouverture":{"module":"h1","mur":"front","type":"door","le_long":1.5}},
{"ajouter_ouverture":{"module":"h1","mur":"left","type":"window","le_long":0.55,"largeur":1.0}},
{"ajouter_ouverture":{"module":"h1","mur":"front","type":"window","le_long":2.75,"largeur":1.0}},
{"ref":"c","cloison":{"module":"h1","de":{"mur":"back","le_long":4.19},"a":{"mur":"front","le_long":1.0},"porte":{"type":"pocket","position":1.0,"largeur":0.66,"charniere":"fin"}}},
{"ajouter":{"module":"h1","kind":"shower","variant":"corner-32-round","coin":["back","right"]}},
{"ajouter":{"module":"h1","kind":"toilet","variant":"standard","coin":["front","right"]}},
{"ajouter":{"module":"h1","kind":"sink","variant":"narrow","contre":"front","le_long":0.48}},
{"cuisine":{"module":"h1","contre":"back","le_long":1.94,"hautes":true,"hotte":true,"unites":[{"kind":"stove","variant":"induction-2-convection"},{"kind":"base","variant":"45"},{"kind":"sink","variant":"std"},{"kind":"fridge","variant":"4.5"}]}},
{"ajouter":{"module":"h1","kind":"loftBed","variant":"double","coin":["front","left"]}},
{"ajouter":{"module":"h1","kind":"sofa","variant":"std","coin":["left","front"]}},
{"ref":"t","ajouter":{"module":"h1","kind":"table","variant":"60x60","contre":"front","le_long":2.72}},
{"ajouter":{"module":"h1","kind":"chair","variant":"std","autour":"@t","places":2}},
{"ajouter":{"module":"h1","kind":"coatHooks","variant":"std","contre":"@c","cote":"pos","le_long":1.42}}
]
```

**Bout du séjour avec une fenêtre basse** (allège sous 0,80, comme au SEDNΔ) : le divan
n'y va pas, et ses côtés restent à 0,31 m de cette fenêtre. Mets-le au mur `back`, à la
suite de la cuisine, à moitié sous la mezzanine posée au coin `back`. Validé au SEDNΔ,
bain à gauche, au mur `back` : cuisine `le_long` 1,05 (cuisinière, armoire 30, évier,
frigo 4.5, soit 2,03 m), divan 3,08 ; en façade : table 60x60 à 1,00, une chaise d'un
côté et un banc rond `low` de l'autre.

**Bain à gauche : le plan en miroir** (validé aussi). Échange `left` et `right` ; pour
ce qui longe `front` ou `back`, le nouveau `le_long` est la longueur du mur moins
l'ancien `le_long` moins la largeur de l'élément ; pour les bouts de cloison, la longueur
du mur moins l'ancien `le_long` ; renverse l'ordre des unités de cuisine ; échange `pos`
et `neg`. La porte dans la cloison ne change pas.

## Côtés d'une cloison

`pos` dépend du sens dans lequel tu la traces. Tracée de `back` vers `front`, `pos` est
le côté `left` ; de `left` vers `right`, `pos` est le côté `front`. Dans l'autre sens,
c'est l'inverse. Une erreur ici ne lève aucun avertissement : les crochets de l'entrée se
retrouvent dans le bain. Vérifie-la avant d'envoyer.

## Plan B : deux modules, le jour devant, les pièces fermées derrière (NÜVIK)

C'est le plan retenu par CAMM. Pars de lui pour tout deux-modules joint façade contre
arrière.

- `h1`, devant, 2,75 de profond : une seule aire ouverte, avec toute la lumière.
- `h2`, derrière, 3,36 de profond : **une cloison droite sur toute la profondeur**, et
  une autre en travers. Trois pièces en sortent : la chambre, le bain-buanderie et un
  **vestibule** qui reçoit la porte d'entrée et dessert les deux, sans couloir perdu.
- Le lit a la tête sous la fenêtre centrée, le pied vers la porte. Le bain aligne
  douche, lavabo et toilette sur la cloison de la chambre, laveuse-sécheuse et lingerie
  en face.
- **L'eau est regroupée autant que ce parti le permet** : l'évier est au bout de la
  cuisine, dans l'axe de cette cloison, à environ 2,4 m de la toilette. Le vestibule reste
  entre les deux ; pour un bain dos à dos avec la cuisine, prends le plan C.
- La cuisine prend tout le mur aveugle ; l'îlot remplace la table.

Les deux retouches d'ouvertures demandent l'accord de la personne. S'il y a déjà une
porte dans la jonction, ajoute d'abord `{"retirer":"j1.o1"}`.

```json
[
{"deplacer_ouverture":"h2.o2","le_long":0.53},
{"ajouter_ouverture":{"module":"h2","mur":"back","type":"window","style":"awning","le_long":3.66,"largeur":0.63,"hauteur":0.61,"allege":1.36}},
{"jonction":{"alias":"j1","etat":"fermee","porte":{"type":"arch","position":3.66,"largeur":1.32}}},
{"ref":"n","cloison":{"module":"h2","de":{"mur":"back","le_long":2.75},"a":{"mur":"front","le_long":2.44},"porte":{"type":"pocket","position":2.79,"largeur":0.76,"charniere":"debut"}}},
{"ref":"b","cloison":{"module":"h2","de":{"x":0.15,"z":0.42},"a":{"mur":"right","le_long":2.1},"porte":{"type":"pocket","position":1.42,"largeur":0.61,"charniere":"fin"}}},
{"ajouter":{"module":"h2","kind":"bed","variant":"queen","contre":"back","le_long":0.59}},
{"ajouter":{"module":"h2","kind":"nightstand","variant":"std","contre":"back","le_long":0.0}},
{"ajouter":{"module":"h2","kind":"nightstand","variant":"std","contre":"back","le_long":2.23}},
{"ajouter":{"module":"h2","kind":"dresser","variant":"90","contre":"front","le_long":3.0}},
{"ajouter":{"module":"h2","kind":"desk","variant":"std","contre":"front","le_long":4.09}},
{"ajouter":{"module":"h2","kind":"shower","variant":"corner-32-round","contre":"@n","cote":"neg","le_long":0.0}},
{"ajouter":{"module":"h2","kind":"sink","variant":"narrow-no-mirror","contre":"@n","le_long":0.85,"cote":"neg"}},
{"ajouter":{"module":"h2","kind":"medicineCabinet","variant":"std","contre":"@n","le_long":0.82,"cote":"neg"}},
{"ajouter":{"module":"h2","kind":"toilet","variant":"standard","contre":"@n","le_long":1.45,"cote":"neg"}},
{"ajouter":{"module":"h2","kind":"storage","variant":"60x45x180","contre":"right","le_long":0.0}},
{"ajouter":{"module":"h2","kind":"washerDryer","variant":"side","contre":"right","le_long":0.62}},
{"ajouter":{"module":"h2","kind":"towelBar","variant":"std","contre":"back","le_long":3.68}},
{"ajouter":{"module":"h2","kind":"coatHooks","variant":"std","contre":"@b","cote":"pos","le_long":0.2}},
{"cuisine":{"module":"h1","contre":"back","le_long":0.0,"hautes":true,"hotte":true,"unites":[{"kind":"tower","variant":"heater-fridge-4.5"},{"kind":"base","variant":"45"},{"kind":"stove","variant":"induction-2-convection"},{"kind":"dishwasher","variant":"std"},{"kind":"sink","variant":"std"}]}},
{"ajouter":{"module":"h1","kind":"kitchenIsland","variant":"150x90","x":-1.1,"z":0.6,"rot":180}},
{"ajouter":{"module":"h1","kind":"roundStool","variant":"high-back","x":-1.98,"z":0.6,"rot":90}},
{"ajouter":{"module":"h1","kind":"roundStool","variant":"high-back","x":-0.2,"z":0.6,"rot":270}},
{"ajouter":{"module":"h1","kind":"pendantLamp","variant":"trio","x":-1.1,"z":0.6,"rot":0}},
{"ajouter":{"module":"h1","kind":"sofaBed","variant":"std","contre":"right","le_long":0.42}},
{"ajouter":{"module":"h1","kind":"coffeeTable","variant":"std","x":1.11,"z":0,"rot":90}},
{"ajouter":{"module":"h1","kind":"pendantLamp","variant":"std","x":1.11,"z":0,"rot":0}},
{"ajouter":{"module":"h1","kind":"floorLamp","variant":"std","contre":"back","le_long":4.79}}
]
```

**Variante à trois places.** Mets l'îlot plus près de la cuisine (`z` 0,31), avec trois
bancs tournés vers elle, dos à la fenêtre. C'est plus convivial, mais l'allée tombe à
0,62 m, ce qui lève un avertissement. Propose-la si la personne veut trois places, et
laisse-la accepter.

**Compromis à dire :** la chambre n'a pas de garde-robe, seulement une commode. Le
divan-lit ouvert demande de tasser la table basse.

**Finitions suggérées :** une couleur par zone, embouveté ocre au jour, bleu brume
(`sky`) à la nuit, plafonds en bois. Ces couleurs ont un supplément : propose, n'impose pas.

### Sans toucher aux fenêtres

Même `h1`. Dans `h2`, la fenêtre arrière de série empêche la cloison droite : remplace
les cloisons, la chambre et le bain par ceux-ci. La chambre y gagne deux grands
rangements ; le bain reste sans fenêtre et ses appareils sont plus loin de l'évier.

```json
[
{"jonction":{"alias":"j1","etat":"fermee","porte":{"type":"arch","position":3.66,"largeur":1.32}}},
{"ref":"b","cloison":{"module":"h2","de":{"x":0.2,"z":0.42},"a":{"mur":"right","le_long":2.1},"porte":{"type":"pocket","position":1.22,"largeur":0.71,"charniere":"fin"}}},
{"ref":"n1","cloison":{"module":"h2","de":{"mur":"back","le_long":3.58},"a":{"x":0.985,"z":0.42}}},
{"ref":"n2","cloison":{"module":"h2","de":{"mur":"front","le_long":2.395},"a":{"x":0.2,"z":0.42},"porte":{"type":"door","position":0.6,"largeur":0.76,"charniere":"debut","sens":"neg"}}},
{"ajouter":{"module":"h2","kind":"shower","variant":"corner-32-round","coin":["right","back"]}},
{"ajouter":{"module":"h2","kind":"washerDryer","variant":"std","contre":"back","le_long":3.66}},
{"ajouter":{"module":"h2","kind":"sink","variant":"narrow","contre":"right","le_long":0.85}},
{"ajouter":{"module":"h2","kind":"toilet","variant":"standard","contre":"right","le_long":1.45}},
{"ajouter":{"module":"h2","kind":"bed","variant":"queen","contre":"left","le_long":1.3}},
{"ajouter":{"module":"h2","kind":"nightstand","variant":"std","contre":"left","le_long":0.83}},
{"ajouter":{"module":"h2","kind":"nightstand","variant":"std","contre":"left","le_long":2.84}},
{"ajouter":{"module":"h2","kind":"storage","variant":"120x45x180","contre":"front","le_long":3.3}},
{"ajouter":{"module":"h2","kind":"storage","variant":"120x45x180","contre":"@n1","cote":"pos","le_long":0.7}},
{"ajouter":{"module":"h2","kind":"coatHooks","variant":"std","contre":"@b","cote":"pos","le_long":0.15}}
]
```

## Plan C : même maison, bain dos à dos avec la cuisine (NÜVIK)

À prendre quand la plomberie compte plus que la largeur de la chambre. Même `h1` que le
plan B.

- **Le bain est derrière la cuisine**, au mur mitoyen : douche, toilette et lavabo y sont
  alignés. L'évier est à moins de 2 m de la toilette.
- **Le vestibule** (environ 1,05 de profond) va de la porte d'entrée au bain, avec
  l'arche et la porte de la chambre au passage. Deux rangées de crochets près de l'entrée.
- **La chambre** a le lit dans le coin du fond, un seul côté libre mais large (0,73), un
  bureau dans une niche au pied, et une **garde-robe fermée** d'environ 1,7 m² : un
  rangement au fond, des crochets sur les deux longs murs.

Les trois retouches d'ouvertures (porte d'entrée, fenêtre arrière, petite fenêtre du bain
au mur `left`) demandent l'accord de la personne. S'il y a déjà une porte dans la
jonction, ajoute d'abord `{"retirer":"j1.o1"}`.

```json
[
{"deplacer_ouverture":"h2.o1","le_long":2.41},
{"deplacer_ouverture":"h2.o2","le_long":2.34},
{"ajouter_ouverture":{"module":"h2","mur":"left","type":"window","style":"awning","le_long":0.83,"largeur":0.5,"hauteur":0.61,"allege":1.36}},
{"jonction":{"alias":"j1","etat":"fermee","porte":{"type":"arch","position":3.66,"largeur":1.32}}},
{"ref":"g","cloison":{"module":"h2","de":{"x":-0.97,"z":0.25},"a":{"mur":"back","le_long":1.625},"porte":{"type":"pocket","position":1.53,"largeur":0.6,"charniere":"debut"}}},
{"ref":"m","cloison":{"module":"h2","de":{"mur":"left","le_long":2.19},"a":{"x":-0.97,"z":-0.51}}},
{"ref":"p","cloison":{"module":"h2","de":{"mur":"front","le_long":2.54},"a":{"x":0.055,"z":0.25},"porte":{"type":"pocket","position":0.41,"largeur":0.61,"charniere":"fin"}}},
{"cloison":{"module":"h2","de":{"x":-0.97,"z":0.25},"a":{"x":0.055,"z":0.25}}},
{"ref":"b","cloison":{"module":"h2","de":{"x":0.055,"z":0.61},"a":{"mur":"right","le_long":2.29},"porte":{"type":"pocket","position":0.61,"largeur":0.71,"charniere":"fin"}}},
{"ajouter":{"module":"h2","kind":"shower","variant":"corner-32-round","coin":["left","front"]}},
{"ajouter":{"module":"h2","kind":"toilet","variant":"standard","contre":"front","le_long":3.8}},
{"ajouter":{"module":"h2","kind":"sink","variant":"narrow-no-mirror","contre":"front","le_long":3.19}},
{"ajouter":{"module":"h2","kind":"medicineCabinet","variant":"std","contre":"front","le_long":3.14}},
{"ajouter":{"module":"h2","kind":"washerDryer","variant":"side","contre":"@m","cote":"pos","le_long":0.07}},
{"ajouter":{"module":"h2","kind":"towelBar","variant":"std","contre":"@p","cote":"neg","le_long":0.76}},
{"ajouter":{"module":"h2","kind":"bed","variant":"queen","contre":"right","le_long":0.0}},
{"ajouter":{"module":"h2","kind":"nightstand","variant":"std","contre":"right","le_long":1.65}},
{"ajouter":{"module":"h2","kind":"desk","variant":"std","contre":"@g","cote":"pos","le_long":0.06}},
{"ajouter":{"module":"h2","kind":"storage","variant":"std","contre":"left","le_long":2.37}},
{"ajouter":{"module":"h2","kind":"coatHooks","variant":"std","contre":"back","le_long":0.65}},
{"ajouter":{"module":"h2","kind":"coatHooks","variant":"std","contre":"@m","cote":"neg","le_long":0.65}},
{"ajouter":{"module":"h2","kind":"coatHooks","variant":"std","contre":"@b","cote":"pos","le_long":1.05}},
{"ajouter":{"module":"h2","kind":"coatHooks","variant":"std","contre":"@b","cote":"pos","le_long":1.69}}
]
```

**Compromis à dire :** une personne passe par-dessus l'autre ou par le pied du lit ; un
seul chevet ; lavabo étroit ; pas de lingerie au bain.

**Changer les profondeurs.** Donner de la profondeur à `h1` élargit l'allée de la
cuisine, mais la reprend à `h2`, donc à la chambre. Essayé avec le lit centré : 0,28 m
de transfert donne 0,90 devant la cuisine et ne laisse que 0,27 de chaque côté d'un grand
lit. Propose plutôt de reculer l'îlot.

## Plan D : deux modules peu profonds (2,14), une seule cloison entre les deux

Pour deux modules de 2,44 de profond hors tout, `h2` joint par son mur `back` au mur
`front` de `h1`, porte-patio et galerie au mur `left` de chacun.

- **La jonction est fermée** et sert de mur aux deux modules. Un passage de 2,20 m relie la
  cuisine au séjour ; une porte coulissante de 0,70 m mène à la chambre.
- `h1` : cuisine au mur `back`, table, bain au bout `right`. `h2` : séjour, puis chambre au
  bout `right`. Une seule cloison par module, droite, d'un mur à l'autre.
- Par rapport au même plan avec la jonction ouverte et une cloison de chaque côté : environ
  0,7 m² de plus pour la chambre et le bain, 4 m de cloison en moins, et plus de fente entre
  les deux.

Les `position` dans la jonction se mesurent sur le mur `mur_de`, ici `front` de `h1` : elles
partent donc de la droite de l'écran. Ce lot suppose les fenêtres hautes au-dessus de la
cuisine et du bain (allège 1,22 et plus).

```json
[
{"jonction":{"alias":"j1","etat":"fermee","porte":{"type":"passage","position":3.94,"largeur":2.2,"hauteur":2.4}}},
{"jonction":{"alias":"j1","etat":"fermee","porte":{"type":"pocket","position":2.1,"largeur":0.7,"charniere":"debut"}}},
{"ref":"n","cloison":{"module":"h1","de":{"mur":"back","le_long":3.57},"a":{"mur":"front","le_long":1.62},"porte":{"type":"pocket","position":1.2,"largeur":0.66,"charniere":"debut"}}},
{"ref":"v","cloison":{"module":"h2","de":{"mur":"front","le_long":2.65},"a":{"mur":"back","le_long":2.54}}},
{"cuisine":{"module":"h1","contre":"back","le_long":0.75,"hautes":false,"unites":[{"kind":"base","variant":"30"},{"kind":"stove","variant":"induction-2-convection"},{"kind":"base","variant":"60"},{"kind":"sink","variant":"std"},{"kind":"fridge","variant":"4.5"}]}},
{"ajouter":{"module":"h1","kind":"shower","variant":"corner-32-round","contre":"back","le_long":3.63}},
{"ajouter":{"module":"h1","kind":"toilet","variant":"standard","contre":"back","le_long":4.46}},
{"ajouter":{"module":"h1","kind":"sink","variant":"std","contre":"front","le_long":0.35}},
{"ref":"t","ajouter":{"module":"h1","kind":"table","variant":"120x75","x":-0.9,"z":0.68,"rot":0}},
{"ajouter":{"module":"h1","kind":"chair","variant":"std","autour":"@t","places":2}},
{"ajouter":{"module":"h2","kind":"bed","variant":"double","coin":["front","right"]}},
{"ajouter":{"module":"h2","kind":"nightstand","variant":"std","contre":"front","le_long":1.38}},
{"ajouter":{"module":"h2","kind":"sofaBed","variant":"std","contre":"@v","cote":"neg","le_long":0.05}},
{"ajouter":{"module":"h2","kind":"storage","variant":"std","contre":"@v","cote":"pos","le_long":0.45}},
{"ajouter":{"module":"h2","kind":"coffeeTable","variant":"std","x":-1.65,"z":0.05,"rot":90}}
]
```

**Compromis à dire :** on ne monte dans le lit que par un côté et par le pied, et il n'y a
qu'un chevet. Le bain ouvre sur l'aire de la cuisine.

## Plan E : deux modules peu profonds, tout le jour d'un même bout (APACHE)

C'est l'intérieur Moderne de l'APACHE dessiné par CAMM, ajusté de quelques centimètres. Pour deux modules de 2,44 de profond hors tout joints **façade contre façade** (`h1.front`
et `h2.front`), porte-patio et galerie du même côté de l'écran (`left` de `h1`, `right` de
`h2`).

- **Un seul espace de jour.** Un passage sans porte de 3,50 m dans la jonction fermée réunit
  cuisine, table et séjour ; les deux portes-patio donnent sur la même terrasse.
- **La table est au bord du passage** et la chaise du bout est à cheval dessus : quatre
  places dans un module où il n'y en aurait que deux. L'épaisseur des deux murs (0,30 m) sert
  au recul de la chaise au lieu d'être perdue.
- **Les pièces fermées sont à l'autre bout**, l'une contre l'autre : bain dans `h1`, chambre
  dans `h2`. La cuisine finit contre la cloison du bain : l'eau est groupée.
- **L'entrée de la chambre est en biais.** Un pan de 1,21 m porte la porte. Le coin coupé
  élargit le séjour et la porte s'ouvre vers le passage, où elle ne gêne rien.
- Télé au mur mitoyen, face au lit ; commode adossée à la cloison du séjour ; le divan-lit
  couche deux personnes de plus.

Ce lot suppose les fenêtres du modèle Moderne : au-dessus du comptoir (allège 1,04), du
lavabo, du lit et du divan (allège 0,91). Compare les allèges lues avant de le reprendre.

```json
[
{"jonction":{"alias":"j1","etat":"fermee","porte":{"type":"passage","position":3.4,"largeur":3.5,"hauteur":2.4}}},
{"cloison":{"module":"h1","de":{"mur":"back","le_long":3.66},"a":{"mur":"front","le_long":1.53},"porte":{"type":"pocket","position":1.37,"largeur":0.66,"charniere":"debut"}}},
{"ref":"n","cloison":{"module":"h2","de":{"mur":"back","le_long":2.49},"a":{"x":-0.1,"z":0.36}}},
{"cloison":{"module":"h2","de":{"mur":"front","le_long":3.68},"a":{"x":-0.1,"z":0.36},"porte":{"type":"door","position":0.61,"largeur":0.81,"charniere":"debut","sens":"pos"}}},
{"cuisine":{"module":"h1","contre":"back","le_long":0.85,"hautes":true,"hotte":true,"unites":[{"kind":"base","variant":"30"},{"kind":"stove","variant":"induction-2-convection"},{"kind":"dishwasher","variant":"std"},{"kind":"sink","variant":"std"},{"kind":"tower","variant":"heater-fridge-7.5"}]}},
{"ajouter":{"module":"h1","kind":"shower","variant":"corner-32-round","coin":["right","back"]}},
{"ajouter":{"module":"h1","kind":"sink","variant":"std","contre":"right","le_long":0.85}},
{"ajouter":{"module":"h1","kind":"toilet","variant":"standard","contre":"right","le_long":1.55}},
{"ajouter":{"module":"h1","kind":"coatHooks","variant":"std","contre":"back","le_long":0.08}},
{"ref":"t","ajouter":{"module":"h1","kind":"table","variant":"120x75","x":-0.92,"z":0.69,"rot":0}},
{"ajouter":{"module":"h1","kind":"chair","variant":"std","x":-0.92,"z":0.43,"rot":0}},
{"ajouter":{"module":"h1","kind":"chair","variant":"std","x":-0.92,"z":0.96,"rot":180}},
{"ajouter":{"module":"h1","kind":"chair","variant":"std","x":-1.43,"z":0.69,"rot":90}},
{"ajouter":{"module":"h1","kind":"chair","variant":"std","x":-0.44,"z":0.69,"rot":270}},
{"ajouter":{"module":"h1","kind":"pendantLamp","variant":"std","x":-0.92,"z":0.69,"rot":0}},
{"ajouter":{"module":"h2","kind":"bed","variant":"double","coin":["back","left"]}},
{"ajouter":{"module":"h2","kind":"dresser","variant":"std","contre":"@n","cote":"pos","le_long":0}},
{"ajouter":{"module":"h2","kind":"tv","variant":"55-wall","contre":"front","le_long":3.87}},
{"ajouter":{"module":"h2","kind":"sofaBed","variant":"std","contre":"back","le_long":2.81}},
{"ajouter":{"module":"h2","kind":"coffeeTable","variant":"std","x":1.17,"z":0.42,"rot":180}}
]
```

**Compromis à dire :** on ne monte dans le lit que par le côté droit et par le pied, il n'y a
pas de garde-robe ni de chevet, et le divan-lit ouvert ferme presque le séjour. Le divan
regarde la cuisine, pas une télé : il n'y en a pas au jour.

## Plan F : deux modules en L, la terrasse dans le coude (ARFÁNG)

Composé en session réelle, puis ouvert à la demande du client. Pour deux modules de 2,44 de
profond hors tout en L : `h2` joint par son mur `front` au mur `right` de `h1`, une
porte-patio dans chacun, sur la même terrasse. La jonction reste ouverte.

- **Le jour est dans le coude.** Divan face à la porte-patio de `h1` ; table au bout `left` de
  `h2`, à côté du passage. Rien devant les deux portes-patio.
- **La nuit est à un bout, le bain à l'autre.** Le lit est au bout `left` de `h1`, sans
  cloison : la vue file jusqu'au séjour. Le bain ferme le bout `right` de `h2`, en travers.
- **L'eau est groupée** : la cuisine finit contre la cloison du bain, évier de ce côté.
- **La douche ne couvre pas la fenêtre haute** du bout (allège 1,65, douche 2,00) : prends
  `alcove-30`, collée à la cloison et non dans le coin. `corner-32-round` au coin est refusée.
- Pas d'armoires hautes : la longue fenêtre de la cuisine est juste au-dessus du comptoir.
- Un seul rangement haut, en façade, entre le passage et la porte-patio : le garde-manger.

Ce lot ne touche à aucune ouverture.

```json
[
{"ajouter":{"module":"h1","kind":"bed","variant":"queen","coin":["back","left"]}},
{"ajouter":{"module":"h1","kind":"nightstand","variant":"std","contre":"back","le_long":1.55}},
{"ajouter":{"module":"h1","kind":"storage","variant":"90x45x90","contre":"front","le_long":2.72}},
{"ajouter":{"module":"h1","kind":"coatHooks","variant":"std","contre":"front","le_long":2.33}},
{"ajouter":{"module":"h1","kind":"sofa","variant":"std","contre":"back","le_long":3.2}},
{"ref":"b","cloison":{"module":"h2","de":{"mur":"back","le_long":4.04},"a":{"mur":"front","le_long":1.15},"porte":{"type":"pocket","position":1.0,"largeur":0.66,"charniere":"fin"}}},
{"ajouter":{"module":"h2","kind":"shower","variant":"alcove-30","contre":"back","le_long":4.09}},
{"ajouter":{"module":"h2","kind":"toilet","variant":"standard","coin":["front","right"]}},
{"ajouter":{"module":"h2","kind":"sink","variant":"narrow","contre":"front","le_long":0.48}},
{"cuisine":{"module":"h2","contre":"back","le_long":1.42,"hautes":false,"unites":[{"kind":"fridge","variant":"7.5"},{"kind":"base","variant":"30"},{"kind":"stove","variant":"induction-2-convection"},{"kind":"base","variant":"45"},{"kind":"sink","variant":"std"}]}},
{"ajouter":{"module":"h2","kind":"storage","variant":"60x45x180","contre":"front","le_long":3.17}},
{"ajouter":{"module":"h2","kind":"table","variant":"120x75","x":-2.21,"z":-0.46,"rot":90}},
{"ajouter":{"module":"h2","kind":"chair","variant":"std","x":-1.8,"z":-0.82,"rot":270}},
{"ajouter":{"module":"h2","kind":"chair","variant":"std","x":-1.8,"z":-0.35,"rot":270}},
{"ajouter":{"module":"h2","kind":"chair","variant":"std","x":-2.21,"z":0.2,"rot":180}},
{"ajouter":{"module":"h2","kind":"pendantLamp","variant":"globe","x":-2.21,"z":-0.46,"rot":0}}
]
```

**Compromis à dire :** le lit est loin du bain, on traverse le séjour et la cuisine ; un seul
côté du lit est libre ; ni garde-robe, ni laveuse-sécheuse, ni télé. À l'année pour deux, le
rangement manque : propose la variante fermée.

### Variante : chambre fermée

Prends-la si la personne veut une chambre fermée. Retire du lot le chevet et les crochets, et
ajoute une armoire haute à côté du lit, une cloison entre les deux fenêtres et des crochets
côté séjour. Le chevet n'y entre plus.

```json
[
{"ref":"p","cloison":{"module":"h1","de":{"mur":"back","le_long":2.53},"a":{"mur":"front","le_long":2.66},"porte":{"type":"pocket","position":0.95,"largeur":0.66,"charniere":"fin"}}},
{"ajouter":{"module":"h1","kind":"storage","variant":"std","contre":"back","le_long":1.56}},
{"ajouter":{"module":"h1","kind":"coatHooks","variant":"std","contre":"@p","cote":"neg","le_long":1.45}}
]
```
