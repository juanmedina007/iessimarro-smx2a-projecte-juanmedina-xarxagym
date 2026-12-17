# 8. Procediment d'implantació previst

Atès que l'abast del projecte arriba fins a p4-fase6 sense execució física de la implantació, es detalla el procediment d'implantació previst per subsistema i fase de treball, indicant els passos a seguir, els recursos necessaris i la prova documental que es generaria en executar-lo.

## Subsistema 1: Armari RACK-01, cablejat i segmentació de xarxa (GW-01, SW-01, AP-01, AP-02)

* **Passos previstos:** S'instal·laria l'armari RACK-01 amb el SAI-01, s'estendria el cablejat UTP Cat 6 fins als punts previstos, es connectarien i configurarien les VLAN (10, 20 i 30) a l'encaminador GW-01 i al commutador SW-01, i es desplegarien els SSID segmentats als punts d'accés AP-01 i AP-02.
* **Recursos i rols:** RACK-01, GW-01, SW-01, AP-01, AP-02, SAI-01 i cablejat Cat 6, sota la responsabilitat del **Rol A** i suport del **Rol B**.
* **Prova documental prevista:** Fitxer de configuració de xarxa/VLAN exportat, fotografies o esquema de connexions actualitzat i registre d'assignació d'IPs a configuracio/ i proves/.

## Subsistema 2: Servidor central SRV-XARXAGYM, serveis de xarxa i seguretat

* **Passos previstos:** S'instal·laria **Ubuntu Server 24.04 LTS** a SRV-XARXAGYM, es crearien els usuaris i grups amb privilegis ajustats, es configurarien els serveis de xarxa (ISC DHCP i BIND9), s'aplicarien les regles de tallafocs (UFW i GW-01) i es programarien les còpies de seguretat automatitzades.
* **Recursos i rols:** Servidor SRV-XARXAGYM i paquets del sistema/serveis, sota la responsabilitat del **Rol B** i col·laboració del **Rol A**.
* **Prova documental prevista:** Fitxers de configuració desats a configuracio/ (sense contrasenyes ni dades sensibles) i captures o sortides de verificació de serveis i tallafocs a proves/.

## Subsistema 3: Portal web XarxaGym i validació integral

* **Passos previstos:** Es desplegaria el portal web a SRV-XARXAGYM, es comprovaria l'accés des de les subxarxes previstes i s'executaria el pla de proves complet per validar tots els requeriments (RQ-01 a RQ-08).
* **Recursos i rols:** Servidor web a SRV-XARXAGYM, equips de prova i pla de proves, sota la responsabilitat del **Rol C** amb revisió conjunta de l'equip.
* **Prova documental prevista:** Captures de funcionament del portal web, registres de execució de proves a proves/ i acta/registre d'incidències si n'aparegueren.
