# SOČ Smart Home – kontext pre Claude

Toto je súhrn projektových rozhovorov a odovzdanie práce. Nadviaž na aktuálne súbory na GitHube a na potvrdené rozhodnutia nižšie. Keď sa starší návod líši, riaď sa aktuálnym kusovníkom a schémou.

## Projekt a súbory

- Repozitár [matejzm2019/SOC](https://github.com/matejzm2019/SOC), vetva `main`. Overený zdrojový commit `c395e7b78e116f7265cc14f4402aee40086f0789` obsahuje zlúčené [PR č. 5](https://github.com/matejzm2019/SOC/pull/5).
- [Celý ZIP](https://github.com/matejzm2019/SOC/raw/refs/heads/baliky-na-stiahnutie/SOC-vsetko.zip) obsahuje projekt `SOC/` a samostatný priečinok simulácie `SOC-simulacia/`.
- [Jeden nákupný zoznam](https://github.com/matejzm2019/SOC/blob/baliky-na-stiahnutie/ZOZNAM-KOMPONENTOV.md) má elektroniku, rezistory, konektory, vodiče, drevené diely aj montážny materiál. Zdroj je `docs/KOMPONENTY.md`. Pri ďalšej zmene aktualizuj tento zoznam aj ZIP.
- `docs/ZAPOJENIE.md` obsahuje schému a poradie skúšok. `docs/INA3221.md` rozlišuje revízie meracích modulov. `docs/AKO-TO-FUNGUJE.md` vysvetľuje systém a `docs/LOKALNY_ASISTENT.md` popisuje AI.
- `model-domu/` obsahuje Blender, GLB, STL, náhľady, stavebné PDF, rezací plán, dĺžky vodičov a šablóny 1:1. `docs/OVERENIE-STAVBY.md` eviduje skúšky pre jednotlivé revízie.

## Ako sa návrh vyvíjal

Projekt je na stredoškolskú odbornú činnosť. Používateľ chce fyzický drevený dom a interaktívny 3D model v aplikácii. Pôvodný nápad s otvoreným rezom do L nahradil dom s celými stenami a šikmou strechou, ktorá voľne sedí na dorazoch a dá sa zdvihnúť v jednom kuse. Vnútri majú byť svetlá a potrebná elektronika, bez výroby nábytku. Čerpadlo, filter a prečerpávanie vody boli zrušené.

Panel je na streche a má rozpojiteľný kábel. Podstava má 600 × 450 mm, pôdorys domu 480 × 330 mm a strecha sklon 35°. Obrys panela 230 × 195 × 17 mm je v CAD iba priestorová rezerva. Prepínače A/B a modrá kontrolka hlavného zdroja sú na vyvýšenom paneli C01 vľavo vpredu mimo vstupného chodníka. Skutočné otvory, rozmery a úchyty premeraj podľa dodaných dielov.

Používateľ preferuje jednoduchú výrobu, primeranú hmotnosť, nízke náklady a dostupné diely prednostne z Techfun. Projekt chce dostávať cez GitHub a jeden kompletný ZIP.

## Aktuálny hardvér

- Doska z fotografie je klasické **ESP32 / ESP-32D**, 38 pinov, USB-C. V Arduino IDE vyber `ESP32 Dev Module` a vypni PSRAM. Kapacita flash z fotografie nie je potvrdená. GPIO6–11 patria flash pamäti.
- Existujúci solárny panel má označenie **12 V**. Používateľ nepozná výkon, napätie naprázdno (Voc), pracovné napätie (Vmp), rozmery ani konektor. Nekupuj druhý panel a nepriraďuj mu parametre iného produktu.
- **CN3791, vstupný variant 12 V**, nabíja jednu **chránenú LiPo 2500 mAh**, 3,7 V nominálne, 4,2 V plne nabitú. **MT3608** za batériou nastav na 5,00 V. Nabíjací limit určuje merací rezistor RCS, pozri schému. Údaj 4 A MAX z ponuky nie je nastavenie pre tento článok.
- **Dva INA3221** nahradili nedostupné INA219. Každý používa CH1 s bočníkom R100 = 0,1 Ω. Panel je na adrese 0x40 (A0 na GND), batéria na 0x41 (A0 na VS 3,3 V). Na staršej doske môže byť vstup bočníkov spoločný, preto používaj oddelené moduly a odlíš meracie piny POW/CH1 od čipového VS a od GND. Na konkrétnej revízii over vývody a adresovacie mostíky podľa `docs/INA3221.md`.
- **Relé 5 V, LOW trigger** hardvérovo prepína LED medzi laboratórnym zdrojom (NO) a meničom (NC). COM ide na LED. ESP je napájané z meniča aj pri dostupnom laboratórnom zdroji, aby ostalo online pri výpadku. Slabé svetlo nemusí pokryť jeho odber. Pri dobíjaní zo zdroja sa podľa schémy odpojí panel a systémová záťaž, pretože CN3791 nemá oddelenú cestu pre záťaž.
- Dve vetvy po troch malých bielych LED spínajú **dva BC547BBK**. Každá LED má vlastný 330 Ω rezistor. Každý BC547 má 1 kΩ do bázy a 10 kΩ medzi bázou a GND. Modrá kontrolka má tiež 330 Ω. **470 µF / 16 V** patrí na záložných 5 V pri ESP so správnou polaritou.
- GPIO34 meria hlavný zdroj cez delič 22 kΩ / 10 kΩ. GPIO32/33 sú prepínače A/B, 25/26 vetvy LED, 27 modrá kontrolka, 21/22 SDA/SCL.
- Orientačné ceny z poslednej kontroly Techfun v novembri 2026: INA3221 4,75 €/ks, hlavné moduly spolu 16,15–16,25 € bez dopravy a drobností. Pri nákupe opäť over cenu a sklad.

## Aplikácia, firmvér a simulácia

- FastAPI a SQLite bežia na PC. Web sa spúšťa cez `start.cmd` a predvolene je na porte 8765. ESP posiela telemetriu cez 2,4 GHz Wi-Fi v lokálnej sieti na `/api/device/telemetry`. Používa LAN adresu PC a kľúč z `data/device_key.txt`. Wi-Fi údaje a kľúč patria iba do lokálneho `secrets.h`.
- Produkčný sketch `firmware/esp32/energia_esp32.ino` je verzia **0.9.0-ina3221**. Závisí od Adafruit INA3221, BusIO a ArduinoJson 7. Kontroluje identitu snímačov a chyby I²C. Ovládanie fyzických prepínačov funguje lokálne nezávisle od HTTP.
- INA3221 merajú napätie a prúd panela aj článku. Kladný prúd batérie znamená nabíjanie, záporný vybíjanie. Percentá sú orientačný odhad z napätia. Kilowattové toky domácnosti sú virtuálny energetický model. Referenčný výkon panela v aplikácii zadaj podľa skutočne nameraných wattov pod prezentačným svetlom.
- Používateľ chce všeobecného AI asistenta s lokálnym modelom okolo 4B. Ollama a Qwen bežia na PC. Aplikácia má nástroj na predpoveď vrátane zajtrajška a voliteľné vyhľadávanie s odkazmi. Chat vykresľuje Markdown vrátane nadpisov, zoznamov, tabuliek a kódu. Zmena asistenta alebo online zdrojov nemá resetovať energetickú históriu.
- Používateľ žiada **BenchTwin**. V priečinku `SOC-simulacia/` je `BENCHTWIN-NAVOD.txt` a `BENCHTWIN-KOD.zip`. ZIP s kódom importuje sketch, obvod sa skladá podľa návodu. Produkčný firmvér používa FreeRTOS, preto má BenchTwin samostatný skúšobný sketch s loop()/millis() pre prepínače, LED, hlavný zdroj a prípadnú kontrolu I²C identity. Úplná podpora INA3221 a sieťovej telemetrie v BenchTwin ostáva nepotvrdená. Návod uvádza aj skúšku virtuálnym multimetrom.

## Stav a otvorené overenia

- Pri poslednej zmene prešlo 85 testov, jeden test pre Windows bol na Linuxe preskočený. Zostavenie produkčného firmvéru aj diagnostického sketchu pre ESP32 prešlo. Kontroloval sa aj dekóder znamienka prúdu, chybné I²C čítania a zhoda geometrie. Celý obvod v BenchTwin ani fyzický dom zatiaľ neboli odskúšané.
- Pred pripojením otestuj polaritu a Voc odpojeného panela s rezervou pod limitom 26 V INA3221 a pod limitmi konkrétnej nabíjačky. Schéma pri nameraných 24 V a viac žiada najprv preveriť maximálne Voc. Over aj Vmp vzhľadom na pevný bod CN3791.
- Potvrď dovolený prúd článku a hodnotu RCS na CN3791. Meracia doska Techfun má deklarovaný limit 1,1 A. Dodrž ho aj pri špičkách vstupu MT3608. Softvérové odmietnutie merania prúd fyzicky nevypne.
- Premeraj skutočný panel, konektory a moduly, potvrď kapacitu flash a potom odskúšaj relé aj telemetriu pri výpadku hlavnej 5 V vetvy. V zostave má zostať jednoduchý drevený dom bez vodného okruhu.
