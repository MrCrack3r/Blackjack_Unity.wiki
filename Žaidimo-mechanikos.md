# Žaidimo Mechanikos ir Sistemos

Šiame skyriuje išsamiai aprašomos pamatinės sistemos, kurios valdo žaidimo logiką. Projektas peržengia tradicinio Blackjack ribas, įvesdamas resursų valdymo, infliacijos ir kintančio sunkumo algoritmus.

---

## 1. Bazinė Kortų Logika (The Core Engine)

Žaidimo širdis – tiksliai atkurtas Blackjack kortų varikliukas. Žaidėjas kovoja ne prieš kitus žaidėjus, o prieš algoritmą (Dylerį).

* **Taškų skaičiavimas:** Kortos nuo 2 iki 10 vertos savo nominalo. Veidinės kortos (J, Q, K) vertos 10 taškų. Algoritmas turi dinaminį Tūzo (Ace) vertinimo metodą – jis automatiškai priskiria tūzui 1 arba 11 taškų vertę taip, kad žaidėjas neviršytų 21 taško.
* **Veiksmai:**
  * **Hit:** Traukti papildomą kortą. Galima naudoti tol, kol taškų suma neviršija 21 (Bust).
  * **Stand:** Baigti savo ėjimo fazę ir perduoti eilę Dyleriui. Dylerio algoritmas suprogramuotas traukti kortas tol, kol pasiekia bent 17 taškų.
  * **Double (Dvigubinti):** Leidžiama tik turint lygiai dvi kortas. Žaidėjas padvigubina savo pradinį statymą, gauna lygiai vieną papildomą kortą ir jo ėjimas automatiškai baigiasi.
  * **Split (Atskyrimas):** Jei pirmosios dvi kortos yra vienodos vertės (pvz., du aštuonetai), žaidėjas gali padalinti jas į dvi atskiras rankas, padvigubindamas bendrą statymo sumą.

---

## 2. Dinaminė Ekonomika ir Parduotuvė (Shop System)

Po kiekvieno sėkmingai išgyvento raundo, sistema užkrauna parduotuvės (Shop) sceną. Tai nėra paprasta prekių vitrina – tai vieta, kur žaidėjas privalo priimti strateginius sprendimus.

*[ĮKELTI NUOTRAUKĄ: Parduotuvės ekranas, kur matomos prekės, jų kainos ir žaidėjo biudžetas]*

### Prekių Generavimas ir Infliacija
* **Atsitiktinumas:** Parduotuvės lentynose sugeneruojamos atsitiktinės Power-up kortos. Tačiau **Gyvybės atstatymo prekė (Širdelė)** visada turi garantuotą, pastovią vietą.
* **Kainų Infliacija:** Siekiant išlaikyti iššūkį vėlesniuose etapuose, kai žaidėjas sukaupia daugiau pinigų, veikia infliacijos algoritmas. Su kiekvienu nauju raundu (arba Shop scenos užkrovimu), visų prekių bazinė kaina išauga nustatytu procentu. Todėl atidėlioti naudingų kortų pirkimą ateičiai yra finansiškai nenaudinga.

### Tranzakcijų Validacija (Soft-Lock Apsauga)
Viena svarbiausių parduotuvės logikos dalių yra nematomas `ShopManager` patikrinimas. 
Žaidėjas privalo turėti pinigų sekančio raundo pradiniam statymui. Jeigu žaidėjas bando nusipirkti prekę, ir sistema apskaičiuoja, kad po tranzakcijos jo likutis bus mažesnis nei minimalus statymas, **pirkimas yra blokuojamas**. Žaidėjui išmetamas informacinis pranešimas, neleidžiantis jam įstrigti žaidime be galimybės tęsti.

---

## 3. Galios ir Inventorius (Power-ups)

Ribotas 4 vietų inventorius skatina žaidėją atidžiai rinktis, kokias galias neštis į sekančius raundus.

*[ĮKELTI NUOTRAUKĄ: Lentelė arba vizualus sąrašas su Power-up ikonomis]*

| Galios Tipas | Kategorija | Veikimo Logika ir Efektas |
| :--- | :--- | :--- |
| **Extra Life** | *Vartojimo (Instant)* | Perkama parduotuvėje. Neužima vietos inventoriuje. Sumokėjus kainą, nedelsiant atkuriama 1 prarasta gyvybė (iki maksimalaus 3 HP limito). |
| **Shield (Skydas)** | *Gynybinė (Defensive)* | Saugoma inventoriuje. Aktyvavus raundo metu, sistema uždeda „Apsaugos“ būseną. Jeigu žaidėjas tą raundą pralaimi, pinigai prarandami, tačiau **gyvybė išsaugoma**. |
| **Coin Boost** | *Ekonominė (Economy)* | Saugoma inventoriuje. Aktyvavus, sistema sugeneruoja atsitiktinę pinigų sumą ir iškart prideda ją prie žaidėjo biudžeto. |
| **Dealer Peek** | *Taktinė (Tactical)* | Saugoma inventoriuje. Aktyvavus per žaidėjo ėjimo fazę, užversta Dylerio korta yra laikinai atidengiama, suteikiant didžiulį informacinį pranašumą prieš atliekant veiksmą. |

* **Kortų Pardavimas:** Sukurta lanksti inventoriaus valdymo sistema. Jei žaidėjui trūksta pinigų arba vietos, būdamas parduotuvėje jis gali paspausti ant turimos kortos inventoriuje. Korta yra sunaikinama, o žaidėjas atgauna **50% jos vertės**, kuri grąžinama tiesiai į biudžetą.

---

## 4. Boso Raundų Sistema (Boss Rounds)

Žaidimo eigos algoritmas nuolat stebi raundų skaičių. Pagrindinis išgyvenimo elementas – griežtai periodiškas (kas 3 raundus: 3, 6, 9...) sunkumo padidėjimas.

*[ĮKELTI NUOTRAUKĄ: Žaidimo stalas boso raundo metu (Pakeistos spalvos, įspėjamieji tekstai)]*

* **Atpažinimas:** Prasidėjus Boso raundui, sistema pakeičia scenos apšvietimą (pvz., aktyvuojamas raudonas post-processing atspalvis) ir išmeta įspėjamąjį tekstą. Žaidėjas iškart supranta, kad taisyklės pasikeitė.
* **Modifikatoriai (Debuffs):** Boso raundo metu pritaikomas algoritminis apribojimas. Pavyzdžiui:
    * Gali būti deaktyvuotas **Double** mygtukas, atimant galimybę greitai užsidirbti.
    * Gali būti pakeista lygiųjų (Push) taisyklė: surinkus vienodą taškų skaičių, pergalė ir žaidėjo pinigai automatiškai atitenka Dyleriui.
* **Būsenos atstatymas:** Sėkmingai išgyvenus šį etapą, visos taisyklės ir vizualiniai efektai grąžinami į normalią, pradinę būseną, iki sekančio ciklo.