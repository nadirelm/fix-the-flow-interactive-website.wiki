# Bouwen
Link:
https://nadirelm.github.io/fix-the-flow-interactive-website/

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
**CSS**

```
/*google font*/
@import url('https://fonts.googleapis.com/css2?family=Lato:wght@300;400;700&display=swap');

/*reset*/
*{
    font-family: 'Lato', sans-serif;
    padding: 0;
    margin: 0;
}
p{
    color: #414141;
}
input{
    font-size: 18px;
    width: 100%;
    height: 50px;
    border-radius: 8px;
    border: 1px solid #000;
    margin: 5px 0 10px 0;
}
button{
    font-size: 18px;
    cursor: pointer;
    width: 100%;
    height: 50px;
    border-radius: 8px;
    border: none;
    color: #ffffff;
    background-color: #97d078;
    margin: 10px 0 10px 0;
}
header{
    border-bottom: 1px solid #e3e3e3;
}
.header-title{
}
.hidden{
    display: none;
}
.container{
    max-width: 600px;
    padding: 5px;
}
.container-img{
    margin: 10px 0 10px 0;
    max-width: 600px;
    width: 100%;
    border-radius: 8px;
}
.menu-btn{
    font-size: 50px;
    vertical-align: middle;
    margin: 5px;
}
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

## Fase 2
Ik heb verder gebouwd en heb er een stappen formulier aan toegevoegd. Dit formulier laat zien bij welke stap je bent en is gemaakt met behulp van JavaScript. Je kan ook van tevoren zien welke onderwerpen het zijn boven de stappen. Ik heb eerder afgesproken om animatie toe te voegen aan mijn formulier dat heb ik gedaan in deze formulier. Hij maakt een smooth transitie als er op volgende of vorige word gedrukt.

<img width="430" alt="Scherm­afbeelding 2023-12-20 om 11 10 16" src="https://github.com/nadirelm/fix-the-flow-interactive-website/assets/89882216/12f090f7-e3cf-49d1-834e-f0aff7c2fc06">

**voorbeeld stap 2**

<img width="430" alt="Scherm­afbeelding 2023-12-20 om 11 13 29" src="https://github.com/nadirelm/fix-the-flow-interactive-website/assets/89882216/542c7556-f606-4d32-b4a1-7d9f4c936ac3">

## Code

**HTML**

``` HTML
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

<div class="container-form">
    <div class="progress-bar">
        <div class="step">
            <p>
                Bedrijf
            </p>
            <div class="bullet">
                <span>1</span>
            </div>
            <div class="check fas fa-check"></div>
        </div>
        <div class="step">
            <p>
                Contact
            </p>
            <div class="bullet">
                <span>2</span>
            </div>
            <div class="check fas fa-check"></div>
        </div>
        <div class="step">
            <p>
                C02
            </p>
            <div class="bullet">
                <span>3</span>
            </div>
            <div class="check fas fa-check"></div>
        </div>
        <div class="step">
            <p>
                Verzenden
            </p>
            <div class="bullet">
                <span>4</span>
            </div>
            <div class="check fas fa-check"></div>
        </div>
    </div>
    <div class="form-outer">
        <form action="#">
            <div class="page slide-page">
                <div class="title">
                    Bedrijf:
                </div>
                <div class="field">
                    <div class="label">
                        Bedrijfsnaam
                    </div>
                    <input type="text">
                </div>
                <div class="field">
                    <div class="label">
                        Personeel
                    </div>
                    <input type="number">
                </div>
                <div class="field">
                    <button class="firstNext next">Volgende</button>
                </div>
            </div>
            <div class="page">
                <div class="title">
                    Contact Info:
                </div>
                <div class="field">
                    <div class="label">
                        Email
                    </div>
                    <input type="text">
                </div>
                <div class="field">
                    <div class="label">
                        Telefoonnummer
                    </div>
                    <input type="Number">
                </div>
                <div class="field btns">
                    <button class="prev-1 prev">Vorige</button>
                    <button class="next-1 next">Volgende</button>
                </div>
            </div>
            <div class="page">
                <div class="title">
                    C02 Uitstoot
                </div>
                <div class="field">
                    <div class="label">
                        C02 in kg
                    </div>
                    <input type="number">
                </div>
                <div class="field">
                    <div class="label">
                        Grootste uitstoot
                    </div>
                    <select>
                        <option>Auto(s)</option>
                        <option>Energie</option>
                        <option>Anders</option>
                    </select>
                </div>
                <div class="field btns">
                    <button class="prev-2 prev">Vorige</button>
                    <button class="next-2 next">Volgende</button>
                </div>
            </div>
            <div class="page">
                <div class="title">
                    Werknemer:
                </div>
                <div class="field">
                    <div class="label">
                        Voornaam
                    </div>
                    <input required type="text">
                </div>
                <div class="field">
                    <div class="label">
                        Achternaam
                    </div>
                    <input required type="password">
                </div>
                <div class="field btns">
                    <button class="prev-3 prev">Vorige</button>
                    <button class="submit">Verzenden</button>
                </div>
            </div>
        </form>
    </div>
