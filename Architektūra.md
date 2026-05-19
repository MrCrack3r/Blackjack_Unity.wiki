# Techninė architektūra ir programinis kodas



Šis skyrius skirtas projekto kodo struktūrai ir sistemų integracijai apžvelgti. Žaidimas kurtas atsižvelgiant į kodo moduliarumą. Tai leidžia ateityje lengvai pridėti naujas kortas ar žaidimo mechanikas.



<img width="1536" height="515" alt="image" src="https://github.com/user-attachments/assets/f7d25b92-d4c3-4e99-9247-d18176d5e0ca" />



## Bendra informacija



Projektas sukurtas naudojant Unity žaidimų variklį ir C sharp programavimo kalbą. Visi elementai atvaizduojami dvimatėje erdvėje. Vartotojo garso nustatymai ir geriausi asmeniniai rekordai išsaugomi įrenginio vietinėje atmintyje. Architektūra paremta atskirais valdykliais. Jie bendrauja tarpusavyje, bet išlaiko vienos atsakomybės principą.



## Pagrindinės sistemos



**Žaidimo valdiklis**

Šis komponentas veikia tik pagrindinėje stalo scenoje. Tai pagrindinis kortų logikos variklis. Jis generuoja ir maišo virtualią kortų kaladę. Jis padalina kortas žaidėjui ir dalintojui. Žaidimo valdyklis turi integruotą tūzų vertinimo algoritmą. Jis realiu laiku perskaičiuoja rankos vertę. Tūzas vertinamas vienuolika taškų tol, kol tai nelemia žaidėjo pralaimėjimo.



**Eigos valdiklis**

Tai svarbiausias komponentas išgyvenimo elementams užtikrinti. Jis nesunaikinamas keičiant scenas. Jis saugo žaidėjo biudžetą ir gyvybių skaičių visos sesijos metu. Kiekvieno naujo raundo pradžioje jis atlieka patikrinimą. Jei raundo numeris dalijasi iš trijų be liekanos, jis siunčia signalą aktyvuoti boso aplinką ir modifikatorius.



**Parduotuvės valdiklis**

Šis komponentas apdoroja visą ekonomikos logiką atskiroje scenoje. Jis naudoja specialią formulę infliacijai skaičiuoti. Bazinė prekės kaina dauginama iš infliacijos koeficiento pagal esamą raundo numerį. Jis taip pat atlieka saugumo validaciją. Prieš vykdant pirkimą tikrinama, ar žaidėjui liks pinigų sekančio raundo minimaliam statymui.



**Garso valdiklis**

Tai globali garso sistema. Ji užtikrina muzikos tęstinumą keičiant scenas. Ji nuskaito išsaugotus vartotojo nustatymus ir pritaiko juos garso kanalams. Visi kiti komponentai kreipiasi į šį valdyklį norėdami iškviesti reikiamą garso efektą.