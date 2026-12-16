Seven Order
Tablette privée de jeu de rôle. Elle regroupe l’inventaire et les mouvements de stock, la caisse, l’agenda, l’annuaire et la gestion des membres. Le propriétaire administre les rôles et les permissions.
Architecture
- GitHub Pages sert l’interface statique index.html. Le code du site est public ; l’accès aux données ne l’est pas.
- Supabase Edge Functions reçoit les demandes du site. La fonction seven-order vérifie la session, valide les données envoyées et applique les permissions pour chaque action.
- PostgreSQL stocke les données. Le navigateur ne lit ni ne modifie les tables de la tablette directement. Seul un signal de révision sans contenu métier déclenche le rafraîchissement en temps réel.
Publier l’interface
1. Vérifier que la version correspondante de la fonction seven-order est déjà active dans Supabase.
2. Remplacer index.html dans le dépôt et attendre la fin du déploiement GitHub Pages.
3. En navigation privée, vérifier l’accueil et la connexion avec un compte de test. Vérifier ensuite que les données autorisées sont visibles, que les options réservées au propriétaire restent indisponibles pour un membre ordinaire et que la déconnexion fonctionne.
4. Si la mise à jour change la connexion, retirer l’ancienne méthode côté serveur après avoir confirmé la mise en ligne de la nouvelle interface. Garder une copie de la version précédente pour pouvoir revenir en arrière.
Sécurité et maintenance
- Les codes et mots de passe ne sont pas stockés en clair. Le serveur compare des empreintes. Les tentatives de connexion sont limitées par compte. Le mot de passe propriétaire doit être long, unique et conservé dans un gestionnaire de mots de passe.
- Les permissions sont contrôlées côté serveur, pas seulement dans les menus. Les opérations SQL liées à la tablette utilisent des fonctions définies à l’avance et des paramètres.
- Ne jamais publier de clé privée Supabase, de mot de passe, de jeton de session, d’export de la base ni de données de membres. Seule la clé publique prévue pour le navigateur doit apparaître dans la configuration publique.
- Activer la double authentification sur GitHub et Supabase pour les administrateurs, limiter le nombre de personnes ayant accès aux consoles et revoir ces accès régulièrement.
- Avant une mise à jour importante, sauvegarder la base et conserver la version précédente de la fonction. Tester avec des données fictives. Revoir les autorisations après chaque migration et vérifier régulièrement les dépendances.
- Le fichier HTML utilise une politique de sécurité du contenu et une empreinte d’intégrité pour la bibliothèque chargée. Si les scripts changent, mettre à jour les empreintes correspondantes et retester l’interface.
Signaler un problème de sécurité
Prévenir le propriétaire en privé. Ne publier ni identifiants, ni données, ni détails d’un problème non corrigé dans les issues du dépôt.
