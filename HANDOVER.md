# SONIC: CHAOS FRACTURE – předání
Aktualizováno 7. 12. 2026. Soukromý fanfilm, trailer 90 s, film 30 min. Shoty 01–06 hotové obrazově, 31/90 s. Zvuk později. Shot 07 – The Alliance: uživatel pojmenoval projekt `Shot07 - The Alliance.blend`, získal moderního Eggmana ze Sonic Generations, čekáme na diagnostický výpis jeho souborů. Dále převod/import, kontrola rigu a textur, import Silvera ze Shot 05, základna, animace, testy, render. Blender 5.3 Windows, EEVEE, Bearder Studio. Po každé významné etapě aktualizovat tento soubor, dokumentaci shotu a deník. Nepřepisovat původní projekty. GitHub ponechat soukromý, nenahrávat zdrojové modely ani osobní cesty. [Shot 07](shots/07.md), [Bearder](docs/bearder.md), [deník](docs/production-log.md), [pipeline](docs/pipeline.md), [storyboard](shots/06-18.md). Nový chat musí vycházet z potvrzených výsledků, nikoli předpokládat lokální přístup.

## Poslední potvrzený krok – 19:30
Aktivní projekt Shot07 - The Alliance.blend potvrzen. Zdroj Eggman obsahuje 33 souborů: Eggman.DAE, Eggman.SMD, Credits.txt, 30 PNG textur (difuzní, normálové, speculární, reflexní a další). Diagnostika bez změn scény. Další krok: převod DAE v přenosném Blenderu 4.5 do samostatného Eggman_Converted.blend; kostra, váhy a textury zatím neověřeny.

## Poslední potvrzený krok – převod Eggmana
Přenosný Blender 4.5.0 úspěšně vytvořil Eggman_Converted.blend na ploše. 1 mesh Eggman, 17461 vrcholů, 83 vertex groups, armatura Reference s 83 kostmi, 18/18 importovaných obrázků packed. OCIO varování: Blender 4.5 (OCIO 2.4.1) zdědil konfiguraci 2.5 z Blenderu 5.3; výstup uložen, barvy ověřit. Shot07 nezměněn. Další krok: append modelu do samostatné kolekce Shot07, diagnostika armature modifieru, vah, kostí, materiálů a rozměrů; bez renderu.

## Poslední potvrzený krok – Eggman importován
Shot07 - The Alliance.blend uložen; kolekce S07_Eggman, 32 importovaných objektů, mesh Eggman 17461 vrcholů, všechny s kladnou vahou, Armature modifier odkazuje na Reference (83 kostí). Rozměry 2.7172 × 0.7682 × 1.7028, spodní hranice Z=0. Osm materiálů Material__140,141,142,143,147,160,145,146; 13 packed images po append oproti 18 v konverzi. Bez shape keys, mimické kosti obočí, rtů, zubů, kníru a prstů. Další krok: diagnostika materiálových uzlů, textur, hierarchie a orientace kostí, následně test pózy a import Silvera. Zatím žádný render.

## Poslední potvrzený krok – diagnostika materiálů a kostí
Všech 8 materiálů Eggmana má packed difuzní mapu zapojenou do Base Color; 5 speculárních map nezapojeno. Roughness 0.5, Metallic 0 všude. Rig Reference má world scale 0.0254 a transformaci X->X, Y->Z, Z->-Y; pozor, skutečnou orientaci postavy ověřit vizuálně. Kosti prakticky nulové délky; animovat podle vektorů mezi hlavami kloubů. Další krok: nastavit materiály a připojit normal maps cloth, metal, seam; potom ověřit orientaci a pózu. Bez změn scény v diagnostice.

## Poslední potvrzený krok – materiály Eggmana
Osm materiálů přejmenováno S07_Eggman_body/metal/cloth/face/lens_b/lens_g/beard/seam, nastaveny plánované roughness a metallic, normálové mapy metal/cloth/seam strength 0.4, 16 packed images, Shot07 uložen. Uživatel chce vidět Eggmana v Layoutu místo krychle. Další krok skrýt výchozí Cube, vybrat mesh Eggman, nastavit barevný solid viewport a přiblížit postavu. Zatím neprovedeno, žádný render.