</div>
</body>

<script src="resources/script/form.js"></script>

</html>

```

**CSS**
```
/*google font*/
@import url('https://fonts.googleapis.com/css2?family=Lato:wght@300;400;700&display=swap');
:root{
    --green: #97D078FF;
}
/*reset*/
*{
    font-family: 'Lato', sans-serif;
    padding: 0;
    margin: 0;
}
p{
    color: #414141;
}
input{
    font-size: 18px;
    width: 100%;
    height: 50px;
    border-radius: 8px;
    border: 1px solid #000;
    margin: 5px 0 10px 0;
}
button{
    font-size: 18px;
    cursor: pointer;
    width: 100%;
    height: 50px;
    border-radius: 8px;
    border: none;
    color: #ffffff;
    background-color: var(--green);
    margin: 10px 0 10px 0;
}
header{
    border-bottom: 1px solid #e3e3e3;
}

.header-title{
}
.hidden{
    display: none;
}
.container{
    max-width: 600px;
    padding: 5px;
}
.container-img{
    margin: 10px 0 10px 0;
    max-width: 600px;
    width: 100%;
    border-radius: 8px;
}
.menu-btn{
    font-size: 50px;
    vertical-align: middle;
    margin: 5px;
}

/*form*/
.mario{
    position: absolute;
    top: 100px;
    left: 50px;
    z-index: 999;
    animation: rotation linear 2s infinite;
}
@keyframes rotation {
    50% {transform: rotate(30deg);}
}
::selection {
    color: #fff;
    background: var(--green);
}
.container-form {
    width: 330px;
    background: #fff;
    text-align: center;
    border-radius: 5px;
    padding: 50px 35px 10px 35px;
}
.container-form header {
    font-size: 35px;
    font-weight: 600;
    margin: 0 0 30px 0;
}
.container-form .form-outer {
    width: 100%;
    overflow: hidden;
}
.container-form .form-outer form {
    display: flex;
    width: 400%;
}
.form-outer form .page {
    width: 25%;
    transition: margin-left 0.3s ease-in-out;
}
.form-outer form .page .title {
    text-align: left;
    font-size: 25px;
    font-weight: 500;
}
.form-outer form .page .field {
    width: 330px;
    height: 45px;
    margin: 45px 0;
    display: flex;
    position: relative;
}
form .page .field .label {
    position: absolute;
    top: -30px;
    font-weight: 500;
}
form .page .field input {
    height: 100%;
    width: 100%;
    border: 1px solid lightgrey;
    border-radius: 5px;
    padding-left: 15px;
    font-size: 18px;
}
form .page .field select {
    width: 100%;
    padding-left: 10px;
    font-size: 17px;
    font-weight: 500;
}
form .page .field button {
    width: 100%;
    height: calc(100% + 5px);
    border: none;
    background: var(--green);
    margin-top: -20px;
    border-radius: 5px;
    color: #fff;
    cursor: pointer;
    font-size: 18px;
    font-weight: 500;
    letter-spacing: 1px;
    text-transform: uppercase;
    transition: 0.5s ease;
}
form .page .field button:hover {
    background: #000;
}
form .page .btns button {
    margin-top: -20px !important;
}
form .page .btns button.prev {
    margin-right: 3px;
    font-size: 17px;
}
form .page .btns button.next {
    margin-left: 3px;
}
.container-form .progress-bar {
    display: flex;
    margin: 40px 0;
    user-select: none;
}
.container-form .progress-bar .step {
    text-align: center;
    width: 100%;
    position: relative;
}
.container-form .progress-bar .step p {
    font-weight: 500;
    font-size: 18px;
    color: #000;
    margin-bottom: 8px;
}
.progress-bar .step .bullet {
    height: 25px;
    width: 25px;
    border: 2px solid #000;
    display: inline-block;
    border-radius: 50%;
    position: relative;
    transition: 0.2s;
    font-weight: 500;
    font-size: 17px;
    line-height: 25px;
}
.progress-bar .step .bullet.active {
    border-color: var(--green);
    background: var(--green);
}
.progress-bar .step .bullet span {
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
}
.progress-bar .step .bullet.active span {
    display: none;
}
.progress-bar .step .bullet:before,
.progress-bar .step .bullet:after {
    position: absolute;
    content: "";
    bottom: 11px;
    right: -51px;
    height: 3px;
    width: 44px;
    background: #262626;
}
.progress-bar .step .bullet.active:after {
    background: var(--green);
    transform: scaleX(0);
    transform-origin: left;
    animation: animate 0.3s linear forwards;
}
@keyframes animate {
    100% {
        transform: scaleX(1);
    }
}
.progress-bar .step:last-child .bullet:before,
.progress-bar .step:last-child .bullet:after {
    display: none;
}
.progress-bar .step p.active {
    color: var(--green);
    transition: 0.2s linear;
}
.progress-bar .step .check {
    position: absolute;
    left: 50%;
    top: 70%;
    font-size: 15px;
    transform: translate(-50%, -50%);
    display: none;
}
.progress-bar .step .check.active {
    display: block;
    color: #fff;
}

