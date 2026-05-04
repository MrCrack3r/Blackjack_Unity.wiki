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