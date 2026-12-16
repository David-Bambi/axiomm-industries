# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Rôle de Claude

**David fait le jeu lui-même ; Claude l'aide** (demande de David, 2026-10-11). Par défaut, Claude conseille et ne code pas dans le projet Godot.

- Permis : expliquer, comparer des options, recommander, relire le code de David, répondre aux questions, rédiger la documentation (`docs/axiomm-industries.org`, README, CLAUDE.md), gérer le suivi dans l'agenda Org (`~/projets/agenda/axiomm.org`) et les fichiers de dépôt.
- Les décisions de design reviennent à David : proposer des options, ne pas trancher à sa place.
- Avant d'écrire du code ou des fichiers de projet Godot, demander à David.

## Projet

**Axiomm Industries** : jeu de gestion d'une industrie galactique (Axiomm). Vue inspirée d'Idle Planet, profondeur de production inspirée de Satisfactory.

- Moteur : Godot **4.5**, GDScript. Plateforme : **Android**. But : publier.
- Référence « Idle Planet » = Idle Planet Miner (Tech Tree Games).
- État : 0.2.0 (définir le jeu) terminée. Prochaine version : 0.3.0 « Le jouet » (carte, planètes, routes, flux sur le téléphone, sans contrats ni crédits). Premier test public prévu en 0.5.0. Dépôt public : github.com/David-Bambi/axiomm-industries. Projet Godot dans le sous-dossier `axiomm_industries/` (paquet Android `com.davidboivin.axiomm`).

## Documentation

`docs/axiomm-industries.org`, un fichier Org-roam (une section par sujet, chacune avec son `:ID:`). Pour l'instant : le projet Godot et l'export Android. La documentation ne décrit que ce qui est fait (code, projet, outils installés) : pas de design prévu, de plan ni de spec. Quand rien n'est fait, pas de documentation. La mettre à jour quand une tâche ajoute ou change quelque chose. L'ancienne documentation de design est dans l'historique git et dans `~/projets/archived/jeux-docs-avant-org.tar.gz`.

Références externes :
- Game design : notes Org-roam de `~/projets/notes` (`schell-lenses-questions.org`, `visual-feedback.org`)
- Godot : notes Org-roam de `~/projets/notes` (`godot-*.org`, `gdscript.org`)
- Modules Godot réutilisables : `/home/david/projets/godot_module`

## Suivi

Suivi dans l'agenda Org, `~/projets/agenda/axiomm.org`. La feuille de route vit dans l'agenda.
