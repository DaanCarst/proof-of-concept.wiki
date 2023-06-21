# Developen

Dit project ben ik veel bezig geweest met coderen in onder andere css, html, js & EJS.

## Time

Dit project ben ik begonnen door met onder andere javascript een klok te maken zodat je de live tijd kan zien van hoelaat het is. Hiervoor heb ik dus JavaScript gebruikt om de klok zelf te maken en CSS om deze klok te stylen.

``` JS
function startTime() {
    var today = new Date();
    var hr = today.getHours();
    var min = today.getMinutes();
    hr = (hr == 0) ? 12 : hr;
    hr = (hr > 12) ? hr - 12 : hr;
    hr = checkTime(hr);
    min = checkTime(min);
    document.getElementById("clock").textContent = hr + ":" + min;
    
    var months = ['Januari', 'Februari', 'Maart', 'April', 'Mei', 'Juni', 'Juli', 'Augustus', 'September', 'Oktober', 'November', 'December'];
    var days = ['Zondag', 'Maandag', 'Dinsdag', 'Woensdag', 'Donderdag', 'Vrijdag', 'Zaterdag'];
    var curWeekDay = days[today.getDay()];
    var curDay = today.getDate();
    var curMonth = months[today.getMonth()];
    var curYear = today.getFullYear();
    var date = curWeekDay+", "+curDay+" "+curMonth+" "+curYear;
    document.getElementById("date").textContent = date;
    
    var time = setTimeout(function(){ startTime() }, 500);
}
function checkTime(i) {
    if (i < 10) {
        i = "0" + i;
    }
    return i;
}
startTime();
```
Hierboven staat de javascript code die ik heb gebruikt om mijn klok te maken, hierin maak ik onder andere verschillende variablen aan waarmee ik de tijd dus makkelijk heb kunnen laten zien.

## EJS

Ook heb ik dit project EJS gebruikt om data te kunnen laten zien uit de API die ik heb gekregen van Simplicate.

```HTML
<% data.data.forEach(function(organization) { %>
   <p class="partner-name"><%= organization.name %> <span class="since"><%= organization.created_at %></span></p> 
<% }); %>
```
Hierboven staat de EJS code die ik heb gebruikt, hierin staat een simpele for each loop waarmee ik de naam van een organization op haal en de datum van wanneer hun partners zijn geworden.

## CSS

### Grid
```CSS
.container {
    width: 80%;
    height: 80%;
    display: grid;
    grid-template-columns: 1fr 1.5fr;
    grid-template-rows: 1fr 1fr;
    grid-template-areas: 
    "header footer"
    "main footer";
    gap: 5em;
  }
```
Hierboven staat het grid dat ik heb gebruikt om mijn blokken te kunnen tonen in mijn project.

### :root
```CSS
:root {
    --c-white: white;
    --c-black: black;
  
    --c-purple: #6557b8;
    --c-dark-purple: #352484;
    --c-yellow: #f9c700;
    --c-light: #eeecfb;
  }
```

Hier staan de kleuren die ik heb gebruikt in mijn root, dit zijn vooral de kleuren uit hun huisstijl.

## Server JS
```JS
app.get('/', (req, res) => {
  const url = "https://demofdnd.simplicate.nl/api/v2/crm/organization?limit=11"; 
  // const urlbirthday = "https://demofdnd.simplicate.nl/api/v2/crm/person?limit=100";  // Replace with the actual API endpoint URL
  const headers = {
    'Authentication-Key': "gS7sibGSth6GQfDkGdLx9AU8T3cj1DoB",
    'Authentication-Secret': "eiZOT04oWOcQUg2XEzkiI42XyvNInifc"
  }
 
  // Make the API request using fetch and the headers
  fetch(url, { headers })
    .then(response => {
      if (!response.ok) {
        throw new Error("Request failed with status " + response.status);
      }
      return response.json();
    })
    // fetch(urlbirthday, { headers })
    // .then(response => {
    //   if (!response.ok) {
    //     throw new Error("Request failed with status " + response.status);
    //   }
    //   return response.json();
    // })

    .then(data => {
      // Render the EJS view with the fetched data
      res.render('index', { data });
      const dataArray = data.data;
      console.log(data);
    })
    .catch(error => {
      // Handle any errors that occurred during the request
      console.error(error);
      res.status(500).send('Error occurred');
    });
});
```

Hier staat de code die ik heb gebruikt om mijn pagina te tonen en deze te connecten met de Simplicate API. Ik was hier best lang mee bezig omdat ik ook niet wist hoe ik bij een API kon komen met een key. Dit is mij uiteindelijk gelukt door te kijken op internet. Ook staat er nu nog veel uigecomment omdat ik bezig was met het nesten van een tweede api link.