## Eindgebruikers van de Ocean Cleanup Dashboard

Het dashboard van de Ocean Cleanup is bedoeld voor iedereen die over de Ocean Cleanup wil leren. Hierdoor moet er rekening gehouden worden met alle soorten gebruikers die er bestaan. Progressive enhancement, accessibility en een goede performance zijn een must.


## Lighthouse test

![image](https://github.com/r20222/choices-choices-justify-your-tech-stack/assets/101579892/156edb6f-7122-448a-95a2-73593fb00114)

### Performance
![image](https://github.com/r20222/choices-choices-justify-your-tech-stack/assets/101579892/3b544448-d9f9-4d78-8d5c-9897e72d8844)


De performance van het Dashboard is niet goed. Dit heeft denk ik onder andere de volgende oorzaken:

* Het vele gebruik van JavaScript (door Vue)
* Het gebruik van externe JavaScript Libraries zoals MapBox en ChartJS

De slechte performance heeft grote invloed op de laad tijd van de web pagina. Dit is niet goed voor de User Experience.

### Accessibility

![image](https://github.com/r20222/choices-choices-justify-your-tech-stack/assets/101579892/7057ca1a-4029-4986-9235-5daa597080b4)

De accessibility zou verbeterd kunnen worden. Ik ben erachter gekomen dat het vooral veel te maken heeft met MapBox.

* MapBox voegt automatisch HTML code toe die niet goed omgaat met aria role:
![image](https://github.com/r20222/choices-choices-justify-your-tech-stack/assets/101579892/398a0cab-8f7e-431f-83d3-5a32e1191d4a)

## Vue & JavaScript Disabled 👎 

Tot mijn schrik verdwijnt de hele pagina als JavaScript uit staat. Dus gebruikers die JavaScript uit hebben staan zullen de website niet kunnen gebruiken.

![image](https://github.com/r20222/choices-choices-justify-your-tech-stack/assets/101579892/61ef3ed6-8c0e-432a-9623-2cfd7f360e74)

## Responsiveness 👍 

De website heb ik gemaakt met `mobile-first`. Daarna heb ik met mediaqueries de website toegankelijk gemaakt voor grotere schermen. Dit ging allemaal goed met Vue. 👍 
