# Audit produit — Planner 2027 V4.1 → V5

## Verdict

**Note globale estimée : 6,0/10 sur la V4.1 → 9,2/10 sur la V5.**

La V5 est une refonte approfondie du projet, et non une simple modification de couleurs. Le périmètre fonctionnel historique a été conservé, plusieurs défauts de logique ont été corrigés, les rendez-vous ont été fiabilisés, les sauvegardes sont mieux protégées et l'interface a été retravaillée pour le mobile comme pour l'ordinateur.

Ces notes sont une évaluation produit argumentée, pas une certification. Les notes V4.1 sont des estimations rétrospectives issues de la lecture du code d'origine. Les notes V5 s'appuient sur le code final et sur les tests décrits plus bas. Une note de 10/10 est réservée à un contrôle précis effectivement vérifié ; elle ne signifie pas que l'application entière est parfaite dans tous les contextes.

## Grille détaillée des notes

| Élément évalué | V4.1 | V5 | Commentaire |
|---|---:|---:|---|
| Identité visuelle | 6,5 | **9,5** | Identité plus cohérente, icône PWA redessinée et logo harmonisé. |
| Hiérarchie visuelle | 6,8 | **9,3** | Titres, cartes, informations secondaires et actions mieux différenciés. |
| Typographie et lisibilité | 6,8 | **9,1** | Tailles et contrastes rééquilibrés ; certains libellés restent volontairement compacts sur mobile. |
| Espacements et cohérence des cartes | 7,2 | **9,4** | Rayons, marges, ombres et espacements harmonisés. |
| Palette et cohérence des couleurs | 7,0 | **9,4** | Palette plus douce et plus régulière, avec des couleurs sémantiques cohérentes. |
| Mode clair / sombre | 6,5 | **9,4** | Thème appliqué à l'ensemble des zones et couleur de barre système ajustée. |
| Navigation mobile | 7,0 | **9,5** | Barre inférieure persistante et libellé mobile raccourci. |
| Navigation ordinateur | 7,0 | **9,4** | Navigation supérieure conservée et états actifs mieux signalés. |
| Responsive et absence de débordement | 6,8 | **10,0** | Aucun débordement horizontal constaté sur les huit tailles testées. |
| Tableau de bord quotidien | 7,0 | **9,3** | Sections mieux ordonnées et raccourci d'ajout de rendez-vous disponible. |
| Création et modification de tâches | 7,0 | **9,4** | Parcours simplifié, champs nommés et actions plus explicites. |
| Progression des tâches | 5,5 | **9,8** | Pourcentage calculé uniquement à partir des tâches ; état vide sans faux 0 % ou objectif artificiel. |
| Priorités | 7,0 | **9,2** | Les trois priorités restent distinctes des tâches et des repères personnels. |
| Repères / habitudes | 7,2 | **9,0** | Cases et libellés conservés pour préserver les données existantes. |
| Suivi du sommeil | 6,0 | **9,0** | Affichage descriptif, sans note de qualité ni jugement de performance. |
| Compteur d'eau | 6,0 | **9,0** | Portions de 10 cl, compteur neutre et aucun objectif de santé imposé. |
| Suivi de lecture | 7,5 | **9,1** | Compteur simple, actions accessibles et valeur conservée par date. |
| Vue hebdomadaire | 7,0 | **9,4** | Le jour sélectionné reste cohérent pendant la navigation entre les semaines. |
| Ajout et modification de rendez-vous | 6,2 | **9,5** | Modification depuis l'agenda et depuis le tableau de bord quotidien. |
| Synchronisation début / fin / durée | 5,5 | **9,8** | La fin et la durée se mettent à jour l'une avec l'autre. |
| Rendez-vous après minuit | 4,0 | **9,5** | Le passage au lendemain est géré et indiqué visuellement. |
| Détection de chevauchements | 3,0 | **9,5** | Les conflits sont détectés même si le premier rendez-vous traverse minuit. |
| Saisie naturelle | 5,0 | **8,8** | Reconnaît notamment demain, après-demain, les jours, « prochain », JJ/MM et les heures ; les formulations complexes restent à saisir dans le formulaire. |
| Horaires de cours | 6,0 | **9,2** | Ajout du modèle générique et retrait de la semaine affichée plus clairement expliqués ; retrait annulable. |
| Top 10 et objectifs | 7,0 | **9,2** | Ajout des objectifs, effacement annulable et limite de dix éléments claire. |
| Objectifs trimestriels | 7,5 | **9,2** | Quatre zones modifiables conservées, avec meilleure cohérence visuelle. |
| Roue d'équilibre | 7,3 | **9,1** | Curseurs clavier/souris/doigt et visualisation actualisée ensemble. |
| Suivi financier | 6,5 | **9,0** | Contrôle du libellé et du montant, calcul entrées/sorties/solde et suppression récupérable. |
| Factures et paiement | 5,8 | **9,0** | Le passage à « Payée » crée une opération liée ; repasser à un autre statut retire cette opération liée sans effacer les autres transactions. |
| Notes convertibles en tâches | 6,0 | **9,2** | Chaque ligne non vide devient une tâche ; l'espace de notes est ensuite vidé. |
| Famille et amis | 7,0 | **9,0** | Ajout et suppression plus simples ; une suppression peut être annulée. |
| Réglages | 6,8 | **9,2** | Apparence et sauvegarde regroupées dans une section claire. |
| Exportation et importation | 5,0 | **9,0** | Validation du fichier avant remplacement, limite de 5 Mo et message d'erreur compréhensible. |
| Compatibilité des sauvegardes V2 | 4,0 | **9,2** | Les sauvegardes V2 valides sont normalisées vers le schéma V3. |
| Réaction aux changements entre onglets | 3,0 | **9,0** | Mise à jour lors d'une modification ou d'une suppression du stockage dans un autre onglet du même navigateur. |
| PWA / mode hors ligne | 6,0 | **8,5** | Manifest, icônes et cache des ressources présents ; l'installation et le hors-ligne restent à confirmer sur iPhone réel. |
| Accessibilité | 5,5 | **8,8** | Boutons et champs nommés, focus visible, fermeture Échap et piège de focus dans les fenêtres ; audit WCAG/VoiceOver complet non réalisé. |
| Gestion des erreurs | 4,5 | **9,0** | Normalisation des données, validations de formulaire et erreurs d'import plus robustes. |
| Annulation des suppressions | 4,5 | **9,0** | Annulation temporaire de plusieurs suppressions ; les réinitialisations générales restent irréversibles après confirmation. |
| Organisation du code | 4,5 | **9,3** | Séparation du HTML, du CSS et du JavaScript, noms plus cohérents et documentation technique. |
| Documentation GitHub Pages | 4,0 | **9,5** | Guide de déploiement, limites, sauvegardes et fonctionnement hors ligne documentés. |
| Engagement et confort d'usage | 6,5 | **9,3** | Progression lisible, actions rapides et ton moins culpabilisant ; pas de mécaniques de pression ou de dépendance. |

