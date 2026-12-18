# Suivi budgétaire — Contrôle de gestion

Application web (un seul fichier `index.html`) de suivi Budget / Réalisé multi-filiales, plan comptable CGNC.

## Fonctions
- **Budget** mensuel par filiale, rubrique et section analytique : saisie, copier-coller depuis Excel, répartition ÷12, import/modèle Excel
- **Réalisé** importé depuis un grand livre ou une balance (export SAP accepté) : détection automatique des colonnes, affectation des comptes 6/7 aux rubriques par préfixe CGNC
- **Reporting B/R** : mois, cumul, budget annuel, atterrissage (réel + budget restant), statut favorable/défavorable selon un seuil de tolérance, export Excel, impression PDF
- **Analyse des écarts** : matrice mensuelle, détail par compte, justifications et plans d'action
- **Comparatif filiales** et **consolidé**
- **Aide & dictionnaire** intégrés : mode d'emploi pas à pas, description des écrans, dictionnaire des termes (avec recherche et formules), dictionnaire des données d'import, rubriques/comptes CGNC, FAQ — imprimable en PDF
- Résultats intermédiaires : exploitation, financier, courant, non courant, net

## Mise en ligne sur GitHub Pages
1. Créer un dépôt (ex. `suivi-budget`) et y déposer `index.html`
2. Settings → Pages → Branch `main` / dossier `/ (root)` → Save
3. L'application est disponible à `https://<compte>.github.io/suivi-budget/`

## Données
Les données restent dans le navigateur de l'utilisateur (localStorage) : rien n'est envoyé sur GitHub.
Exporter régulièrement une sauvegarde JSON (onglet Paramètres).