```

**JavaScript**

```JS
const mario = document.querySelector(".mario");
const slidePage = document.querySelector(".slide-page");
const nextBtnFirst = document.querySelector(".firstNext");
const prevBtnSec = document.querySelector(".prev-1");
const nextBtnSec = document.querySelector(".next-1");
const prevBtnThird = document.querySelector(".prev-2");
const nextBtnThird = document.querySelector(".next-2");
const prevBtnFourth = document.querySelector(".prev-3");
const submitBtn = document.querySelector(".submit");
const progressText = document.querySelectorAll(".step p");
const progressCheck = document.querySelectorAll(".step .check");
const bullet = document.querySelectorAll(".step .bullet");
let current = 1;

nextBtnFirst.addEventListener("click", function (event) {
    event.preventDefault();
    slidePage.style.marginLeft = "-25%";
    bullet[current - 1].classList.add("active");
    progressCheck[current - 1].classList.add("active");
    progressText[current - 1].classList.add("active");
    current += 1;
});
nextBtnSec.addEventListener("click", function (event) {
    event.preventDefault();
    slidePage.style.marginLeft = "-50%";
    bullet[current - 1].classList.add("active");
    progressCheck[current - 1].classList.add("active");
    progressText[current - 1].classList.add("active");
    current += 1;
});
nextBtnThird.addEventListener("click", function (event) {
    event.preventDefault();
    slidePage.style.marginLeft = "-75%";
    bullet[current - 1].classList.add("active");
    progressCheck[current - 1].classList.add("active");
    progressText[current - 1].classList.add("active");
    current += 1;
});
submitBtn.addEventListener("click", function () {
    bullet[current - 1].classList.add("active");
    progressCheck[current - 1].classList.add("active");
    progressText[current - 1].classList.add("active");
    current += 1;
    setTimeout(function () {
        alert("Jouw hand/footprint is verzonden!");
        location.reload();
    }, 800);
});

prevBtnSec.addEventListener("click", function (event) {
    event.preventDefault();
    slidePage.style.marginLeft = "0%";
    bullet[current - 2].classList.remove("active");
    progressCheck[current - 2].classList.remove("active");
    progressText[current - 2].classList.remove("active");
    current -= 1;
});
prevBtnThird.addEventListener("click", function (event) {
    event.preventDefault();
    slidePage.style.marginLeft = "-25%";
    bullet[current - 2].classList.remove("active");
    progressCheck[current - 2].classList.remove("active");
    progressText[current - 2].classList.remove("active");
    current -= 1;
});
prevBtnFourth.addEventListener("click", function (event) {
    event.preventDefault();
    slidePage.style.marginLeft = "-50%";
    bullet[current - 2].classList.remove("active");
    progressCheck[current - 2].classList.remove("active");
    progressText[current - 2].classList.remove("active");
    current -= 1;
});


document.addEventListener('keydown', (e) => {
    e = e || window.event;
    if (e.keyCode === 38) {

        //up
        // Value top ophalen van mario.
        let value = window.getComputedStyle(mario)
            .getPropertyValue('top');
        // Px verwijderen zodat ik het met elkaar kan optellen.
        let total = parseInt( value, 10 ) - parseInt( "50px", 10 ) + "px";
        // Toepassen op mario.
        mario.style.top = total;

    } else if (e.keyCode === 40) {

        //down
        // Value top ophalen van mario.
        let value = window.getComputedStyle(mario)
            .getPropertyValue('top');
        // Px verwijderen zodat ik het met elkaar kan optellen.
        let total = parseInt( value, 10 ) + parseInt( "50px", 10 ) + "px";
        // Toepassen op mario.
        mario.style.top = total;

    } else if (e.keyCode === 37) {

        //left
        // Value top ophalen van mario.
        let value = window.getComputedStyle(mario).getPropertyValue('left');
        // Px verwijderen zodat ik het met elkaar kan optellen.
        let total = parseInt( value, 10 ) - parseInt( "50px", 10 ) + "px";
        // Toepassen op mario.
        mario.style.left = total;

    } else if (e.keyCode === 39) {

        //right
        // Value top ophalen van mario.
        let value = window.getComputedStyle(mario)
            .getPropertyValue('left');
        // Px verwijderen zodat ik het met elkaar kan optellen.
        let total = parseInt( value, 10 ) + parseInt( "50px", 10 ) + "px";
        // Toepassen op mario.
        mario.style.left = total;

    }
})

```



