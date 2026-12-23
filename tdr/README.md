# TdR en 3D

Presentació del treball de recerca «Optimització aerodinàmica en l’aviació comercial», de Mario Costin Fartaes (INS Pineda de Mar, curs 2026-27).

## Com es fa servir

La web té quatre opcions. Tots els aparells han de tenir el mateix codi de sala, que surt a baix del menú.

| Opció | On s’obre | Què fa |
|---|---|---|
| Presentar | Ordinador de classe | La pantalla gran |
| Carregar gràfics | Ordinador de casa | Dibuixa el 3D i l’envia a classe en directe |
| Comandaments | Tauleta | El simulador: flaps, angle, pes i vista |
| Guió | Mòbil o tauleta | El text de cada escena i el cronòmetre, que passen sols |

Si l’ordinador de casa no hi és, o la xarxa de classe no deixa passar el vídeo, «Presentar» fa els gràfics al mateix ordinador sense que calgui tocar res.

Tecles a «Presentar»: → avança, ← torna, F pantalla completa, B negre, L simulador, G canvia entre els gràfics de casa i els d’aquest ordinador, Q qualitat, Inici torna al principi, C crèdits.

## Com està feta

three.js, GSAP i WebRTC. Els aparells es troben a la Realtime Database de Firebase, i tot el que s’hi envien va xifrat amb una clau que surt del codi de la sala.

## Crèdits i llicències

- Airbus A350-900: fuselatge i cues d’«Updated Airbus A350-941», d’arya.g.winarto (Sketchfab, CC BY 4.0). Lliurea Carbon F-WWCF, tren d’aterratge i planta de l’ala del projecte A350XWB de FlightGear (GPL v2 o posterior).
- Pales del motor: «Roll Royce Trent XWB Engine», de hakai315 (CC BY 4.0).
- Terminal: «Airport Terminal 1 South Concourse», de Patrick Kin Yu YOUNG (CC BY 4.0), amb dades del CSDI Portal de Hong Kong.
- Torre: «Control Tower San Francisco», de Lucas Sobral (CC BY 4.0).
- Boeing 707 i Concorde: models de FlightGear (GPL v2 o posterior).
- Institut i barri: model 3D de Mario Costin Fartaes, a partir del Cadastre i de l’ortofoto.
- Pineda i Calella: ortofoto i mapa topogràfic de l’Institut Cartogràfic i Geològic de Catalunya (CC BY 4.0).
- Tipografies: Archivo i B612 (OFL).

Airbus, A350 i les seves lliurees són marques dels seus propietaris. Programada amb l’ajuda de Claude (Anthropic).
