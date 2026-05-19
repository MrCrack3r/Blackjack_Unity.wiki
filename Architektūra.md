# Techninė architektūra ir programinis kodas

Šis skyrius skirtas projekto kodo struktūrai ir sistemų integracijai apžvelgti. Žaidimo kodas išskaidytas į atskirus modulius. Tai palengvina priežiūrą ir leidžia ateityje lengvai pridėti naujas kortas ar žaidimo mechanikas.

<img width="1536" height="515" alt="image" src="https://github.com/user-attachments/assets/f7d25b92-d4c3-4e99-9247-d18176d5e0ca" />

## Bendra informacija

Projektas sukurtas naudojant Unity žaidimų variklį ir C sharp programavimo kalbą. Grafika atvaizduojama dvimatėje erdvėje. Projekto architektūra remiasi atskirais valdykliais. Jie bendrauja tarpusavyje, bet išlaiko vienos atsakomybės principą. Žaidimo progresas ir garso nustatymai išsaugomi įrenginio vietinėje atmintyje naudojant standartines variklio funkcijas. Tarp skirtingų scenų informacija perduodama pasitelkiant vienintelio objekto šabloną.

## Pagrindinės sistemos

**Žaidimo valdyklis**
Šis komponentas veikia tik pagrindinėje stalo scenoje. Tai kortų logikos variklis. Žaidimo valdyklis kontroliuoja visus etapus: statymų priėmimą, žaidėjo ėjimą, dalintojo ėjimą ir rezultato fiksavimą. Jis generuoja bei maišo virtualią kortų kaladę. Valdyklis turi integruotą tūzų vertinimo algoritmą. Jis realiu laiku perskaičiuoja rankos vertę. Tūzas vertinamas vienuolika taškų tol, kol tai nelemia žaidėjo pralaimėjimo. Viršijus ribą, tūzo vertė automatiškai pakeičiama į vieną.

**Eigos valdyklis**
Tai svarbiausias komponentas išgyvenimo elementams užtikrinti. Jis sukuriamas žaidimo pradžioje ir nesunaikinamas keičiant scenas. Valdyklis saugo žaidėjo biudžetą ir gyvybių skaičių visos sesijos metu. Kiekvieno naujo raundo pradžioje jis atlieka patikrinimą. Jei raundo numeris dalijasi iš trijų be liekanos, siunčiamas signalas aktyvuoti boso aplinką ir modifikatorius. Pasibaigus žaidimui, šis komponentas atnaujina geriausius asmeninius rekordus.

**Parduotuvės valdyklis**
Šis komponentas apdoroja visą ekonomikos logiką atskiroje scenoje. Jis generuoja atsitiktines prekes lentynose. Valdyklis naudoja specialią formulę infliacijai skaičiuoti. Bazinė prekės kaina dauginama iš infliacijos koeficiento pagal esamą raundo numerį. Prieš vykdant pirkimą atliekama saugumo validacija. Algoritmas tikrina, ar po numatomo pirkimo žaidėjui liks pakankamai pinigų sekančio raundo minimaliam statymui. Tai užkerta kelią žaidimo aklavietėms.

**Garso valdyklis**
Tai globali garso sistema. Ji užtikrina muzikos tęstinumą keičiant scenas be jokių pertrūkių. Programa paleidimo metu nuskaito išsaugotus vartotojo nustatymus ir pritaiko juos pagrindiniams garso kanalams. Visi kiti komponentai kreipiasi į šį valdyklį norėdami iškviesti reikiamą garso efektą. Tai leidžia išvengti pasikartojančio kodo skirtingose scenose.

**Vartotojo sąsajos valdyklis**
Šis modulis atsakingas už informacijos atvaizdavimą ekrane ir vartotojo įvesties apdorojimą. Jis seka pelės paspaudimus ir klaviatūros mygtukus. Siekiant taupyti kompiuterio resursus, sąsajos elementai neatnaujinami kiekvieną kadrą. Tekstai ir indikatoriai perskaičiuojami tik tada, kai įvyksta realus duomenų pasikeitimas.