# Produkční deník
## 7. 12. 2026
- Shot 06 Fast: 16 renderovacích a volumetrických vzorků, dlaždice 16 px. Test 72: 58,6 s; sekvence 3195,6 s, 120 snímků. MP4 ověřeno, náhled na GitHubu, vizuální schválení. 149 PNG a 25 záloh přesunuto do koše, 4375,15 MiB; koš nevyprázdněn.
- Shot 07: získán Eggman, projekt pojmenován, čeká se na výpis zdrojových souborů.
- Repozitář přejmenován uživatelem na Sonic_Chaos_Fracture. Zaveden průběžný handover.

- 19:30: potvrzen aktivní projekt Shot 07 a diagnostika Eggmana (DAE, SMD, 30 textur, Credits.txt). Zvolen převod DAE přes Blender 4.5; zatím neprovedeno.

- Eggman.DAE převeden v Blenderu 4.5.0: 17461 vrcholů, 83 kostí/skupin, 18 zabalených obrázků. OCIO nekompatibilita zděděné konfigurace 5.3 nezastavila uložení; vizuální kontrola nutná. Další krok append a diagnostika.

- Eggman append do S07_Eggman: 32 objektů, 17461/17461 váhovaných vrcholů, 83 kostí, 8 materiálů, 13 packed images, bez shape keys; mimické kosti dostupné. Shot uložen. Další krok diagnostika materiálů a kostí.

- Diagnostika: 8 funkčně zapojených difuzních map, 5 nezapojených specular, materiály uniformní. Kosti téměř nulové délky. Navrženo rozlišení materiálů a připojení normálových map; orientaci a deformace nutno ověřit.

- Eggman: 8 materiálů upraveno, 3 normálové mapy zapojeny, 16 packed images; uloženo. Další krok zpřehlednění Layoutu pro vizuální kontrolu postavy.

- Layout Eggmana nastaven, Cube skryta, projekt uložen. Čeká se na vizuální kontrolu screenshotu.

- Screenshot Layoutu potvrzuje kompletní vzpřímený model Eggmana s texturami v T-póze. Následuje test přirozené pózy.

- Test pózy Eggmana neúspěšný: paže výrazně protažené navzdory alignment 1.0. Záloha existuje; další pokus pouze lokální rotace a kontrola délek kloubů.

- Opravná póza Eggmana: lokální quaternion rotace zachovaly všechny čtyři měřené délky segmentů (poměr 1.0). Uloženo; čeká se na screenshot.

- 19:55: druhá Eggmanova póza vizuálně zamítnuta, paže nadále protažené i při správných délkách kloubů. Další krok diagnostika skinningu a pomocných kostí po návratu do T-pózy. Práce ukončena na žádost uživatele, bez dalšího skriptu či renderu.

## 8. 12. 2026
- Obnovena T-póza Eggmana a proveden izolovaný test 10° levého nadloktí. Max posun vrcholu .32218, P99 .31352. Rest bounds obnoveny, uloženo. Rig a mesh mají rozdílnou orientaci world matrix, pomocné kosti váhované; příčina deformace neověřena. Další krok kontrola pivotů a rigidní deformace.

- Diagnostika pivotů potvrdila chybnou orientaci armatury vůči meshi (Rx90°); ramena/head mimo povrch. Rigidní transformace 2345 vrcholů max chyba 1e-6. Další krok bezpečná korekce orientace a test s rollbackem.

- Korekce rigu: první skript zastaven na neexistujícím Object.parent_recursive, před změnou orientace. Odeslána oprava s vlastní funkcí depth; čeká se na výsledek.

- Korekce orientace Eggmanova rigu úspěšná: klouby nyní ve správné výšce, rest mesh max change 3.9e-7. Uloženo, záloha existuje. Následuje test pózy a vizuální kontrola.

- Po korekci orientace rigu základní póza numericky úspěšná: délky paží zachovány, šířka 2.7172 -> 1.1613, výška a spodní hranice beze změny. Projekt uložen. Čeká se na screenshot, poté import Silvera.

- Screenshot potvrzuje opravu Eggmanových paží; základní póza schválena. Přechod k diagnostice zdroje Silvera a selektivnímu importu.

- Identifikovány čtyři objekty Silvera ve zdroji Shot05 (150 objektů celkem). Odeslán selektivní import bez prostředí a efektů; čeká se na výsledek.

