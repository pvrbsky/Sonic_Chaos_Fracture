# Rift Runner — dokumentace a stav rozpracování

> **Rift Runner 1.5.0 – Realistic Worlds (Windows + Android):** [Vizuální aktualizace všech levelů, API a návod](1.5-Realistic-Worlds.md). Záplaty jsou nasazeny; Unity build a vizuální test zatím neověřen.

> **Android 1.4.1 – mobilní hotfix Luminara a automatický PowerShell spouštěč:** [návod a stav testování](1.4.1-Android-AutoUpdate.md). Windows zůstává na 1.4.0; nový Android APK zatím nebyl ověřen na zařízení.

> **Aktualizace 24. 12. 2026:** APK 1.3.1 bylo podle uživatele úspěšně sestaveno. Online obsah 1.4.0 (revize 6) je nasazen a zdrojové záplaty pro Windows a Android jsou dostupné z API. Nové binární buildy 1.4.0 zatím nebyly sestaveny. Podrobný postup, příběh, API, SHA-256 a stav testování: [Rift Runner 1.4 — Story Adventure](1.4-Story-Adventure.md).
>
> Níže je zachován historický stav z 23. 12. 2026 pro diagnostiku.

**Datum předání:** 23. 12. 2026  
**Windows:** 1.3.1 (funkční online obsah podle testu hráče)  
**Android:** 1.3.1 Mobile (zdrojový projekt připraven; APK dosud nesestaveno)  
**Online katalog:** poslední potvrzená revize 5  
**Unity:** 6000.7.1f1 (Unity 6.7 LTS)

Tento dokument zachycuje postup celého samostatného herního projektu Rift Runner a zejména stav, ve kterém bylo dnes přerušeno sestavování Android verze. Nejde o vydání nové verze ani o distribuci herních assetů. Tento repozitář je veřejný; modely, binární buildy, osobní cesty a soukromé podpisové klíče zde nejsou zveřejněny.

## 1. Herní koncept

Původní 3D prototyp byl přepracován na rychlou 2.5D plošinovku v Unity, s originálními fantasy kontinenty, mapou světa a kombinací sběru krystalů, akce, přesných skoků a rozhovorů.

- Hratelné postavy: sedm modelů dodaných uživatelem — Sonic, Shadow, Tails, Knuckles, Metal Sonic, Eggman a Robot. Postavy mají odlišné speciální schopnosti.
- Základní kontinenty/tratě: Aurelia / Prism Coast, Ignifer / Ember Foundry, Astralis / Aurora Observatory, Zephyria / Sky Sanctuary.
- Pět druhů nepřátel: Scout, Hopper, Turret, Armored, Guardian (boss).
- Pohyb, dvojskok, boost, přesný pohyb, běžný útok, dash, výboj a speciální schopnost.
- Zdraví, checkpointy, odrazové můstky, krystaly, zlatá jádra, rekordy, NPC a volby odpovědí. Obvyklý cíl vyžaduje tři jádra; bonusový úkol pět.
- Windows: příběh, závod dvou hráčů, hra na čas, přežití. Druhý hráč může použít telefon jako vzdálený ovladač v místní síti.
- Android: pouze jeden hráč, příběh, hra na čas, přežití. Přímo na displeji jsou dotykové ovládací prvky; vzdálený mobilní ovladač a režim pro dva jsou vynechány.

## 2. Historie vývoje

| Verze | Vývoj |
| --- | --- |
| 0.1 | První Unity prototyp, později import dodaného FBX modelu. |
| 0.2–0.3 | Prism Isles / Prism Coast, další plošinovkové prostředí. |
| 0.4 | World Tour, výběr tratí a postav, rozšíření herního konceptu. |
| 0.5–0.5.3 | Fantasy World, hotfixy vstupu a skriptů, oprava orientace Knucklese, kompletní projekt, ukončovací tlačítko. Lokální mobilní ovladač zprovozněn po řešení sítě. |
| 1.0 | Fantasy Worlds: čtyři základní světy, herní módy a schopnosti. |
| 1.1 | Online Content: stahovatelná data a cache katalogu přes API. |
| 1.2 | Community Studio, publikování vlastních levelů. |
| 1.3 | Studio přímo v herní aplikaci, vlastní objekty, pozadí a JSON datový editor; komunitní API. |
| 1.3.1 | Windows updater s RSA ověřováním; obsahové aktualizace bez nového EXE. Samostatný port pro Android. |

