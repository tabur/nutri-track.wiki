## Johdanto

Sivuston ydintarkoitus on mahdollistaa käyttäjille heidän syömänsä ruoan ravintosisällön ja kalorien seuranta sekä painonhallinta.

# Yleistä

## Toiminnallisuusvaatimukset

1. tason vaatimuksia on sisäänkirjautuminen järjestelmään salasanalla, syödyn ruoan lisääminen omaan päiväkirjaan, pystyminen poistamaan ruoan päiväkirjasta ja mahdollisuus editoida ruoan tietoja, uuden ruoan luominen kantaan ja ruoan poistaminen kannasta.

2. tasolla reseptien luominen, henkilökohtaiset tavoitteet käyttäjälle kuten tavoitepaino, päivittäiset kalorit, rasvat ja proteiinit.

## Hakemisto- ja tiedostorakenne

Varmaan paras että seurataan kurssin mallia, eli erilliset backend and frontend kansiot juuressa, ja frontendin alla public, src ja layout. Backendin rakenne tbd. Koitetaan myös pitää kiinni siitä, että jokaisessa tiedostossa on vaan 1 luokka / komponentti että pysyy systeemi paremmin hahmotettavana.

## Käytetyt teknologiat

React, node ja express varmaankin, mutta mites kanta?

# Backend

## Tietorakenne

Päivä - sisältää päivämäärän ja ruokailuja

Ruokailu sisältää kentät id, ruoka ja määrä

Ruoka sisältää id, valmistajan, kuvauksen, energia, hiilihydraatit, sokerin, kuidun, rasvan kokonaismäärän ja tyydyttyneet ja epätyydyttyneet rasvat, proteiinin ja suolan. Sokeria ja kuitua ei voi olla yli hiilihydraattien kokonaismäärää, kuten ei myöskään eriteltyjä rasvoja enempää kuin kokonaisrasvaa. Kentistä id, valmistaja, kuvaus, energia, hiilarit, rasva ja proteiini ovat vaadittuja. Arvot eivät saa olla negatiivisia.

Käyttäjä - id, sähköposti, salasana, tavoite-energia, hiilihydraatit, proteiini, rasva, tavoitepaino, tavoiteltu painon muutostahti, vyötärönympärys, rinnanympärys, niskanympärys, päivät. Sähköposti ajaa käyttäjätunnuksen asiaa. Ainoastaan id, sähköposti ja salasana ovat pakollisia kenttiä. Muutostahti on kiloa viikossa ja voi olla negatiivinen.

Energia on parasta tallentaa jouleina ja näyttää käyttäjän preferenssin mukaan joko jouleina tai kaloreina. Muunnos on 1 cal = 4,184J.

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
    targetrate int
    waist int
    chest int
    neck int
    days day  

# Frontend

## Tarvittavat näkymät

1. vaiheessa Sisäänkirjautuminen, kalenterinäkymä, syödyn ruoan lisääminen kalenteriin, uuden ruoan lisääminen kantaan.

2. vaihe reseptin luominen

3. vaihe Tilastonäkymä D3.js, data driven documents

## Toiminnallisuus

### Päivänäkymä
![Kalenteri layout](https://i.imgur.com/VfS83y3.png)

Ruokalistan yläpuolella olevat nuolet menevät edelliseen ja seuraavaan päivään. Keskellä olevaa päivämäärää painamalla saa esiin kalenterin, josta voi siirtyä pidemmälle helpommin. Ruokalistan ruoan nimeä klikkaamalla aukeaa popup josta voi editoida ruoan määrää. Add food aukaisee ruoan lisäys näkymän. Rivin lopussa olevaa äksää painamalla rivi poistetaan.

Ruokalistan rivin ravintotiedot perustuvat ruoan per 100g arvoihin, joista ruoan määrän mukaan lasketaan rivin arvot. Kokonaismäärään ynnätään jokaisen pystyrivin arvot.

### Ruoan lisäys
![ruoan lisäys leiska](https://i.imgur.com/jTjvI6p.png)

Pakollisia kenttiä on toinen energioista, carbs, fat ja protein. Muut voi olla tyhjiä. 

## Validaatio