# HémoRack

**Un porte-tubes de prélèvement sanguin à imprimer en 3D, avec l'aide-mémoire des examens au dos.**

![HémoRack avec ses tubes](images/presentation.png)

HémoRack garde les tubes debout, rangés dans l'ordre de prélèvement. Chaque trou porte un anneau de la couleur du bouchon. En retournant la pièce, on retrouve quel tube prendre pour 37 examens courants.

## En bref

- **Dessus** : 16 trous numérotés de 1 à 8 dans l'ordre de prélèvement, avec des repères pour les flacons d'hémoculture (1A aérobie, 1B anaérobie) et l'ailette
- **Dessous** : 37 examens reliés à leurs tubes, les abréviations, le jeûne et les tubes à prélever à part
- **Devant** : une règle de 21 cm
- **Dimensions** : 216 × 51 × 21 mm environ ; trous de 14 mm de diamètre et 18 mm de profondeur, pour des tubes de 13 mm

![Vue de dessus](images/dessus.png)

| N° | Tube | Couleur | Emplacements |
|---|---|---|---|
| 1 | Neutre (purge) | blanc | 1 |
| 2 | Citraté | bleu | 1 |
| 3 | Sec + gel | jaune | 2 |
| 4 | Sec | rouge | 2 |
| 5 | Hépariné + gel | vert clair | 2 |
| 6 | Hépariné | vert foncé | 2 |
| 7 | EDTA | violet | 5 |
| 8 | Fluoré | gris | 1 |

<details>
<summary><b>Voir l'aide-mémoire du dos</b></summary>

<img src="images/dessous.png" width="360" alt="Aide-mémoire au dos">

</details>

## Imprimer

![Toutes les pièces à imprimer](images/pieces.png)

Le modèle complet est dans [`HemoRack.blend`](HemoRack.blend) (Blender 5.3). Les pièces identiques n'ont qu'un seul fichier STL, à imprimer plusieurs fois :

| Fichier | Quantité | Couleur |
|---|---|---|
| [`Bloc_dessus.stl`](STL/Bloc_dessus.stl) | 1 | gris clair, puis **noir à partir de 18,0 mm** de hauteur |
| [`Plaque_dessous.stl`](STL/Plaque_dessous.stl) | 1 | gris clair, puis **noir à partir de 2,0 mm** de hauteur |
| [`Anneau.stl`](STL/Anneau.stl) | 16 | voir ci-dessous |
| [`Point.stl`](STL/Point.stl) | 12 | voir ci-dessous |
| [`Petit_point.stl`](STL/Petit_point.stl) | 4 | voir ci-dessous |
| [`Goupille.stl`](STL/Goupille.stl) | 3 | au choix, elles sont cachées |

**Combien dans chaque couleur ?**

| Couleur | Anneau | Point | Petit point |
|---|---|---|---|
| Blanc | 1 | – | – |
| Bleu | 1 | 1 | – |
| Jaune | 2 | 3 | 1 |
| Rouge | 2 | 3 | 1 |
| Vert clair | 2 | 2 | 1 |
| Vert foncé | 2 | 1 | 1 |
| Violet | 5 | 1 | – |
| Gris foncé | 1 | 1 | – |
| **Total** | **16** | **12** | **4** |

**Réglages**

- Filament (FDM), PLA standard ou mat, sans supports, en gardant l'orientation des fichiers
- Unité : **millimètres**. À l'import, l'anneau doit mesurer 19 mm, le point 5 mm, le petit point et la goupille 4 mm
- Buse de **0,4 mm**, ou plus fine : les textes et les traits en relief font environ 0,5 mm de large au minimum
- Couche de 0,2 mm, première couche comprise, pour que le passage au noir tombe juste
- Bloc : 3 ou 4 parois, remplissage de 15 à 20 %
- Plaque : remplissage de 100 %, avec la détection des parois fines activée si le logiciel la propose
- Petites pièces : remplissage de 100 %

**Montage**