## Poslední potvrzený krok – Layout
Eggman vybrán a vycentrován v Layoutu, výchozí Cube skryta ve viewportu a renderu, Solid Texture, overlays vypnuty. Shot07 uložen, render nespuštěn. Následuje screenshot Layoutu pro ověření orientace a textur, potom přirozená póza a import Silvera.

## Poslední potvrzený krok – vizuální kontrola Layoutu
Screenshot potvrzuje viditelného vzpřímeného Eggmana v T-póze, barevné textury, kompletní hlavní části a skrytou výchozí krychli. Materiály ve finálním osvětlení dosud neověřeny. Další krok: test přirozené pózy pomocí světových vektorů mezi klouby, nikoli délky kostí; poté kontrola screenshotu a Silver import.

## Poslední krok – neúspěšná póza Eggmana
Skript aim přepisující pose bone matrix ve světových souřadnicích vykázal alignment 1.0, ale screenshot ukazuje extrémně prodloužené paže. Póza zamítnuta, neanimovat ani nerenderovat. Záloha před skriptem existuje. Další krok reset matrix_basis a test pouze lokálních quaternion rotací, kontrola vzdáleností kloubů a screenshot. Příčina škálování/posunu zatím nepotvrzena.

## Poslední potvrzený krok – opravná póza Eggmana
Lokální quaternion rotace po resetu kostí zachovaly délky kloubových segmentů: obě nadloktí 0.3225, obě předloktí 0.4403, poměry 1.0. Shot07 uložen, bez keyframes/renderu. Čeká se na screenshot pro ověření povrchové deformace; teprve po schválení pózy import Silvera.

## STOP POINT – konec práce 7. 12. 2026, 19:55
**Tento stav má přednost před dřívějšími kroky.** Druhá póza Eggmana vizuálně neúspěšná: screenshot ukazuje dlouhé paže sahající pod chodidla, přestože numerické délky kloubových segmentů zůstaly 0.3225 a 0.4403 (poměr 1.0). Layout nyní šedý Solid, Bearder sidebar otevřen. Projekt Shot07 - The Alliance.blend uložen, bez keyframes/renderu. Předchozí zálohy existují; před první chybnou pózou je záloha se suffixem BeforeScript_1796669456187010000.blend, před druhým pokusem BeforeScript_1796669679487601900.blend. Příčina neověřena: zkontrolovat pomocné kosti UpperArmSub/ForeArmSub/Elbow, jejich hierarchii, deform weights, armature modifier, rest vs pose matrices, parent transforms, constraints/drivers a skutečné evaluated mesh bounds. Zvlášť prověřit, zda rig.matrix_world odpovídá mesh bind prostoru; pouhé směry a délky kloubů nestačí. Nejprve bezpečně obnovit výchozí T-pózu (ověřit screenshot), potom izolovaně testovat jednu malou rotaci a měřit deformaci meshe, nikoli naslepo opakovat celé pózy. Nepřepisovat zdroj Eggman_Converted.blend. Import Silvera až po vyřešení. Uživatel končí, žádný další lokální příkaz ani render nepožadován. Při pokračování ověřit aktivní projekt a stav bridge.

## 8. 12. 2026 – obnovení práce a izolovaný test
Shot07 aktivní, EEVEE Full HD 24 FPS, zatím 250 frames, default Camera, samples 64. Reset pose obnovil bounds X ±1.3586, Y -0.4905..0.2777, Z 0..1.7028. Rig world Rx90° scale .0254, mesh world uniform .0254, rig parent chr_Eggman_HD, mesh parent Reference. Armature vertex groups true, envelopes false, preserve volume false. Levé pomocné kosti váhované, bez constraints, rest scales 1. Test UpperArm_L local Z 10°: max vertex movement .32218, P99 .31352, posed bounds X -1.3586..1.0907, Y/Z beze změny. Reset a save úspěšné. Příčina stále neověřena. Další krok porovnat evaluated vertex positions s rigidní transformací jednotlivých kostí, world joint positions a bind vzdálenosti; neměnit bind matice naslepo.

