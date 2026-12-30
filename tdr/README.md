# TdR en 3D

Presentació del treball de recerca «Optimització aerodinàmica en l’aviació comercial», de Mario Costin Fartaes (INS Pineda de Mar, curs 2026-27).

## Com es fa servir

La web té quatre opcions. Tots els aparells han de tenir el mateix codi de sala: surt a dalt a la dreta, i si hi toques en veus el QR.

| Opció | On s’obre | Què fa |
|---|---|---|
| Presentar | Ordinador de classe | La pantalla gran. Primer pregunta a quin ordinador es connecta |
| Carregar gràfics | Ordinador de casa | Dibuixa el 3D i l’envia |
| Comandaments | Tauleta o mòbil | Només controls. Al simulador: flaps, angle, pes, vista, girar i llums. A l’escena de vol: pilotar l’A350 |
| Guió | Mòbil o tauleta | El text de cada escena i el cronòmetre, que passen sols |

1. A casa, obre «Carregar gràfics» i deixa la pàgina oberta.
2. A classe, obre «Presentar» i prem «Connecta-m’hi» a la targeta de l’ordinador de casa. Aquest aparell només rep la imatge; el 3D no s’hi carrega.
3. Si no hi ha cap ordinador, o no en vols fer servir cap, tria «Aquest aparell».

En moure el ratolí a dalt de tot surt d’on ve la imatge. Si l’ordinador de casa es talla, ho diu a la pantalla, prova de reconnectar i, si no torna en uns segons, continua a la mateixa escena amb l’aparell de classe. Un mòbil, un Chromebook o un ordinador fluix no ho fan sols: cal prémer «Segueix aquí».

A l’escena de vol, el mòbil és l’avió: baixa el costat dret i vira a la dreta, puja la vora de dalt cap a tu i aixeca el morro. «Recentra» fa que la postura del moment sigui el centre. Qui no vulgui inclinar-lo pot fer servir la palanca tàctil. A la pantalla gran hi ha un QR (`#CODI/v`) perquè qualsevol, amb el seu mòbil, premi «Agafa els comandaments» i piloti. Mana l’últim que els ha agafat.

Quan la xarxa no permet la connexió directa, el vídeo passa per Firebase.

Tecles a «Presentar»: → avança, ← torna, F pantalla completa, B negre, L simulador, G d’on ve la imatge, Q qualitat, Inici torna al principi, C crèdits.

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
