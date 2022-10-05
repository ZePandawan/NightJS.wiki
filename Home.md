# Partie JavaScript
## Utilitaire de tests unitaires : **MochaJS/Jest Framework** 
### Installation
[https://mochajs.org](https://mochajs.org)
https://mochajs.org
`npm install --global mocha`<br>
### Utilisation
#### Fichier Fonction
`const add = (a, b) => a + b
`
#### Fichier Test
```js
const chai = require('chai')
const expect = chai.expect
const calculator = require('../src/calculator')
describe('Calculator', () => {
  describe('Addition', () => {
    it('should sum two numbers', () => {
        expect(calculator.add(2, 2)).to.equal(4)
        expect(calculator.add(50, 39)).to.equal(89)
      })
  })
```
<br>
Utilitaire des tests d'acceptation : **Cucumber** <br>
Utilitaire doublures et simulacres lors des tests unitaires : <br>
Calculateur de couverture de code : <br>
Calculateur de score ABC : <br>
Calculateur de complexité cyclomatique : <br>
Extracteur de diagrammes de classes ou équivalent : <br>

# Partie PHP
Utilitaire de tests unitaires : **PHPUnit** <br>
Utilitaire des tests d'acceptation : **PHP** <br>
Utilitaire doublures et simulacres lors des tests unitaires : **PHPUnit** <br>
Calculateur de couverture de code : **PHPUnit** <br>
Calculateur de score ABC : ****<br>
Calculateur de complexité cyclomatique : **PHPMetrics** <br>
Extracteur de diagrammes de classes ou équivalent : ****<br>
Bonne chance les bro ❤️ 