## 8. 12. – potvrzena nesprávná orientace kloubů
Rig world Rx90° oproti mesh world; hlavy kostí jsou v armature prostoru již Z-up. World Head (0,-1.4813,.0329), weighted centroid (-.0005,-.0428,1.5827); UpperArm_L (.2268,-1.4768,.0547), centroid (.5271,.0535,1.4706). Podobný nesoulad obou paží. Test 10°: 2345 plně ovlivněných vrcholů, rigid transform error max 1e-6, mean zaokrouhleně 0. Deformace kolem chybného pivotu, nikoli prokázaná chyba vah. Rest pose obnovena, bez save/renderu. Další krok: bezpečně srovnat world orientaci rig s mesh při zachování world transformací všech potomků, ověřit rest mesh a skutečné kloubové pozice, izolovaný test pózy. Při neúspěchu rollback. Zdroj zachovat.

## 8. 12. – oprava orientace, první pokus zastaven
Script digest d640a838... selhal na AttributeError: Object nemá parent_recursive, před změnou world orientace rigu. Póza byla resetována, projekt nebyl uložen tímto skriptem. Opravený příkaz používá vlastní depth(o) s průchodem o.parent, zachovává world matice potomků, kontrolu rest mesh max error <0.0001 a výšku hlavy/ramene 1.3–1.7, rollback při chybě. Oprava zatím nepotvrzena; čeká se na script_status. Bez renderu.

## 8. 12. – korekce orientace rigu úspěšná
Opravený skript c52f6607... úspěšný, Shot07 uložen. Rest mesh max change 3.9e-7. World klouby Hips (0,-.0053,.9245), Head (0,.0329,1.4813), UpperArm_L (.2268,.0547,1.4768), ForeArm_L (.5493,.0548,1.4768), Hand_L (.9896,.0548,1.4768), pravá strana zrcadlová, chodidla Z .1912. Záloha BeforeScript_1796753214503123400.blend. Orientace opravena, původní geometrie zachována, bez keyframes/renderu. Další krok: lokální quaternion rotace paží, kontrola délek a evaluated mesh bounds, screenshot. Vizuální deformace po opravě zatím nepotvrzena.

## 8. 12. – přirozená póza po opravě rigu, numericky úspěšná
Script 592ed34e... úspěšný, Shot07 uložen. UpperArm L/R .3225, ForeArm L/R .4403, alignment 1.0. Rest bounds X ±1.358606, posed X -.579760.. .581545; Y -.490492.. .277718 a Z .00001054..1.702844 beze změny. Geometrie nezasahuje pod podlahu. Lokální quaternion rotace po korekci rigu; žádné keyframes/render. Backup BeforeScript_1796753465322443600.blend. Další krok screenshot Layoutu, vizuální kontrola paží a rukou; po schválení import Silvera ze Shot05. Nepovažovat vizuální kvalitu za potvrzenou před screenshotem.

## 8. 12. – Eggmanova póza vizuálně schválena
Screenshot v Layoutu potvrzuje normální proporce paží po opravě orientace rigu. Základní postoj schválen, prsty později mírně pokrčit. Šedý Solid viewport, materiály nebyly tímto screenshotem ověřeny. Další krok: prohlédnout zdroj Silvera (Shot5 - First Look.blend), identifikovat mesh, armaturu, závislosti a materiály pro selektivní append bez starého prostředí, kamery a světel. Bez renderu.

## 8. 12. – identifikace Silvera
Zdroj Shot5 - First Look.blend dostupný, 150 objektů. Kolekce Silver_Imported, Shot05_Environment, S05_Psychokinesis, Collection. Kandidáti Silver_Armature, Silver_Body, Silver_LMouth, Silver_RMouth. Action S05_Silver_First_Look. Odeslán selektivní append těchto čtyř objektů do S07_Silver, odpojení animace a reset pose, kontrola armature modifierů, zachování materiálů a modifierů včetně opravy víček. Výsledek importu dosud nepotvrzen. Dále ověřit závislosti, oči, rozměry a rozmístit postavy. Bez renderu.