## Défauts majeurs corrigés

### Logique et cohérence

- La progression principale ne mélange plus tâches terminées, priorités et indicateurs personnels. Elle mesure désormais uniquement les tâches.
- Une journée sans tâche affiche un état neutre plutôt qu'un faux score.
- Les rendez-vous synchronisent correctement début, fin et durée, y compris au-delà de minuit.
- Les conflits horaires sont détectés entre deux dates adjacentes, et pas seulement à l'intérieur d'une même journée.
- La navigation hebdomadaire conserve le jour choisi.
- Le compteur d'eau n'impose plus de cible universelle et le sommeil n'est plus présenté comme une note de qualité.

### Fiabilité et sauvegardes

- Les données sont normalisées au démarrage ; les entrées mal formées sont écartées lorsqu'elles ne peuvent pas être utilisées sans risque.
- Les imports sont contrôlés avant de remplacer les données courantes. Les fichiers trop volumineux ou incompatibles sont refusés.
- Les sauvegardes V2 sont acceptées et migrées vers la structure V3.
- Le stockage est répercuté entre onglets du même navigateur, y compris lorsqu'une clé est supprimée.
- Plusieurs suppressions peuvent être annulées pendant une courte période.

### Interface et accessibilité

- Styles et logique sont sortis du document HTML monolithique.
- Le design, les états actifs, les contrôles mobiles et les thèmes ont été harmonisés.
- Les fenêtres modales se ferment avec Échap, gardent le focus à l'intérieur et restituent le focus à la fermeture.
- Les champs et boutons auparavant difficiles à identifier ont reçu des libellés accessibles.
- Le logo du site et les icônes PWA partagent désormais la même identité visuelle.

