# Žaidimo pavadinimas (pvz., Roguelike Blackjack)

## Komandos nariai
* Vardenis Pavardenis
* Vardenis Pavardenis
* Vardenis Pavardenis

---

## 1. Techninė užduotis ir projekto apžvalga

**Projekto tikslas:**
Sukurti dvimatį (2D) kortų žaidimą, apjungiantį klasikines Blackjack taisykles su išgyvenimo (roguelike) žanro elementais. Žaidimo pagrindinis iššūkis – išgyventi kuo daugiau raundų nuolat sunkėjančiomis sąlygomis, protingai valdant turimą biudžetą, atsargiai atliekant statymus ir strategiškai naudojant modifikuojančias kortas.

**Pagrindinės techninės sistemos:**
* **Kortų logikos varikliukas:** Pilnai veikianti Blackjack sistema, apdorojanti kortų traukimą, taškų skaičiavimą, tūzų vertės adaptaciją (1 arba 11) ir žaidėjo veiksmus.
* **Ekonomikos ir parduotuvės modulis:** Dinaminė prekybos sistema su kainų infliacija, perkant ir parduodant inventoriaus elementus.
* **Progresijos ir modifikatorių sistema:** Automatiškai besikeičiantis žaidimo sunkumas, valdomas per periodinius boso raundus.
* **Duomenų išsaugojimo sistema:** Vartotojo statistikos ir asmeninių rekordų fiksavimas bei saugojimas vietinėje atmintyje tarp žaidimo sesijų.
* **Garso ir vaizdo valdymas:** Globali garso sistema AudioManager ir dinaminiai vizualiniai efektai (ekrano drebėjimas, spalvų keitimas) reaguojantys į žaidimo būseną.

---

## 2. Naudotojo dokumentacija

### 2.1. Žaidimo taisyklės ir pagrindinė eiga
Žaidimo pagrindas atitinka tradicines Blackjack taisykles. Žaidėjas žaidžia prieš dalintoją (dylerį). Tikslas – surinkti kortų sumą, kuo artimesnę 21, bet jos neviršyti.
* Žaidėjas pradeda žaidimą turėdamas 3 gyvybes ir pradinį biudžetą.
* Kiekvieno raundo pradžioje atliekamas statymas.
* Pralaimėjus ranką, prarandamas statymas ir viena gyvybė. Praradus gyvybę, ekranas trumpai sublyksi raudonai, indikuojant žalą.
* Praradus visas gyvybes, žaidimas baigiasi ir parodomas Game Over ekranas su statistika.
* Laimėjus raundą, pereinama į parduotuvės ekraną, o po jo prasideda naujas, sunkesnis raundas. Apie naują raundą informuoja ekrane pasirodantis ir tolygiai išblunkantis užrašas.

### 2.2. Vartotojo sąsaja ir valdymas
Žaidimas sukurtas taip, kad jį būtų galima patogiai valdyti tiek pele, tiek klaviatūra. Visi vartotojo sąsajos elementai turi unikalų, tematinį dizainą.

**Statymų valdymas:**
* **Žetonai:** Standartinis statymas spaudžiant ant skirtingos vertės žetonų.
* **Slankiklis (Slider):** Skirtas greitam didelių sumų įvedimui, jo maksimali reikšmė dinamiškai prisitaiko prie žaidėjo biudžeto.
* **Max Bet:** Mygtukas, perkeliantis visą turimą biudžetą į statymo lauką (All-In).
* **Clear Bet:** Mygtukas, anuliuojantis statymą ir grąžinantis pinigus į balansą.

**Klaviatūros trumpiniai (Shortcuts):**
* **Space (Tarpas)** – Patvirtinti statymą (Deal) / Traukti kortą (Hit)
* **S** – Sustoti (Stand)
* **D** – Padvigubinti statymą (Double)
* **1, 2, 3, 4** – Aktyvuoti atitinkamą galios kortą iš asmeninio inventoriaus.