- 8. 12., konec práce: Eggmanova opravená póza schválena a Silver importován (109 kostí, 3 meshe, eyelid MASK zachován, původní animace odpojena). Projekt uložen, bez renderu. Další krok vizuální a geometrická kontrola Silvera a rozmístění postav. Uživatel ukončil práci.

## 13. 12. 2026
- Silverova diagnostika úspěšná: shodná orientace rig/mesh, klouby odpovídají geometrii, eyelid MASK aktivní. Výšky Silver 1.1814, Eggman 1.7028. Další krok rozmístění, póza Silvera a společný Layout. Bez renderu.

- Společné rozmístění Eggmana a Silvera úspěšné, Silverova póza geometricky prošla, bez překrývání, výšky a podlaha zachovány. Nastaveno 120 frames/24 FPS, projekt uložen. Čeká se na screenshot Layoutu.

- Společný Layout vizuálně schválen: obě postavy texturované, Silver oči otevřené, bez zjevných deformací. Přechod ke stavbě technologické základny.

- Technologická základna S07_Base vytvořena (59 objektů), projekt uložen, bez renderu. Následuje filmová kamera a tříbodové osvětlení pro kontrolu kompozice.

- Filmová kamera 55 mm a tříbodové osvětlení vytvořeny, S07_Cinematography 4 objekty, projekt uložen. Bez renderu. Čeká se na screenshot z kamery a kontrolu kompozice.

- Kompozice v Camera Perspective schválena pro první úsporný test snímku 1. Obě postavy a monitory v rámu. Skutečné osvětlení dosud neověřeno.

- Preview render snímku 1 dokončen za 15.4 s, 1/1, exit code 0. Čeká se na vizuální kontrolu PNG.

- Preview frame 1 vizuálně zkontrolován a základní osvětlení schváleno. Navrženy odlišná grafika prostředního monitoru, kontaktní stíny a jemný Fog Glow bez volumetriky.

- Vizuální doladění provedeno: reaktorová grafika 12 objektů, stíny, Fog Glow. Projekt uložen. Vyžádán druhý preview snímku 1 pro porovnání vzhledu a výkonu.

- Druhý preview frame 1 dokončen za 52.1 s (původně 15.4 s, 3.38×). Bez chyby, ale výrazné zpomalení. Čeká se na obrázek, poté optimalizace stínů a případně compositoru.

- Druhý preview vizuálně zkontrolován. Reaktor schválen, malý přínos stínů/glow vzhledem k času. Odeslána optimalizace stínů při zachování reaktoru a Fog Glow. Čeká se na výsledek skriptu a třetí preview.

- Optimalizace stínů úspěšná: 16 samples, 1 ray/4 steps, raytracing off, fill/rim bez stínů, reaktor a Fog Glow zachovány. Uloženo. Vyžádán třetí preview, skutečné zrychlení zatím neověřeno.

- Třetí preview 6.2 s, 1/1, bez chyby. Vizuálně schválen, úspora času 88.1 % proti 52.1 s. Přechod k animaci obou postav, prostředí zachovat.

- Základní animace obou postav a kamery vytvořena, šest klíčových póz, projekt uložen na frame 72. Bez renderu a psychokinetických efektů. Následuje vizuální kontrola pózy.

- Vizuální kontrola f72: základní animace funguje, Silverovu ruku je třeba vysunout od obličeje směrem mezi postavy. Následuje korekce klíčových póz před efekty.

- Korekce Silverovy pravé paže numericky úspěšná, projekt uložen na f72. Následuje vizuální kontrola a psychokinetický efekt. Bez renderu.

