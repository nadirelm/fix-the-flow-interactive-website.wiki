# Bouwen

Ik heb met behulp van de breakdown die ik heb gemaakt HTML geschreven en heb JavaScript gebruikt voor de interacties.

## Scherm afbeeldingen

De homepagina waar de gebruiker(bedrijfsmedewerker) op zal belanden:

<img width="624" alt="Scherm­afbeelding 2023-12-08 om 01 26 42" src="https://github.com/nadirelm/fix-the-flow-interactive-website/assets/89882216/3b865cef-9e0b-4b12-856b-81a21b8af920">

De formulierpagina:

<img width="647" alt="Scherm­afbeelding 2023-12-08 om 01 29 19" src="https://github.com/nadirelm/fix-the-flow-interactive-website/assets/89882216/922ac857-4c74-4774-bf66-eb9c1ebc501c">

## Code

**HTML**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Crossmarks</title>
    <link href="resources/style/style.css" rel="stylesheet">
</head>

<body>
    <header>
        <span class="menu-btn">≡</span>
        <span class="header-title"> Footprint & handprint </span>
    </header>
    <div class="container">
        <h1>
            Calculator
        </h1>
        <p>
           Met deze calculator kan je je handprint en footprint bereken voor je bedrijf.
        </p>
        <img class="container-img" src="resources/img/calculator.jpeg">

        <form class="calculator-form hidden">
            <label for="vraag1">Vraag 1</label><br/>
            <input id="vraag1" type="text" name="Vraag 1"><br/>

            <label for="vraag2">Vraag 2</label><br/>
            <input id="vraag2" type="text" name="Vraag 2"><br/>

            <label for="vraag3">Vraag 3</label><br/>
            <input id="vraag3" type="text" name="Vraag 3"><br/>

            <label for="vraag4">Vraag 4</label><br/>
            <input id="vraag4" type="text" name="Vraag 4"><br/>

            <button id="submit">Verzenden</button>
            <button onclick="location.reload();">Terug</button>
        </form>

        <button id="calcBtn">Start berekening</button>
    </div>
</body>

<script src="resources/script/microInteraction.js"></script>

</html>
```


**JavaScript**

```
const calcBtn = document.getElementById('calcBtn');
const conImg = document.querySelector('.container-img');
const calcForm = document.querySelector('.calculator-form');

calcBtn.addEventListener("click", function(){
    conImg.classList.toggle('hidden');
    calcBtn.classList.toggle('hidden');
    calcForm.classList.toggle('hidden');
})

```
