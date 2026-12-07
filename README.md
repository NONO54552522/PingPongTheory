# PINGPONGTHEORIE — prototype 0.1

Premier prototype mobile-friendly du site PINGPONGTHEORIE.

## Ce qui fonctionne
- Page d'accueil responsive.
- Rubriques de l'encyclopédie.
- Chat de démonstration avec quelques réponses prédéfinies.
- Notes documentaires enregistrées localement dans le navigateur.
- Export des notes au format JSON.

## Limites importantes
Ce prototype n'est pas encore une véritable IA connectée à une base documentaire.
Les réponses du chat sont des démonstrations locales, pas des réponses générées par un modèle.
Les notes sont stockées dans le navigateur utilisé et ne sont ni privées ni synchronisées.
Il n'y a pas encore de compte administrateur, de serveur, ni de protection d'accès.

## Ouvrir le prototype
Ouvre `index.html` dans un navigateur moderne. Pour publier gratuitement une version statique, le projet pourra être déployé sur GitHub Pages.

## Prochaines étapes techniques
1. Constituer un corpus de documents autorisés et sourcés (ITTF, FFTT, archives, ouvrages dont les droits le permettent).
2. Définir les métadonnées : titre, auteur/organisme, date, version du règlement, pages, URL, date de consultation.
3. Ajouter un backend sécurisé et une authentification administrateur.
4. Ajouter une base de données et un moteur de recherche documentaire (RAG).
5. Connecter un modèle IA via un fournisseur ou un modèle hébergé. Vérifier les conditions, coûts et limites avant de choisir.
6. Ajouter des tests de fiabilité et afficher les citations des sources dans chaque réponse.

## Principes éditoriaux
- Ne pas inventer une règle, une date ou un palmarès.
- Distinguer règles actuelles et anciennes versions.
- Toujours afficher la source et sa date pour les informations factuelles.
- Respecter les droits d'auteur : indexer des informations et des extraits autorisés, ne pas republier des documents protégés sans autorisation.