Historické potíže s Windows: chybějící verze Editoru, neúspěšné propojení Unity project ID, použití syntaxe CMD v PowerShellu, chyby kompilace RunnerInput a nekompletní partial class, orientace modelu, nedostupný server mobilního ovladače na telefonu při profilu Wi-Fi Public, neúplný Windows build (MonoBleedingEdge / složka _Data), změna pracovního adresáře Editoru a chybějící modul JSON. Ne všechny historické opravy byly samostatně regresně otestovány. U kompletního Windows buildu je nutné zachovat EXE i všechny doprovodné soubory v jedné složce.

## 3. Architektura a aktualizace

Cloudflare Worker zajišťuje API katalogu, komunitní publikování a metadata aktualizací. D1 ukládá komunitní levely. Hra získává katalog při startu a může jej ručně obnovit; Android má navíc pravidelnou kontrolu na mapě každé dvě minuty. Stažený katalog je uložen do Application.persistentDataPath/OnlineContent/catalog.json. Při neúspěchu se ponechává poslední validní kopie.

Důležité cesty API (základní URL je v ApiOrigin v souboru RiftRunnerOnline.cs):

- GET /api/v1/health
- GET /api/v1/catalog.json — revize katalogu, levely, případné metadata vydání.
- GET /api/v1/update.json — metadata binárního vydání a zdrojové záplaty.
- GET /api/v1/project-patch.json a /api/v1/project-patch/1.3.1.zip — zdrojový patch pro Windows Unity projekt.
- GET/POST/DELETE /api/v1/community — komunitní katalog a publikace/odstranění vlastního levelu.
- GET /api/v1/background/{sha256}.jpg — schválené pozadí.

Online obsah je deklarativní JSON; nespouští cizí C# kód. Katalog validuje rozsahy, ID, počet objektů a dosažitelnost startu a cíle na terénu. Level používá terrain (body x,y), gems, cores (přesně pět), checkpoints, pads, enemies (kind 0–4), props (tvar, barva, dekorace nebo pevná plošina), finishX, finishY, theme (0–3). Studio umožňuje úpravu mapy, uložení konceptu, import/export JSON, publikování a výběr pozadí.

### Poslední obsahové aktualizace

- Luminara — první online svět.
- Revize 4: přidán online svět Velaris s devíti ostrovy, pěti jádry a strážcem.
- Revize 5: v Luminaře vznikla volitelná bonusová trasa: třetí ostrov, nový odrazový můstek na x=46 m, šest fialových plošin a 18 krystalů. Hráč si zprvu spletl první základní trať Prism Coast s prvním online světem; bonus je pouze v Luminara. Nasazení obou změn bylo potvrzeno na serveru. Hráč potvrdil, že nový svět vidí; průchod bonusovou trasou nebyl potvrzen.
- Základní čtyři tratě jsou zatím pevně v C#; jejich změna vyžaduje nový build. Verze EXE proto zůstala 1.3.1, ačkoliv se revize obsahu změnila.

### Celá aplikace

Windows updater je připraven v RiftRunnerAutoUpdate.cs a Tools/Initialize-UpdateTrust.ps1, Tools/New-SignedRelease.ps1. Soukromý RSA klíč byl vytvořen lokálně, veřejný klíč slouží k ověření podpisu vydání. Soukromý klíč se nesmí sdílet ani commitovat. R2 nebylo aktivováno a binární release nebyl publikován podle přání uživatele. Automatická instalace nového EXE nebyla ověřena end-to-end. Android samočinně stahuje herní obsah, ale Windows updater se na Androidu nepoužívá; nový APK se instaluje zvlášť.

## 4. Zdrojové projekty a důležité soubory

Aktuální soukromé archivy jsou uložené v ChatGPT Library:
- RiftRunner_1.1_Online_Content.zip — základ Windows projektu.
- RiftRunner_1.3_Studio_Source_Patch.zip — in-app editor.
- RiftRunner_1.3.1_AutoUpdater_Source_Patch.zip — aktualizační systém.
- RiftRunner_Android_1.3.1_Unity_Project.zip — kompletní samostatný Unity projekt Androidu (nikoli APK).
- RiftRunner_Luminara_bonusova_trasa.mp4 — animovaný návod, nikoli záznam gameplaye.

