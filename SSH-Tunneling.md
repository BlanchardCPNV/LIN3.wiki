## Module LIN3 (Blanchard/Journet) - SSH Tunneling

### Prérequis
* Un Client SSH (Putty dans cet exemple)
* Un Parefeu ayant un serveur SSH
* Créer un serveur SSH sur la machine à contrôler

### Configuration du client SSH
1. Dans l’onglet Host Name (or IP adresse) tapez l’adresse IP du serveur SSH (normalement l’adresse IP WAN du site distant)
2. En dessous de Saved Session donnez un nom à votre paramétrage
3. Dans la colonne de gauche cliquez sur SSH, et cochez la case « Enable Compression »
4. Dans « preferred SSH protocole version » vérifiez que 2 soit coché
5. Cliquez ensuite sur Tunnels (dans la colonne de gauche)
6. Source Port : c’est le port qui sera utilisé pour ouvrir la connexion (une sorte de port virtuel)
7. Destination : de la forme x.x.x.x:3389 où x.x.x.x est l’adresse IP de votre serveur RDP et 3389 le port RDP
8. Enregistrer la configuration

### Connexion via le tunnel SSH
1. Cliquer sur "Ouvrir" pour tester la connexion
2. Tapez votre identifiant et votre mot de passe, une fois le shell accessible lancez votre client RDP
3. Ouvrir une "Connexion Bureau à distance" et entrer 127.0.0.1:2830