### 2.3. Boso raundai (Boss Rounds)
Siekdama išlaikyti iššūkį, žaidimo logika naudoja nuspėjamą boso raundų sistemą. 
* Lygiai kas trečią raundą (3, 6, 9 ir t.t.) aktyvuojamas boso raundas.
* Apie pavojaus lygį žaidėją informuoja pasikeitęs aplinkos apšvietimas (pvz., raudonas atspalvis) ir ekrane atsiradęs įspėjamasis tekstas.
* Šio raundo metu žaidėjui automatiškai pritaikomas atsitiktinis neigiamas modifikatorius (pvz., uždraudžiamas Double veiksmas, dalintojas laimi lygiąsias ir pan.).
* Išgyvenus raundą, visi neigiami efektai ir vizualiniai pakeitimai išvalomi, žaidimas tęsiamas normaliomis sąlygomis.

### 2.4. Parduotuvė, ekonomika ir inventorius
Po kiekvieno raundo žaidėjas patenka į ShopManager valdomą parduotuvę. Čia galima planuoti savo biudžetą:
* **Gyvybių atstatymas:** Visada prieinama galimybė nusipirkti širdelę prarastai gyvybei atkurti. Ji iškart panaudojama ir neužima vietos inventoriuje.
* **Galių pirkimas:** Sugeneruojamos atsitiktinės Power-up kortos. Prieš pirkimą sistema patikrina, ar po tranzakcijos žaidėjui liks pakankamai pinigų sekančio raundo minimaliam statymui. Jei ne, pirkimas blokuojamas.
* **Kainų infliacija:** Kad žaidimas netaptų per lengvas, visų prekių bazinės kainos su kiekvienu raundu proporcingai auga (naudojant nustatytą infliacijos daugiklį).
* **Kortų pardavimas:** Inventoriuje turimas kortas galima parduoti. Paspaudus ant turimos kortos parduotuvės lange, ji pašalinama, o žaidėjui grąžinama 50% jos vertės.

### 2.5. Statistika ir nustatymai
* **Settings:** Pagrindiniame meniu arba per pauzės ekraną galima pasiekti nustatymus. Čia esantys slankikliai leidžia keisti fono muzikos ir garso efektų lygį. Nustatymai išsaugomi ir užkraunami kitos sesijos metu.
* **Game Over ir Istorija:** Pralaimėjus atidaromas detalių rezultatų langas. Sistema fone nuolat seka ir čia atvaizduoja: pasiektą raundą, didžiausią turėtą biudžetą, nupirktų/sunaudotų kortų skaičių. Asmeniniai rekordai perrašomi tik tada, jei dabartinis rezultatas yra geresnis už buvusį.

---

## 3. Testavimas ir jo rezultatai

Projekto kūrimo metu buvo atliekamas sistemingas funkcionalumo, vartotojo sąsajos ir žaidimo logikos testavimas.

### 3.1. Pagrindinio meniu (Main Menu) testavimas
| Žingsnis | Aprašymas | Tikėtinas rezultatas | Faktinis rezultatas / Statusas |
| :--- | :--- | :--- | :--- |
| **1** | Žaidimo aplikacija paleidžiama iš naujo, sulaukiama Main menu ekrano. | Meniu užsikrauna sėkmingai. Visi UI elementai matomi teisingose pozicijose ir yra interaktyvūs. | Visi UI elementai užsikrovė ir reaguoja į pelę. (Išlaikyta) |
| **2** | Paspaudžiamas mygtukas „RULES“ ir „Learn about powerups!“. | Atsidaro informaciniai langai. Tekstas įskaitomas, slankiojimo funkcija veikia, langus galima uždaryti. | Informaciniai langai atsidarė, tekstas įskaitomas, veikia. (Išlaikyta) |
| **3** | Paspaudžiamas mygtukas „SETTINGS“. Pajudinami garso slankikliai. | Atsidaro nustatymų langas. Garsumas keičiasi. Uždarius langą nustatymai išlieka. | Nustatymų langas atsidaro, garsas keičiasi realiu laiku. (Išlaikyta) |
| **4** | Meniu ekrane paspaudžiamas mygtukas „START“. | Sistema inicijuoja naują žaidimą. Scena pasikeičia, inventoriuje sugeneruojama 1 pradinė korta. | Scena užsikrovė, inventoriuje atsirado atsitiktinė korta. (Išlaikyta) |

