# 📅 04-12-2023 | User Story & Gebruiker

EINDRESULTAAT: https://itsvalyria.github.io/fix-the-flow-interactive-website/contact.html

Hier meer informatie over waar de onderstaande wireflow op is gebaseerd.

**Gebruiker:** ```De buurtbewoners van Amsterdam West.``` <br>
**User Stoty:** ```Als stichting of bewoner kan ik een initiatief aanmelden via een contactformulier op de website.```

# 📅 04-12-2023 | Wireflow

Ik heb eigenlijk twee verschillende scenario's uitgebeeld voor mijn wireflow, bekijk ze hieronder!

![image](https://github.com/itsValyria/fix-the-flow-wireflow/assets/76444716/618e63b6-70fb-4ecd-bf83-8bde8d377969)

# 📅 07-12-2023 | Wireflow

Vandaag heb ik de JavaScript voor deze wireflow geschreven, enkel alleen voor de bovenste rij. De invalid e-mail ben ik nog niet aan begonnen wegens tijdgebrek.

Ik heb hierbij de volgende bronnen geraadpleegt:
1. [MDN - Blur event](https://developer.mozilla.org/en-US/docs/Web/API/Element/blur_event)
2. [MDN - classList property](https://developer.mozilla.org/en-US/docs/Web/API/Element/classList)
3. Op het einde een klein beetje trouble shooting (= het ook toepassen op de dropdown) met mijn vriend ^^

Eerst maak ik een item voor de form aan. In dit geval is het een text input voor de voornaam van de persoon die de form invult. Hier voeg ik een ID aan toe zodat ik deze in de JavaScript code kan aanroepen.

```html
<label for="fname">Voornaam<span>*</span></label>
<input type="text" id="vnaam" name="voornaam" placeholder="Jouw voornaam.." required>
```

Dan schrijf ik de JavaScript die dus met het ID dit stukje code aanroept. Wanneer de element out of focus gaat (ook wel blurred genoemd) voert de functie ```checkIfEmpty``` uit.

```js
let vnaam = document.getElementById('vnaam');
vnaam.addEventListener('blur', () => {
  checkIfEmpty(vnaam);
});
```

Hier declare ik wat de functie ```checkIfEmpty``` nou eigenlijk doet. Hij kijkt of de element value 0 is, of te wel, leeg. Indien dit het geval is, triggered hij de class ```form__invalid--visible``` waardoor de border van het veld rood wordt. Indien er wel wat in het veld staat,  dus de input value is **niet** 0, dan haalt hij die class weg, als die er was door bijvoorbeeld een vorige poging.

```js
function checkIfEmpty(element) {
  if(element.value == null || element.value == '') {
    element.classList.add('form__invalid--visible')
    document.getElementById('invalidFieldMessage').classList.add('form__invalid--message');
  } else {
    element.classList.remove('form__invalid--visible')
    document.getElementById('invalidFieldMessage').classList.remove('form__invalid--message');
  }
}
```

Zie hier het eindresultaat:

![image](https://github.com/itsValyria/fix-the-flow-wireflow/assets/76444716/0e8676c8-ab08-44ee-ab27-47b3a8c7fb56)
![image](https://github.com/itsValyria/fix-the-flow-wireflow/assets/76444716/7d128592-9bed-4740-a9ea-7651d3713404)

PS: De focus ring is hier oranje en hoort zwart te zijn, dit moet ik nog aanpassen. Hij was eerst wel zwart, maar toen magisch niet meer!

# 📅 20-12-2023 | Feedforward, feedback & Zero State

### Feedforward
Wat gaat er gebeuren? Hoe bereik je dat?

Als feedforward gebruik ik bijvoorbeeld de sterretjes die aangeven dat een veld verplicht is. Dit laat zien dat als je deze niet voldoet, je feedback kunt verwachten. Zie de foto hieronder als voorbeeld.

![image](https://github.com/itsValyria/fix-the-flow-wireflow/assets/76444716/9c920462-a9bf-4df5-90dd-6a103c2c0f9d)

### Feedback
Wat is er gebeurd? Hoe ging dat?

Als feedback heb ik in de contact form een error message en een rode border die laten zien dat je iets vergeten bent.

![image](https://github.com/itsValyria/fix-the-flow-wireflow/assets/76444716/5a5aad73-329b-423a-8b67-df5d4ecfbe4e)

Als je het formulier wel geheel invult, word je doorgestuurd naar een pagina die bevestigt dat je het goed hebt ingevuld en een bedankje geeft.

![image](https://github.com/itsValyria/fix-the-flow-wireflow/assets/76444716/1bab3730-4b4f-47ca-9b51-729af2c00519)

![image](https://github.com/itsValyria/fix-the-flow-wireflow/assets/76444716/b88e9497-f805-4750-8edc-3d290b224552)

### Zero State
Bij de Zero State heb ik gebruik gemaakt van de normale, rustige kleuren van de website. Er is nog niks ''gebeurd'' als het ware. De Zero State van het contactformulier ziet zo uit.

![image](https://github.com/itsValyria/fix-the-flow-wireflow/assets/76444716/af6f5e7f-145d-402e-9229-7eb600a44871)
