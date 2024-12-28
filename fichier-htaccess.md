# DO NOT REMOVE. CLOUDLINUX PASSENGER CONFIGURATION BEGIN
PassengerAppRoot "/home/electr71/ecole1"
PassengerBaseURI "/"
PassengerNodejs "/home/electr71/nodevenv/ecole1/20/bin/node"
PassengerAppType node
PassengerStartupFile server.js
# DO NOT REMOVE. CLOUDLINUX PASSENGER CONFIGURATION END
# DO NOT REMOVE OR MODIFY. CLOUDLINUX ENV VARS CONFIGURATION BEGIN
<IfModule Litespeed>
</IfModule>
# DO NOT REMOVE OR MODIFY. CLOUDLINUX ENV VARS CONFIGURATION END

# Configuration pour gérer les fichiers statiques (_next et public)
<IfModule mod_rewrite.c>
  RewriteEngine On

  # Exclure les fichiers statiques (_next, static, public) des routes Passenger
  RewriteCond %{REQUEST_URI} ^/(_next|static|public)/
  RewriteCond %{DOCUMENT_ROOT}/ecole1%{REQUEST_URI} -f
  RewriteRule ^ - [L]

  # Rediriger les autres requêtes vers Passenger
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule ^/(.*)$ /$1 [L]
</IfModule>
