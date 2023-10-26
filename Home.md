# Sivujen dynaaminen data

![https://raw.githubusercontent.com/TimoKuukka/NodeHarjoituksia/main/Index-app-db.png](Index-app-db)


Kotisivun renderöintiin tarvittavan datan hakemisessa SQL-lause on määritelty tiedostossa 'getPriceData.js'

Kotisivun dynaaminen data renderöidään 'app.js'-tiedostossa seuraavasti:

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
