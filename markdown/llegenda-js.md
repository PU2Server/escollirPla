| Concepte             | Per a què serveix                                               | Exemple                                    |
| -------------------- | --------------------------------------------------------------- | ------------------------------------------ |
| `let`                | Crear una variable que pot canviar                              | `let intents = 5;`                         |
| `const`              | Crear una variable que no es reassignarà                        | `const nom = "Kim";`                       |
| `if`                 | Executar codi si es compleix una condició                       | `if (edat >= 18)`                          |
| `else`               | Executar una alternativa si l’`if` no es compleix               | `else { ... }`                             |
| `else if`            | Comprovar una altra condició                                    | `else if (nota >= 5)`                      |
| `==`                 | Comparar dos valors                                             | `numero == 5`                              |
| `===`                | Comparar valor i tipus                                          | `numero === 5`                             |
| `>` `<` `>=` `<=`    | Comparar nombres                                                | `preu <= 20`                               |
| `&&`                 | Les dues condicions han de ser certes                           | `edat >= 18 && carnet`                     |
| `\|\|`               | N’hi ha prou que una condició sigui certa                       | `dia == "dissabte" \|\| dia == "diumenge"` |
| `!`                  | Negar una condició                                              | `!connectat`                               |
| `array`              | Guardar una llista de valors                                    | `const plans = ["cinema", "pizza"]`        |
| `[0]`, `[1]`...      | Accedir a una posició d’un array                                | `plans[0]`                                 |
| `.length`            | Saber quants elements té un array                               | `plans.length`                             |
| `objecte`            | Guardar diverses dades relacionades                             | `{nom:"Cinema", preu:15}`                  |
| `.propietat`         | Accedir a una dada d’un objecte                                 | `plan.preu`                                |
| `function`           | Agrupar codi que podem reutilitzar                              | `function saludar() {}`                    |
| `return`             | Retornar un resultat d’una funció                               | `return numero;`                           |
| `Math.random()`      | Generar un número aleatori entre 0 i 1                          | `Math.random()`                            |
| `Math.floor()`       | Eliminar decimals arrodonint cap avall                          | `Math.floor(4.8)`                          |
| `getElementById()`   | Buscar un element HTML pel seu `id`                             | `document.getElementById("btn")`           |
| `querySelector()`    | Buscar un element HTML amb un selector CSS                      | `document.querySelector(".card")`          |
| `addEventListener()` | Detectar accions de l’usuari                                    | `boton.addEventListener("click", ...)`     |
| `click`              | Detectar un clic                                                | `addEventListener("click", ...)`           |
| `input.value`        | Llegir el que ha escrit l’usuari                                | `nomInput.value`                           |
| `textContent`        | Canviar el text d’un element HTML                               | `missatge.textContent = "Hola"`            |
| `innerHTML`          | Afegir text i etiquetes HTML                                    | `resultat.innerHTML = "<h2>Hola</h2>"`     |
| `classList.add()`    | Afegir una classe CSS                                           | `card.classList.add("error")`              |
| `classList.remove()` | Eliminar una classe CSS                                         | `card.classList.remove("error")`           |
| `setTimeout()`       | Executar alguna cosa després d’un temps                         | `setTimeout(..., 1000)`                    |
| `console.log()`      | Mostrar informació per comprovar el codi                        | `console.log(numero)`                      |
| `preventDefault()`   | Evitar el comportament automàtic d’un formulari                 | `event.preventDefault()`                   |
| `filter()`           | Crear un nou array amb els elements que compleixen una condició | `plans.filter(plan => plan.preu < 20)`     |
