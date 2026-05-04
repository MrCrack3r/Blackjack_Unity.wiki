### 1 Testas: Kortos pirkimas turint pakankamai biudžeto
*Testas tikrina, ar žaidėjas gali sėkmingai nusipirkti kortą (PowerUp) turint pakankamai žaidimo pinigų.*

| Žingsnis | Aprašymas | Tikėtinas rezultatas | Faktinis rezultatas / Statusas |
| :--- | :--- | :--- | :--- |
| **1** | Įjungiamas parduotuvės („SHOP“) langas po baigto raundo. | Parduotuvė užsikrauna, ekrane rodomas teisingas žaidėjo turimas biudžetas (pvz., $210). | Parduotuvė užsikrovė, biudžetas rodomas teisingai, sugeneruotos 4 kortos. (Išlaikyta) |
| **2** | Paspaudžiamas mygtukas „Buy“ po korta (pvz., „Extra life“ už $150), kurios kaina yra mažesnė arba lygi turimam biudžetui ($210). | Korta perkama. Žaidėjo biudžetas ekrane iškart sumažėja kortos kainos suma (lieka $60). Korta dingsta iš parduotuvės arba tampa neaktyvi. | Korta nupirkta, pinigai tiksliai nuskaičiuoti (liko $60), prekė dingo iš pasirinkimų. (Išlaikyta) |
| **3** | Paspaudžiamas mygtukas „Continue The Game?“. | Įjungiamas pagrindinis žaidimo stalas. | Scena užsikrovė be klaidų. (Išlaikyta) |
| **4** | Žaidimo scenoje patikrinamas gyvybių / inventoriaus skaičius. | Nupirktas „Extra life“ (ar kita korta) sėkmingai atvaizduojamas žaidėjo inventoriuje arba prie gyvybių. | Gyvybių kiekis padidėjo, pinigų likutis atitinka parduotuvės duomenis. (Išlaikyta) |

<br>

### 2 Testas: Bandymas pirkti kortą neturint pakankamai pinigų
*Testas tikrina, ar žaidimas neleidžia nusipirkti prekės, kai žaidėjas neturi pakankamai biudžeto.*

| Žingsnis | Aprašymas | Tikėtinas rezultatas | Faktinis rezultatas / Statusas |
| :--- | :--- | :--- | :--- |
| **1** | Įjungiamas parduotuvės („SHOP“) langas turint mažai pinigų (pvz., rodomas biudžetas $100). | Parduotuvė užsikrauna, ekrane rodomas $100 biudžetas. | Parduotuvė užsikrovė, biudžetas $100 rodomas teisingai. (Išlaikyta) |
| **2** | Paspaudžiamas „Buy“ mygtukas po korta, kurios kaina yra didesnė nei žaidėjo turimas biudžetas (pvz., bandoma pirkti „Dice“ už $200 turint $100). | Žaidimas neleidžia nupirkti kortos. Biudžetas nesumažėja (lieka $100), korta lieka parduotuvėje prieinama. | Pirkimas neįvyko, pinigų balansas nepasikeitė. (Išlaikyta) |
| **3** | Stebimas vartotojo sąsajos (UI) atsakas į nepavykusį pirkimą. | Ekrane parodomas pranešimas, informuojantis, kad nepakanka pinigų operacijai atlikti. | Ekrane atsirado pranešimas apie lėšų trūkumą. (Išlaikyta) |

<br>

### 3 Testas: Parduotuvės kainų infliacijos (kainų kilimo) veikimas
*Testas tikrina, ar teisingai veikia parduotuvės kainų infliacija (brangimas) vėlesniuose raunduose.*

| Žingsnis | Aprašymas | Tikėtinas rezultatas | Faktinis rezultatas / Statusas |
| :--- | :--- | :--- | :--- |
| **1** | Praeinamas 1-as raundas ir užeinama į parduotuvę. Įsimenamos kortų bazinės kainos (pvz., kortos kainuoja $200). | Parduotuvėje kortos kainuoja savo standartinę (bazinę) kainą. | Užfiksuotos bazinės kainos ($200/$150). (Išlaikyta) |
| **2** | Žaidžiama toliau, pasiekiamas 3-ias (arba vėlesnis) raundas ir vėl užeinama į parduotuvę. | Parduotuvė sėkmingai užsikrauna. | Parduotuvė sėkmingai atidaryta 3-iame raunde. (Išlaikyta) |
| **3** | Patikrinamos sugeneruotų kortų ir gyvybių („Extra life“) kainos. | Kortų kainos yra pastebimai didesnės nei 1-ame raunde, nes pritaikytas numatytas kainų augimo daugiklis (kainos didesnės nei $200). | Kortų kainos padidėjusios (pvz., kainuoja $280), matematikos logika veikia. (Išlaikyta) |

