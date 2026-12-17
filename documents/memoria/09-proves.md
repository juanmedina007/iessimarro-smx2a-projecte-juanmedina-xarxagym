# 9. Proves i validació

En mode previsió (p4-fase6), es defineix el pla de proves vinculat als requeriments de l'apartat 3, indicant el procediment, el resultat esperat / criteri d'acceptació i deixant el resultat obtingut com a *Pendent d'execució*.

| Codi | RQ | Procediment | Resultat esperat i criteri d'acceptació | Resultat obtingut | Correcta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| PR-01 | RQ-01 | Comprovar la segmentació de les VLAN 10, 20 i 30 i l'assignació d'adreces IPv4 dins del rang corresponent | Cada subxarxa rep el seu rang IP i porta d'enllaç correctes sense comunicació no permesa entre VLANs | Pendent d'execució | Pendent |
| PR-02 | RQ-02 | Contrastar plànols (documents/planols/), llistat d'equips de l'apartat 6 i partides de l'apartat 7 | 100% dels equips i codis (RACK-01, GW-01, SW-01, SRV-XARXAGYM, SAI-01, AP-01, AP-02) coincideixen en codi i quantitat | Pendent d'execució | Pendent |
| PR-03 | RQ-03 | Verificar la creació d'usuaris, grups i permisos d'accés segons el rol en el sistema | Els usuaris sense privilegis no poden executar accions restringides i els permisos coincideixen amb la política | Pendent d'execució | Pendent |
| PR-04 | RQ-04 | Comprovar l'estat actiu i la resolució/assignació dels serveis de xarxa configurats a SRV-XARXAGYM | Els serveis arrenquen sense errors i responen correctament a les consultes/peticions de la xarxa interna | Pendent d'execució | Pendent |
| PR-05 | RQ-05 | Provar l'accés des de ports i xarxes no autoritzades cap a SRV-XARXAGYM i la gestió de la xarxa | El tallafocs bloqueja el 100% dels ports/connexions no autoritzades i permet només els serveis habilitats | Pendent d'execució | Pendent |
| PR-06 | RQ-06 | Executar la tasca programada de còpia de seguretat i comprovar la generació i integritat del fitxer de còpia | Es genera la còpia de seguretat en la destinació prevista sense errors i es pot restaurar en entorn de prova | Pendent d'execució | Pendent |
| PR-07 | RQ-07 | Accedir al portal web XarxaGym des d'un equip client de la xarxa interna | El portal web carrega correctament (HTTP 200) i mostra la informació i funcionalitats previstes | Pendent d'execució | Pendent |
| PR-08 | RQ-08 | Revisar l'historial de GitHub, incidències NM1–NM4, commits amb Refs #n, tauler Kanban i etiquetes | Totes les incidències tenen commits enllaçats amb Refs #n, revisions creuades i etiquetes publicades | Pendent d'execució | Pendent |
