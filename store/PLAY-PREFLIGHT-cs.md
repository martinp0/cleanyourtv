# Předběžná kontrola před nahráním na Google Play

Tento seznam je pro Martina, než schválí nahrání. Nic z tohoto souboru se samo nenahrává.
Nahrává se jen sestavení `play` launcheru `com.gathin.tvhome` (Android TV). Galaxy Store se vynechává.

Sestavení: v `launcher/` spusťte `./gradlew bundlePlay`. Výstup je `app/build/outputs/bundle/play/app-play.aab`.
Podpis v repozitáři je jen ladicí klíč, aby šla místní instalace. Nahrávací klíč sem nepatří.

## Už hotovo v repozitáři

- [x] Sestavení `play` je jen pro Android TV (`leanback` povinné, dotyková obrazovka ne).
- [x] Sloučený manifest `play` nemá `InputKeyService`, `HomeKeyService` ani `WRITE_SECURE_SETTINGS`.
- [x] Banner v APK je 320×180 a je uvedený jako `android:banner`.
- [x] `targetSdk` 34 splňuje pravidlo Play pro Android TV.
- [x] Koncepty záznamu, Data safety a hodnocení obsahu jsou v `store/`.
- [x] Zásady ochrany soukromí k vystavení: [privacy-policy-en.html](privacy-policy-en.html) a [privacy-policy-cs.html](privacy-policy-cs.html).

## Zbývá před schválením nahrání

1. [ ] **Vystavit zásady.** Nahrajte anglické HTML na stabilní veřejnou HTTPS adresu. V HTML doplňte e-mail vydavatele, pokud ho Play Console bude chtít — v repozitáři žádný není, nevymýšlejte ho. Tuto URL vložte do Play Console. Nepoužívejte zásady telefonní aplikace na `https://cleanyour.tv/app/android/privacy`.
2. [ ] **Nahrávací klíč.** AAB podepište místně nahrávacím klíčem. Klíč, hesla ani keystore necommitujte.
3. [ ] **Play Console.** Založte aplikaci jen pro Android TV. Žádný telefon, žádný tablet, žádné tvrzení o debloatu nebo ADB. Texty: [listing-en.md](listing-en.md), [listing-cs.md](listing-cs.md). Jméno vývojáře srovnejte s „Martin Pohl“, nebo upravte zásady.
4. [ ] **Grafika v konzoli.** TV banner 1280×720 a snímky z televize (typicky 1920×1080). Banner v APK název aplikace jako text nemá; pokud recenze chce jméno na banneru, připravte ho až po zkoušce na skutečné TV.
5. [ ] **Formuláře.** Data safety podle [data-safety.md](data-safety.md) (nic se neshromažďuje). Hodnocení podle [content-rating.md](content-rating.md). Reklamy: ne. Designed for Families: ne. Deklarace přístupnosti: ne, u sestavení `play`.
6. [ ] **Zkouška na skutečné Android TV.** Emulátor nestačí. Ověřte instalaci `play`, otázku k názvu Wi-Fi (Souhlasím i Teď ne), Home, D-pad ze všech okrajů, návrat na původní plochu. Sestavení `play` nemá pomocníky tlačítek ovladače.
7. [ ] **compileSdk.** Nechte `compileSdk` 34 a `targetSdk` 34. Zvýšení `compileSdk` na 35 se v tomto prostředí sestavilo, ale Android Gradle Plugin 8.5.2 je ověřený jen do API 34 a CI instaluje platformu 34. Workflow v `.github/workflows/` se v běžném PR nemění.
8. [ ] **Galaxy Store.** Nenahrávat.

Až budou body 1–6 hotové, teprve potom nahrání schvalujte. Tento draft PR nic nenahrává a nic neslučuje.