<br>

### 4 Testas: Pagrindinio meniu (Main Menu) testavimas
*Testas tikrina, ar teisingai veikia pagrindinio meniu UI elementai ir žaidimo paleidimo sekos.*

| Žingsnis | Aprašymas | Tikėtinas rezultatas | Faktinis rezultatas / Statusas |
| :--- | :--- | :--- | :--- |
| **1** | Žaidimo aplikacija paleidžiama iš naujo, sulaukiama, kol užsikraus `Main_menu_scene` ekranas. | Meniu užsikrauna sėkmingai. Visi UI elementai (logotipas, veikėjas, 6 mygtukai) matomi teisingose pozicijose ir yra interaktyvūs (reaguoja į pelės užvedimą). | Visi UI elementai užsikrovė ir reaguoja į pelę. (Išlaikyta) |
| **2** | Paspaudžiamas mygtukas **„RULES“** ir po to žalias mygtukas **„Learn about powerups!“**. | Atsidaro atitinkami informaciniai langai. Tekstas juose yra įskaitomas, slankiojimo (Scroll) funkcija veikia sklandžiai. Langus galima uždaryti. | Informaciniai langai atsidarė, tekstas įskaitomas, uždarymo mygtukai veikia. (Išlaikyta) |
| **3** | Paspaudžiamas mygtukas **„SETTINGS“**. Nustatymų lange pajudinami garso slankikliai ir langas uždaromas. | Atsidaro nustatymų langas. Judinant slankiklius keičiasi žaidimo garsumas. Uždarius langą, nustatymai išlieka. | Nustatymų langas atsidaro, garsas keičiasi realiu laiku, langas sėkmingai užsidaro. (Išlaikyta) |
| **4** | Meniu ekrane paspaudžiamas mygtukas **„START“**. | Sistema inicijuoja naują žaidimą (Run). Scena pasikeičia į `Blackjack_table_scene`. Žaidėjui sugeneruojama ir inventoriuje parodoma 1 atsitiktinė pradinė korta. | Scena sėkmingai užsikrovė, inventoriuje atsirado 1 atsitiktinė korta. (Išlaikyta) |
| **5** | Grįžtama atgal į `Main_menu_scene` ir paspaudžiamas mygtukas **„EXIT“**. | Žaidimo aplikacija sėkmingai ir be klaidų užsidaro. | Aplikacija sėkmingai išsijungė. (Išlaikyta) |

<br>

### 5 Testas: Žaidimo mechanikos testavimas (Hit, Stand, Double, Split)
*Testas tikrina, ar pagrindinės Blackjack žaidimo taisyklės ir mygtukai veikia pagal numatytą logiką.*

