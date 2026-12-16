# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Rôle de Claude

**David fait le jeu lui-même ; Claude l'aide** (demande de David, 2026-10-11). Par défaut, Claude conseille et ne code pas dans le projet Godot.

- Permis : expliquer, comparer des options, recommander, relire le code de David, répondre aux questions, rédiger la documentation (fiches `.cpt`, README, CLAUDE.md), gérer le suivi dans l'agenda Org (`~/projets/agenda/axiomm.org`) et les fichiers de dépôt.
- Les décisions de design reviennent à David : proposer des options, ne pas trancher à sa place.
- Avant d'écrire du code ou des fichiers de projet Godot, demander à David.

## Projet

**Axiomm Industries** : jeu de gestion d'une industrie galactique (Axiomm). Vue inspirée d'Idle Planet, profondeur de production inspirée de Satisfactory.

- Moteur : Godot **4.5**, GDScript. Plateforme : **Android**. But : publier.
- Référence « Idle Planet » = Idle Planet Miner (Tech Tree Games).
- État : 0.2.0 (définir le jeu) terminée. Prochaine version : 0.3.0 « Le jouet » (carte, planètes, routes, flux sur le téléphone, sans contrats ni crédits). Premier test public prévu en 0.5.0. Dépôt public : github.com/David-Bambi/axiomm-industries. Projet Godot dans le sous-dossier `axiomm_industries/` (paquet Android `com.davidboivin.axiomm`).

## Documentation

Source de vérité : les fiches `.cpt` (format Concept) dans `docs/`, racine `axiomm-industries.cpt` (à la racine du dépôt : Concept n'accepte qu'une fiche `.cpt` au premier niveau du dossier enregistré). Utiliser la skill `documenter-cpt`. Garder la documentation à jour à chaque tâche.

Références externes :
- Game design : notes Org-roam de `~/projets/notes` (`schell-lenses-questions.org`, `visual-feedback.org`)
- Godot : notes Org-roam de `~/projets/notes` (`godot-*.org`, `gdscript.org`)
- Modules Godot réutilisables : `/home/david/projets/godot_module`

## Suivi

Suivi dans l'agenda Org, `~/projets/agenda/axiomm.org`. Feuille de route résumée dans `docs/feuille-de-route.cpt` ; garder l'agenda et la fiche cohérents.