1. Placer les 3 goupilles sous le bloc.
2. Coller la plaque sous le bloc, textes vers l'extérieur.
3. Coller les anneaux sur le dessus et les points sur le dessous, avec une colle cyanoacrylate en gel.

## Sources

Les informations de prélèvement ont été rassemblées à partir de ces documents, consultés en totalité ou par extraits.

**Ordre de prélèvement**
- [BD – Order of draw (Newcastle Hospitals, 2025)](https://laboratories.newcastle-hospitals.nhs.uk/wp-content/uploads/2025/05/BD_order_of_draw.pdf)
- [Greiner Bio-One – ordre de prélèvement, dont le tube de purge avec une ailette](https://www.gbo.com/fileadmin/media/GBO-International/02_Downloads_Preanalytics/TECHNICAL_Posters_Info/Poster_Order_of_Draw_fr_rev03_2021-04_DIN-A1_PRINT.pdf)
- [Centre Léon Bérard – hémocultures](https://www.centreleonberard.fr/sites/default/files/2023-04/prelevements_d_hemocultures.pdf)

**Correspondance entre tubes et examens**
- [Biolaris – couleur des tubes](https://biolaris.fr/blog/couleur-des-tubes-de-prelevement-sanguin-a-quoi-correspondent-elles/)
- [Nomedika – tableau des tubes](https://nomedika.com/fr/blood-tube-color-chart)
- [CUSM – guide des tubes Vacutainer](https://cusm.ca/sites/default/files/docs/m-Labs/vacutainer-tubes-guide-fr.pdf)
- [Synlab Oxabio – préconisations des tubes](https://www.synlab.fr/synlab-oxabio/wp-content/uploads/sites/81/2026/05/Preconisations-des-tubes-V20.pdf)

**Tubes à part (EDTA)**
- [Synlab Biofrance – nombre de tubes](https://biofrance.synlab.fr/Media/PDF/SYNLABBiofrance/Nombre_de_tubes_d_.pdf)
- [EFS – demande d'analyses d'immuno-hématologie, tube EDTA de 5 mL](https://www.efs.sante.fr/sites/default/files/2025-11/Demande%20d%27analyses%20medicales%20-%20IMMUNO%20HEMATOLOGIE-11.pdf)

**Jeûne**
- [Hôpital Paris Saint-Joseph – examens à jeun](https://www.hpsj.fr/storage/2020/02/A_Jeun.pdf)
- [Synlab Auvergne – examens à prélever à jeun](https://www.synlab.fr/synlab-auvergne/wp-content/uploads/sites/114/2026/06/SY-PRE-IT-007-07-Recapitulatif-des-examens-a-prelever-a-jeun.pdf)
- [Que Choisir – préparer sa venue au laboratoire](https://www.quechoisir.org/conseils-sante-bien-preparer-sa-venue-au-laboratoire-d-analyse-medicale-n52704)

**Choix entre tube sec et tube hépariné**
- [BD – questions fréquentes sur les tubes avec gel](https://www.bd.com/en-eu/offerings/capabilities/specimen-collection/blood-specimen-collection/venous-collection/bd-vacutainer-blood-collection-tubes/vacutainer-blood-collection-tubes-faq/gel-tubes-faqs)
- [Potassium mesuré sur sérum ou sur plasma (PubMed)](https://pubmed.ncbi.nlm.nih.gov/18591376/)

Le tube à part pour la charge virale et la répartition entre vert clair et vert foncé reposent sur les usages courants, sans source directe.

## Avertissement

Les couleurs, les tubes et les durées de jeûne varient selon les fabricants et les laboratoires. **Le manuel de prélèvement du laboratoire fait foi** : le contenu est à faire vérifier avant toute utilisation. HémoRack n'est pas un dispositif médical certifié.

## Soutenir le projet

HémoRack est gratuit. S'il vous rend service, vous pouvez m'offrir un café. Merci ! ☕

<a href="https://buymeacoffee.com/masktell"><img src="images/cafe.png" alt="Offrez-moi un café sur Buy Me a Coffee" width="220"></a>