## 13. 12. – pokračování v novém chatu: gesto a psychokineze
- Bearder status potvrdil Shot07, f72, 120 frames/24 FPS, S07_FilmCamera; render před úpravami ukončen (6.2 s, exit 0).
- Screenshot původní korekce: ruka stále překrývala obličej. Diagnostika bc3fbb3c... bez uložených změn; dostupné Hand_R, EffectHand_R a prstové kosti. Korekce e4622495... upravila existující quaternion keyframes UpperArm_R/ForeArm_R f48/72/96/120; délky segmentů zachovány. Hand f72 (.58484,-.04248,.61406), screen (.66008,.33745); uloženo, backup BeforeScript_1797184052817489700.blend. Screenshot f72 potvrdil čitelnou siluetu a prostor pro efekt.
- První skript psychokineze 83678d01... selhal na odstraněném Material.shadow_method v Blenderu 5.3 před vytvořením geometrie a uložením. Oprava vynechala transparentní obálku, legacy F-curves a přímé bone parenting (rig scale .0254).
- Script 2a4bff61... úspěšný: S07_Psychokinesis, S07_PsyOrbitRoot bez parentu, světová poloha každý snímek Hand_R + (-.09,-.025,.15), jádro a 10 orbitujících částic. Relativní scale efektu 0 do f48 (technicky .0001), smoothstep do f72, 1 do f96, .82 f120. Center f72 (.4948,-.0675,.7641), rozměr jádra .1308 jednotky. Uloženo, backup BeforeScript_1797184229491696800.blend. Preview f72 6.2 s, exit 0; obrázek potvrdil textury, oči, čitelné gesto, ale koule a tečky působily příliš jednoduše.
- Script 95d7f6fd... úspěšný: jádro zmenšeno na .0963 jednotky f72, 3 animované emisní křivky (bevel .0018), 10 zmenšených částic, tyrkysové bodové světlo bez stínů (~4 W f72); zachována kamera, prostředí a optimalizace EEVEE. Uloženo, backup BeforeScript_1797184359596887000.blend. Preview f72 5.6 s, status complete 1/1, ale running true a bez exit_code; obrázek doručen a vizuálně zkontrolován, energetické oblouky a lokální světlo působí lépe. Vizuální podobu f72 asistentka doporučila ponechat; celá animace a FullHD rychlost dosud neověřeny. Před další změnou znovu ověřit render_status.
- Diagnostika mimiky/prstů 13631694... úspěšná bez změn, backup BeforeScript_1797185036674153500.blend. Výstup oříznut na konci: potvrzuje Silverovy prstové řetězce Index/Middle/Ring/Pinky/Thumb 1–3 L/R, BrowA_C/L/R, Jaw/Lip kosti a téměř nulové délky kostí. Eggmanova část výpisu není v dodaném výstupu vidět. Další krok cílená krátká diagnostika Eggmana a orientace prstových kloubů obou postav; potom opatrné lokální quaternion pózy, mimika a reakce, kontrola f1/48/72/96/120 a animace. Nezasahovat do masky víček bez důvodu.
- Dokumentace doplněna zpětně po upozornění uživatele; dál aktualizovat po každé významné etapě HANDOVER.md, shots/07.md a docs/production-log.md. Žádné lokální osobní cesty ani zdrojové modely nezveřejňovat.

## 13. 12. – diagnostika mimiky dokončena
Render f72 po doladění psychokineze definitivně ukončen: 5.6 s, running false, exit_code 0. Script 9b7054d8... úspěšný bez změn, backup BeforeScript_1797185290484409100.blend. Eggman Reference: Brow1–3_L/R, LipUp/Low_L/C/R, Mustache_L/R a Mustache1_L/R, Hand_L/R a Index/Middle/Ring/Pinky/Thumb 1–3 L/R, všechny vypsané prstové a mimické kosti identity quaternion. Kloubové rest heads potvrzují zrcadlené prstové řetězce. Následuje mírná flexe prstů pomocí vektorů mezi klouby a palmární normály odvozené z rest geometrie, drobná mimika obočí s časovým posunem; bez animace úst zatím. Psychokinezi, kameru a světla zachovat. Vizuální a časová kontrola celé sekvence zbývá.

## 13. 12. – animace prstů a obočí uložena
Script f035e974... úspěšný, Shot07 uložen na f72, backup BeforeScript_1797185355381844000.blend. Osm klíčových póz f1/24/48/60/72/84/96/120. Lokální quaternion flexe Index/Middle/Ring/Pinky 1–2 obou rukou obou postav, osa odvozena z rest kloubového vektoru a předpokládané palmární normály (0,0,-1). Eggman flexe 9–15°, Silver pravá 3–13°, levá 6° před individuálními multiplikátory. Eggman Brow1–3_L/R jemná translace s vrcholem f84, Silver BrowA_C/L/R soustředění f72–84. Ústa, palce, dosavadní animace paží, hlav, kamery a efektu skriptem neměněny. Směr flexe a výsledná deformace dosud vizuálně neověřeny; další krok preview f84 (vrchol reakce Eggmana), kontrola rukou/obočí a poté další testy celé animace. Finální render zatím neprovádět.

