# 04 - Servidor Web

## - Introducció

El servidor Web té la tasca de instal·lar el programa NGINX i MYSQL. El programa NGINX ens permet poder crear una pàgina web, i l'utilitarem per projectar la base de dades que té el servidor de Bases de Dades.

### ¿Perquè hem escollit NGINX per al Servidor Web?

Hem escollit el programa de NGINX ja que és un programa que hem utilitzat abans i ja tenim pràctica. A part, NGINX conté una jerarquia de directoris més simple, ja que cada arxiu és una pàgina web distinta com veurem més endavant.

## Desplegament del servidor de Web

### Instal·lació i verificació de funcionament de NGINX

Primer instal·lem NGINX, llavors, per verificar de que NGINX funciona accedem a "http://localhost", amb això podrem veure de que funciona ja que apareix el text *Welcome to nginx!*.

![Instal·lació de Nginx](./Imatges/Sprint1/WEB/W01-Instal·lació-NGINX.png)
Fig. Instal·lació de Nginx.

![Nginx funciona](./Imatges/Sprint1/WEB/W02-Funcionament-NGINX.png)
Fig. Verificació de que, efectivament NGINX funciona.

### Instal·lació de PHP, i preparació de les pàgines web

Per poder permetre afegir codi de PHP i crear arxius PHP per les pàgines web instal·lem PHP pel contingut necessesari amb *apt install*.

![Apt install de PHP](./Imatges/Sprint1/WEB/W03-Instal·lació-PHP.png)
Fig. Instal·lació de PHP.

### Configuració de NGINX i creació de la pàgina web

Posem a l'arxiu "/etc/nginx/sitex-available/default" les dades per defecte i és la part que fa al NGINX utilitzar PHP, ja que si no espermet el d'ús de PHP NGINX no pot funcionar correctament.

![aRxiu default](./Imatges/Sprint1/WEB/W04-Arxiu-default.png)
Fig. *Default* de NGINX.

Ara, creem la pagina web que mostrará la base de dades i ens permetrà editar-la a l'arxiu *index.php*.
Com podem veure al arxiu, principalment definim les dades per la connexió a la base de dades dins dins d'unes variables, ja que són obligatories per permetre que el servidor web pugui veure la base de dades. I seguidament de les variables de les dades es descriu tota la pàgina web.

![Arxiu pàgina web](./Imatges/Sprint1/WEB/W05-Arxiu-pàgina-web.png)
Fig. Arxiu *index.php* de la pàgina web.
 
I observem com ficant en el nostre cas a "http://localhost/index.php" o en el cas dels clients a "http://192.168.10.11/index.php" podem veure, y modificar la base de dades.

![Akceso desde el propio web](./Imatges/Sprint1/WEB/W06-Accés-propi.png)
Fig. Accés des de el propi servidor web.

![Akkceso desde cliente](./Imatges/Sprint1/WEB/W07-Accés-desde-client.png)
Fig. Accés des de un dels clients.

Ara per exemple anem a inserir una nova dada i podrem observar com efectivament es queda reflexat al servidor BBDD.

![Metiondo datos](./Imatges/Sprint1/WEB/W08-Insercció-de-dada.png)
Fig. Inserint dades noves a la taula.

![Datos metidos](./Imatges/Sprint1/WEB/W09-Dades-inserides.png)
Fig. Observació de les dades ja inserides.

![Datos proyectados](./Imatges/Sprint1/WEB/W10-Dades-projectades.png)
Fig. Observació de que les dades es troben al servidor de BBDD.

---

[← 03 - Router + DNS + DHCP](<03 - Router + DNS + DHCP.md>) -------------------------------------------------------------------------------------------------- [05 - Servidor de BBDD →](<05 - Servidor de BBDD.md>)