## STOP POINT – konec práce 8. 12. 2026
Tento stav má přednost před staršími záznamy. Shot07 - The Alliance.blend uložen. Eggman: orientace rigu opravena, rest mesh zachován (max změna 3.9e-7), základní póza numericky i vizuálně schválena. Silver selektivně importován do S07_Silver ze Shot5 - First Look.blend: Silver_Armature (109 kostí, bez parent), Silver_Body (1.0312 × .6007 × 1.1814), Silver_LMouth a Silver_RMouth (oba .2106 × .1606 × .1128), všechny tři meshe parent Silver_Armature a Armature modifier odkazuje na správný rig. Body zachovává S05_Eyelid_Diagnostic MASK, materiály Material__16 až __27; ústa Material__16. Původní animace odpojena, pose reset, zdroj nezměněn. Script digest f07320b2..., záloha BeforeScript_1796753879641027900.blend. Žádný render. Silver zatím vizuálně neověřen a postavy dosud nerozmístěny; mohou se překrývat. Příště ověřit aktivní projekt a bridge, diagnostikovat world bounds, orientaci a pivoty Silvera vůči meshi (poučení z Eggmana), ověřit oči a textury, rozmístit postavy pomocí jejich kořenových objektů, zobrazit obě v Layoutu. Poté základna, animace, kamera, světla, 120 frames/24 FPS, testy. Uživatel končí, žádný další lokální příkaz. Průběžná dokumentace po každém významném kroku.

## 13. 12. 2026 – Silver diagnostika potvrzena
Shot07 aktivní, 39 objektů, EEVEE Full HD, 24 FPS, zatím 250 frames, default Camera. Silver rig a mesh world shodné, uniform scale .0254, bez rotace. 109 kostí; klouby odpovídají váhovaným oblastem (UpperArm .024, ForeArm .064, Hand .057, Hips .011 rozdíl od centroidu). Body bounds X ±.5156, Y -.2478.. .3528, Z 0..1.1814. Eggman X -.5798.. .5815, Y -.4905.. .2777, Z 0..1.7028. Armature a S05_Eyelid_Diagnostic MASK aktivní viewport/render. Bez změn/renderu. Další krok: posun kořenů postav, mírné natočení k sobě, lokální quaternion póza Silvera, kontrola evaluated bounds a kloubových délek, 120 frames, společný Layout. Vizuální ověření očí a deformací dosud čeká.

## 13. 12. – společné rozmístění potvrzeno
Script aef2404f... úspěšný. Eggman root posun (-.9,.12,0), rotace Z +25°, Silver rig posun (.85,-.05,0), rotace Z -25°. Silver lokální quaternion aim UpperArm L/R (±.55,0,-.83), ForeArm L/R (±.15,-.3,-.94), alignment 1.0, kontrola délek prošla. Eggman bounds X -1.42924..-.29589, Y -.38403.. .42931, Z .0000106..1.70284; Silver X .54552..1.21475, Y -.32352.. .36363, Z .00000015..1.18144. Bez překryvu, podlaha a výšky OK. 120 frames, 24 FPS, frame 1. Shot07 uložen, bez keyframes/renderu. Backup BeforeScript_1797178414321736600.blend. Další krok screenshot společného Layoutu, vizuální kontrola pózy, očí, orientace a materiálů, poté stavba základny.

## 13. 12. – společný Layout vizuálně schválen
Screenshot potvrzuje obě postavy s texturami, Silver otevřené oči, přirozené paže, Eggman správné proporce. Bez zjevných deformací. Zachovat měřítko a odstup, další natočení během animace. Další krok S07_Base: tmavá kovová podlaha, zadní stěna, řídicí konzole, 3 monitory s cyan grafikou, konstrukční sloupy a červené emisní pásy, jednoduchá geometrie bez volumetriky. Odeslán návrh stavby, výsledek zatím nepotvrzen. Poté screenshot a kamera/světla.

