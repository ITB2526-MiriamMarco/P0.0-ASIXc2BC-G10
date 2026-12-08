# 03 - Router + Servidor DNS + DHCP

## - Introducció

Aquesta màquina ens servirà per fer tres rols, el rol de router, enroutar tot el tràfic provinent de fora cap a els serveis de la DMZ, denegar la conexió de la xarxa DMZ a la Intrane i servir com a Firewall.
El rol de servidor DNS el qual és qui s'encarrega de traduix les IPs a noms.
I per últim el rol de DHCP el qual dona automàticament les IPs als ordinadors de la xarxa Intranet.

# Configuració de router, DHCP, DNS i tallafocs (`nftables`)

Al router **R-N10**, es configuren els serveis de ruteig IPv4, DHCP i DNS (`bind9`), i el filtratge de paquets amb `nftables` definint les polítiques per permetre i bloquejar el trànsit entre les zones de xarxa (**WAN**, **intranet** i **DMZ**), alhora que s'integren regles de NAT/enmascarament per mantenir l'accés a Internet.

---

## 1. Configuració inicial del router

### Creació de l'usuari `bchecker` i configuració dels permisos
Afegim l'usuari `bchecker` al grup `sudo` per administrar el sistema:

![Creació de l'usuari bchecker](./Images/Sprint1/ROUTER-DHCP-DNS/01-create-bchecker-user.png)

### Activació del reenviament d'IPv4 (`ip_forward`)
Activem el reenviament de paquets entre interfícies amb `sysctl`:

![Activació del reenviament d'IP](./Images/Sprint1/ROUTER-DHCP-DNS/02-enable-ip-forward.png)

### Actualitzar el sistema i instal·lar paquets bàsics
Actualitzem els repositoris i instal·lem `iptables-persistent`:

![Actualitzar i instal·lar paquets](./Images/Sprint1/ROUTER-DHCP-DNS/03-install-iptables-persistent.png)

### Regles de filtratge inicials i persistència
Definim les regles inicials per al trànsit DNS (port 53 UDP/TCP) a la interfície DMZ (`enp3s0`) i desem la configuració:

![Regles inicials i persistència](./Imatges/Sprint1/ROUTER-DHCP-DNS/04-iptables-dns-persistence-rules.png)

---

## 2. Configuració del servidor DHCP (`isc-dhcp-server`)

### Instal·lació del servei DHCP
Instal·lem el paquet `isc-dhcp-server`:

![Instal·lació d'isc-dhcp-server](./Images/Sprint1/ROUTER-DHCP-DNS/05-install-isc-dhcp-server.png)

### Configuració de la interfície d'escolta
Editem `/etc/default/isc-dhcp-server` per especificar que el servei ha d'escoltar a la interfície Intranet (`enp2s0`):

![Configuració de la interfície DHCP](./Images/Sprint1/ROUTER-DHCP-DNS/06-configure-dhcp-interface.png)

### Definició de la subxarxa i l'interval d'adreces
Configurem `/etc/dhcp/dhcpd.conf` per al domini `empresa.local`, la subxarxa `192.168.20.0/24` (interval `.30` a `.100`), la passarel·la `192.168.20.10` i el servidor DNS `192.168.20.10`:

![Configuració de dhcpd.conf](./Imatges/Sprint1/ROUTER-DHCP-DNS/07-configure-dhcpd-conf.png)

### Reiniciar i habilitar el servei DHCP
Reiniciem el servei i el configurem perquè s'iniciï amb el sistema:

![Reiniciant i habilitant isc-dhcp-server](./Imatges/Sprint1/ROUTER-DHCP-DNS/08-restart-enable-dhcp.png)

---

## 3. Configuració del servidor DNS (`bind9`)

### Instal·lació de `bind9`
Instal·lem els paquets necessaris per al servidor DNS (`bind9`, `bind9utils`, `bind9-doc`):

![Instal·lació de bind9](./Images/Sprint1/ROUTER-DHCP-DNS/09-install-bind9.png)

### Configuració dels reenviadors
Editem `/etc/bind/named.conf.options` i hi afegim els servidors DNS externs (`8.8.8.8` i `8.8.4.4`):

![Configuració de delegants a named.conf.options](./Images/Sprint1/ROUTER-DHCP-DNS/10-configure-dns-forwarders.png)

### Declaració de la zona `empresa.local`
Configurem la zona mestra a `/etc/bind/named.conf.local`:

![Declaració de la zona a named.conf.local](./Imatges/Sprint1/ROUTER-DHCP-DNS/11-declare-empresa-local-zone.png)

### Creació del fitxer de la zona
Copiem la plantilla `db.local` per crear `/etc/bind/db.empresa.local`:

![Còpia de la plantilla db.local](./Images/Sprint1/ROUTER-DHCP-DNS/12-copy-db-local-template.png)

### Règims DNS per a la zona `empresa.local`
Definim els règims `SOA`, `NS`, `A` i `CNAME` per al router (`R-N10`), els clients de la intranet (`win-cli`, `lin-cli`) i els servidors de la DMZ (`web`, `bbdd`):

![Fitxer de zona db.empresa.local](./Images/Sprint1/ROUTER-DHCP-DNS/13-dns-records-empresa-local.png)

### Validació de la sintaxi de la zona
Comprovem que la zona `empresa.local` no conté errors amb `named-checkzone`:

![Comprovació amb named-checkzone](./Images/Sprint1/ROUTER-DHCP-DNS/14-validate-zone-named-checkzone.png)g)

---

## 4. Comprovacions de la xarxa i del client

### Configuració de la xarxa en un client de Linux (Intranet)
Comprovem l'assignació DHCP al client Ubuntu (`192.168.20.32`, passarel·la `192.168.20.10` i DNS `192.168.20.10`):

![Configuració de la xarxa del client Ubuntu](./Imatges/Sprint1/ROUTER-DHCP-DNS/15-red-dhcp-cliente-ubuntu.png)

### Prova de la connectivitat a Internet des del client de Linux
Verifiquem la connectivitat amb `8.8.8.8`:

![Ping a 8.8.8.8 des del client d'Ubuntu](./Images/Sprint1/ROUTER-DHCP-DNS/16-ping-internet-ubuntu-client.png)

### Configuració de la xarxa i connectivitat a Internet al client de Windows
Comprovem `ipconfig /all` (`192.168.20.31`, domini `empresa.local`) i la connectivitat amb `ping 8.8.8.8`:

![Configuració IP i ping en un client de Windows](./Images/Sprint1/ROUTER-DHCP-DNS/17-ipconfig-ping-windows-client.png)

### Resolució de DNS a Internet des d'un client de Windows
Provem la resolució de noms externa amb `ping www.google.es`:

![Ping a www.google.es des d'un client de Windows](./Imatges/Sprint1/ROUTER-DHCP-DNS/18-ping-dns-google-windows.png)

---

## 5. Interfícies del encaminador i transició a `nftables`

Verifiquem les interfícies de xarxa del router (`enp1s0` WAN, `enp2s0` intranet `192.168.20.10/24`, `enp3s0` DMZ `192.168.10.10/24`), esborrem les taules `iptables` antigues i activem el servei `nftables`:

![Interfícies del router i activació de nftables](./Images/Sprint1/ROUTER-DHCP-DNS/19-router-interfaces-enable-nftables.png)

---

[← 02 - Direccionament de IPs](<02 -  Direccionament de IPs.md>) ------------------------------------------------------------------------------------------------- [04 - Servidor Web →](<04 - Servidor Web.md>)
