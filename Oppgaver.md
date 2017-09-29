# Introduksjon

Bli kjent med [konsepter](https://docs.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings) og Api`er. Følg små [5 minutters tutorials](https://docs.microsoft.com/en-us/azure/azure-functions/) fra Microsoft. Det kan være verdt å teste ut debugging, feilhåndtering, logging etc. Oppgavene kan løses først i webportalen til Azure, og så i Visual Studio.
* [Http trigger](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-azure-function)
* [Timer trigger](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-scheduled-function)
* [Github Webhook trigger](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-github-webhook-triggered-function)
* [Blob trigger](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function)
* [Queue trigger](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-storage-queue-triggered-function)
* [Http trigger med output til queue](https://docs.microsoft.com/en-us/azure/azure-functions/functions-integrate-storage-queue-output-binding)

# Hopster

![](https://raw.githubusercontent.com/Forse/faghalvdag-serverless/master/process.jpg)

## Registrering

Registrer laget ditt på [hopster.azurewebsites.net](https://hopster.azurewebsites.net/)

## Generelt

Alle kall som går mot `/api` krever en api-nøkkel. Du må derfor legge det i header eller som query parameter med argument-navn `apiKey`. Har du glemt hva api-nøkkelen din er, får du tak i denne med å gå til din [lagside](https://hopster.azurewebsites.net/team).

## Prosessen/Spillet

Målet er at man skal få tomflasker, fylle de med øl, vente på fermentering og deretter sende de til butikken.

### 1. Få tak i flasker

**Enkeltflasker** `POST /api/conveyorbelt/step`

Denne vil returnere en flaske. Typisk respons ser ca slik ut:

```
{
    "teamId": "c3a6011f-64ca-4e6d-a397-dd4145f1bfb4",
    "beerType": "Pilsner",
    "label": "Freaking Piping Dollar Bill",
    "content": 0,
    "maxContent": 50,
    "state": 0,
    "corkedTime": null,
    "consumeBefore": null,
    "fermentationSeconds": 20,
    "id": "03970389-98fa-4efd-b4a0-a04557f0873c",
    "createdTime": "2017-09-29T08:52:59.6435680+00:00",
    "updatedTime": "2017-09-29T08:52:59.6435683+00:00"
}
```
NB: Det er viktig å merke seg at vi har en begrensning/overraskelse på hvor ofte man kan spørre etter enkeltflasker. Vi oppfordrer dere sterkt til å implementere et samlebånd-konsept. Dere kan dog vente med dette til ende-til-ende-løpet er ferdig. Dette avhenger av hvor raskt dere ønsker å øke poeng-scoren.

**Samlebånd**

Vi ønsker at hvert lag lager en webhook som er starten på samlebåndet. Denne webhooken skal registreres på [lagsiden](https://hopster.azurewebsites.net/team) deres. Derfra kan også samlebåndet startes. Vi vil da `POST`e flasker på samlebåndet med jevne mellomrom. Formatet kommer til å være den samme som for enkeltflasker. Se over.

Her er utfordringen å lagre unna flaskene som kommer og deretter trigge processering av disse. Bruk gjerne en "kø" av noe slag. Blob storage, table storage, database, event hubs, service bus etc. kan være gode alternativer.

### 2. Fyll på flaskene

**Endepunkter**

Fylle på en flaske: 

`POST /api/brewingmachine/fillbottle/{bottleId}`

Når en flaske fylles, blir det mindre og mindre på tanken for den gitte øltypen. *Det er viktig at dere overvåker nivået og fyller opp ved behov.*

Hente nivå på container: 

`GET /api/brewingmachine/level/{beerType}`

Fylle på container: 

`POST /api/brewingmachine/fillContainer/{beerType}`

NB: Fylle på container tar lang tid. Maskinen er ubrukelig i mellomtida.

### 3. Kjør til butikken

Når en flaske er ferdig fermentert, kan sendes til butikken. 

Sende enkeltflasker:
`POST /api/bottleshop/ship/{bottleId}`

Sende kasser:
`POST /api/bottleshop/ship/case`

Denne forventer en `body` på dette formatet:

```
{
	"bottleIds": ["{bottleId1}","{bottleId2}", ... ,"{bottleId24}"]
}
```
NB: Shippe hele kasser gir ekstrapoeng. Hele kasser av samme øltype gir enda mer ekstrapoeng


# Bonusoppgaver
Test ut alternative microservice rammeverk.
* [serverless.com](https://serverless.com/)
* Amazon Lambda