## 13. 12. – preview f84 vizuálně zkontrolován
Preview f84 dokončen 6.1 s, 1/1, running false, exit_code 0, preview_704003874d2d. Obrázek potvrzuje přirozenější pokrčení Eggmanových prstů, čitelné gesto Silvera, žádné zjevné deformace rukou či obličeje. Mimika decentní; asistentka doporučuje ponechat. Energetické oblouky mají odlišnou konfiguraci než f72. Jednotlivý snímek vizuálně vyhovuje; plynulost celé animace dosud neověřena. Další krok preview celé 120snímkové sekvence, kontrola pohybu, následně test FullHD před finálním renderem. Zvuk a střih později.

## 13. 12. – kompletní preview sekvence dokončeno
Preview celé sekvence Shot07: 120/120 snímků, 210.7 s (3 min 30.7 s), průměr 1.756 s/snímek, running false, exit_code 0, výstup preview_bed325236b6b. Profil preview, frame null. Výsledný pohyb dosud vizuálně nezkontrolován. Další krok ověřit kompletnost PNG a vytvořit kontrolní MP4 H.264 CRF17 při 24 FPS pomocí FFmpeg bez mazání zdrojových snímků; zkontrolovat dekódování a přehrávání. Poté test FullHD a finální sekvence. Čas FullHD zatím neověřen.

## 13. 12. – kontrolní MP4 vytvořeno a ověřeno
Script 6d21c066... úspěšný. Ověřeno 120 souvisle pojmenovaných neprázdných PNG, FFmpeg H.264 CRF17, preset fast, yuv420p, 24 FPS, faststart, výstup Shot07_The_Alliance_PREVIEW.mp4 ve složce preview_bed325236b6b. Velikost 0.63 MiB, nominální délka 5 s; úplné dekódování FFmpeg s -xerror úspěšné. Zdrojové PNG zachovány. Backup BeforeScript_1797186294084033700.blend. Plynulost a herecký pohyb dosud nezhodnoceny při přehrávání; uživatel má zkontrolovat MP4, poté podle výsledku případná korekce nebo test FullHD (profil original, jednotlivý snímek) před finální sekvencí. Žádný finální render zatím nevyžádán.

## 13. 12. – kontrola dodaného preview MP4
Uživatel dodal Shot07_The_Alliance_PREVIEW.mp4. FFprobe potvrdil 960×540, 24 FPS, 120 snímků, 5.000 s. Asistentka vizuálně zkontrolovala deset vzorků v půlsekundových intervalech: kompozice, materiály, gesto Silvera a náběh psychokineze vyhovují; Eggmanova reakce je velmi decentní a scéna spíše statická. Doporučeno mírné naklonění Eggmana a výraznější reakce hlavy před finálním renderem, pokud uživatel souhlasí. Kontrola vzorků není přímým ověřením plynulosti přehrávání všech snímků. Finální render dosud nespouštěn.

## 13. 12. – uživatel schválil animaci Shot07
Uživatel po kontrole preview MP4 schválil současnou animaci a požádal pokračovat. Navrhovaná dodatečná reakce Eggmana se nebude realizovat. Zachovat stávající projekt a efekty beze změn. Odeslán příkaz render_start profile original frame 84 pro test FullHD před finální sekvencí; výsledek zatím nepotvrzen. Po úspěšném testu a kontrole obrazu následuje original render 120 snímků, MP4 a aktualizace galerie a stavu výroby. Zvuk a střih později.

## 13. 12. – test original render f84 dokončen
Profil original, frame 84, 1/1, 9.2 s, running false, exit_code 0, výstup original_d3f31f92bcbe. Preview téhož snímku 6.1 s, nárůst času 50.8 %. Rozlišení a vizuální kvalita výsledného PNG dosud přímo neověřeny; očekáváno 1920×1080 podle nastavení projektu. Další krok kontrola PNG, následně finální original sekvence 120 snímků bez dalších změn animace dle schválení uživatele. Rychlost celé FullHD sekvence zatím neověřena.