Klíčové soubory Unity:
- Assets/Scripts/RiftRunnerGame.cs — jádro hry, procedurální levely a HUD.
- RiftRunnerWorld.cs — mapa, výběr režimu a postav, dialogy, Windows závod.
- RiftRunnerModes.cs, RiftRunnerAbilities.cs — režimy a speciální schopnosti.
- RunnerInput.cs, RunnerMotor.cs, RunnerCamera.cs — vstup, pohyb, kamera.
- RiftRunnerOnline.cs, RiftRunnerStudio.cs, RiftRunnerAutoUpdate.cs — online obsah, editor, updater.
- PhonePadServer.cs — vzdálený vstup pouze Windows.
- Assets/Resources/RiftRunner/ — soukromé modely, textury a pozadí.
- Assets/Scenes/AsterBasin.unity — hlavní scéna.
- Assets/Editor/RiftRunnerAndroidBuild.cs — menu Rift Runner > Build Android APK.
- MobileControls.cs — multitouch, bezpečná oblast displeje, mobilní HUD.
- MobileStudioKeyboard.cs — klávesnice telefonu pro textové vstupy editoru.
- MobileImagePicker.cs — výběr obrázku přes nativního Android providera.
- Assets/Plugins/Android/RiftRunnerPicker.androidlib — Java plugin s ImagePickerActivity, manifestem a build.gradle.

## 5. Android: sestavení a současný stav

Unity Hub: u verze 6000.7.1f1 nainstalovány Android Build Support, Android SDK & NDK Tools, OpenJDK. Android build je ARM64, IL2CPP, min SDK 26, cílové SDK Auto, internet permission, orientace na šířku, lokální debug podpis pro osobní test. ID aplikace = cz.riftrunner.mobile. Cílový soubor: Builds/Android/RiftRunner-Mobile.apk.

Zdroj je na Windows v `C:\Games\RiftRunner_Android_1.3.1`. Původní stažená složka zůstala zachována. Unity se spouští pomocí Start-Android.bat. Build byl spuštěn přes **Rift Runner > Build Android APK**. C# kompilace a Java compile task běžely; finální APK dosud nevzniklo.

### Chyba A — neplatná cesta projektu (vyřešeno přesunem)

```text
UnityException: Invalid project path
Project path contains non-ASCII characters at position 10,
Android Tools don't work properly with non-ASCII paths.
```

Důvod: uživatelský profil Windows obsahoval diakritiku. Projekt zkopírován mimo Downloads do C:\Games\RiftRunner_Android_1.3.1. Tím tato kontrola prošla.

### Chyba B — Gradle/Prefab CMake (obcházena přesměrováním cache)

```text
Execution failed for task ':unityLibrary:configureCMakeRelWithDebInfo[arm64-v8a]'.
[CXX1429] error when building with cmake ... C++ build system [prefab] failed
Error: Could not find or load main class com.google.prefab.cli.AppKt
Caused by: java.lang.ClassNotFoundException: com.google.prefab.cli.AppKt
```

V logu měla cesta do původního .gradle adresáře poškozený znak uživatelského jména. Navržené a použité přesměrování procesu (spustit v PowerShellu po uzavření Unity):

```powershell
New-Item -ItemType Directory -Force "C:\Games\GradleCache"
New-Item -ItemType Directory -Force "C:\Games\Temp"
$env:GRADLE_USER_HOME = "C:\Games\GradleCache"
$env:TEMP = "C:\Games\Temp"
$env:TMP = "C:\Games\Temp"
Set-Location "C:\Games\RiftRunner_Android_1.3.1"
.\Start-Android.bat
```

Poslední log skutečně potvrzuje GRADLE_USER_HOME = C:\Games\GradleCache. Build se následně zastavil na jiné chybě manifestu. Úplné vyřešení CMake se zatím neprokázalo finálním buildem.

### Chyba C — aktuální blokátor: duplicitní namespace Android knihovny

Poslední přiložený log (23. 12. 2026), hlavní chyba:

