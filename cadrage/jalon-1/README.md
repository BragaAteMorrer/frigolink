# J1 — Problème, terrain et marché

**FrigoLink (nom provisoire)** · Groupe 4 · Point d’étape : 9 décembre 2026 · Rendu : 11 décembre 2026 · Tag : `jalon-1`.

> État au 9 décembre : cadrage documentaire et visuels préparés ; enquête terrain et validation collective à réaliser. Ce document ne constitue pas encore un J1 complet.

## 1. Énoncé en deux phrases

**Problème.** Les commerces alimentaires ont du mal à écouler leurs invendus encore consommables et les acheteurs à trouver des offres abordables adaptées à leurs besoins, parce que la demande, la visibilité des produits et les horaires de retrait ne coïncident pas toujours, ce qui entraîne des pertes de denrées et de chiffre d’affaires (kg et euros par commerce et par semaine à mesurer).

**Solution.** Nous proposons une plateforme de réservation et d’achat d’invendus identifiés à l’unité, associée à des réfrigérateurs connectés qui rendent les stocks consultables à distance et permettent un retrait autonome dans des plages horaires définies.

## 2. Preuves terrain — à compléter avant le rendu

Selon le SDES, en France en 2024, 3,9 millions de tonnes de déchets alimentaires étaient comestibles (39 % du total), et la distribution représentait environ 4 kg de gaspillage par habitant : [publication officielle](https://www.statistiques.developpement-durable.gouv.fr/dechets-et-gaspillage-alimentaires-en-france-en-2024-le-gaspillage-domicile-toujours-preponderant). Ce chiffre national établit l’ampleur du problème, mais ne mesure ni notre marché accessible ni la volonté d’adopter un frigo connecté. Au 9 décembre, aucun entretien ni questionnaire exploitable n’a été communiqué : 0 entretien et 0 réponse **documentés dans ce dossier**. Les freins supposés (horaires, composition des paniers, coût de manutention, confiance et masse critique locale) restent à confronter à des personnes réelles. Après collecte, remplacer ce paragraphe par une synthèse d’une demi-page incluant les noms, fonctions et organisations autorisés, les effectifs réels, les résultats et les contradictions.

**Protocole :** [questionnaire consommateurs](terrain/questionnaire-consommateurs.md) · [guide commerçants et sites d’accueil](terrain/guide-entretiens.md) · [registre de preuves à renseigner](terrain/registre-preuves.csv) · [trame de synthèse](terrain/synthese-a-completer.md). Les questionnaires et résultats réels doivent être liés ici avant le rendu. Les comptes rendus nominatifs ne sont publiés qu’avec l’accord des personnes.

## 3. Carte des parties prenantes

![Carte des parties prenantes : douleurs, décisions, influence et flux financiers](parties-prenantes.svg)

[Source SVG modifiable](parties-prenantes.svg). Les flèches financières décrivent une hypothèse économique, non des contrats existants.

## 4. Paysage concurrentiel

![Matrice de positionnement](positionnement.svg)

**Axes :** visibilité/réservation des invendus à l’unité (horizontal), autonomie de retrait via matériel connecté (vertical). Ces axes testent les deux différenciateurs proposés, pas la qualité globale des solutions. Positions qualitatives fondées sur les parcours documentés ; le point FrigoLink est une cible, non un produit existant. Les positions et les critères sont à confirmer par démonstration ou entretien.

| Alternative (6 maximum) | Atout | Limite pour notre cas | Source |
|---|---|---|---|
| Statu quo : démarque en rayon / Excel | Aucun nouveau canal ni matériel ; maîtrise locale | Visibilité à distance et retrait autonome non garantis | Hypothèse de référence à observer en magasin |
| Too Good To Go — Paniers Surprise | Réseau existant, réservation, valorisation des invendus | Composition variable ; retrait en magasin au créneau indiqué | [Parcours partenaire](https://www.toogoodtogo.com/fr/become-a-partner) |
| Phenix — application anti-gaspi | Paniers à prix réduit ; espace commerçant | Retrait autonome et stock par casier non établis dans ce parcours | [Application](https://www.wearephenix.com/application-anti-gaspi/) |
| Foodles — frigo d’entreprise | Frigo connecté, capteurs, paiement via application ou frigo | Offre de restauration d’entreprise ; la revente multi-enseignes d’invendus n’est pas établie | [Frigo connecté](https://www.foodles.co/nos-offres/frigo-connecte-entreprise) |
| Open Food Network (open source, AGPL) | Catalogue, stock et commerce alimentaire local | Retrait sécurisé via casiers et contraintes spécifiques des invendus à intégrer | [Code et licence](https://github.com/openfoodfoundation/openfoodnetwork), [catalogue](https://guide.openfoodnetwork.org/fr/basic-features/products) |
| Karrot (open source) | Coordination de collectes locales et de communautés | Vente commerciale, réservation de stock individuel et contrôle des casiers non établis | [Documentation](https://docs.karrot.world/users/what-is-karrot), [code](https://codeberg.org/karrot/karrot-frontend) |

**Conclusion (3 lignes)**  
Contribuer à Open Food Network serait pertinent si son catalogue et ses flux de commandes s’adaptent au besoin.  
La spécificité frigo connecté / retrait sécurisé justifie à ce stade l’étude d’un module complémentaire open source plutôt que la duplication d’une marketplace entière.  
Décision provisoire : réaliser un court test d’intégration OFN et vérifier la licence, puis décider entre contribution et nouveau projet au J2.

## Risque transversal — masse critique (retour du 20 novembre)

Un commerce n’alimentera pas durablement un frigo sans acheteurs ; sans produits réguliers, les acheteurs ne reviendront pas. La densité d’offre **et** de demande doit être testée dans la même zone. Hypothèse de lancement : un site d’accueil (campus ou bureaux), un commerce d’ancrage, puis 1 à 2 commerces supplémentaires. Recruter simultanément des consommateurs à proximité. Ne pas acheter de matériel tant que le flux d’invendus, la demande et les responsabilités sanitaires ne sont pas établis.

**Indicateurs de décision proposés (non mesurés)** : commerces prêts à alimenter le pilote, unités éligibles par jour, acheteurs réellement intéressés dans un rayon défini, taux de retrait, part des unités proposées effectivement vendues, réachat, coût de traitement par produit. Fixer des seuils avec les commerces après les entretiens ; l’intention déclarée ne vaut pas achat. Si l’offre est irrégulière ou les coûts dépassent les recettes, tester un retrait en magasin sans frigo ou revoir le périmètre.

## Contribution et regard critique

- [Nelson Almeida](almeida-nelson-contribution-critique.md)
- [Sébastien Gratade](gratade-sebastien-contribution-critique.md)
- [Abdulrahman Abdulrahman Adam](abdulrahman-adam-abdulrahman-contribution-critique.md)
- [Déclaration d’usage de l’IA](declaration-ia.md)

Sources consultées le 9 décembre 2026. [Consignes officielles J1](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j1). Les trois fiches doivent être complétées individuellement avant le rendu.