## 13. 12. – FullHD test vizuálně schválen
Dodaný obrázek f84 má ověřené rozlišení 1920×1080; materiály, postavy a psychokinetické oblouky vizuálně vyhovují. Bez dalších úprav dle rozhodnutí uživatele. Odeslán příkaz render_start profile original bez frame pro finální sekvenci 120 snímků; spuštění ani dokončení zatím nepotvrzeno. Další krok render_status, po dokončení kontrola kompletnosti PNG, vytvoření finálního MP4 H.264 CRF17/24 FPS a kontrola dekódování; následně galerie a README. Shot07 zatím neoznačovat za dokončený.

## 13. 12. – odstranění kontrolního MP4 na žádost uživatele
Script 067b5cd8... úspěšně přesunul pouze Shot07_The_Alliance_PREVIEW.mp4 (0.63 MiB) do koše Windows. Zdrojové PNG a finální render nedotčeny. Automatická záloha BeforeScript_1797187114404441900.blend. Koš nevyprázdněn. Další krok ověřit render_status finální original sekvence, vytvořit a ověřit finální MP4; širší úklid až poté.

## 13. 12. – finální render Shot07 dokončen
Profil original, 120/120 snímků, 473.3 s (7 min 53.3 s), průměr 3.944 s/snímek, running false, exit_code 0, výstup original_fcd645779207. Preview sekvence 210.7 s, poměr 2.246×. Odeslán skript na ověření všech 120 PNG (1920×1080), vytvoření Shot07_The_Alliance_FINAL.mp4 (H.264 CRF17, preset slow, 24 FPS, yuv420p, faststart), úplné dekódování a ffprobe kontrolu rozlišení, délky 5 s a počtu snímků. Výsledek skriptu zatím nepotvrzen. Zdrojové PNG ponechat; po ověření finálního MP4 aktualizovat README a galerii, následně bezpečný úklid redundantních souborů. Shot07 zatím neoznačovat za MP4 dokončený.

## 13. 12. – Shot07 obrazově dokončen, finální MP4 ověřeno
Script dbf4d8c3... úspěšný. Všech 120 PNG ověřeno na 1920×1080; Shot07_The_Alliance_FINAL.mp4 vytvořeno ve složce original_fcd645779207, H.264 CRF17, preset slow, yuv420p, 24 FPS, 120 dekódovaných snímků, délka 5.000000 s, velikost 1.7 MiB. Úplné dekódování bez chyby. Zdrojové PNG zachovány, záloha BeforeScript_1797187702095064000.blend. Animaci preview schválil uživatel, FullHD f84 vizuálně zkontrolován; finální MP4 technicky ověřeno, nikoli nově vizuálně přehráno asistentkou. Shot07 obrazově dokončen, celkem 36/90 s (40 %), 7/18 shotů. Zvuk a střih později. Další krok inventura redundantních PNG a záloh před bezpečným úklidem do koše, zachovat finální MP4 a aktuální .blend, následně Shot08 podle storyboardu. Galerie čeká na nahrání skutečného náhledu f84.

## STOP POINT – konec práce 13. 12. 2026
Uživatel ukončuje práci. Shot07 The Alliance obrazově dokončen, finální MP4 H.264 CRF17, 1920×1080, 24 FPS, 120 snímků, 5 s, 1.7 MiB, úplné dekódování ověřeno. Finální render 473.3 s, exit 0, running false. Úklid script 345f0fd2... úspěšný: 282/282 souborů přesunuto do koše, 526.6 MiB, koš nevyprázdněn. Finální MP4, frame_0084.png, nejnovější záloha BeforeScript_1797187801026829300.blend a aktivní Shot07 - The Alliance.blend zachovány. Žádný další lokální příkaz není potřeba. README již 36/90 s (40 %), 7/18 shotů. Zbývá doplnit skutečný náhled Shot07 do galerie, poté navázat Shot08 podle shots/06-18.md; nejprve ověřit storyboard, stav bridge a nový projekt, nepřepisovat Shot07. Zvuk a střih později. Tento bod má přednost před staršími pokyny.


