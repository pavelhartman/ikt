HON NA ZLATONKU - VANOCNI SITOVY POHAR

PUBLIKOVANI
1. Rozbal ZIP. V repozitari ikt otevri existujici slozku zlatonka (mala pismena).
2. Nahraj soubory multiplayer.html, multiplayer.css, multiplayer.js a index.html.
   index.html nahrazuje predchozi verzi pouze kvuli odkazu na sitovy pohar.
   Slozka assets zustava stejna. Kompletny ZIP ji obsahuje pro pripad obnovy.
3. Commit changes. Po publikovani otevri:
   https://pavelhartman.github.io/ikt/zlatonka/multiplayer.html

ZKUSEBNI ZAPAS
Na PC 1 vyber CLASSIC / ARCADE / CHRISTMAS a pocet bodu (5/10/15).
Stiskni Zalozit sitovy zapas a predej zobrazeny osmimistny kod PC 2.
Na PC 2 otevri stejnou adresu, zadej kod a stiskni Pripojit.
Na PC 1 stiskni Zahajit zapas. Po odpoctu 3-2-1 se hraje.
Oba ovladaji sipkami nebo WASD, mezernikem zrychli, Enterem seslou kouzlo.
Po zapase host spusti odvetu; host muze hru opustit.
Bez prihlasovani. Vsechny herni bonusy jsou jiz naprogramovane.

REZIMY
CLASSIC: puvodni hra, bez bonusu.
ARCADE: zrychlovani zlatonky, mizení, potlouk, Nimbus 2000.
CHRISTMAS: ARCADE + darky a 5 kouzel (Immobulus, Accio, Protego, Confundo, Nimbus).
MISTNI HRA: Nebelvir WASD / Q / E, Havraspar sipky / M / N.

SITOVA OMEZENI
PeerJS 1.5.5 se nacita z CDN jsDelivr. PeerJS Cloud zajistuje signalizaci;
prenos hernich dat pouziva WebRTC. V nekterych sitich je potreba TURN relay,
ktery tato verze neposkytuje. Nejsou zadne ucty, chat ani centralni evidence.
Skutecne pripojeni je nutne otestovat na dvou skolnich PC. Pokud se nepodari,
zkontroluj pristup k CDN a PeerJS, pripadne pouzij mistni rezim.
MISTNI herni logika a UI byly otestovany v Chromium; sitova synchronizace
byla otestovana simulovanym datovym kanalem, nikoli pres verejny PeerJS Cloud.