```text
> Task :launcher:processReleaseMainManifest FAILED

Namespace 'cz.riftrunner.mobile' is used in multiple modules
and/or libraries: AndroidManifest.xml,
:unityLibrary:RiftRunnerPicker.androidlib.
Please ensure that all modules and libraries have a unique namespace.
Validation failed, exiting

Execution failed for task ':launcher:processReleaseMainManifest'.
> Manifest merger failed with multiple errors, see logs

BUILD FAILED in 1m 1s
Exception: Android build failed: Failed
```

Zkontrolováno ve zdrojovém projektu: Android build nastavuje application ID cz.riftrunner.mobile a Android library plugin má stejný Gradle namespace. Příčinou je tedy duplicitní namespace v generované konfiguraci modulu launcher a modulu RiftRunnerPicker.androidlib.

**Příští krok – návrh opravy, dosud NEAPLIKOVÁNO ani NEOTESTOVÁNO:**

V trvalém zdrojovém souboru:

```text
Assets/Plugins/Android/RiftRunnerPicker.androidlib/build.gradle
```

změnit pouze namespace knihovny z:

```gradle
namespace "cz.riftrunner.mobile"
```

na jedinečný:

```gradle
namespace "cz.riftrunner.mobile.picker"
```

Application ID hry ponechat cz.riftrunner.mobile. Java třídu ImagePickerActivity a její plně kvalifikované jméno cz.riftrunner.mobile.ImagePickerActivity v manifestu a C# zatím ponechat; Gradle namespace je samostatný od Java package a plugin nepoužívá vlastní R. Pokud se Java package přejmenuje později, je nutné synchronně změnit soubor Java, manifest i JNI volání. Neupravovat ručně Gradle soubory v Library/Bee, jsou generované. Po změně znovu sestavit; pokud je použit zastaralý Gradle export, až po zavření Unity lze přegenerovat pouze cache Android buildu, nikoli Assets.

Referenční dokumentace: https://developer.android.com/studio/build/configure-app-module#set-namespace

### Vedlejší varování

- CS0162: unreachable code u podmíněných Android/Windows větví. CS0414: nepoužitá proměnná autoAttempt na Androidu. Nejsou zobrazená jako chyby kompilace.
- Android Gradle plugin upozorňuje na zastaralé android.builtInKotlin a android.enableJetifier a zastaralé Gradle funkce.
- SDK package.xml hlásí „Probably the SDK is read-only“ v Program Files (build-tools 36.0.0, platform-tools, android-34/36). Zatím neřešit plošným zvyšováním oprávnění; poslední rozhodující chyba je namespace.
- Dříve se objevila PSSecurityException při Initialize-UpdateTrust.ps1: vyřešena dočasnou ExecutionPolicy RemoteSigned na úrovni procesu a odblokováním konkrétního známého skriptu.

## 6. Checklist pro další sezení

- [ ] Opravit konflikt namespace ve zdrojovém Android pluginu.
- [ ] Otevřít Unity s ASCII cestou projektu a Gradle cache.
- [ ] Sestavit APK, ověřit, že soubor vznikl a je instalovatelný na ARM64 Android.
- [ ] Otestovat spuštění, orientaci displeje a dotykový pohyb s více prsty (běh + skok, boost + skok).
- [ ] Otestovat všechny postavy, čtyři základní světy, příběh, čas, přežití, souboj, checkpoint a NPC.
- [ ] Zkontrolovat, že režim pro dva a Wi-Fi server nejsou na Androidu dostupné.
- [ ] Ověřit načtení online katalogu, Luminara a Velaris, offline cache, aktualizaci revize a bonusovou trasu.
- [ ] Otestovat in-app Studio, dotyková pole, výběr JPG/PNG (max. 8 MB a 4096 px na stranu), publikaci vlastního levelu a odstranění.
- [ ] Později řešit Android APK updater, soukromé úložiště vydání a vzdálenou konfiguraci základních tratí; zatím není požadováno veřejné šíření buildu.
- [ ] Zálohovat pouze vlastní zdrojový projekt a klíče bezpečně lokálně, nepřidávat soukromé assety ani klíče do veřejného repozitáře.

**Předání:** Vývoj dnes pozastaven na přání uživatele. Poslední blokátor je dobře lokalizován, ale oprava a výsledný APK zatím nejsou ověřeny.
