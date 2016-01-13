Installation

    Installer Wordpress dans compo/
    Redirection apache avec Alias /compo/wp-content "D:/Dev/ludumdare/ludumdare-2008/compo" (ou symlink?)

<Directory "D:/Dev/ludumdare/">
    Options Indexes FollowSymLinks MultiViews
    AllowOverride all
    Order allow,deny
    Allow from all
    Require all granted
</Directory>
 
<VirtualHost *:80>
  ServerName ludumdare2008
  DocumentRoot "D:/Dev/ludumdare/ludumdare-2008/"
  DirectoryIndex index.html index.php
 
  Alias /compo/wp-content "D:/Dev/ludumdare/ludumdare-2008/compo"
 
  <Directory "D:/Dev/ludumdare-2008/">
      Options Indexes FollowSymLinks MultiViews
      AllowOverride all
      Require all granted
  </Directory>
 
  ErrorLog "logs/ludumdare2008-error.log"
  CustomLog "logs/ludumdare2008-custom.log" common
</VirtualHost>

    Activer dans l'administration le thème ludumdare

Usage général

    Selon le type d'utilisateur, couleurs de posts particulières (soit admin, soit éditeur (ou juste le nom "news" hardcodé ?, soit normal). Utilisation de posts Sticky.
    TODO Comment avoir le 2e sticky sans le body ?
    Pages spéciales :
        "status" : Contient l'essentiel du header
        "ludum-dare-XX" : Contient "[compo2]" avec différents paramètres pour activer le plugin "compo2" des tournois LD