| Žingsnis | Aprašymas | Tikėtinas rezultatas | Faktinis rezultatas / Statusas |
| :--- | :--- | :--- | :--- |
| **1** | Žaidėjo ėjimo metu paspaudžiamas mygtukas **„Hit“**. | Žaidėjas gauna vieną papildomą kortą, turimų taškų suma (Score) atsinaujina ekrane. | Korta sėkmingai pridedama, taškai persiskaičiuoja. (Išlaikyta) |
| **2** | Naudojamas **„Hit“** ir surenkama daugiau nei 21 taškas (Bust). | Žaidėjas pralaimi raundą (Bust). Jei tai buvo „Split“ ranka, pereinama prie kitos rankos. | Sistema teisingai užfiksuoja „Bust“ ir baigia ėjimą. (Išlaikyta) |
| **3** | Naudojamas **„Hit“** ir surenkama lygiai 21 taškas. | Žaidėjo ėjimas automatiškai užbaigiamas ir pereinama į Dalintojo ėjimą (DealerTurn). | Ėjimas automatiškai perduodamas dalintojui. (Išlaikyta) |
| **4** | Žaidėjo ėjimo metu paspaudžiamas mygtukas **„Stand“**. | Žaidėjo ėjimas baigiamas esamu taškų skaičiumi, pereinama į Dalintojo ėjimą (DealerTurn). | Žaidėjas sėkmingai sustoja, dalintojas pradeda ėjimą. (Išlaikyta) |
| **5** | Paspaudžiamas **„Stand“** turint padalintas (Split) rankas (žaidžiant 1-a ranka). | Baigiamas 1-os rankos ėjimas, žaidimas automatiškai pereina prie 2-os rankos veiksmų. | Sėkmingai pereita prie antrosios rankos. (Išlaikyta) |
| **6** | Paspaudžiamas **„Double“** turint tik 2 pradines kortas ir pakankamai pinigų. | Statymas padvigubinamas, žaidėjas gauna lygiai 1 papildomą kortą, ėjimas automatiškai perduodamas dalintojui. | Statymas padvigubintas, korta duota, ėjimas perduotas. (Išlaikyta) |
| **7** | Bandoma spausti **„Double“**, kai rankoje yra daugiau nei 2 kortos. | Veiksmas neleidžiamas (mygtukas neaktyvus / nereaguoja). | Mygtukas deaktyvuotas, žaidimas ignoruoja paspaudimą. (Išlaikyta) |
| **8** | Bandoma spausti **„Double“**, kai žaidėjui trūksta biudžeto statymo padvigubinimui. | Veiksmas blokuojamas, ekrane gali pasirodyti pranešimas apie pinigų trūkumą. | UI neleidžia padvigubinti, statymas nepasikeičia. (Išlaikyta) |
| **9** | Po **„Double“** panaudojimo ištraukta korta viršija 21 tašką. | Žaidėjas pralaimi (Bust), raundas baigiamas ir prarandamas padvigubintas statymas. | Fiksuojamas „Bust“, prarandamas dvigubas statymas. (Išlaikyta) |
| **10** | Paspaudžiamas **„Split“**, kai rankoje yra dvi vienodos vertės kortos. | Ranka padalinama į dvi atskiras rankas, pridedamas papildomas statymas už antrą ranką. | Kortos sėkmingai atskirtos vizualiai ir logiškai. (Išlaikyta) |
| **11** | Bandoma naudoti **„Split“** su skirtingos vertės kortomis. | Veiksmas neleidžiamas (mygtukas neaktyvus / nereaguoja). | Sistema neleidžia atlikti padalinimo. (Išlaikyta) |
| **12** | Bandoma naudoti **„Split“**, kai nepakanka pinigų antram statymui. | Veiksmas blokuojamas, mygtukas neaktyvus. | Split neįvyksta dėl lėšų trūkumo. (Išlaikyta) |
| **13** | Po **„Split“** panaudojimo atliekamas **„Hit“** veiksmas. | Kortos sėkmingai traukiamos atskirai tik tai rankai, kuri tuo metu yra aktyvi. | Kortos pridedamos tik aktyviai rankai. (Išlaikyta) |
| **14** | Po **„Split“** abi padalintos rankos viršija 21 tašką (Bust). | Raundas nedelsiant baigiamas žaidėjo pralaimėjimu, dalintojas kortų netraukia. | Raundas baigtas iškart po abiejų „Bust“. (Išlaikyta) |
| **15** | Po **„Split“** viena ranka viršija 21 tašką, o kita ne. | Žaidimas tęsiamas su likusia aktyvia ranka, po to pereinama prie dalintojo ėjimo. | Tęsiama su antra ranka be klaidų. (Išlaikyta) |

<br>

### 6 Testas: Klaviatūros valdiklių (Shortcuts) testavimas
*Testas tikrina, ar žaidimas tinkamai reaguoja į klaviatūros mygtukų paspaudimus vietoje UI mygtukų.*

