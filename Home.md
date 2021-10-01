[System](System)
# Installerings guide GIDD

## Krav for installering

- [git](https://github.com/git-guides/install-git)

### Frontend

- [Node package manager (npm)](https://www.npmjs.com/get-npm)

### Backend

- [Java 11 eller senere](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)

## Installering

Før installering kan begynne, må prosjektet klones fra gitlab. Det gjøres ved å gå inn i en mappe i terminalen og skrive:

```
git clone https://gitlab.stud.idi.ntnu.no/martsha/idatt2106_2021_3.git
```

En mappe kalt idatt2106_2021_3 blir opprettet av kommandoen over. Den inneholder hele prosjektet. For å gå inn i mappen skriv:

```
cd idatt2106_2021_3
```

### Frontend

Lag en fil med navn config.json i mappen kalt frontend (inni idatt2106_2021_3). I config.json skal dette legges inn:

```
{
  "googleAPIKey": "ExampleAPIKey"
}
```

Der en google api key må legges inn istedenfor ExampleAPIKey.\
Videre går man inn i terminalen, og skriver:

```
cd frontend
npm install
```

Node-sass kan gi litt problemer basert på hvilken versjon av node man har, om det skulle være problemer å laste det ned, kjør dette istedenfor kommandoene over. Men det skal i teorien ikke være nødvendig:

```
cd frontend
npm install node-sass --force
npm rebuild node-sass --force
npm install
```

En ressurs for å løse eventuelle problemer ligger her: [node-sass](https://www.npmjs.com/package/node-sass)

### Backend

Først må mysql database og e-postkonto legges til. Da må man til resources mappen, som man kommer til ved å kjøre:

```
cd backend/src/main/resources
```

Fra idatt2106_2021_3 mappen.
Lag så en fil kalt config.properties. Der linje 1 er url-en til databasen, linje 2 er brukernavn til databasen, linje 3 er passord til databasen, linje 4 er brukernavn til e-postadresse og linje 5 er passord til e-postadresse:

```
jdbc:mysql://exampleURL:examplePortNumber/
exampleDatabaseUsername
exampleDatabasePassword
exampleEmailUsername
exampleEmailPassword
```

## Kjøring

Instruksene under antar at man allerede er i idatt2106_2021_3 i terminalen.\
For å faktisk bruke applikasjonen ordentlig må både frontend og backend kjøres i hvert sitt separate terminalvindu.

### Frontend

Sørg for å være i frontend-mappen, så fra idatt2106_2021_3 mappen, skriv:

```
cd frontend
npm run serve
```

Gå inn på nettleser på localhost:3000

### Backend

For å kunne kjøre backend må maven være installert og man må ha JAVA_HOME i miljøvariablene sine satt til der java installasjonsfilen er (mappen med bin-mappen i). Deretter, fra idatt2106_2021_3 mappen må man skrive:

```
cd backend
./mvnw spring-boot:run 
```

eller hvis det feiler:

```
cd backend
.\mvnw spring-boot:run 
```