# 12. Conclusions i propostes de millora

## Compliment d'objectius específics

A partir dels indicadors definits a l'apartat 2 i tenint en compte que l'abast del projecte arriba fins a l'etiqueta p4-fase6 (mode previsió per a la implantació física), s'avalua a continuació el grau de compliment de cada objectiu específic:

| Codi | Indicador | Resultat | Estat |
| :--- | :--- | :--- | :--- |
| OE1 | 100% de subxarxes, equips i esquemes lògics i de planta definits i documentats | 3 VLAN definides (10, 20, 30), 7 equips identificats i plànols creats a documents/planols/ | Assolit |
| OE2 | 100% dels serveis i polítiques d'accés configurats i verificats en el pla de proves | Especificacions i configuracions definides; verificació en entorn real pendent d'execució | Pendent d'execució |
| OE3 | 100% de regles de tallafocs, còpies programades i procediments de recuperació definits | Regles perimetrals, SAI-01 i procediment de còpies definits; proves de restauració pendents | Pendent d'execució |
| OE4 | Portal web operatiu i validat en les proves corresponents als requeriments associats | Arquitectura i desplegament previstos documentats; prova en producció pendent d'execució | Pendent d'execució |
| OE5 | Memòria completa amb apartats 1 a 13, pressupost amb IVA i etiquetes de lliurament publicades | Memòria completa, pressupost verificat (2.071,74 € IVA inclòs) i traçabilitat completa a GitHub | Assolit |

* **Comentari sobre OE2, OE3 i OE4 (pendents d'execució):** Aquests tres objectius es troben en estat *pendent d'execució* perquè el projecte s'ha tancat a la fase de disseny, planificació i documentació (p4-fase6) sense desplegament físic en el centre. Tots els paràmetres tècnics, procediments i proves de validació (PR-03 a PR-07) queden llestos per a la seva implantació.

## Valoració tècnica i propostes de millora

Des del punt de vista tècnic, la segmentació mitjançant VLAN (GW-01 i SW-01) i la centralització de serveis al servidor SRV-XARXAGYM sobre Ubuntu Server 24.04 LTS aporten una base sòlida, econòmica i escalable per a **XarxaGym**.

Com a propostes de millora futures per a una segona fase d'evolució del centre es plantegen:
1. **Monitoratge centralitzat:** Incorporar un sistema d'alertes (com Prometheus/Grafana o Zabbix) per supervisar en temps real l'estat de SRV-XARXAGYM, els punts d'accés AP-01 i AP-02 i la càrrega del SAI-01.
2. **Control d'accés físic integrat:** Connectar torns o lectors RFID/QR a una VLAN dedicada de control d'accés integrada amb la base de dades de socis del portal web.
3. **Còpia de seguretat externa xifrada:** Afegir una rèplica automàtica xifrada fora de l'armari RACK-01 (en emmagatzematge extern o núvol privat) per complir la regla 3-2-1.

## Valoració personal i de l'equip

La realització d'aquesta memòria tècnica ha permès integrar de manera coherent tots els blocs treballats durant les fases anteriors del projecte **XarxaGym**, comprovant la importància de mantindre la coherència entre els plànols, les especificacions tècniques, el pressupost i el pla de proves. Assumir de forma ordenada els tres rols simulats (Rol A, Rol B i Rol C) mitjançant GitHub Issues, revisions creuades i commits traçables ha facilitat detectar incoherències a temps i estructurar una documentació clara perquè qualsevol tècnic puga executar i mantindre la instal·lació en el futur.
