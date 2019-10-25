Welcome to the M10_P1 wiki!


Màquina virtual _**TURNKEY LAPP**_ - `https://www.turnkeylinux.org/lapp` (descarrega .VM)

008

## 1. TURNEKY LAPP

Un cop descarregada l'execuratem i crearem la nostra màquina virtual Turnkey Lapp, avançarem ens el pasos crean't una nova contrasenya, .. (l'usuari serà **root**)
Desprès d'aixó rebrem unes IP's, les quals es important que emmagatzemem les quals són

005

## 2. MÀQUINA REAL

### 2.1 CONFIGURACIÓ NAVEGADOR

Un cop ja esta tot configurat en la màquina virtual, anirem a la màquina real al nostre navegador i habilitarem la connexió amb les nostres IP's donades en la imatge anterior, d'aquesta manera:

- Anirem als paràmetres de xarxa: 

006

- I finalment la nostra finestra tindria que quedar aixi:

007

(**Important: **  en la casella 'Sense servidor intermediari per a), tindrem que afegir totes les IP's donades per turnkey lapp, separades per ','.

009

### 2.2 CONNECTAR-NOS DES D'EL NAVEGADOR

- Buscarem la nostra ip 'WebShell', i l'afegirem al navegador afegin't "https://" davant.

010

- I ens conectarem (primer de tot ens dira **lapp login**)

011

(El login serà **root**, i seguidament introduirem la nostra contrasenya, si tot es correcte ens conectara amb root a la ip esmentada).

013

_(no es necessaria l'instal·lació de postgres)_

014

## 3. INSTAL·LACIÓ ODOO

015

- En el moment de clonar el git de odoo al nostre, necessitarem modificar l'arxiu **/etc/profile**, de la següent manera:

 - Cercarem a la terminal : **nano** /etc/profile
 - Baixarem fins abaix del arxiu, i afegirem les següents linies: 

016

- En aquest moment ja has habilitat el proxy, i ja pots realitzar la clonació del git.

017




