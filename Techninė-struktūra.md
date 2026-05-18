# Techninė Architektūra ir Programinis Kodas

Šis dokumentacijos skyrius skirtas projekto kodo struktūros, naudotų šablonų (Design Patterns) ir sistemų integracijos apžvalgai. Projektas kurtas atsižvelgiant į kodo moduliarumą, kad ateityje būtų galima lengvai pridėti naujas kortas ar žaidimo mechanikas.

*[ĮKELTI NUOTRAUKĄ: Unity Editoriaus vaizdas su atidaryta hierarchija (Hierarchy) ir matomu Scripts aplanku]*

---

## 1. Variklis ir Konfigūracija (Engine & Configuration)
* **Variklis:** Projektas realizuotas naudojant Unity žaidimų variklį, pilnai išnaudojant 2D erdvės galimybes (Sprite renderers, 2D fizikos/UI kolideriai).
* **Kalba:** C# (objektinis programavimas).
* **Duomenų išsaugojimas:** Naudojama PlayerPrefs sistema, leidžianti išsaugoti žaidėjo nustatymus (Muzikos ir SFX garsumą) ir geriausius asmeninius rekordus į įrenginio vietinę atmintį.

---

## 2. Pagrindinės Sistemos (Core Managers)

Architektūra paremta atskirais vadybininkais (Managers), kurie bendrauja tarpusavyje, tačiau išlaiko vienos atsakomybės principą (Single Responsibility Principle).

### GameManager
Šis komponentas veikia tik pagrindinėje stalo scenoje. Tai pagrindinis Blackjack logikos variklis.
* **Atsakomybės:** Generuoja ir maišo virtualią kortų kaladę, paskirsto kortas (Instantiate objektus ekrane) žaidėjui ir dyleriui, apdoroja ėjimų fazes.
* **Tūzų (Ace) Logika:** Įdiegtas algoritmas, kuris realiu laiku perskaičiuoja rankos vertę. Tūzas visada vertinamas 11 taškų, nebent tai lemtų žaidėjo pralaimėjimą (Bust > 21) – tokiu atveju jo vertė automatiškai pakeičiama į 1.

### RunManager (Singleton)
Tai svarbiausias komponentas Roguelike žanro elementams užtikrinti. Kadangi Unity sunaikina objektus keičiant scenas (tarp stalo ir parduotuvės), RunManager naudoja Singleton šabloną ir `DontDestroyOnLoad` funkciją.
* **Atsakomybės:** Saugo žaidėjo biudžetą, gyvybių skaičių ir dabartinį raundą visos sesijos (Run) metu.
* **Boso Trigeris:** Kiekvieno naujo raundo pradžioje atlieka patikrinimą `(currentRound % 3 == 0)`. Jei sąlyga tenkinama, į žaidimo stalą išsiunčiamas signalas aktyvuoti Boso aplinką ir modifikatorius.

### ShopManager
Apdoroja visą parduotuvės ir ekonomikos logiką atskiroje scenoje.
* **Infliacijos Algoritmas:** Naudojama formulė, kuri bazinę prekės kainą padaugina iš infliacijos koeficiento pagal esamą raundą `(BasePrice * (1 + (Round * InflationRate)))`.
* **Saugumo Validacija:** Prieš vykdant tranzakciją, atliekamas patikrinimas: `if (PlayerBudget - ItemPrice >= MinNextBet)`. Tai užkerta kelią vadinamajam „Soft-lock“, kai žaidėjas nebegalėtų pradėti kito raundo dėl lėšų trūkumo.

### AudioManager
Globalus garso vadybininkas (taip pat Singleton), užtikrinantis muzikos tęstinumą keičiant scenas. Jis nuskaito PlayerPrefs duomenis ir pritaiko juos atitinkamiems AudioMixer kanalams. Visi kiti skriptai (pvz., kortų dalinimas, mygtukų paspaudimai) kreipiasi į AudioManager norėdami iškviesti reikiamą garso efektą (SFX).

---

## 3. Vartotojo Sąsajos (UI) Atnaujinimas
Siekiant išvengti dažno ir resursus ryjančio `Update()` metodo naudojimo, UI atnaujinamas per įvykius (Event-driven). Žaidėjo pinigų tekstas ar gyvybių širdelės ekrane atnaujinamos tik tada, kai atitinkamas kintamasis RunManager komponente pasikeičia (po statymo arba žalos gavimo).