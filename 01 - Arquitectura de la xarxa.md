# 01 - Arquitectura de la xarxa

## Antiga arquitectura de la xarxa

![Imatge antiga Xarxa](./Imatges/Sprint1/Altres/Antiga_infraestructura.jpg)
Fig. 1.1. Antiga arquitectura de la nostra xarxa.

La nostra xarxa es separa en tres parts, la part d’accés a internet, la xarxa dmz i la xarxa intranet.

La zona principal, on es troba el servidor router és la zona d’accés a internet, on el router redirecciona el tràfic necessari per a als servidors i els clients. Redirecciona tot el tràfic forense d’internet cap a la xarxa DMZ, i permet que a xarxa intranet pugui accedir a la DMZ, però que la xarxa DMZ no pugui accedir a la xarxa intranet.

La **xarxa DMZ** es defineix per obtenir tots els servidors de serveis que es mostren de manera pública a la gent fora de l’empresa, la xarxa DMZ conté els següents serveis:
- **Servidor Web**: És el servidor que permet als usuaris clients fora de l’empresa poder accedir a la pàgina web de l’empresa.
- **Servidor FTP**: Permet als usuaris descarregar arxius dels nostres serveis i en el cas de que ho necessitin també pujar els seus a la pàgina web.
- **Servidor de bases de dades**: Es troba a la xarxa DMZ però només el servidor web té accés a aquest de lectura, tots els altres ports que no siguin necessaris per connectar el servidor web i aquest estan bloquejats mitjançant un firewall això es fa només per a que el servidor web pugui mostrar la informació de la base de dades i no pugui accedir cap persona.

La **xarxa intranet** és la xarxa que conté els serveis privats, és a dir, que no poden ser accedits per persones fora de l’empresa per aquest cas només hi ha:
- **Servidor DHCP + DNS**: És el indicat per a crear el pool de les ip per posar automàticament als serveis i és el que resol els noms de R-N10 i R pels altres sistemes.
- **Client Windows i Client Ubuntu**: Són els que s’utilitzaran per a posar a prova tots els serveis i verificar de que tot funciona.

## Nova arquitectura de la xarxa

Després d'analitzar la infraestructura inicial, es van identificar diverses oportunitats de millora orientades a simplificar l'arquitectura, centralitzant alguns serveis i 

![Imatge Xarxa Actualitzada](./Imatges/Sprint1/Altres/Nova_infraestructura.jpg)
Fig. 1.2. Nova arquitectura de la nostra xarxa

La connexió amb Internet es realitza a través d'una Xarxa NAT, que proporciona accés a l'exterior als diferents sistemes de la infraestructura. Entre aquesta xarxa i la resta de la infraestructura s'ha implementat un firewall, encarregat de filtrar el trànsit entrant i sortint segons les regles de seguretat definides.

Al centre de la infraestructura es troba el **servidor R-N10**, que simultàniament, funciona com a **router**, **servidor DNS i servidor DHCP**. 
Com a router, permet l'encaminament del trànsit entre la xarxa DMZ i la xarxa Intranet. Com a servidor DHCP, assigna automàticament adreces IP a les màquinas de la xarxa Intranet, simplificant la seva administració. Finalment, com a servidor DNS, proporciona la resolució de noms necessària perquè els equips puguin comunicar-se utilitzant noms de domini en lloc d'adreces IP.

La **xarxa DMZ** està destinada a allotjar els serveis que poden ser accessibles des de l'exterior de l'organització. En aquesta zona s'ubiquen:

- **Servidor Web (W-N10)**: Allotja la pàgina web i és el punt d'entrada principal pels usuaris externs. Aquest servidor processa les peticions HTTP i mostra la informació als clients per poder modificar-la i analitzar-la.
 
- **Servidor de Base de Dades** (B-N10): Emmagatzema la informació utilitzada per l'aplicació web. Per motius de seguretat, aquest servidor no està exposat directament a Internet i únicament accepta connexions provinents del servidor web a través dels ports estrictament necessaris.

La **xarxa Intranet** conté els recursos d'ús intern de l'organització. En aquesta zona es troben:

- **Client Windows**: Màquina utilitzada per realitzar proves de connectivitat, validació dels serveis desplegats i simulació d'usuaris finals en entorns Windows.

- **Client Ubuntu**: Màquina utilitzada per realitzar proves de connectivitat, validació dels serveis desplegats i simulació d'usuaris finals en entorns Linux.

- **Servidor FTP (F-N10)**: servei intern destinat a l'intercanvi i emmagatzematge de fitxers. En estar situat a la Intranet, només és accessible des de la xarxa interna, fet que augmenta la seguretat dels fitxers compartits i evita la seva exposició directa a Internet.

Aquesta arquitectura garanteix que els serveis públics estiguin aïllats dels recursos interns, mantenint el principi de mínim privilegi i facilitant la seguretat de tota l'infraestructura.

---

[← README](README.md) -------------------------------------------------------------------------------------------------------------------- [02 - Direccionament de IPs →](<02 -  Direccionament de IPs.md>)