## 21. 12. 2026 – Shot 08 obrazově dokončen (lokální Blender 5.3.1 bez Bearderu)
- Metal Sonic ze Sonic Generations rozbalen a převeden přes přenosný Blender 4.5.0 (`MetalSonic_Converted.blend`); opravena 90° odchylka orientace rigu (`MetalSonic_Ready.blend`, max změna rest meshe `2,4e-7`).
- Vytvořena scéna `Shot08_Robot_Attack.blend` (`Shot08_Build_V1.py`): město Green Hills v bouřlivém soumraku, armáda 35 Metal Soniců ve 3 pózách (velitel v popředí, letecká formace, útočníci s lasery, pozemní jednotky, roj na obloze), 3 načasované exploze, jiskry a dynamická kamera.
- Testovací snímky `f001`, `f065`, `f105` vizuálně zkontrolovány a schváleny uživatelem.
- Finální Full HD render 120/120 snímků (1920×1080, 24 FPS, EEVEE, 16 vzorků) dokončen za 305,9 s (průměr 2,549 s/snímek), 0 chybějících snímků; zakódováno `Sonic_Shot_08.mp4` a uložen náhled `docs/previews/shot08.jpg` (frame 105).
- Celkem hotovo 8/18 shotů (41/90 s, 45,6 %).


## 21. 12. 2026 – Shot 09 obrazově dokončen (Knuckles bojuje s roboty)
- Knuckles ze Sonic Generations převeden přes Blender 4.5.0 (`Knuckles_Converted.blend`), srovnán na Z-up (`Knuckles_Ready.blend`, výška 1,12 m, 98 kostí).
- Scéna `Shot09_Knuckles_Fight.blend` (`Shot09_Build_V1.py`): otevřené oči přes MASK modifikátor, bojová choreografie (pravý hák f44, levý zvedák f78) proti nalétávajícím Metal Sonicům na hlavní ulici Green Hills, ohnivé rázové vlny, jiskry, lasery a akční kamera.
- Testovací snímky `f020`, `f045`, `f079` schváleny uživatelem; finální Full HD render 120/120 snímků + MP4 `Sonic_Shot_09.mp4` (4,23 MiB, H.264, 24 FPS, 5 s) dokončeny za 4 min 34 s.
- Náhled `docs/previews/shot09.jpg` (frame 79) přidán do galerie; `shots/09-18.md` aktualizován na `shots/10-18.md`.
- Celkem hotovo **9/18 shotů (46/90 s, 51,1 %)**.


## 21. 12. 2026 – Shot 10 obrazově dokončen (Silver telekinezí zastaví Sonica)
- Sestavena scéna `Shot10_Silver_Stops_Sonic.blend` (`Shot10_Build_V1.py`): TBSF Sonic (optimalizované EEVEE PBR materiály bez cyklických driverů) + Silver ze Shot 05 na hlavní ulici Green Hills.
- Animace sprintu Sonica s elektrickými stopami, náhlé zastavení a zvednutí do rotující tyrkysové psychokinetické klece (snímek 42), levitující kameny a přechod kamery do širokého pohledu na obě postavy.
- Testovací snímky `f020`, `f044`, `f095` schváleny uživatelem; finální Full HD render 120/120 snímků + MP4 `Sonic_Shot_10.mp4` (3,94 MiB, H.264, 24 FPS, 5 s) dokončeny za 6 min 44 s.
- Náhled `docs/previews/shot10.jpg` (frame 44) přidán do galerie; `shots/10-18.md` aktualizován na `shots/11-18.md`.
- Celkem hotovo **10/18 shotů (51/90 s, 56,7 %)**.


## 21. 12. 2026 – Shot 11 obrazově dokončen (Tails zachraňuje Sonica)
- Připraven čistý letecký asset `Tails_Flight_Ready.blend` bez cyklických závislostí se samostatně rotující vrtulí ze dvou ocasů.
- Sestavena scéna `Shot11_Tails_Saves_Sonic.blend` (`Shot11_Build_V1.py`) v přímé návaznosti na Shot 10: Tailsův nálet, zlatý výboj rozbíjející Silverovu cyan klec (snímek 44), pád levitujících kamenů a odlet Tailse se Sonicem.
- Testovací snímky `f036`, `f045`, `f085` schváleny uživatelem; finální Full HD render 120/120 snímků + MP4 `Sonic_Shot_11.mp4` (2,84 MiB, H.264, 24 FPS, 5 s) dokončeny za 5 min 48 s.
- Náhled `docs/previews/shot11.jpg` (frame 45) přidán do galerie; `shots/11-18.md` aktualizován na `shots/12-18.md`.
- Celkem hotovo **11/18 shotů (56/90 s, 62,2 %)**.


