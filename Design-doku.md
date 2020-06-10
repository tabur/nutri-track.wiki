## Johdanto

Sivuston ydintarkoitus on mahdollistaa käyttäjille heidän syömänsä ruoan ravintosisällön ja kalorien seuranta sekä painonhallinta.

# Yleistä

## Toiminnallisuusvaatimukset

1. tason vaatimuksia on sisäänkirjautuminen järjestelmään salasanalla, syödyn ruoan lisääminen omaan päiväkirjaan, pystyminen poistamaan ruoan päiväkirjasta ja uuden ruoan luominen ja ruoan poistaminen kannasta sekä ruoan tietojen editoiminen.

2. tasolla reseptien luominen, henkilökohtaiset tavoitteet käyttäjälle kuten tavoitepaino, päivittäiset kalorit, rasvat ja proteiinit, paljon käytetyt ruoat näkymä aterian lisäämiseen.

## Hakemisto- ja tiedostorakenne

Varmaan paras että seurataan kurssin mallia, eli erilliset backend and frontend kansiot juuressa, ja frontendin alla public, src ja layout. Backendin rakenne tbd. Koitetaan myös pitää kiinni siitä, että jokaisessa tiedostossa on vaan 1 luokka / komponentti että pysyy systeemi paremmin hahmotettavana.

## Käytetyt teknologiat

React, node ja express varmaankin, mutta mites kanta?

# Backend

## Tietorakenne

Päivä - sisältää päivämäärän ja ruokailuja

Ruokailu sisältää kentät id, ruoka ja määrä

Ruoka sisältää id, valmistajan, kuvauksen, energia, hiilihydraatit, sokerin, kuidun, rasvan kokonaismäärän ja tyydyttyneet ja epätyydyttyneet rasvat, proteiinin ja suolan. Sokeria ja kuitua ei voi olla yli hiilihydraattien kokonaismäärää, kuten ei myöskään eriteltyjä rasvoja enempää kuin kokonaisrasvaa. Kentistä id, valmistaja, kuvaus, energia, hiilarit, rasva ja proteiini ovat vaadittuja. Arvot eivät saa olla negatiivisia.

Käyttäjä - id, sähköposti, salasana, tavoite-energia, hiilihydraatit, proteiini, rasva, tavoitepaino, tavoiteltu painon muutostahti, tavoiteravintoarvot, historia, päivät. Sähköposti ajaa käyttäjätunnuksen asiaa. Ainoastaan id, sähköposti ja salasana ovat pakollisia kenttiä. Muutostahti on kiloa viikossa ja voi olla negatiivinen.

Historia - käyttäjäid, tietojen lisäyspäivä, paino, vyötärönympärys, rinnanympärys, niskanympärys

Energia on parasta tallentaa jouleina ja näyttää käyttäjän preferenssin mukaan joko jouleina tai kaloreina. Muunnos on 1 cal = 4,184J.

    Day
    date Date
    meal Meal

    Meal
    id UUID
    food food
    amount float

    Food
    id UUID
    info json {
    manufacturer text
    description text
    energy float
    carbs float
    sugar float
    fiber float
    fat float
    saturated float
    unsaturated float
    protein float
    salt float
    }

    User
    id UUID
    email varchar
    password varchar
    targetenergy float
    targetprotein float
    targetfat float
    targetcarbs float
    targetweight float
    targetrate float
    history history
    days day  

    History
    userId UUID
    date Date
    weight float
    waist float
    chest float
    neck float

# Frontend

## Tarvittavat näkymät

1. vaiheessa Sisäänkirjautuminen, kalenterinäkymä, syödyn ruoan lisääminen kalenteriin, uuden ruoan lisääminen kantaan.

2. vaihe reseptin luominen, rekisteröityminen, ruoan editoiminen

3. vaihe Tilastonäkymä D3.js, data driven documents

## Toiminnallisuus

### Sisäänkirjautumisnäkymä

Kentät käyttäjätunnukselle ja salasanalle, Login avaa päivänäkymän tälle päivälle. Rekisteröitymislinkki vie käyttäjätilinluomisnäkymään

### Päivänäkymä
![Kalenteri layout](https://i.imgur.com/VfS83y3.png)

Ruokalistan yläpuolella olevat nuolet menevät edelliseen ja seuraavaan päivään. Keskellä olevaa päivämäärää painamalla saa esiin kalenterin, josta voi siirtyä pidemmälle helpommin. Ruokalistan ruoan nimeä klikkaamalla aukeaa popup josta voi editoida ruoan määrää. Add food aukaisee ruoan lisäys näkymän. Rivin lopussa olevaa äksää painamalla rivi poistetaan.

Ruokalistan rivin ravintotiedot perustuvat ruoan per 100g arvoihin, joista ruoan määrän mukaan lasketaan rivin arvot. Kokonaismäärään ynnätään jokaisen pystyrivin arvot.

### Ruoan lisäys kantaan
![ruoan lisäys leiska](https://i.imgur.com/jTjvI6p.png)

Pakollisia kenttiä on toinen energioista, carbs, fat ja protein. Muut voi olla tyhjiä. Add new food lisää ruoan kantaan, cancel palauttaa tätä kutsuneeseen näkymään.

### Olemassaolevan ruoan editointi

Käyttää ruoan lisäämisformia, populoidaan hakemalla ruoan id:n perusteella kannasta tiedot.

### Aterian lisääminen päivään

Hakukenttään syötetyn termin perusteella haetaan ruoista manufacturer ja description kenttien perusteella mahdollisia sopivia ruokia ja näytetään ne listassa, mistä voi valita sopivan. Valitun ruoan ravintosisältö näytetään listan vieressä. Jos sopiva ruoka löytyy listasta, käyttäjä valitsee syödyn määrän ruokaa ja lisää ruoan päivään. Jos sopivaa ruokaa ei löydy, voi käyttäjä lisätä uuden ruoan tai jos ruoan arvot ovat virheelliset, voi sitä editoida.

## Validaatio