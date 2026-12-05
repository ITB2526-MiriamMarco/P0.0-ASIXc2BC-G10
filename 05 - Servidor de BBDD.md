# 05 - Servidor de BBDD

## - Introducció

El servidor de BBDD és el servidor encarregat de instal·lar el programa de MYSQL per a la base de dades i mantenr aquesta. També ha de poder permetre al servidor Web poder acceir a la base de dades per a que el servidor web pugui mostrar als clients la base de dades que només volem que es mostri.

### ¿Perquè hem escollit MYSQL per a la Base de Dades?

Hem escollit MYSQL, ja que permet una connexió senzilla de codi entre la base de dades que anem a crear i el programa NGINX, el qual és el que utilitzarem per al servidor web. Ja que per conectar-los només necessitem el llenguatge de programari PHP.

## Desplegament del servidor de BBDD

### Instal·lació de MYSQL i creació de la BBDD

Primer instal·lem el servei MYSQL, i després per verificar que s'ha instal·lat amb èxit executem la comanda "sudo systemctl status mysql" i aixì podem veure l'estat de MYSQL i que s'ha instal·lat.

![Instal·lació de MYSQL](./Imatges/Sprint1/BBDD/BD01-Instal·lació-MYSQL.png)
Fig. Instal·lació de MYSQL al servidor de BBDD.

![Systemctl status MYSQL](./Imatges/Sprint1/BBDD/BD02-Status-MYSQL.png)
Fig Observació de estat de MYSQL.

Com ja hem verificat que funciona MYSQL, creem una base de dades anomenada *escoles* i una taula dins d'aquesta base de dades amb el nom de *taula_escoles*. La taula la creem amb totes les columnes que s'indiquen a l'arxiu CSV que descarregarem més endavant. La columna d'ID la declarem com *BIGINT*, ja que les IDs de les escoles son números llargs, i totes les altres dades les deixem com a *VARCHAR* ja que és text pla.

![Creació de la base de dades](./Imatges/Sprint1/BBDD/BD03-Creació-BBDD.png)
Fig. Ús de la comanda *CREATE DATABASE escoles;* per crear la base de dades.

![*CREATE TABLE* de taula_escoles](./Imatges/Sprint1/BBDD/BD04-Create-Table.png)
Fig. Ús de la comanda *CREATE TABLE* per crear la taula de escoles.

Per últim per preparar el servidor de Bases hem de canviar la configuració per a que el servidor de Bases de Dades pugui acceptar peticions d'accés cap a la base de dades a MYSQL des d'altres màquines.

![Canvi d'accés de IPs](./Imatges/Sprint1/BBDD/BD05-Canvi-accés-BBDD.png)
Fig. Canví de *blind-address*.

### Creació de l'usuari bchecker

Ara creem un usuari el qual només es pot utilitzar desde la IP del servidor web, així cap altre sistema pot accedir a la base de dades, si no es des de el servidor WEB. Com volem que l'usuari pugui afegir i eliminar dades li donem els permisos *INSERT*, *UPDATE* i *DELETE*, ELS PERMISOS DE *SELECT* és per a que pugui veure les dades.

![Creació de usuari mysql](./Imatges/Sprint1/BBDD/BD06-Creació-d'usuari.png)
Fig. Creació d'usuari exclusiu per al servidor Web.

![Permisos usuari myslq](./Imatges/Sprint1/BBDD/BD07-Permisos-al-usuari.png)
Fig. Assignació de permisos a l'usuari *bchecker*.

### Descàrrega i importació de l'arxiu CSV

Ara descarreguem l'arxiu CSV de la pàgina web que s'ha donat, i obrim dit arxiu amb el programa LibreOffice Calc per a exportar-lo en CSV i que quedi net. Això degut a que si s'intenta importar la base de dades directament del CSV de la pàgina web MYSQL ens dona errors degut als espais que hi ha.

![Descàrrega de CSV](./Imatges/Sprint1/BBDD/BD08-Descàrrega-CSV.png)
Fig. Decàrrega de l'arxiu CSV de la base de dades demanada.

![Abrició de CSV amb OpenOffice](./Imatges/Sprint1/BBDD/BD09-Abrició-CSV.png)
Fig. Obrint l'arxiu CSV amb OpenOffice Calc.

Ara, per poder permetre que el programa de MYSQL pugui agafar arxius locals hem d'editar larxiu */etc/mysql/mysql.conf/mysqld.cnf* i afegir les següents línies, *loose-local-infile=1* i *local_infile=1*:

![Canvi Configuració de BBDD](./Imatges/Sprint1/BBDD/BD10-Canvi-configuració.png)
Fig. Canvi a la configuració de MYSQL.

Ara per importar l'arxiu CSV a la taula que hem creat abans utilitzem la comanda *LOAD DATA LOCAL INFILE* amb els paràmetres necessaris per determinar a quina taula s'importa tot i com es separen les dades.

![Importació del CSV](./Imatges/Sprint1/BBDD/BD11-Importació-CSV.png)
Fig. Importació del CSV a la base de dades.

I per últim, per verificar que s'han afegit de manera correcta les dades a la taula, i que el servidor Web té accés a la base de dades ens ficarem desde l'usuari del servidor Web amb el paràmetre *-h* per indicar el servidor de base de dades, i el paràmetre *-u* per indicar a l'usuari amb el que anem a ficar-nos, en aquest cas, bchecker. Després d'haver-nos ficat exitòsament amb l'usuari utilitzem la comanda *SELECT* per veure totes les dades.

![Accés a la base de dades](./Imatges/Sprint1/BBDD/BD12-Accés-BBDD.png)
Fig. Accedint a MYSQL desde el servidor Web.

![SELECT a la taula taula_escoles](./Imatges/Sprint1/BBDD/BD13-Select-BBDD.png)
Fig. Ús de la comanda *SELECT* per veure les dades de la taula.

---

[← 04 - Servidor Web](<04 - Servidor Web.md>) ---------------------------------------------------------------------------------------------- [06 - Client Windows i Linux →](<06 - Clients Windows i Linux.md>)
