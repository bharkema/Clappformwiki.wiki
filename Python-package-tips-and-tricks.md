### Projection
Met Projection in de query functie kun je projecten welke data je nodig bent en alleen die data opvragen bij de API. Dit maakt gebruik van dezelfde opmaak als dat je zou gebruiken bij een MongoDB query. Wat hierbij belangrijk is is dat je $data voor de info zet zodat de correcte variabelen gebruikt worden.

Voor meer info kijk hier:

```json
{
  "_id": 0,
  "id": 1,
  "kamers": "$data.aantal_kamers",
  "aantal_kamers": {
    "$add": [
      "$data.aantal_kamers",
      "$data.afstand_tot_ziekenhuis"
    ]
  },
  "afstand": {
    "$add": [
      "$data.afstand_tot_ziekenhuis"
    ]
  }
}

```

### Filter
```json
{
  "data.userid": {
    "$eq": 1
  }
}
```