# Žaidimo mechanikos ir sistemos

Šiame skyriuje aprašomos pamatinės sistemos. Projektas peržengia tradicinio kortų žaidimo ribas. Čia įvesti resursų valdymo, infliacijos ir kintančio sunkumo algoritmai.

## Bazinė kortų logika

Žaidimo širdis yra tiksliai atkurtas dvidešimt vieno taško varikliukas. Žaidėjas kovoja ne prieš kitus žaidėjus, o prieš algoritmą. 

Kortos nuo dviejų iki dešimties vertos savo nominalo. Veidinės kortos vertos dešimt taškų. Algoritmas turi dinaminį tūzo vertinimo metodą. Jis automatiškai priskiria tūzui vieno arba vienuolikos taškų vertę, kad žaidėjas neviršytų limito. 

Žaidėjas gali traukti papildomą kortą. Jis gali sustoti ir perduoti eilę dyleriui. Jis gali padvigubinti pradinį statymą, gauti vieną kortą ir baigti ėjimą. Turint vienodas kortas, jas galima atskirti į dvi atskiras rankas.

## Parduotuvė ir ekonomika

Po kiekvieno sėkmingo raundo sistema užkrauna parduotuvės ekraną. Tai vieta strateginiams sprendimams priimti.

<img width="1060" height="589" alt="image" src="https://github.com/user-attachments/assets/09f0c2f9-2761-4038-af44-ffcf420c64e1" />

Lentynose sugeneruojamos atsitiktinės specialios kortos. Gyvybės atstatymo prekė visada turi garantuotą ir pastovią vietą. 

Siekiant išlaikyti iššūkį vėlesniuose etapuose, veikia infliacijos algoritmas. Su kiekvienu nauju raundu visų prekių kaina išauga nustatytu procentu. Atidėlioti naudingų kortų pirkimą ateičiai yra finansiškai nenaudinga.

Parduotuvėje veikia nematomas saugumo patikrinimas. Žaidėjas privalo turėti pinigų sekančio raundo pradiniam statymui. Jeigu po planuojamo pirkimo likutis bus per mažas, tranzakcija blokuojama. Žaidėjui rodomas perspėjimas. Tai apsaugo nuo įstrigimo žaidime.

## Inventorius ir specialios kortos

Ribotas keturių vietų inventorius skatina žaidėją atidžiai rinktis prekes. 

<img width="407" height="127" alt="image" src="https://github.com/user-attachments/assets/ad882a63-1e46-4296-9b14-97182f780c82" />

* **Papildoma gyvybė:** Neužima vietos inventoriuje. Sumokėjus kainą iškart atkuriama viena prarasta širdelė.
* **Skydas:** Saugoma inventoriuje. Aktyvavus raundo metu, sistema uždeda apsaugą. Pralaimėjus tą raundą pinigai prarandami, tačiau gyvybė išsaugoma.
* **Pinigų priedas:** Saugoma inventoriuje. Aktyvavus pridedama atsitiktinė pinigų suma prie žaidėjo biudžeto.
* **Dylerio peržiūra:** Saugoma inventoriuje. Aktyvavus savo ėjimo metu, užversta dylerio korta laikinai atidengiama. Tai suteikia didžiulį informacinį pranašumą.

Sukurta lanksti inventoriaus valdymo sistema. Parduotuvės ekrane žaidėjas gali paspausti ant turimos kortos. Korta sunaikinama, o žaidėjas atgauna pusę jos vertės tiesiai į biudžetą.

## Boso raundai

Žaidimo algoritmas nuolat stebi raundų skaičių. Pagrindinis išgyvenimo elementas yra periodiškas sunkumo padidėjimas kas tris raundus.

<img width="1077" height="608" alt="image" src="https://github.com/user-attachments/assets/659d62ee-d8e0-414c-b260-478c29d0d107" />

Prasidėjus boso raundui sistema pakeičia scenos apšvietimą ir parodo įspėjamąjį tekstą. Žaidėjas iškart supranta pasikeitusias taisykles. Šiame etape pritaikomas algoritminis apribojimas. Žaidėjui gali būti uždrausta dvigubinti statymą. Sistema gali pakeisti lygiųjų taisyklę ir automatiškai priskirti pergalę dyleriui. Išgyvenus šį etapą taisyklės ir vizualiniai efektai grąžinami į normalią būseną.