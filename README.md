# Planner 2027 — V5

Application web personnelle, responsive et installable en PWA. Le projet reste statique : aucune API, aucun compte, aucun abonnement et aucun service externe ne sont nécessaires.

## Déploiement GitHub Pages

1. Décompresser l’archive et déposer **tout le contenu** à la racine du dépôt (y compris `.nojekyll`, `styles.css`, `app.js`, `sw.js`, `manifest.webmanifest` et `icons/`).
2. Dans GitHub : **Settings → Pages → Deploy from a branch**, choisir la branche et le dossier `/ (root)`.
3. Ouvrir l’URL HTTPS publiée dans Safari sur iPhone, puis **Partager → Sur l’écran d’accueil**.

## Données et sauvegardes

Les données sont enregistrées localement dans le navigateur (`localStorage`). Il n’y a pas de synchronisation cloud : les données ne suivent pas automatiquement un changement d’appareil ou de navigateur. Utiliser **Mon quotidien → Réglages & sauvegarde → Exporter** avant de changer d’appareil ou de navigateur, puis importer le fichier JSON sur le nouvel appareil.

L’import accepte les sauvegardes Planner V2 et V3 valides. Une validation est effectuée avant remplacement des données en cours. Les champs sont normalisés au chargement pour éviter qu’un élément corrompu bloque toute l’application.

## Fonctionnement hors ligne

Après un premier chargement en ligne, le service worker met en cache les fichiers de l’application. À chaque nouvelle version, la clé `CACHE` dans `sw.js` doit être incrémentée pour forcer le renouvellement des ressources.

## Fonctionnalités V5

- Tableau de bord par date, tâches, priorités et repères personnels.
- Agenda hebdomadaire, rendez-vous modifiables avec début, durée et fin synchronisés, y compris les rendez-vous qui passent minuit (durée maximale de 12 heures).
- Détection des chevauchements de rendez-vous avec demande de confirmation.
- Ajout et retrait des blocs de cours d’une semaine.
- Objectifs annuels, roue d’équilibre, finances, factures, notes libres et contacts.
- Thème clair/sombre, navigation mobile, annulation de certaines suppressions et raccourcis clavier des fenêtres modales.
- Export JSON avec feuille de partage iOS lorsque le navigateur la prend en charge.

## Limites connues

- Les horaires de cours proposés sont un modèle générique : vérifier et modifier les blocs si les horaires réels sont différents.
- La saisie rapide d’événement comprend des formats usuels (jour de semaine, demain, date `JJ/MM`, heure). Pour les cas ambigus, utiliser le formulaire détaillé.
- Les rappels et notifications système ne sont pas inclus : GitHub Pages ne permet pas à lui seul d’assurer des notifications fiables en arrière-plan sur iOS.
- Le rendu a été vérifié en navigateur automatisé à plusieurs largeurs. Une validation finale sur l’iPhone réel, notamment l’ajout à l’écran d’accueil, le partage de fichier et le mode hors ligne, reste nécessaire.