### 3.2. Žaidimo mechanikos testavimas (Hit, Stand, Double, Split)
| Žingsnis | Aprašymas | Tikėtinas rezultatas | Faktinis rezultatas / Statusas |
| :--- | :--- | :--- | :--- |
| **1** | Žaidėjo ėjimo metu paspaudžiamas „Hit“. | Žaidėjas gauna papildomą kortą, taškų suma atsinaujina. | Korta pridedama, taškai persiskaičiuoja. (Išlaikyta) |
| **2** | Naudojamas „Hit“ ir surenkama >21 taškas. | Žaidėjas pralaimi raundą (Bust). | Sistema užfiksuoja „Bust“ ir baigia ėjimą. (Išlaikyta) |
| **3** | Naudojamas „Stand“. | Žaidėjo ėjimas baigiamas, pereinama į dalintojo ėjimą. | Žaidėjas sustoja, dalintojas pradeda ėjimą. (Išlaikyta) |
| **4** | Paspaudžiamas „Double“ turint 2 kortas. | Statymas padvigubinamas, duodama 1 korta, ėjimas perduodamas dalintojui. | Statymas padvigubintas, korta duota. (Išlaikyta) |
| **5** | Bandoma spausti „Double“, kai trūksta biudžeto. | Veiksmas blokuojamas. | UI neleidžia padvigubinti statymo. (Išlaikyta) |
| **6** | Paspaudžiamas „Split“ su vienodomis kortomis. | Ranka padalinama į dvi, pridedamas papildomas statymas. | Kortos atskirtos vizualiai ir logiškai. (Išlaikyta) |

### 3.3. Parduotuvės ir ekonomikos testavimas
| Žingsnis | Aprašymas | Tikėtinas rezultatas | Faktinis rezultatas / Statusas |
| :--- | :--- | :--- | :--- |
| **1** | Paspaudžiama „Buy“ po korta, kuriai pakanka biudžeto. | Korta perkama. Biudžetas sumažėja, korta dingsta iš lentynos. | Korta nupirkta, pinigai tiksliai nuskaičiuoti. (Išlaikyta) |
| **2** | Bandoma pirkti kortą neturint pakankamai pinigų minimaliam kitam statymui. | Pirkimas blokuojamas, rodomas pranešimas apie lėšų trūkumą. | Pirkimas neįvyko, balansas nepasikeitė. (Išlaikyta) |
| **3** | Praeinamas 3 raundas, tikrinamos prekių kainos. | Kortų kainos padidėjusios dėl infliacijos daugiklio. | Kortų kainos perskaičiuotos teisingai. (Išlaikyta) |

### 3.4. Galių (Power-ups) panaudojimo testavimas
| Žingsnis | Aprašymas | Tikėtinas rezultatas | Faktinis rezultatas / Statusas |
| :--- | :--- | :--- | :--- |
| **1** | Paspaudžiama ant galios piktogramos inventoriuje. | Sistema užfiksuoja pasirinkimą, galia aktyvuojama. | Paspaudimas užfiksuotas, galia aktyvuota. (Išlaikyta) |
| **2** | Stebima žaidimo eiga po galios aktyvavimo. | Pritaiko efektą, iškviečiamas garsas ir vizuali animacija. | Efektas pritaikytas pagal kortos tipą. (Išlaikyta) |
| **3** | Patikrinamas inventorius po panaudojimo. | Korta ištrinama, UI langelis tampa tuščias. | Korta pašalinta, UI atsinaujino be klaidų. (Išlaikyta) |

### 3.5. Klaviatūros valdiklių (Shortcuts) testavimas
| Žingsnis | Aprašymas | Tikėtinas rezultatas | Faktinis rezultatas / Statusas |
| :--- | :--- | :--- | :--- |
| **1** | Paspaudžiamas „Space“ klavišas. | Atliekamas „Deal“ arba „Hit“ veiksmas pagal fazę. | Veiksmai atitinka UI mygtukų logiką. (Išlaikyta) |
| **2** | Paspaudžiami klavišai S arba D. | Atliekamas „Stand“ arba „Double“ veiksmas. | Veiksmas atpažįstamas sėkmingai. (Išlaikyta) |
| **3** | Paspaudžiami skaičiai 1–4. | Aktyvuojamos inventoriaus galios pagal poziciją. | Galios sėkmingai panaudojamos. (Išlaikyta) |
| **4** | Klavišai spaudžiami dalintojo ėjimo metu. | Įvestis ignoruojama, žaidimas nestringa. | Paspaudimai ignoruojami korektiškai. (Išlaikyta) |