## 21. 12. 2026 – Shot 12 obrazově dokončen (Shadow dramaticky vystupuje z kouře)
- Sestavena scéna `Shot12_Shadow_Emerges.blend` (`Shot12_Build_V1.py`) s TBSF Shadow Rig V1.0 (vyčištěné nevyužité kolekce a cyklické drivery, póza paží z ověřeného Shot 06).
- Animace výstupu Shadowa z ohnivě červeného volumetrického kouře po mokré ulici s 65 poletujícími jiskrami, žhnoucími tryskami bot, rotujícími prstenci Chaos Energy a 48mm nájezdem kamery.
- Testovací snímky `f015`, `f065`, `f110` schváleny uživatelem; finální Full HD render 120/120 snímků + MP4 `Sonic_Shot_12.mp4` (3,26 MiB, H.264, 24 FPS, 5 s) dokončeny za 20 min 10 s.
- Náhled `docs/previews/shot12.jpg` (frame 65) přidán do galerie; `shots/12-18.md` aktualizován na `shots/13-18.md`.
- Celkem hotovo **12/18 shotů (61/90 s, 67,8 %)**.


## 21. 12. 2026 – Shot 13 obrazově dokončen (Sonic a Shadow spojí síly)
- Sestavena scéna `Shot13_Sonic_Shadow_Unite.blend` (`Shot13_Build_V1.py`) kombinující vyčištěného TBSF Sonica (sjednocený IK postoj obou paží) a TBSF Shadowa na noční hlavní ulici Green Hills.
- Animace příběhu Sonica se světelnými pruhy vedle Shadowa, vzájemného kývnutí a společného zažehnutí modré rychlostní aury a karmínově-zlaté Chaos Energy s rázovou vlnou a dvoubarevným nasvícením.
- Testovací snímky `f025`, `f055`, `f100` schváleny uživatelem; finální Full HD render 120/120 snímků + MP4 `Sonic_Shot_13.mp4` (3,61 MiB, H.264, 24 FPS, 5 s) dokončeny za 18 min 32 s.
- Náhled `docs/previews/shot13.jpg` (frame 100) přidán do galerie; `shots/13-18.md` aktualizován na `shots/14-18.md`.
- Celkem hotovo **13/18 shotů (66/90 s, 73,3 %)**.

- **Oprava očí Sonica:** přepnuto `extension = 'EXTEND'` na `Eyes - Iris/Pupil` a `Eyes - Catchlights` (odstraněno opakování duhovky po kraji bělma), přerenderováno 120/120 Full HD snímků, aktualizováno `Sonic_Shot_13.mp4` (3,60 MiB) a náhled `docs/previews/shot13.jpg`.


## 21. 12. 2026 – Shot 14 obrazově dokončen (Eggman aktivuje obřího robota)
- Připraven a převeden model Gun Beetle přes přenosný Blender 4.5.0 (`GunBeetle_Converted.blend`, 9 zabalených HD textur) a sestavena scéna `Shot14_Eggman_Activates_Robot.blend` (`Shot14_Build_V1.py`) s Dr. Eggmanem ze Shot 07 v temném ocelovém hangáru.
- Animace aktivace u konzole, červené rázové vlny na startovací plošině, rozžhavení oka/reflektorů a vzletu obřího robota na plazmové trysce.
- Testovací snímky `f020`, `f055`, `f105` schváleny uživatelem; finální Full HD render 120/120 snímků + MP4 `Sonic_Shot_14.mp4` (2,47 MiB, H.264, 24 FPS, 5 s) dokončeny za 4 min 22 s (2,10 s/snímek).
- Náhled `docs/previews/shot14.jpg` (frame 105) přidán do galerie; `shots/14-18.md` aktualizován na `shots/15-18.md`.
- Celkem hotovo **14/18 shotů (71/90 s, 78,9 %)**.


## 21. 12. 2026 – Shot 15 obrazově dokončen (Tails pilotuje letadlo)
- Procedurálně vymodelován červeno-bílý dvouplošník Tornado (`Shot15_Tails_Pilots_Tornado.blend`, `Shot15_Build_V1.py`) s roztočenou zlatou třílistou vrtulí, kokpitem s radarem, křídelními kanóny a kondenzačními stopami; do kokpitu usazen čistý `Tails_Flight_Ready.blend`.
- Animace dynamického náklonu a průletu mraky za západu slunce s přestřelkou červených nepřátelských laserů a tyrkysových výbojů Tornada.
- Testovací snímky `f020`, `f060`, `f105` schváleny uživatelem; finální Full HD render 120/120 snímků + MP4 `Sonic_Shot_15.mp4` (2,59 MiB, H.264, 24 FPS, 5 s) dokončeny za 3 min 04 s (1,44 s/snímek).
- Náhled `docs/previews/shot15.jpg` (frame 105) přidán do galerie; `shots/15-18.md` aktualizován na `shots/16-18.md`.
- Celkem hotovo **15/18 shotů (76/90 s, 84,4 %)**.

