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