## 13. 12. – technologická základna vytvořena
Script c2d34a83... úspěšný, S07_Base 59 objektů, projekt uložen, postavy nezměněny. DeprecationWarning Material.use_nodes pro budoucí Blender 6.0, nikoli chyba 5.3. Backup BeforeScript_1797178851182666500.blend. Bez renderu. Další krok statická filmová kamera a tříbodové osvětlení, EEVEE úsporné nastavení, screenshot z kamery, později test render a animace. Vizuální podoba základny dosud nepotvrzena.

## 13. 12. – kamera a světla vytvořeny
Script 15b511aa... úspěšný, S07_Cinematography 4 objekty (kamera a 3 area světla), kamera S07_FilmCamera 55 mm, pozice (0,-6.2,1.42), target (-.05,.05,.97). Key 380 W, ColdFill 180 W, CyanRim 260 W, fill/rim bez stínů podle skriptu. EEVEE FullHD, 120 frames/24 FPS. Projekt uložen, backup BeforeScript_1797179000952252500.blend. World.use_nodes DeprecationWarning pro Blender 6.0, bez chyby. Bez renderu. Další krok screenshot pohledu z kamery, kontrola kompozice a poté test osvětlení; skutečný vzhled a počet samples ještě ověřit.

## 13. 12. – kompozice kamery schválena pro test
Screenshot Camera Perspective: obě postavy celé v rámu, tři monitory viditelné, základna správně sestavena. Kompozice zatím statická a symetrická, Silver méně výrazný; plán pomalého přiblížení kamery a animace. Materiálový viewport není ověření filmových světel. Odeslán render_start profile preview frame 1, zatím nepotvrzen. Další krok kontrola výsledného snímku, světel a stínů, poté animace a efekty.

## 13. 12. – první preview render dokončen
Bearder render_status complete, profile preview, frame 1, 1/1, elapsed 15.4 s, exit_code 0, running false. Výstup Bearder_renders/Shot07 - The Alliance_preview_4444c91f2697. Vizuální výsledek zatím neposkytnut; rychlost FullHD nelze odvodit. Další krok otevřít PNG a poslat snímek, vyhodnotit světla/stíny a případné úpravy před animací.

## 13. 12. – preview frame 1 vizuálně zkontrolován
960×540 náhled: textury a oči obou postav správné, cyan osvětlení a červený kabát kontrastují, základna čitelná. Slabé kontaktní stíny, tři podobné monitory, zatím bez výrazné záře. Základní osvětlení schváleno, navrženo odlišit prostřední monitor energetickým reaktorem, přidat jemné kontaktní stíny a Fog Glow bez volumetriky. Další krok vizuální doladění, následně animace. Úpravy zatím nepotvrzeny.

## 13. 12. – vizuální doladění provedeno
Script 452bfe7e... úspěšný, S07_VisualDetails 12 objektů reaktorové grafiky prostředního monitoru, původní grafika skryta. Podle skriptu Key size 2.2, fill/rim stíny zapnuty, Fog Glow strength .4 a threshold 1.2 pokud sockety dostupné. Projekt uložen, backup BeforeScript_1797179952593806100.blend. DeprecationWarning Scene.compositing_node_group pro Blender 6.0, bez chyby. Odeslán druhý preview frame 1, dosud nepotvrzen. Ověřit, že nejde o cached předchozí render, vizuálně porovnat stíny a glow, čas vůči 15.4 s. Poté animace postav.

## 13. 12. – druhý preview dokončen, výkonnostní regrese
Preview frame 1 complete, 1/1, exit code 0, 52.1 s, složka Bearder_renders/Shot07 - The Alliance_preview_cdadd3c5c9aa. První preview 15.4 s, nyní 3.38× (+238.3 %). Vizuální výsledek zatím neposkytnut. Pravděpodobné příčiny: zapnuté stíny fill/rim, zvýšené shadow rays/steps, Fog Glow; jednotlivé vlivy zatím neizolovány. Další krok screenshot druhého renderu, zachovat reaktorovou grafiku a podle vzhledu optimalizovat stíny samostatně, případně otestovat compositor. Neextrapolovat preview na FullHD jako potvrzený čas. Poté animace.

