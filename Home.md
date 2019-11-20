Welcome to the M10_P1 wiki!


Màquina virtual _**TURNKEY LAPP**_ - `https://www.turnkeylinux.org/lapp` (descarrega .VM)

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_008.png)

## 1. TURNEKY LAPP

Un cop descarregada l'execuratem i crearem la nostra màquina virtual `Turnkey Lapp` , avançarem ens el pasos crean't una nova contrasenya, .. (l'usuari serà **root** ).

Desprès d'aixó rebrem unes **IP's** , les quals es important que emmagatzemem les quals són:


![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_005.png)

## 2. MÀQUINA REAL

### 2.1 CONFIGURACIÓ NAVEGADOR

Un cop ja esta tot configurat en la màquina virtual, anirem a la màquina real al nostre navegador i **habilitarem** la connexió amb les nostres IP's donades en la imatge anterior, d'aquesta manera:

- Anirem als paràmetres de xarxa: 

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_006.png)

- I finalment la nostra finestra tindria que quedar aixi:

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_007.png)

( **Important:**  en la casella `Sense servidor intermediari per a` ), tindrem que afegir totes les **IP's** donades per _turnkey lapp_ , separades per `,`.

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_009.png)

### 2.2 CONNECTAR-NOS DES D'EL NAVEGADOR

- Buscarem la nostra ip `WebShell` , i l'afegirem al navegador afegin't `https://` davant.

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_010.png)

- I ens conectarem (primer de tot ens dira **lapp login**)

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_011.png)

(El login serà **root**, i seguidament introduirem la nostra **contrasenya**, si tot es correcte ens conectarà amb **root** a la ip esmentada).

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_013.png)

_**(no es necessaria l'instal·lació de postgres si fem servir turnkey lapp, ja que esta integrat dins seu!)**_

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_014.png)

## 3. INSTAL·LACIÓ `ODOO`

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_015.png)

### 3.1 CONFIGURACIÓ PROXY, CLONACIÓ GIT `ODOO`

- En el moment de clonar el git de odoo al nostre, necessitarem modificar l'arxiu **/etc/profile**, de la següent manera:

 - Cercarem a la terminal : **nano /etc/profile**
 - Baixarem fins abaix del arxiu, i afegirem les següents linies: 

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_016.png)

- En aquest moment ja has habilitat el `proxy`, i ja pots realitzar la clonació del **git**. (Però encara falta modificar els fitxers de conexió)

(`git clone https://github.com/odoo/odoo.git -b 12.0 --depth=1`)

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_017.png)

### 3.2 CONFIGURACIÓ FITXERS D'INTERNET

- Arxius a modificar:

 - **/etc/environment** (_Recorda:_ nano /etc/environment)

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_019.png)

 - **/etc/apt/apt.conf** (_Recorda:_ nano /etc/apt/apt.conf)

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_018.png)

- Realitzarem un `apt-get update` i veurem que es tot correcte

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_020.png)

## 4. INSTAL·LACIÓ PYTHON

 ### 4.1 INSTAL·LACIÓ INICIAL

 - Comandes necessariès:

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_021.png)

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_022.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_023.png)

 Nomès per a versió **9,10,11** (Altres no ho necessiten).

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_024.png)

 ### 4.2 ARXIU REQUERIMENTS.TXT

 - `pip3 install -r ~/odoo-dev/odoo/requirements.txt`

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_025.png)

 - `pip3 install num2words phonenumbers psycopg2-binary watchdog xlwt`

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_026.png)

## 5. EXECUCIÓ ODOO

- Arrel: ~/odoo-dev/odoo/odoo-bin
- Necessitarem executar el **odoo-bin** de la següent forma: `./odoo-bin`

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_027.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_028.png)

 ### 5.1 CONNEXIÓ AMB ODOO

 - Odoo escolta el port **8096**, necessitarem anar al nostre navegador i navegar al link:
 - `http://<<server-name>>:8069` en el meu cas serà: `http://192.168.2.105:8069`
 - Tornarem al punt **2.1** i actualitzarem el punt següent afegint l'ip corresponent:

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_029.png)

 ### 5.2 CREACIÓ DE BASE DE DADES DINS D'ODOO

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_030.png)

- Omplenarem les dades i crearem la nostra bd.

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_031.png)

- En aquest moment ja tens la teva base de dades creada!

## 6. CREACIÓ DE BASE DE DADES

-`MyDB`, es el nom que li he donat en el pas **5.2** aleshores ja esta creada.

 - `createdb MyDB`
 - `psql -l`

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_032.png)

## 6.1 CREACIÓ D'EMPRESA ODOO

