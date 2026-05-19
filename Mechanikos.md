# Žaidimo mechanikos ir sistemos

Šiame skyriuje aprašomos pamatinės žaidimo sistemos. Projektas peržengia tradicinio kortų žaidimo ribas. Čia integruoti resursų valdymo, kainų infliacijos ir kintančio sunkumo algoritmai. Šie elementai reikalauja ne tik sėkmės, bet ir loginio planavimo.

## Bazinė kortų logika

Žaidimo pagrindas yra tiksliai atkurtas dvidešimt vieno taško varikliukas. Žaidėjas kovoja tiesiogiai prieš sisteminį dalintojo algoritmą. 

Kortos nuo dviejų iki dešimties atitinka savo nominalią vertę. Veidinės kortos visada vertos dešimt taškų. Algoritmas naudoja dinaminį tūzo vertinimo metodą. Sistema automatiškai priskiria jam vieno arba vienuolikos taškų vertę. Tai padeda žaidėjui išvengti per didelio taškų skaičiaus. 

Žaidėjas savo ėjimo metu gali traukti papildomą kortą. Jis gali sustoti ir perduoti eilę dalintojui. Žaidėjas gali padvigubinti pradinį statymą. Tokiu atveju jis gauna lygiai vieną kortą ir ėjimas baigiamas. Turint dvi vienodos vertės kortas, jas galima padalinti į dvi atskiras rankas. Tai prideda papildomą statymą ir atveria naujas taktines galimybes.

## Parduotuvė ir ekonomika

Po kiekvieno laimėto raundo atidaromas parduotuvės ekranas. Čia priimami svarbiausi strateginiai sprendimai.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/09f0c2f9-2761-4038-af44-ffcf420c64e1" />

Lentynose kaskart sugeneruojamos atsitiktinės specialios kortos. Gyvybės atstatymo prekė yra išimtis. Ji visada turi garantuotą ir pastovią vietą. 

Žaidime integruotas nuolatinis infliacijos algoritmas. Jis padeda išlaikyti aukštą iššūkio lygį. Su kiekvienu nauju raundu visų prekių kaina išauga nustatytu procentu. Dėl šios priežasties atidėlioti naudingų prekių pirkimą yra finansiškai žalinga.

Parduotuvėje veikia griežta finansinė validacija. Žaidėjas privalo pasilikti lėšų privalomam sekančio raundo statymui. Jeigu po planuojamo pirkimo likutis tampa per mažas, tranzakcija nedelsiant blokuojama. Ekrane parodomas tekstinis perspėjimas. Šis mechanizmas patikimai apsaugo nuo techninio įstrigimo žaidime.

## Inventorius ir specialios galios

Ribotas keturių vietų inventorius priverčia žaidėją atidžiai planuoti pirkinius. Žaidėjas negali kaupti visų išteklių vienu metu. Parduotuvėje galima įsigyti šiuos devynis unikalius elementus:

<img width="407" alt="image" src="https://github.com/user-attachments/assets/ad882a63-1e46-4296-9b14-97182f780c82" />

* **Papildoma gyvybė:** Ši prekė neužima vietos inventoriuje. Sumokėjus nurodytą kainą iškart atkuriama viena prarasta širdelė.
* **Skydas:** Korta saugoma inventoriuje. Ją aktyvavus sistema uždeda laikiną apsaugą. Pralaimėjus raundą statymas prarandamas, tačiau gyvybė išsaugoma.
* **Pinigų dvigubinimas:** Korta saugoma inventoriuje. Ją aktyvavus sėkmingo raundo pabaigoje jūsų laimėjimas padvigubinamas.
* **Pinigų maišas:** Korta saugoma inventoriuje. Aktyvavus šią galią sugeneruojama nustatyta pinigų suma. Ji nedelsiant pridedama prie turimo biudžeto.
* **Kauliukai:** Korta saugoma inventoriuje. Ją panaudojus pritaikomas atsitiktinumo efektas esamai stalo situacijai pakeisti.
* **Rankos paspaudimas:** Korta saugoma inventoriuje. Ji leidžia taikiai susitarti su dalintoju ir baigti esamą raundą lygiosiomis.
* **Piliulė:** Korta saugoma inventoriuje. Ją aktyvavus žaidėjui pritaikomas specialus teigiamas efektas.
* **Revolveris:** Korta saugoma inventoriuje. Ši galia leidžia pašalinti vieną nepageidaujamą kortą nuo žaidimo stalo.
* **Ėjimo praleidimas:** Korta saugoma inventoriuje. Ji leidžia saugiai pasitraukti iš pavojingo raundo neprarandant nei statymo, nei gyvybės.

Žaidime sukurta lanksti turto valdymo sistema. Esant parduotuvės ekrane žaidėjas gali paspausti ant turimos kortos. Ši korta sėkmingai pašalinama iš inventoriaus. Žaidėjas iškart atgauna pusę jos bazinės vertės atgal į savo biudžetą. Tai leidžia atlaisvinti vietą svarbesniems pirkiniams.

## Boso raundai

Žaidimo eigos algoritmas nuolat seka žaistų raundų skaičių. Svarbiausias išgyvenimo elementas yra griežtai periodiškas sunkumo šuolis. Jis įvyksta lygiai kas tris raundus.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/659d62ee-d8e0-414c-b260-478c29d0d107" />

Prasidėjus sunkiam etapui sistema kardinaliai pakeičia scenos vizualiką. Ekrane parodomas ryškus įspėjamasis tekstas. Žaidėjas akimirksniu supranta apie padidėjusį pavojų. Šiame raunde pritaikomas atsitiktinis loginis apribojimas. Žaidėjui gali būti visiškai uždrausta dvigubinti statymą. Sistema taip pat gali pakeisti lygiųjų taisyklę. Tokiu atveju surinkus vienodą taškų skaičių pergalė automatiškai priskiriama dalintojui. Sėkmingai išgyvenus šį iššūkį visos taisyklės ir aplinkos spalvos grąžinamos į normalią būseną.