## 13. 12. – druhý preview vizuálně zkontrolován
Reaktorová grafika schválena, kontaktní stíny mírně lepší, Fog Glow v aktuálním obrazu sotva patrný. Vizuální přínos neospravedlňuje 52.1 s proti 15.4 s. Odeslán optimalizační skript: Key shadow on size 2.2, ColdFill/CyanRim shadow off, shadow_ray_count 1, shadow_step_count 4, taa_render_samples 16, raytracing off pokud dostupné. Zachovat reaktor a Fog Glow pro psychokinezi. Výsledek skriptu dosud nepotvrzen. Další krok třetí preview frame 1, porovnání času a vzhledu, poté animace. Příčina zpomalení dosud neizolována.

## 13. 12. – optimalizace stínů potvrzena
Script e01a9c4a... úspěšný. ColdFill a CyanRim shadow off, taa_render_samples 16, shadow_ray_count 1, shadow_step_count 4, use_raytracing False, Key shadow on dle skriptu. Reaktor a Fog Glow zachovány. Projekt uložen, backup BeforeScript_1797181810462441000.blend. Vyžádán třetí preview frame 1, výsledek zatím nepotvrzen. Porovnat čas s 15.4 a 52.1 s, vizuálně zkontrolovat, potom animace postav. Bez potvrzeného zrychlení zatím.

## 13. 12. – optimalizovaný preview schválen
Třetí preview frame 1 complete 1/1, 6.2 s, exit code 0, running false, složka preview_51ed966e8e49. Obrázek frame_0001(3) vizuálně schválen: reaktor, materiály a barevnost zachovány, bez zásadního zhoršení proti druhému preview. Úspora času 88.1 % proti 52.1 s, 59.7 % proti 15.4 s. FullHD čas zatím neověřen. Prostředí a světla ponechat. Další krok základní animace lokálními quaterniony (Eggman head turn, Silver pravá ruka, jemný pohyb těla, kamera); mimika a psychokineze samostatně. Kontrola kloubů a bounds před uložením. Žádný render neběží.

## 13. 12. – základní animace vytvořena
Script 7f682937... úspěšný, šest klíčových póz f1/24/48/72/96/120, Eggman Head yaw 0/3/28/30/24/12°, Silver pravá ruka blend 0/0/.12/1/1/.85. Podle skriptu animovány také Spine obou, Silver Head, UpperArm_R a ForeArm_R, kamera push-in .24 jednotky. Projekt uložen na frame 72, backup BeforeScript_1797183319495874800.blend. Bez renderu a psychokinetických efektů. Další krok screenshot frame 72, ověřit směr pohledu, deformace, polohu ruky a kompozici; podle výsledku upravit pózu, mimiku, prsty a přidat psychokinezi. Vizuální ani časová kontrola celé animace dosud neprovedena.

## 13. 12. – kontrola animace frame 72
Screenshot potvrzuje otočení Eggmanovy hlavy k Silverovi a zvednutí Silverovy pravé ruky. Ruka je příliš blízko obličeje; navrženo vysunout ji do prostoru mezi postavami úpravou existujících quaternion keyframes f48/72/96/120, bez nové akce. Solid viewport šedý/kovový, materiály zde neposuzovat. Odeslán návrh korekce paže; výsledek zatím nepotvrzen. Poté screenshot f72, kontrola zápěstí a efekt psychokineze.

## 13. 12. – korekce Silverova gesta potvrzena numericky
Script 82c8c461... úspěšný, upraveny existující quaternion keyframes UpperArm_R/ForeArm_R f48/72/96/120. Hand f72 (.5957,-.0775,.6521), f96 (.5957,-.0795,.6527); head joint distance .2576 v obou. Kontroly délek prošly. Projekt uložen na f72, backup BeforeScript_1797183568967399600.blend. Bez renderu. Další krok screenshot f72, ověřit siluetu paže a prostor nad dlaní, poté psychokinetický efekt navázaný na Hand_R, mimika a testy animace. Vizuální korekce zatím nepotvrzena.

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