_Tornarem a entrar a odoo seguin't el pas_ ****

- Anirem al nostre compte i desplegarem..

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_022.png)

  - Seleccionarem **My Database**

  - I la crearem **New Database**

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_023.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_024.png)

- I crearem la nostra empresa

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_025.png)

- En aquest moment s'esta configurant..

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_026.png)

  - Un cop aqui la nostra empresa ja esta creada

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_028.png)

  - Tot seguit activarem la nostra base de dades en el correu

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_027.png)

  - I serem redirigits fins aqui, aleshores anirem al nostre lloc web..

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_029.png)

## 7. CREACIÓ DE VENTES

- Anirem a l'icona de **ventes**

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_030.png)

- Tot seguit ja serem al departament de vendes

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_031.png)

  - Premem **!Empecemos!** botó, per empesar la configuració

  - Un cop acabat, seguirem

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_032.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_033.png)

  #### - Diseño de presupuesto

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_034.png)

  #### - Payment method

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_035.png)

  #### - Ejemplo de Presupuesto

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_036.png)

   - I ja tindrem creat el nostre primer presupost

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci_037.png)

## 8. CREACIÓ DE UN CLIENT

- Desplegarem **Pedidos** , i seleccionarem _Clientes_

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_038.png)

- Crearem un de nou

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_039.png)

- Podem observar un apartat en rectangle en la part baixa de la pantalla amb diferents apartats

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_042.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_043.png)

- Un cop acabat 

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_040.png)

- I ja el podrem visualitzar al nostre apartat de clients

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_041.png)

## 9. CREACIÓ D'UN PRODUCTE

- Anirem al apartat **Producte** per empesar a crear els nostres productes

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_045.png)

- Podrem observar que ja tenim un article simple creat de 1.00 **$**

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_046.png)

- I crearem un de nou

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_047.png)

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_048.png)

- I ja tindrem un nou producte!

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_049.png)

## 10. CREACIÓ D'UNA ORDRE DE VENDA

- Apartat **Pedidos** - **pedidos**

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_050.png)

- Un cop creat quedara aixi: (afegirem el producte creat anteriorment)

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_052.png)

- Premem sobre l'icona **Cliente previsualizar** (Visualització del client)

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_053.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_054.png)

- L'acceptarem i firmarem!

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_055.png)

- Aqui podem observar una de les nostres factures de venta

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_056.png)


## 11. INSTAL·LACIÓ APLICATIU CRM

- Tornarem al menú principal, premem el botó aplicacions i escollirem **CRM**

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_057.png)

- Tot seguit crearem un nou usuari al menu principal un altre cop, **Ajustes** , dins d'ajustes anirem a **Usuarios y compañias** i crearem un nou usuari.

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_058.png)

- Premem el link i afegim una contraseña per l'usuari

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_059.png)

- Ara tornarem a **CRM**

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_060.png)

- I escollirem l'usuari acabat de crear, i cambiarem l'apartat **Comercial** dins de:

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_061.png)

## 12. CREACIÓ DE NOU FLUXE (CRM)

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_063.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_064.png)

- Podrem editar-lo 
  
  - Premem el nostre fluxe, i seguidament el botó editar

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_065.png)

  - També podrem editar les dues pestañes de **Notas internas** i **Seguimiento**

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_066.png)

  - També podrem planificar una activitat sobre el nostre fluxe

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_067.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_068.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_072.png)

  - I quedara planifica una activitat per al nostre fluxe

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_069.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_070.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_071.png)


### 12.1. CREACIÓ D'UNA PROPOSTA

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_073.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_074.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_075.png)

### 12.2 MODIFICACIÓ D'UNA VENTA

- Arrastrarem la nostra activitat 

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_076.png)

- Fins la columna **Ganado**, quedan't aixi finalment

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_077.png)

### 12.3 TANCAMENT D'UNA VENTA

- Premem sobre la nostra activitat i tot seguit **Nuevo presupuesto**

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_078.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_079.png)

- Crearem factura

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_080.png)

- I ara la nostra Activitat que anteriorment em afegit a la columna **Ganado**, es convertira en una oportunitat

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_086.png)

## 13 FEN'T SERVIR CALENDARI (reunions,discursos,events...)

- Menu principal i premem sobre calendario

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_081.png)

- Premem un dia i crearem un event

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_082.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_083.png)

- L'editarem premen damunt seu i **Editar** on podrem afegir (participants,recordatoris,tags,...)

![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_084.png)
![](https://github.com/mariocasanova/M10_P1/blob/master/Selecci%C3%B3_085.png)


