## Johdanto

Sivuston ydintarkoitus on mahdollistaa käyttäjille heidän syömänsä ruoan ravintosisällön ja kalorien seuranta sekä painonhallinta.

## Toiminnallisuusvaatimukset

1. tason vaatimuksia on sisäänkirjautuminen järjestelmään salasanalla, syödyn ruoan lisääminen omaan päiväkirjaan, pystyminen poistamaan ruoan päiväkirjasta ja mahdollisuus editoida ruoan tietoja, uuden ruoan luominen kantaan ja ruoan poistaminen kannasta.

2. tasolla reseptien luominen, henkilökohtaiset tavoitteet käyttäjälle kuten tavoitepaino, päivittäiset kalorit, rasvat ja proteiinit.

# Backend

## Tietorakenne

Päivä - sisältää päivämäärän ja ruokailuja

Ruokailu sisältää kentät id, ruoka ja määrä

Ruoka sisältää id, valmistajan, kuvauksen, kalorit, hiilihydraatit, sokerin, kuidun, rasvan kokonaismäärän ja tyydyttyneet ja epätyydyttyneet rasvat ja proteiinin. Sokeria ja kuitua ei voi olla yli hiilihydraattien kokonaismäärää, kuten ei myöskään eriteltyjä rasvoja enempää kuin kokonaisrasvaa.

Käyttäjä - id, sähköposti, salasana, tavoitekalorit, hiilihydraatit, proteiini, rasva, tavoitepaino, , vyötärönympärys, rinnanympärys, niskanympärys, päivät. Sähköposti ajaa käyttäjätunnuksen asiaa

    Day
    date Date
    meal meal

    Meal
    id
    food food
    amount int

    Food
    id
    manufacturer varchar
    description varchar
    energy int
    carbs int
    sugar int
    fiber int
    fat int
    saturated int
    unsaturated int
    protein int
    salt int

    User
    id
    email varchar
    password varchar
    targetenergy int
    targetprotein int
    targetfat int
    targetcarbs int
    targetweight int
    waist int
    chest int
    neck int
    days day  

# Frontend

## Tarvittavat näkymät

1. vaiheessa Sisäänkirjautuminen, kalenterinäkymä, syödyn ruoan lisääminen kalenteriin, uuden ruoan lisääminen kantaan.

2. vaihe reseptin luominen

3. vaihe Tilastonäkymä D3.js, data driven documents