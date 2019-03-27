## Funktsionaalsed nõuded - Mida peab tarkvara tegema
### Iga inimene saab Google'i kasutajaga sisse logida
<table>
<tr>
<th>Test case Scenario ID</th>
    <th>login1</th>
    <th>Test Case Description</th>
    <th>Iga inimene saab Google'i kasutajaga sisse logida</th>
    <th>Eeldus</th>
    <th>Inimesel on Google'i kasutaja</th>
   <th>Prioriteet</th>
    <th>Kõrge</th>
  </tr>
  <tr>
    <th>Nr</th>
    <th>Action</th>
    <th>Inputs</th>
    <th>Expected Output</th>
    <th>Actual Output</th>
    <th>Test Browser</th>
    <th>Test Result</th>
    <th>Test Comments</th>
  </tr>
<tr>
    <th>1</th>
    <th>Launch application</th>
    <th>http://localhost:8080/</th>
    <th>Home leht</th>
    <th>Home leht</th>
    <th>Mozilla Firefox</th>
    <th>Pass</th>
    <th>[27/03/2019 15:06 PM]: Launch successful</th>
  </tr>
<tr>
    <th>2</th>
    <th>Saab vajutada sisselogimise nuppu</th>
    <th>http://localhost:8080/</th>
    <th>Google kontoga sisselogimise leht</th>
    <th>Google kontoga sisselogimise leht</th>
    <th>Mozilla Firefox</th>
    <th>Pass</th>
    <th>[27/03/2019 15:07 PM]: Redirect successful</th>
  </tr>
  <tr>
    <th>3</th>
    <th>Iga inimene saab Google'i kasutajaga sisse logida</th>
    <th>Google'i konto email ja prool</th>
    <th>SignUp või Profile leht</th>
    <th>SignUp</th>
    <th>Mozilla Firefox</th>
    <th>Pass</th>
    <th>[27/03/2019 15:08 PM]: Login successful</th>
  </tr>

</table>

### Esimesel sisselogimisel saab registreerida ennast lehel

<table>
<tr>
 <th>Test case Scenario ID</th>
    <th>registration1</th>
    <th>Test Case Description</th>
    <th>Esimesel sisselogimisel saab registreerida ennast lehel</th>
    <th>Eeldus</th>
    <th>Inimene on loginud esimest korda Google'i kasutajaga sisse</th>
   <th>Prioriteet</th>
    <th>Kõrge</th>
  </tr>
  <tr>
    <th>Nr</th>
    <th>Action</th>
    <th>Inputs</th>
    <th>Expected Output</th>
    <th>Actual Output</th>
    <th>Test Browser</th>
    <th>Test Result</th>
    <th>Test Comments</th>
  </tr>
<tr>
    <th>1</th>
    <th>Register</th>
    <th>firstName, lastName, age, cLvlLangs, bLvlLangs, aLvlLangs, hobbies, bioGraphy</th>
    <th>Profile leht</th>
    <th>Profile leht</th>
    <th>Mozilla Firefox</th>
    <th>Pass</th>
    <th>[27/03/2019 15:20 PM]: Registration successful</th>
  </tr>


</table>

### Kasutaja saab uuendada oma profiili infot

<table>
<tr>
<th>Test case Scenario ID</th>
    <th>update1</th>
    <th>Test Case Description</th>
    <th>Kasutaja saab uuendada oma profiili infot</th>
    <th>Eeldus</th>
    <th>Kasutaja on Profile lehel</th>
    <th>Prioriteet</th>
    <th>Kõrge</th>
  </tr>
  <tr>
    <th>Nr</th>
    <th>Action</th>
    <th>Inputs</th>
    <th>Expected Output</th>
    <th>Actual Output</th>
    <th>Test Browser</th>
    <th>Test Result</th>
    <th>Test Comments</th>
  </tr>
<tr>
    <th>1</th>
    <th>Vajuta "Change personal data" nuppu</th>
    <th>http://localhost:8080/profile</th>
    <th>Andmete uuendamise vorm</th>
    <th>Andmete uuendamise vorm</th>
    <th>Mozilla Firefox</th>
    <th>Pass</th>
    <th>[27/03/2019 15:32 PM]: Form opened successfully</th>
  </tr>
<tr>
    <th>1</th>
    <th>Andmete lisamine vormi ja andmete uuendamise nupu vajutamine</th>
    <th>firstName, lastName, age, cLvlLangs, bLvlLangs, aLvlLangs, hobbies, bioGraphy</th>
    <th>http://localhost:8080/profile</th>
    <th>http://localhost:8080/profile</th>
    <th>Mozilla Firefox</th>
    <th>Pass</th>
    <th>[27/03/2019 15:33 PM]: Updating profile successful</th>
  </tr>
  

</table>

* Kasutaja saab otsida teisi kasutajaid
* Kasutaja saab lisada teisi kasutajaid sõbraks

### Mitte-funktsionaalsed nõuded- Kuidas peab tarkvara toimima
* Kasutaja saab ennast registreerida 20 sekundiga
* Kasutajale meeldib selge kasutajaliides, sest saab aru kuhu vajutama peab
* Kasutaja saab lehekülge vaadata inglise keeles
* Veebileht peab olema kättesaadav kättesaadav brauseris ja mobiilivaates