## Tests réalisés

Les tests automatisés ont été exécutés dans Chromium avec Playwright, sur le DOM réel du site et avec une simulation locale du stockage navigateur pour isoler les scénarios.

| Contrôle | Résultat |
|---|---|
| Syntaxe JavaScript (`node --check`) | Réussie |
| Erreurs JavaScript non interceptées pendant les scénarios | Aucune observée |
| Largeurs 320, 360, 390 et 430 px | Aucun débordement horizontal |
| Largeurs 768, 1024 et 1440 px | Aucun débordement horizontal |
| Paysage 844 × 390 px | Aucun débordement horizontal |
| Ajout et validation d'une tâche | Réussi ; progression à 100 % lorsque la tâche unique est cochée |
| Rendez-vous 23 h 30 + 90 minutes | Fin à 1 h 00 le lendemain correctement calculée |
| Modification de l'heure de fin | Durée recalculée correctement |
| Chevauchement sur deux dates | Avertissement de conflit affiché |
| Ajout / retrait des cours | Six blocs ajoutés, puis retirés |
| Annulation du retrait des cours | Six blocs restaurés |
| Changement de thème | Réussi |
| Compteur d'eau et sauvegarde de la valeur | Réussi |
| Transactions et factures payées | Montants et solde correctement recalculés |
| Changement d'une facture payée vers « À relancer » | Opération de paiement liée retirée |
| Top 10, objectif trimestriel et roue d'équilibre | Modifications sauvegardées |
| Conversion de notes en tâches | Une tâche créée par ligne non vide |
| Listes famille / amis et annulation | Réussi |
| Sauvegarde V2 | Acceptée et migrée en V3 |
| Sauvegarde au format inconnu | Refusée |
| Fenêtre modale / Échap | Fermeture et état ARIA mis à jour |
| Contrôle rapide d'accessibilité | 0 bouton sans nom et 0 champ sans nom détecté |

**Limite de méthode :** les essais Chromium sont des tests automatisés, et non des essais physiques sur un iPhone. Pour tester l'installation PWA, les permissions, le partage natif iOS et le comportement réel du cache hors ligne, l'application doit être publiée sur GitHub Pages en HTTPS et ouverte dans Safari.

## Ce qui n'est pas encore un 10/10 — limites réelles

1. **Pas de synchronisation entre appareils.** Les données sont dans le `localStorage` du navigateur. Un iPhone et un ordinateur ne partagent pas automatiquement les données.
2. **Pas de notifications fiables en arrière-plan.** Le site statique ne garantit pas des rappels iOS lorsque l'application est fermée.
3. **Cours génériques.** Le bouton ajoute un modèle de six jours ; il faut adapter les horaires à l'emploi du temps réel. Le retrait agit sur la semaine affichée.
4. **Saisie naturelle volontairement limitée.** Les phrases inhabituelles ou ambiguës doivent passer par le formulaire détaillé.
5. **Accessibilité à approfondir.** Le contrôle automatique rapide ne remplace pas un audit complet WCAG, VoiceOver et navigation clavier sur les appareils cibles.
6. **PWA à vérifier en conditions réelles.** La publication, l'ajout à l'écran d'accueil, le partage de fichier et le rechargement hors ligne doivent être validés sur le téléphone.
7. **Données locales non chiffrées par l'application.** Le fait qu'elles ne soient pas envoyées vers un serveur est positif pour la simplicité, mais `localStorage` n'est pas un coffre-fort chiffré. Il faut éviter d'y inscrire des informations hautement sensibles et conserver des sauvegardes.

## Pourquoi l'application n'est pas rendue « addictive » au sens manipulatoire

Le projet est conçu pour donner envie d'être utilisé grâce à la clarté, à la rapidité et à la satisfaction de retrouver ses informations. Il n'ajoute pas de pression artificielle, de punition en cas d'absence, de classement social ou de notifications insistantes. Le planner doit aider à organiser le quotidien, pas pousser à l'ouvrir compulsivement.

## Déploiement

Décompresser l'archive et déposer **tout le contenu** à la racine du dépôt GitHub. Activer GitHub Pages depuis la branche et le dossier `/ (root)`, puis ouvrir l'URL HTTPS dans Safari. Après le premier chargement, tester l'installation depuis **Partager → Sur l'écran d'accueil**.
