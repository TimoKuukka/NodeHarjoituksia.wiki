# Sivujen dynaaminen data

Eri sivujen dynaaminen data luodaan `app.js`-tiedoston reitityslohkoissa. Tietojen hakemiseen on luotu erilliset moduulit, jotta työt voidaan jakaa usemman sovelluskehittäjän kesken siten, että kukin koodaa omaa tiedostoaan. Tällöin vältytään yhdistämisvirheiltä (merge conflict). Seuraavissa kaavioissa on kuvattu, mitä tiedostoja, Handlebars-paikkamerkkejä ja näkymiä tai tauluja tietojen tuottamiseen tarvitaan.

![index-app-db](https://github.com/TimoKuukka/NodeHarjoituksia/blob/main/Index-app-db.png)


Kotisivun renderöintiin tarvittavan datan hakemisessa SQL-lause on määritelty tiedostossa `getHomePageData.js`

Kotisivun dynaaminen data renderöidään `app.js`-tiedostossa seuraavasti:

```
// Route to home page 
app.get('/', (req, res) => {

    let homePageData = {
        'price': 0,
        'wind': 0,
        'temperature': 0
    };

    cprice.getCurrentPrice().then((resultset) => {

        // Set the price value to the data object
        homePageData.price = resultset.rows[0]['price']
        
        // Render index.handlebars and send dynamic data to the page
        res.render('index', homePageData)
    })
});
```

## Sähkön hinta tunneittain sivu

Tämän sivun data saadaan samasta lähteestä ja lähes samalla funktiolla, kuin kotisivunkin data:

![priceHourly](https://github.com/TimoKuukka/NodeHarjoituksia/blob/main/priceHourly.png)

Kyselyn tulosjoukosta luetaan kuitenkin kaikki rivit ja renderöidään ne html-taulukoksi.