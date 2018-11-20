## Module LIN3 (Blanchard/Journet) - Mise en page

### Titre des pages
Tous les titres des pages sont composées de la manière suivante :
1. Une entête entre crochet définissant la catégories à laquelle la page fait référence
2. Le titre de la page
> Exemple : [TEST] Création d'un test 

### Composition des pages
Toutes les pages sont composées d'un titre en H2 composé de la manière suivant : 
1. L'intitulé du module et le nom de famille des membres du groupe entre parenthèses
2. Le titre de la page
> Exemple : Module LIN3 (Blanchard/Journet) - Page de test

### Configuration du client SSH
1. Dans l’onglet Host Name tapez l’adresse IP du serveur SSH (IP WAN du site distant)
2. En dessous de Saved Session donnez un nom à votre paramétrage
3. Dans la colonne de gauche cliquez sur SSH, et cochez la case « Enable Compression »
4. Dans « preferred SSH protocole version » vérifiez que 2 soit coché
5. Cliquez ensuite sur Tunnels (dans la colonne de gauche)
6. Source Port : c’est le port qui sera utilisé pour ouvrir la connexion (une sorte de port virtuel)
7. Destination : Adresse IP de votre serveur RDP avec 3389, le port RDP
8. Enregistrer la configuration