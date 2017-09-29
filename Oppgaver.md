# Introduksjon

Bli kjent med [konsepter](https://docs.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings) og Api`er. Følg små [5 minutters tutorials](https://docs.microsoft.com/en-us/azure/azure-functions/) fra Microsoft. Det kan være verdt å teste ut debugging, feilhåndtering, logging etc. Oppgavene kan løses først i webportalen til Azure, og så i Visual Studio.
* [Http trigger](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-azure-function)
* [Timer trigger](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-scheduled-function)
* [Github Webhook trigger](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-github-webhook-triggered-function)
* [Blob trigger](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function)
* [Queue trigger](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-storage-queue-triggered-function)
* [Http trigger med output til queue](https://docs.microsoft.com/en-us/azure/azure-functions/functions-integrate-storage-queue-output-binding)

# Hopster

## Registrering
* Registrer laget ditt på [hopster.azurewebsites.net](https://hopster.azurewebsites.net/)

## Generelt om api-er

Alle kall som går mot `/api` krever en api-nøkkel. Du må derfor legge det i header eller som query parameter med argument-navn `apiKey`. Har du glemt hva api-nøkkelen din er, får du tak i denne med å gå til din lagside: [hopster.azurewebsites.net/team](https://hopster.azurewebsites.net/team)

### 1. Få tak i flasker

**Enkeltflasker**

Endepunkt: `/api/`

**Samlebånd**

### 2. Fyll på flaskene



### 3. Kjør til butikken


* Opprett en funksjon som aksepterer mottak av flasker. Husk detaljert logging om noe skulle gå galt.
* Deploy om du jobber lokalt på egen maskin. Lagre adressen til funksjonen på lagets side.
* Start transportbåndet og se at du klarer å motta flasker.
* Lagre innholdet til table storage. Verifiser Azure Storage Explorer.
* Videresend innholdet til en egen kø.
* Kall api-funksjonen for å fylle på flasken, og oppdater tilsvarende i table storage.
* ..

# Bonusoppgaver
Test ut alternative microservice rammeverk.
* [serverless.com](https://serverless.com/)
* Amazon Lambda