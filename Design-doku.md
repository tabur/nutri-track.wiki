## Johdanto

Sivuston ydintarkoitus on mahdollistaa käyttäjille heidän syömänsä ruoan ravintosisällön ja kalorien seuranta.

## Toiminnallisuusvaatimukset

1. tason vaatimuksia on sisäänkirjautuminen järjestelmään salasanalla, syödyn ruoan lisääminen omaan päiväkirjaan, pystyminen poistamaan ruoan päiväkirjasta ja mahdollisuus editoida ruoan tietoja, uuden ruoan luominen kantaan ja ruoan poistaminen kannasta.

2. tasolla reseptien luominen, henkilökohtaiset tavoitteet käyttäjälle esimerkiksi kalorit, hyvänlaatuiset rasvat ja proteiinit.

## Tietorakenne

Päivä - sisältää ruokailuja

ruokailu sisältää kentät id, ruoka ja määrä

ruoka sisältää id, valmistajan, kuvauksen, kalorit, hiilihydraatit, sokerin, kuidun, tyydyttyneet ja epätyydyttyneet rasvat ja proteiinin.

käyttäjä - id, käyttäjänimi, salasana, tavoitekalorit, hiilihydraatit, proteiini, rasva, tavoitepaino, päivät

## Tarvittavat näkymät

1. vaiheessa Sisäänkirjautuminen, kalenterinäkymä, syödyn ruoan lisääminen kalenteriin, uuden ruoan lisääminen kantaan.

2. vaihe reseptin luominen

3. vaihe Tilastonäkymä D3.js, data driven documents