- **Oprava duhovek Tailse:** zprůhledněna vrstva `S11_Tails - Eyes - Catchlight` a zapojena `UV_Eyes` k `ViewportEye_Tails.png`, přerenderováno 120/120 Full HD snímků (3 min 05 s), aktualizováno `Sonic_Shot_15.mp4` (2,60 MiB) a náhled `docs/previews/shot15.jpg`.


## 21. 12. 2026 – Shot 16 obrazově dokončen (Knuckles ničí roboty)
- Sestavena scéna `Shot16_Knuckles_Smashes_Robots.blend` (`Shot16_Build_V1.py`): Knuckles (otevřené oči přes `MASK` na 222 vrcholech víček) + 3 Metal Sonicové + 3 Gun Beetle na zničeném náměstí při ohnivém soumraku.
- Animace výskoku a drtivého Meteor Ground Slamu (snímek 50), trojité ohnivé rázové vlny, 36 létajících kusů asfaltu, explozí a odmrštění všech 6 robotů do vzduchu.
- Testovací snímky `f028`, `f055`, `f095` schváleny uživatelem; finální Full HD render 120/120 snímků + MP4 `Sonic_Shot_16.mp4` (2,98 MiB, H.264, 24 FPS, 5 s) dokončeny za 3 min 58 s (1,90 s/snímek).
- Náhled `docs/previews/shot16.jpg` (frame 55) přidán do galerie; `shots/16-18.md` aktualizován na `shots/17-18.md`.
- Celkem hotovo **16/18 shotů (81/90 s, 90,0 %)**.


## 21. 12. 2026 – Shot 17 obrazově dokončen (Epický střet Sonica a Silvera)
- Sestavena scéna `Shot17_Sonic_vs_Silver_Clash.blend` (`Shot17_Build_V1.py`): Sonic (s opravenýma `EXTEND` očima ze Shot 13) a Silver (ze Shot 05) nad noční ulicí Green Hills pod zářící fialovou dimenzionální trhlinou Chaos Fracture.
- Animace vzdušného střetu (snímek 48) s energetickým jádrem, vertikálními a horizontálními rázovými vlnami, 14 levitujícími kameny, 70 jiskrami a 30mm obletovou kamerou s otřesem.
- Testovací snímky `f025`, `f055`, `f100` schváleny uživatelem; finální Full HD render 120/120 snímků + MP4 `Sonic_Shot_17.mp4` (3,27 MiB, H.264, 24 FPS, 5 s) dokončeny za 7 min 14 s (3,41 s/snímek).
- Náhled `docs/previews/shot17.jpg` (frame 55) přidán do galerie; `shots/17-18.md` nahrazen `shots/17.md` a `shots/18.md`.
- Celkem hotovo **17/18 shotů (86/90 s, 95,6 %)**.


## 21. 12. 2026 – Shot 18 obrazově dokončen (Odhalení loga) – 100 % obrazu traileru hotovo!
- Sestaveno závěrečné 3D odhalení loga `Shot18_Logo_Reveal.blend` (`Shot18_Build_V1.py`, 168 snímků / 7,0 s): velké elektricky modré 3D `SONIC` s modrými energetickými prstenci + pod ním vpravo zaprášené černé `CHAOS FRACTURE` s červeným žhnoucím ohraničením, červenou trhlinou a 140 prachovými částicemi.
- Testovací snímky `f055`, `f095`, `f150` schváleny uživatelem; finální Full HD render 168/168 snímků + MP4 `Sonic_Shot_18.mp4` (3,77 MiB, H.264, 24 FPS, 7,0 s) dokončeny za 3 min 22 s (1,13 s/snímek).
- Náhled `docs/previews/shot18.jpg` (frame 150) přidán do galerie; `shots/18.md` aktualizován jako dokončený.
- **MILNÍK:** Obrazová část celého traileru je hotová — **18/18 shotů (100 %, 93 s hrubého obrazu na finální 90s střih + zvukovou postprodukci)**!