| Žingsnis | Aprašymas | Tikėtinas rezultatas | Faktinis rezultatas / Statusas |
| :--- | :--- | :--- | :--- |
| **1** | Paspaudžiamas klavišas **„Space“** (Tarpas). | Statymų fazėje atliekamas „Deal“ veiksmas, o žaidėjo ėjimo metu – atliekamas „Hit“. | Veiksmai sėkmingai atitinka UI mygtukų „Deal“ / „Hit“ logiką. (Išlaikyta) |
| **2** | Paspaudžiamas klavišas **„S“**. | Žaidėjo ėjimo metu atliekamas „Stand“ veiksmas. | Veiksmas atpažįstamas sėkmingai. (Išlaikyta) |
| **3** | Paspaudžiamas klavišas **„D“**. | Žaidėjo ėjimo metu (turint 2 kortas) atliekamas „Double“ veiksmas. | Veiksmas atpažįstamas sėkmingai. (Išlaikyta) |
| **4** | Paspaudžiami skaičių klavišai **„1–4“**. | Žaidimo metu aktyvuojamos atitinkamos inventoriaus galios (Power-ups) pagal jų poziciją. | Galios sėkmingai panaudojamos iš inventoriaus. (Išlaikyta) |
| **5** | Spaudžiami klavišai neleidžiamu metu (pvz., „Hit“ per dalintojo ėjimą). | Sistema ignoruoja įvestį, žaidimo eiga nesutrikdoma. | Paspaudimai ignoruojami, klaidų neatsiranda. (Išlaikyta) |

<br>

### 7 Testas: Galių (Power-ups) panaudojimas žaidimo metu
*Testas tikrina, ar žaidėjas gali sėkmingai panaudoti turimas galias iš inventoriaus ir ar jos pritaiko teisingus efektus.*

| Žingsnis | Aprašymas | Tikėtinas rezultatas | Faktinis rezultatas / Statusas |
| :--- | :--- | :--- | :--- |
| **1** | Žaidimo metu patikrinamas inventorius ekrano apačioje, kai jame yra bent viena galia (Power-up). | Galios piktograma aiškiai matoma inventoriaus UI langelyje. | Power-up piktograma matoma ir pasiekiama. (Išlaikyta) |
| **2** | Paspaudžiama ant galios piktogramos (arba naudojamas atitinkamas klaviatūros klavišas 1–4). | Sistema užfiksuoja pasirinkimą ir galia yra aktyvuojama. | Paspaudimas užfiksuotas, galia aktyvuota. (Išlaikyta) |
| **3** | Stebima žaidimo eiga po galios aktyvavimo. | Pritaiko galios efektą (pvz., padidėja pinigai, aktyvuojamas skydas, priverstinis laimėjimas). Žaidimo parametrai atitinkamai pasikeičia. | Efektas pritaikytas teisingai pagal kortos tipą. (Išlaikyta) |
| **4** | Patikrinamas inventoriaus langelis po galios panaudojimo. | Panaudota korta ištrinama iš inventoriaus. UI atsinaujina (langelis tampa tuščias, informacinis tekstas/Tooltip pasislepia). | Korta pašalinta iš inventoriaus, UI atsinaujino be klaidų. (Išlaikyta) |

<br>

### 8 Testas: Garso nustatymų reguliavimas „Pause“ meniu
*Testas tikrina, ar žaidimo metu galima sėkmingai keisti garso nustatymus per pauzės ekraną.*

| Žingsnis | Aprašymas | Tikėtinas rezultatas | Faktinis rezultatas / Statusas |
| :--- | :--- | :--- | :--- |
| **1** | Žaidimo metu atidaromas „Pause“ meniu. | Meniu sėkmingai atsidaro, ekrane rodomi muzikos (Music) ir efektų (SFX) garso reguliavimo slankikliai (Sliders). | Meniu atsidarė, slankikliai matomi ir interaktyvūs. (Išlaikyta) |
| **2** | Pakeičiama fono muzikos garsumo slankiklio reikšmė. | Fono muzikos garsumas realiu laiku pasikeičia (padidėja / sumažėja) pagal pasirinktą reikšmę. | Muzikos garsumas reaguoja į slankiklį sklandžiai. (Išlaikyta) |
| **3** | Pakeičiama garso efektų (SFX) slankiklio reikšmė ir atliekamas veiksmas (pvz., mygtuko paspaudimas). | Garso efektų garsumas pasikeičia pagal nustatytą reikšmę. | SFX garsumas sėkmingai pakeistas. (Išlaikyta) |
| **4** | Slankiklis nutempiamas iki pat minimumo (arba paspaudžiamas nutildymo/Mute mygtukas, jei toks yra). | Atitinkamas garsas visiškai nutildomas (Mute). | Garsas sėkmingai ir visiškai nutildytas. (Išlaikyta) |
| **5** | Uždarius ir vėl atidarius „Pause“ meniu, patikrinama nustatymų būsena. | Garso nustatymai išlieka tokie, kokius vartotojas paliko (negrįžta į pradinius). | Garsumo nustatymai sėkmingai išsaugomi. (Išlaikyta) |