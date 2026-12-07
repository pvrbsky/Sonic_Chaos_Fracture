# Výrobní workflow

Blender 5.3, Bearder Studio (lokální řízení, ruční schvalování Python skriptů), EEVEE pro dostupný hardware. Standard traileru: Full HD 1920 × 1080, 24 FPS, PNG sekvence, MP4. Přenosný Blender 4.5 pouze pro převod Collada. Pracovní soubory a modely zůstávají lokální.

## Kontrola
Zálohy před zásahy; samostatný projekt pro každý shot; testovací snímky; uživatelská vizuální kontrola; kompletní render; ověření počtu snímků a MP4. Po ověření videa lze redundantní PNG přesunout do koše.

## Postprodukce (plán)
Po dokončení všech záběrů přidat individuální zvukové efekty, zachovat existující dialogy, doplnit hudbu, sjednotit hlasitost a spojit videa pomocí Pythonu a FFmpeg. Původní videa nepřepisovat. Výsledný soubor `SONIC_CHAOS_FRACTURE_OFFICIAL_TRAILER.mp4`.

## Výkonnostní profil Fast (ověřeno na Shot 06)
EEVEE: 16 renderovacích vzorků, 16 volumetrických vzorků, dlaždice 16 px, Full HD. Testovat vždy na samostatné kopii a porovnat stejný snímek. Shot 06: 120 snímků za 3195,6 s; průměr 26,63 s. Nižší počet vzorků může způsobit časové blikání; profil není automaticky vhodný pro každou scénu.
