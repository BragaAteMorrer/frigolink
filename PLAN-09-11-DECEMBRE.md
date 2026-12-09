# Rattrapage — 9 au 11 décembre 2026

## Mercredi 9 décembre, avant 10h30
- Relire le README et les deux visuels ensemble ; confirmer le concept et le nom de travail.
- Présenter honnêtement au point d’étape : cadrage fait aujourd’hui, terrain non documenté, plan de collecte, décision open source à instruire, risque de masse critique prioritaire.
- Créer le dépôt collaboratif, inviter les trois membres, convenir de la visibilité exigée par l’école. Ne pas apposer le tag de rendu maintenant.

## Mercredi 9 décembre, après le passage
- Nelson (proposition) : créer le Forms et diffuser aux consommateurs ; consigner le questionnaire et les résultats.
- Sébastien (proposition) : interroger des responsables de commerce et examiner Open Food Network.
- Abdulrahman (proposition) : interroger commerces et gestionnaire de site ; documenter les freins opérationnels.
- Tous : récolter des preuves réelles, noter le consentement, les refus et les contradictions. Répartition à valider par les intéressés.

## Jeudi 10 décembre
- Relances et entretiens ; synthèse chiffrée, limites, modification des hypothèses et du plan de masse critique.
- Vérifier le benchmark et la décision open source ; ajuster les deux visuels.
- Renseigner les trois fiches personnelles et la déclaration IA ; relecture croisée.

## Vendredi 11 décembre — rendu
- Cible interne proposée : finaliser le matin, vérifier l’heure officielle si précisée par l’enseignant.
- Contrôler tous les chemins, liens GitHub, images et preuves autorisées ; aucun placeholder dans le rendu final.
- Commit final, tag exact `jalon-1`, push, contrôle du tag distant. Ne pas antidater ni déplacer artificiellement le tag.

```bash
git add README.md cadrage PLAN-09-11-DECEMBRE.md
git commit -m "docs: finalize milestone 1 framing and field evidence"
git push origin HEAD
git tag -a jalon-1 -m "Jalon 1 - Problème, terrain et marché"
git push origin jalon-1
git ls-remote --tags origin refs/tags/jalon-1
```

Ne lancer ces commandes qu'après création du dépôt, initialisation Git et validation du rendu réel.
