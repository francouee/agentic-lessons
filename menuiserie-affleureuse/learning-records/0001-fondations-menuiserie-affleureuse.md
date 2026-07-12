# Objectif : Piètement de Table Basse Architectural sans Vis ni Clous

L'utilisateur démarre une session d'apprentissage axée sur la menuiserie et l'ébénisterie fine. Son objectif à court terme est de concevoir et fabriquer un piètement de table basse sous plateau de verre en bois massif, sans vis ni clous, en utilisant principalement une scie sauteuse et une affleureuse. 

L'utilisateur a un lourd background d'ingénieur en Machine Learning, est très visuel, apprécie les schémas détaillés, la physique des forces et la rigueur géométrique.

## Évolution de la Conception : Plateau Rectangulaire & Quadripode
Le plateau de verre de l'utilisateur étant **rectangulaire**, un piètement tripode introduirait un porte-à-faux important sur les coins de la table, provoquant un risque de basculement lors d'une charge excentrée (physique de la statique plane). 
Pour étendre le **polygone de stabilité** vers les quatre quadrants du rectangle, la conception a été modifiée en **Quadripode Réciproque (4 pieds)** :
- Les quatre pieds sont rigoureusement identiques (le copiage au gabarit à l'affleureuse reste la méthode reine, avec un seul master MDF).
- Au centre, le nœud d'assemblage réciproque forme un carré parfait de dessus, avec des intersections à **exactement 90°**.
- Cette modification simplifie grandement la fabrication (les usinages d'encoches à 90° sont beaucoup plus simples à régler avec un guide parallèle d'affleureuse que les angles complexes à 60° du tripode).

## Implications & Choix Pédagogiques
- **Concept d'ancrage** : Le **Quadripode Réciproque (Reciprocal Frame)**. C'est une structure auto-porteuse et auto-bloquante de style architectural. Les forces se transmettent de manière circulaire d'un pied à l'autre. C'est un concept hautement satisfaisant sur le plan géométrique et physique, et particulièrement esthétique sous un plateau de verre transparent.
- **Enseignement de l'Affleureuse** : L'affleureuse est présentée comme l'outil de précision ultime.
  - La méthode clé enseignée est le **copiage au gabarit** à l'aide d'une fraise à copier à roulement. Cela garantit que les 4 pieds sont rigoureusement identiques à \( \pm 0.1 \) mm près, condition indispensable pour l'équilibre planaire d'une structure réciproque.
  - La sécurité d'usinage est mise en avant via la notion physique de **sens d'avance** (usinage en opposition de gauche à droite sur les chants extérieurs, contre-fil, et interdiction de l'avalement pour un débutant).
- **Défi de conception ajouté** : quatre alternatives sans vis ni clous sont maintenant comparées dans la leçon #0001 : portiques en tenons-mortaises traversants et clavettes, deux X croisés à mi-bois, cadre périphérique à queues d'aronde glissantes, et noyau central à queues d'aronde radiales. Chaque option possède une vue 3D, une méthode d'usinage et un risque principal à challenger par prototype.
- **Paramètre géométrique fourni pour l'option B** : hauteur souhaitée de 400 mm et distance horizontale entre appuis de 900 mm. La diagonale théorique est \(L=\sqrt{900^2+400^2}=984,9\) mm ; la leçon retient une longueur finie d'environ 985 mm et un débit brut de 1040 mm avant montage à blanc.
- **Prochaines étapes / Leçons candidates** :
  1. **Tolérances et Rétraction du bois** : Comprendre le comportement hygroscopique du bois massif (le bois qui travaille) et comment cela affecte l'ajustement serré d'un assemblage à mi-bois tridimensionnel sans colle ni vis.
  2. **Usinage des assemblages complexes inclinés** : Techniques pour brider des guides d'onglet inclinés à l'affleureuse afin de creuser des mortaises ou des embrèvements en biais de manière répétable.
  3. **Finitions à l'affleureuse** : Utilisation des fraises à chanfreiner (chamfer bit) et à quart de rond (roundover bit) pour adoucir les chants et donner un aspect fini "ébéniste" haut de gamme.
