# Rift Runner Android 1.6.0 — Module-ready APK (lokální sestavení)

**30. 12. 2026.** Po upřesnění zadání pouze příprava a sestavení Android APK; žádné publikování nových funkcí ani aktualizace Windows.

## Implementace v klientovi

`Assets/Scripts/RiftRunnerModules.cs` přidává sandboxovaný interpret budoucích datových herních pravidel. Klient při spuštění kontroluje `/api/v1/gameplay-modules.json`, validuje omezené JSON schéma, uloží novější revizi atomicky do `Application.persistentDataPath/OnlineContent/gameplay-modules.json` a při offline režimu použije uloženou kopii. Nové moduly se aktivují při zahájení dalšího pokusu, nikoli uprostřed rozehrané tratě.

Podporované události: start, gem, core, checkpoint, enemy, fall, finish, second, damage, pad.
Akce: energy, heal, shield, bounce, points, notify. Pravidla mají omezení počtu opakování, podmínky, rozsah světa a režimu. Povolují pouze příběh a přežití (ne závod ani režim na čas). Žádné libovolné stahované C#, DLL, příkazy ani změna podepsaného APK na disku. Budoucí pravidla v podporovaných mezích budou přidávat nové mechaniky bez nového APK; zcela nové nativní instrukce mimo interpret by vyžadovaly build.

Na žádost uživatele **nebyly nasazeny žádné moduly**. Předchozí krátké testovací nasazení 1.6 bylo vráceno; Worker `739c32bad932494784c2b7bfcbdf7078` opět nabízí Windows 1.5.1 a Android 1.5.0, děj a data levelů jsou zachovány. Revize katalogu zůstává monotónní, aby klienti neodmítli starší revizi. Endpoint modulů nyní není publikován; klient pokračuje bez modulů, pokud nemá uložená data.

## APK

Unity 6000.7.1f1, stejné application ID `cz.riftrunner.mobile`, versionName 1.6.0, versionCode 160, ARM64. Zachována grafika a všechny starší funkce včetně opravy BoxCollider na Androidu. Lokální skript `Build-RiftRunner-Android-1.6.0.ps1` byl předán uživateli; obsahuje zdrojovou záplatu (SHA-256 `747e8ece0afc537f66b17206f7c60278fe1c8bfeed1cd6a365755e7efbc5b164`) a sestavuje izolovanou kopii z posledního Android projektu, bez změny API či aktivní instalace.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "$HOME\Downloads\Build-RiftRunner-Android-1.6.0.ps1"
```

Výsledná cesta: `C:\Games\RiftRunner-Android-ModuleBuild\v1.6.0-...\RiftRunner-Android-1.6.0.apk`.

**Stav:** zdrojový ZIP a vložený hash zkontrolovány; sestavení APK v této relaci nebylo možné (Unity je instalováno na uživatelově Windows PC, nikoli v pracovním prostředí). Je třeba spustit lokální skript a následně potvrdit build a test na telefonu. Žádné modely ani APK se nezveřejňují.
