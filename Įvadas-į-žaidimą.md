# Įvadas į žaidimą ir Vartotojo Sąsają (UI)

Sėkmingas žaidimo dizainas prasideda nuo intuityvios vartotojo patirties (UX). Šiame puslapyje detaliai aprašoma, kaip žaidėjas sąveikauja su žaidimo sistemomis per pagrindinį meniu ir žaidimo stalo interfeisą.

---

## 1. Pagrindinis Meniu (Main Menu Navigation)

Pagrindinis meniu yra žaidėjo vartai į žaidimą. Jis sukurtas išlaikant vientisą, tamsią ir atmosferinę (Noir/Casino) stilistiką, atsisakant bet kokių standartinių Unity UI elementų.

*[ĮKELTI NUOTRAUKĄ: Didelė ir ryški pagrindinio meniu nuotrauka su START, RULES, SETTINGS mygtukais. Pageidautina su pilnu ekranu]*

* **START:** Mygtukas, kuris aktyvuoja scenos keitimo logiką. Prieš užkraunant žaidimo stalą, sistema fone inicijuoja `RunManager` komponentą, nustato pradines žaidėjo gyvybes (3) ir pradinį biudžetą.
* **RULES (Taisyklės):** Atidaro iššokantį informacinį skydelį (Popup), kuriame naujokams detaliai, pasitelkiant ikonas, paaiškinamos kortų vertės, galimų veiksmų (Hit/Stand) prasmės bei parduotuvės pagrindai. Šis langas turi atskirą slankiojimo (Scroll) funkcionalumą ilgam tekstui.
* **SETTINGS (Nustatymai):** Iškviečia garso ir žaidimo patirties konfigūracijos langą.
* **EXIT (Išeiti):** Saugiai užbaigia aplikacijos darbą. Standalone versijoje tai išjungia žaidimą, o Unity Editor aplinkoje – sustabdo testavimo režimą.

---

## 2. Nustatymų Langas (Options Menu)

Žaidimo garso sistema yra lanksti ir valdoma per globalų `AudioManager` skriptą, kuriam informaciją perduoda šis nustatymų meniu.

*[ĮKELTI NUOTRAUKĄ: Nustatymų (Settings) meniu nuotrauka su aiškiai matomais garso slankikliais]*

**Prieinami nustatymai:**
* **Music Volume (Muzikos garsumas):** Interaktyvus slankiklis (Slider), leidžiantis reguliuoti foninės muzikos stiprumą nuo 0% iki 100%. Pakeitimai girdimi realiu laiku, leidžiant žaidėjui rasti idealų balansą.
* **SFX Volume (Efektų garsumas):** Atskiras slankiklis, skirtas reguliuoti interakcijų garsus (kortų dalinimo šlamštimą, žetonų kritimo garsą, mygtukų paspaudimus bei galių aktyvavimo efektus).
* **Išsaugojimo logika (Persistence):** Paspaudus "Return" arba uždarius langą, visos slankiklių reikšmės yra automatiškai įrašomos į įrenginio atmintį naudojant `PlayerPrefs`. Žaidėjui iš naujo paleidus aplikaciją, šie nustatymai nuskaitomi ir pritaikomi dar prieš užkraunant pagrindinį ekraną.

---

## 3. Žaidimo Sąsajos Anatomija (Game UI)

Prasidėjus žaidimo sesijai, didžiausias dėmesys buvo skirtas tam, kad ekranas nebūtų perkrautas, tačiau žaidėjas vienu žvilgsniu gautų visą kritinę informaciją.

*[ĮKELTI NUOTRAUKĄ: Aukštos raiškos žaidimo stalas (Gameplay) su aiškiai matomais žetonais, žaidėjo ir dylerio kortomis, gyvybėmis ir inventoriumi]*

Sąsaja suskirstyta į keturias strategines zonas:

### 3.1 Viršutinė zona: Būsena ir Informacija
* **Gyvybių Indikatorius (Hit Points):** Kairiajame viršutiniame kampe atvaizduojamos širdelės. Tai pagrindinis išgyvenimo rodiklis. Praradus raundą, viena širdelė dramatiškai dingsta, o ekranas pateikia vizualinį (raudono blykstelėjimo) ir garsinį grįžtamąjį ryšį apie patirtą žalą.
* **Informaciniai Pranešimai (Notifications):** Ekrano centre esantis nematomas tekstinis laukas, kuris aktyvuojasi tik svarbių įvykių metu (pvz., pranešant apie nepakankamą biudžetą parduotuvėje arba indikuojant „Bust!“ būseną viršijus 21 tašką).

### 3.2 Centrinė zona: Žaidimo Laukas
* Čia matomos interaktyvios kortų zonos. Dylerio kortos atvaizduojamos viršuje (viena korta visada užversta iki žaidėjo ėjimo pabaigos), o žaidėjo kortos – arčiau ekrano apačios. Taškų sumos nuolat skaičiuojamos fone ir atvaizduojamos mažuose UI rėmeliuose šalia kortų.

### 3.3 Apatinė zona: Ekonomika ir Veiksmai
* **Biudžeto Ekranas (Bankroll):** Aiškiai matomas turimų pinigų skaitiklis, atnaujinamas su dinaminėmis animacijomis (pvz., skaičiai greitai kyla laimėjus).
* **Statymų Valdymas:** Žaidėjas turi net tris būdus atlikti statymą:
    1. Spaudinėti pavienius, skirtingų verčių žetonus tikslioms sumoms.
    2. Naudoti naujai integruotą **Slider (Slankiklį)**, kuris leidžia greitai pasirinkti didelę sumą be daugkartinio spaudinėjimo. Slankiklio maksimumas automatiškai prisitaiko prie esamo žaidėjo biudžeto.
    3. Naudoti **Max Bet** (visų pinigų statymas) ir **Clear Bet** (statymo atšaukimas) greituosius mygtukus.
* **Veiksmų Mygtukai:** *Hit, Stand, Double, Split*. Šie mygtukai atsiranda/tampa aktyvūs tik tada, kai baigiasi statymų fazė ir prasideda kortų traukimas.

### 3.4 Inventorius (Power-up Slots)
* Ekrano pačioje apačioje arba šone yra dedikuoti 4 langeliai (Slots). Tai vizualus žaidėjo resursų krepšelis. Nusipirkus kortą parduotuvėje, ji atsiranda čia. Žaidėjas bet kuriuo metu gali paspausti ant šių langelių ir pritaikyti galią esamai situacijai (pvz., panaudoti skydą prieš rizikingą traukimą).