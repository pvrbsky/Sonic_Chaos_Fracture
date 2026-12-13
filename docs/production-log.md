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
