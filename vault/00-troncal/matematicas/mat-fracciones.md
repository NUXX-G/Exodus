---
id: mat-fracciones
title: "Fracciones: significado, equivalencia, comparación y las cuatro operaciones"
area: matematicas
trunk_level: 2
prerequisites: [mat-divisibilidad, mat-numeros-enteros]
academic_sources:
  - "Cuchillo, E. Matemáticas 1.º de ESO (LOMLOE), capítulo 5: «Fracciones», secciones 1 (interpretación y términos), 2.1-2.4 (suma y resta con igual y distinto denominador, fracciones equivalentes, propiedades), 3.1-3.4 (reducción, producto, propiedades y cociente) y 4.1-4.3 (comparación, representación, descomposición y fracciones negativas). Apuntes Marea Verde, rev. 11/08/2024. https://www.apuntesmareaverde.org.es/grupos/mat/LOMLOE/1ESO/1%2005%20Fracciones.pdf"
  - "Moya, P. Matemáticas 3.º de ESO (LOMLOE), capítulo 1: «Números racionales» (operaciones combinadas y problemas con fracciones). Apuntes Marea Verde, rev. 27/08/2022. https://www.apuntesmareaverde.org.es/grupos/mat/LOMLOE/3ESO/01%20Racionales%203.pdf"
hints:
  - "Concepto: a/b son a partes de las b iguales en que se divide la unidad. Multiplicar arriba y abajo por el mismo número no cambia la fracción. Para sumar hace falta el mismo denominador (las partes deben ser del mismo tamaño); para multiplicar, se multiplica arriba por arriba y abajo por abajo; dividir es multiplicar por la inversa."
  - "Herramienta: busca el mcm de los denominadores para sumar; simplifica dividiendo por el mcd; en los problemas, dibuja una barra partida en partes y razona sobre lo que queda en cada paso."
  - "Documentación: Marea Verde 1.º ESO, cap. 5; 3.º ESO, cap. 1."
exercises:
  - id: fraccion-de-una-cantidad
    tier: 1
    type: numero
    sig: 10
    prompt: |
      Calcula $\dfrac{{{a}}}{{{b}}}$ de ${{N}}$.
    variants:
      - values: {"a":3,"b":5,"N":40}
        answers: ["sha256:c5440ebf96752e4cb0da3e0f157061e14f49473741c5d377f8e5216216e5c0c4","sha256:4abf78d33aec1b7db45db5b5d026e7da682ac90f21ec722e0bccbf5b45a1cd2b","sha256:b4d0dfabcdb27d9eb5d08ab1736dc38e925c37c0e4c95b8db2018709767a12b5"]
      - values: {"a":5,"b":8,"N":96}
        answers: ["sha256:97f4596f4c78a1327f262f2d55af2240afc492e35c225cba3a9298b92aa2f6cc","sha256:857c0b6c46ff23a12ba6a1e3b109ad46ef20ed83fb2016d45888767db0c0715e","sha256:e42d742c0d8f68300a2a8d0e18194248640bea38fd86f9f35af3eb2d9750660d"]
      - values: {"a":7,"b":12,"N":180}
        answers: ["sha256:ebd2727d0bca1d7d60fe1a1e96d06159170fd7dc27a8e4933e3baecb8ee22e7c","sha256:55c1b052fbfba413e29c8ec6ce1378da37dc715712a78a6239920ece27eacd35","sha256:abf97f6beb912bebf48ebac5bc168552b3af0e5a9c88c9e9fc745795dd4dff30"]
      - values: {"a":2,"b":9,"N":135}
        answers: ["sha256:cc724d003f07608c9f627e8b762ab0f311510b49f83c2d33b5726e47ac0d93ec","sha256:279961fa548453fef7ad2063cd49778a90e87233cbe57ebf04c869b44091531b","sha256:52f80253f302684fd21cbdd167764ff4aebfe8610a557a23d6f601d0bc65ced6"]
      - values: {"a":4,"b":7,"N":210}
        answers: ["sha256:1dfb48675b0e02e7322c326a63153e7f7c48cdfc031fad1fd4af24391a7c4d5a","sha256:3a1c28c37b2927ec16f2ea3d15f49a8d331e7dde097c236ad4b42ac05c88129b","sha256:2ac6c9cea0fd08d5f7e42886571f78cf55b9f7fb4815f7669b4caa3151f01638"]
      - values: {"a":11,"b":20,"N":300}
        answers: ["sha256:f00b1bd9f434f30d71707460ff0121545094a3e68828fa80760a3f451e73b952","sha256:02231525c60b69b803e7217aaae68dc98e88f0cb2ce711da4a31b125d12effce","sha256:1f06c9dac95a80e37dc315d8314e3b0d2b832471f5797a7add102a643d098180"]
  - id: simplificar-fraccion
    tier: 1
    prompt: |
      Simplifica $\dfrac{{{a}}}{{{b}}}$ hasta obtener una fracción irreducible. Respuesta: `p/q`.
    variants:
      - values: {"a":36,"b":48}
        answers: ["sha256:5132a20379415fe98f3a0700afc2a901e9b01af839b5454a8659152f0782c223"]
      - values: {"a":45,"b":75}
        answers: ["sha256:e8692ca200b54ddada768e71960a0511416137a374776dcfd1aa8305d0a96fa3"]
      - values: {"a":84,"b":126}
        answers: ["sha256:484aa6ccd17c9fe96eb955b9b56ed0c883b275301479deec1b817afe2abdaf72"]
      - values: {"a":150,"b":210}
        answers: ["sha256:a524479da1a7b96f24eecaa8da1cf07eb7fb144cdca7625825bffb3bdefd0c37"]
      - values: {"a":91,"b":143}
        answers: ["sha256:6bbc2e197b33c9264fb156ad7d312ff230cf23ba8b4b8ac23f404798f4e0496d"]
      - values: {"a":128,"b":320}
        answers: ["sha256:0b9db2ecfb8de65fb248232d099982a827055c98d6372e9b4e1fa81d98dc1cc2"]
  - id: termino-que-falta
    tier: 1
    type: numero
    sig: 10
    prompt: |
      ¿Qué número hay que poner en el hueco para que las fracciones sean equivalentes? $\dfrac{{{a}}}{{{b}}} = \dfrac{{{c}}}{\square}$
    variants:
      - values: {"a":3,"b":7,"c":12}
        answers: ["sha256:19eb590aa8b088beeca19c47a4b51c7162b5fba2e9b67ef787bfbca6d69c3814","sha256:95a15b9afba01c2c4cdf671a07f8b69467b8516e23d1e4aafdb5ad2d1f8bd3e8","sha256:d0a197c99cac7fafc176b04e856a008f516962d63104ee2f282bab5cac775a89"]
      - values: {"a":5,"b":6,"c":35}
        answers: ["sha256:2483daa12030e6bd75cea3ab065a829ec6888fd2902ba307cad010d89b3b981d","sha256:00a75e32e0061c2462713f29c3ea059c56ba57f7c4cf0a32c3a26119811fc6d8","sha256:b153f859abc4366c04e8783e7e6369b387f31210080e962fc7227d665eba5499"]
      - values: {"a":4,"b":9,"c":28}
        answers: ["sha256:6c596c998e14b6f6e027e2ee6a87c599cdc6270e55e1cab7feb920dc8125b6fd","sha256:7ac5454b9599985a5b12dca93509d6967cd8b64cac922a521af8a22de710fa3b","sha256:5555cd94d0f0f4873288c6a9d443ebc2d3f76a106c249640999b610921e94e1a"]
      - values: {"a":2,"b":15,"c":10}
        answers: ["sha256:ac14797f52a9561c8dbe34ba33500e16c17b0192e8bcc5de03c243b7e362d51a","sha256:3b86a94f60e7fa24f9e9a2aa342b83ebdf8ad5427e7737b2f5be09d639e10c9b","sha256:7e8c1fff303722151e31b1d35de23bcb8f98f07a20fc9775b7591151e835e8fd"]
      - values: {"a":7,"b":8,"c":63}
        answers: ["sha256:e85975f2da1c22b57c9b7f66807e238e33762927ef936210e4775e20e3fac640","sha256:bcd11f040575b20f789dd3402fbf664cdc73a9b23c1a1a1957ed414adf3d8e9c","sha256:89adf3d3af30a61a8126ba51fd94f8b3b0f81ac740c1f7b8caf64da8c97ec4f1"]
      - values: {"a":9,"b":4,"c":54}
        answers: ["sha256:42ec60e0ec32543f8448ff08795db9912ff38acd72f87dc3a0cf44d695402f35","sha256:7a9eada2f487cf4cf0857044aff92ac7b012f47a7c28483ab8715e1b55f0e742","sha256:9fc4e4f93279b60f324cd14cd38074fdd1444ebe7b476c3aa28808cad81005d4"]
  - id: ordenar-fracciones
    tier: 2
    prompt: |
      Ordena de menor a mayor: ${{L}}$. Respuesta: las fracciones separadas por `;`, escritas `p/q`.
    variants:
      - values: {"L":"\\dfrac{3}{4},\\ \\dfrac{5}{8},\\ \\dfrac{2}{3}"}
        answers: ["sha256:d6cda2815c2e099e2bbb9ca87cea823bb9a33c1199a8d5b9469bbdc55ce27987"]
      - values: {"L":"\\dfrac{7}{10},\\ \\dfrac{3}{5},\\ \\dfrac{5}{7}"}
        answers: ["sha256:a06d8a5535ee26a77e94bcb23c0a7229ca410d824481e65e59041ef21fb6774e"]
      - values: {"L":"\\dfrac{5}{6},\\ \\dfrac{7}{9},\\ \\dfrac{11}{12}"}
        answers: ["sha256:f37487bc4f299ff5edee2197e3d47668b684aeb98c998b7b1d5a616627882e6a"]
      - values: {"L":"\\dfrac{2}{5},\\ \\dfrac{3}{8},\\ \\dfrac{4}{11}"}
        answers: ["sha256:46d6c4807815e7b44a0d7a1495a35e7a9352c2384d6e13e9fe10c4c8d95bc8e2"]
      - values: {"L":"\\dfrac{9}{10},\\ \\dfrac{8}{9},\\ \\dfrac{10}{11}"}
        answers: ["sha256:ed85869369b8b68d19f048634b867313299cae1ee026eb14cb5177f553282811"]
      - values: {"L":"\\dfrac{1}{3},\\ \\dfrac{2}{7},\\ \\dfrac{3}{10}"}
        answers: ["sha256:65086c46e46c7d4769d553ef718c89b8c2c58ce6d292951aeb3b97eff2f81f63"]
  - id: sumar-y-restar-fracciones
    tier: 1
    prompt: |
      Calcula y simplifica: ${{p}} {{op}} {{q}}$. Respuesta: `p/q` (irreducible).
    variants:
      - values: {"p":"\\dfrac{2}{3}","op":"+","q":"\\dfrac{3}{4}"}
        answers: ["sha256:426cc2a5ba30d12079f3b46f1fd3f77f513de124946d0b9e958f423a77d215c0"]
      - values: {"p":"\\dfrac{5}{6}","op":"-","q":"\\dfrac{2}{9}"}
        answers: ["sha256:240aba76e7b16aef4fcca9d89a4612f3eed6b587c17a981b536a039653d23a40"]
      - values: {"p":"\\dfrac{7}{10}","op":"+","q":"\\dfrac{4}{15}"}
        answers: ["sha256:90e3ecb4f1352fad02f6db03fae08f1be366d9461ad8a3d37a451b5a8ea60415"]
      - values: {"p":"\\dfrac{3}{8}","op":"-","q":"\\dfrac{5}{12}"}
        answers: ["sha256:1ce4856c4a21fbc42febc2cb8beef69c54cb9b95582ab48e88802fe9b61d206e"]
      - values: {"p":"\\dfrac{1}{6}","op":"+","q":"\\dfrac{3}{10}"}
        answers: ["sha256:170b6fbc9474e95f607d477059c3c48ff15439a74041d912f83b384ab1e15820"]
      - values: {"p":"\\dfrac{11}{12}","op":"-","q":"\\dfrac{7}{18}"}
        answers: ["sha256:c2e69355fa15adfd076805e858bdcad8cfecb83cabb89ffeb1e6cf51cff9ffd2"]
  - id: multiplicar-fracciones
    tier: 1
    prompt: |
      Calcula y simplifica: ${{p}} \cdot {{q}}$. Respuesta: `p/q` (o un entero).
    variants:
      - values: {"p":"\\dfrac{4}{9}","q":"\\dfrac{15}{8}"}
        answers: ["sha256:6527243b137e313aee168954360944e5a3bdd5e700e74a5b1ac6a44bd24dd652"]
      - values: {"p":"\\dfrac{7}{12}","q":"\\dfrac{6}{35}"}
        answers: ["sha256:9d5d5c10c5dfaa296101bfabcab5d27d45675232f717d055b60662578d31e64c"]
      - values: {"p":"\\dfrac{5}{6}","q":"\\dfrac{9}{10}"}
        answers: ["sha256:5132a20379415fe98f3a0700afc2a901e9b01af839b5454a8659152f0782c223"]
      - values: {"p":"\\dfrac{9}{16}","q":"\\dfrac{8}{27}"}
        answers: ["sha256:8f854692d8bc8def84a88d511dd150de9dd8b6bfe000d5a417dde49e4a3d12c2"]
      - values: {"p":"\\dfrac{14}{15}","q":"\\dfrac{10}{21}"}
        answers: ["sha256:2b4a3397494a9e1bf65517b40760ebeb3313a738a9eabd4e73f0ddbf1df441a5"]
      - values: {"p":"\\dfrac{8}{25}","q":"\\dfrac{5}{12}"}
        answers: ["sha256:3d9e0949dfd88625c2042dd6d84f515e48907b31a7e8c4232c891613ddce9e00"]
  - id: dividir-fracciones
    tier: 1
    prompt: |
      Calcula y simplifica: ${{p}} : {{q}}$. Respuesta: `p/q` (o un entero).
    variants:
      - values: {"p":"\\dfrac{5}{8}","q":"\\dfrac{3}{4}"}
        answers: ["sha256:6527243b137e313aee168954360944e5a3bdd5e700e74a5b1ac6a44bd24dd652"]
      - values: {"p":"\\dfrac{9}{10}","q":"\\dfrac{6}{5}"}
        answers: ["sha256:5132a20379415fe98f3a0700afc2a901e9b01af839b5454a8659152f0782c223"]
      - values: {"p":"\\dfrac{2}{7}","q":"\\dfrac{4}{21}"}
        answers: ["sha256:6d27ca189b30af4f85eab024881ab00a37ef4bab14248c18349e900f40510397"]
      - values: {"p":"\\dfrac{3}{5}","q":"\\dfrac{9}{10}"}
        answers: ["sha256:484aa6ccd17c9fe96eb955b9b56ed0c883b275301479deec1b817afe2abdaf72"]
      - values: {"p":"\\dfrac{12}{7}","q":"\\dfrac{3}{14}"}
        answers: ["sha256:2c624232cdd221771294dfbb310aca000a0df6ac8b66b696d90ef06fdefb64a3"]
      - values: {"p":"\\dfrac{5}{9}","q":"\\dfrac{10}{3}"}
        answers: ["sha256:8f854692d8bc8def84a88d511dd150de9dd8b6bfe000d5a417dde49e4a3d12c2"]
  - id: combinadas-con-fracciones
    tier: 2
    prompt: |
      Calcula respetando la jerarquía y simplifica: ${{e}}$. Respuesta: `p/q` (o un entero).
    variants:
      - values: {"e":"\\dfrac12 + \\dfrac23 \\cdot \\dfrac34"}
        answers: ["sha256:6b86b273ff34fce19d6b804eff5a3f5747ada4eaa22f1d49c01e52ddb7875b4b"]
      - values: {"e":"\\left(\\dfrac12 + \\dfrac23\\right) \\cdot \\dfrac34"}
        answers: ["sha256:fc5755dd88ccc67dae22b275accd73534cff79d13189ef7c90da6db72f075178"]
      - values: {"e":"2 - \\dfrac35 : \\dfrac{9}{10}"}
        answers: ["sha256:88a09c48f589386b2d18d8be987cffe6a938c9e22314f3542082f7f6243efdb5"]
      - values: {"e":"\\dfrac56 - \\dfrac13 \\cdot \\left(1 - \\dfrac14\\right)"}
        answers: ["sha256:2d0ba250dbdb3e61c40f6500fcb6cd35f793a14e94bacab7197ab693092f3521"]
      - values: {"e":"\\left(\\dfrac34 - \\dfrac12\\right) : \\left(\\dfrac23 + \\dfrac16\\right)"}
        answers: ["sha256:088ae5cc7815cf98be130c0421b8ba0cb92125b5a50045e0aff058e5e04bfe94"]
      - values: {"e":"3 \\cdot \\dfrac29 + \\dfrac{5}{12} : \\dfrac{10}{9}"}
        answers: ["sha256:75796a167c4483b7a98938c56d835299d3ee18deaa14cb2f2d4dc81033ecfbb2"]
  - id: cuanto-tenia
    tier: 3
    prompt: |
      Ana gasta ${{pq}}$ de su dinero en un libro y después ${{rs}}$ de lo que le quedaba en una camiseta. Al final le quedan ${{Q}}$ €.
      ¿Cuánto dinero tenía al principio?
    variants:
      - values: {"pq":"\\dfrac{1}{3}","rs":"\\dfrac{1}{2}","Q":40}
        answers: ["sha256:2abaca4911e68fa9bfbf3482ee797fd5b9045b841fdff7253557c5fe15de6477"]
      - values: {"pq":"\\dfrac{2}{5}","rs":"\\dfrac{1}{3}","Q":36}
        answers: ["sha256:69f59c273b6e669ac32a6dd5e1b2cb63333d8b004f9696447aee2d422ce63763"]
      - values: {"pq":"\\dfrac{1}{4}","rs":"\\dfrac{3}{5}","Q":54}
        answers: ["sha256:7b69759630f869f2723875f873935fed29d2d12b10ef763c1c33b8e0004cb405"]
      - values: {"pq":"\\dfrac{3}{8}","rs":"\\dfrac{2}{5}","Q":60}
        answers: ["sha256:a512db2741cd20693e4b16f19891e72b9ff12cead72761fc5e92d2aaf34740c1"]
      - values: {"pq":"\\dfrac{1}{6}","rs":"\\dfrac{1}{4}","Q":50}
        answers: ["sha256:48449a14a4ff7d79bb7a1b6f3d488eba397c36ef25634c111b49baf362511afc"]
      - values: {"pq":"\\dfrac{2}{7}","rs":"\\dfrac{3}{10}","Q":70}
        answers: ["sha256:dbae772db29058a88f9bd830e957c695347c41b6162a7eb9a9ea13def34be56b"]
  - id: fraccion-de-fraccion
    tier: 2
    prompt: |
      En una clase de ${{N}}$ estudiantes, ${{cd}}$ hacen deporte, y de ellos ${{ab}}$ juegan al baloncesto. ¿Cuántos juegan al
      baloncesto?
    variants:
      - values: {"ab":"\\dfrac{2}{3}","cd":"\\dfrac{3}{4}","N":240}
        answers: ["sha256:2abaca4911e68fa9bfbf3482ee797fd5b9045b841fdff7253557c5fe15de6477"]
      - values: {"ab":"\\dfrac{3}{5}","cd":"\\dfrac{5}{6}","N":180}
        answers: ["sha256:69f59c273b6e669ac32a6dd5e1b2cb63333d8b004f9696447aee2d422ce63763"]
      - values: {"ab":"\\dfrac{1}{2}","cd":"\\dfrac{4}{9}","N":360}
        answers: ["sha256:48449a14a4ff7d79bb7a1b6f3d488eba397c36ef25634c111b49baf362511afc"]
      - values: {"ab":"\\dfrac{5}{7}","cd":"\\dfrac{7}{10}","N":420}
        answers: ["sha256:d29d53701d3c859e29e1b90028eec1ca8e2f29439198b6e036c60951fb458aa1"]
      - values: {"ab":"\\dfrac{3}{4}","cd":"\\dfrac{2}{9}","N":216}
        answers: ["sha256:76a50887d8f1c2e9301755428990ad81479ee21c25b43215cf524541e0503269"]
      - values: {"ab":"\\dfrac{4}{5}","cd":"\\dfrac{5}{8}","N":400}
        answers: ["sha256:27badc983df1780b60c2b3fa9d3a19a00e46aac798451f0febdca52920faaddf"]
  - id: numero-mixto
    tier: 1
    prompt: |
      Escribe $\dfrac{{{a}}}{{{b}}}$ como número mixto: un entero más una fracción propia con denominador ${{b}}$. Respuesta:
      `entero;numerador`.
    variants:
      - values: {"a":23,"b":5}
        answers: ["sha256:4705493788fb5f8c7e7ed1fc8f84dae22845ae13fdec95541c3ae7bd229fb945"]
      - values: {"a":47,"b":6}
        answers: ["sha256:27d5035446fd7debd92dd7e0db440f25d9b2de7e6a1662a4ab2f9b12f1d55047"]
      - values: {"a":100,"b":7}
        answers: ["sha256:89422f37d4ebac5b81530a52eb18a787bc81c7d8c83c130b6960d4fa55d1c2b5"]
      - values: {"a":31,"b":4}
        answers: ["sha256:affd7224c792f22eaeb6e2b0dc6414c6d7a6bcb18ad6eeda6f6086de7b1d1a63"]
      - values: {"a":85,"b":12}
        answers: ["sha256:43bc2a0c49952d30f7f66177268b363d564635c0cdca978aa6a3067ef8b1b92b"]
      - values: {"a":59,"b":9}
        answers: ["sha256:852d67a1c4dce9756ad0ff93bdd48460b98c50d683afc2b6177790edd407378f"]
  - id: capacidad-del-deposito
    tier: 2
    prompt: |
      Un depósito está lleno hasta ${{pq}}$ de su capacidad. Si se le añaden ${{L}}$ litros, queda lleno hasta ${{rs}}$. ¿Cuál es su
      capacidad, en litros?
    variants:
      - values: {"pq":"\\dfrac{2}{5}","rs":"\\dfrac{3}{4}","L":70}
        answers: ["sha256:27badc983df1780b60c2b3fa9d3a19a00e46aac798451f0febdca52920faaddf"]
      - values: {"pq":"\\dfrac{1}{3}","rs":"\\dfrac{5}{6}","L":90}
        answers: ["sha256:7b69759630f869f2723875f873935fed29d2d12b10ef763c1c33b8e0004cb405"]
      - values: {"pq":"\\dfrac{3}{8}","rs":"\\dfrac{7}{8}","L":60}
        answers: ["sha256:2abaca4911e68fa9bfbf3482ee797fd5b9045b841fdff7253557c5fe15de6477"]
      - values: {"pq":"\\dfrac{1}{4}","rs":"\\dfrac{2}{3}","L":40}
        answers: ["sha256:7b1a278f5abe8e9da907fc9c29dfd432d60dc76e17b0fabab659d2a508bc65c4"]
      - values: {"pq":"\\dfrac{2}{7}","rs":"\\dfrac{5}{7}","L":39}
        answers: ["sha256:1da51b8d8ff98f6a48f80ae79fe3ca6c26e1abb7b7d125259255d6d2b875ea08"]
      - values: {"pq":"\\dfrac{3}{10}","rs":"\\dfrac{4}{5}","L":45}
        answers: ["sha256:69f59c273b6e669ac32a6dd5e1b2cb63333d8b004f9696447aee2d422ce63763"]
  - id: fracciones-con-signo
    tier: 2
    prompt: |
      Calcula y simplifica: ${{p}} {{op}} {{q}}$. Respuesta: `p/q` (con el signo delante si es negativa, por ejemplo `-3/4`).
    variants:
      - values: {"p":"\\left(-\\dfrac{3}{4}\\right)","op":"+","q":"\\dfrac{5}{6}"}
        answers: ["sha256:47ba35745effadff9e578cbc46df1652bbf082998fb90393de64b5c1f5bd1fa6"]
      - values: {"p":"\\dfrac{2}{3}","op":"-","q":"\\left(-\\dfrac{7}{9}\\right)"}
        answers: ["sha256:bfe348545647ca66590fe95f01a47d47a7464b962b04f15809d2b252a72952fe"]
      - values: {"p":"\\left(-\\dfrac{5}{8}\\right)","op":"\\cdot","q":"\\left(-\\dfrac{4}{15}\\right)"}
        answers: ["sha256:8f854692d8bc8def84a88d511dd150de9dd8b6bfe000d5a417dde49e4a3d12c2"]
      - values: {"p":"\\left(-\\dfrac{9}{10}\\right)","op":":","q":"\\dfrac{3}{5}"}
        answers: ["sha256:2e96b5de46e5936d858bafc1abe4050882dbab1e54fffbc55fd98b977356c938"]
      - values: {"p":"\\dfrac{7}{12}","op":"-","q":"\\dfrac{5}{4}"}
        answers: ["sha256:527a7f0844472f3cc7360c10db36011507264f496f7e8f147317b11256624805"]
      - values: {"p":"\\left(-\\dfrac{2}{5}\\right)","op":"\\cdot","q":"\\dfrac{25}{6}"}
        answers: ["sha256:9092f2c4bfa6a5f7502e7bfac90de9c2dc4470c74321be0c870edc341658bf08"]
  - id: fracciones-irreducibles
    tier: 3
    type: numero
    sig: 10
    prompt: |
      ¿Cuántas fracciones **irreducibles** $\dfrac{k}{{{n}}}$ hay entre $0$ y $1$ (con $1 \le k < {{n}}$)?
    variants:
      - values: {"n":12}
        answers: ["sha256:c83bf7e9ebe7bcfe421292c2e4c8ff50ac20ad00db25baef57fb259cdd5deb1f","sha256:ab6638f9693d649f1b96613005d459c6662b0487f02bd1e4948811c204dee24a","sha256:5bc7d8fe300f6280ef8110ebdc546fb8250019dc57d044dbe7d0c7a9f0b48994"]
      - values: {"n":15}
        answers: ["sha256:fc440b4406292dc447649e2a03cbdc833fdb96e4f85eac16dffcd6cbffa7f4da","sha256:0f8d7a356599da4d301e6cbda0577c1f26da0532c302543dc5bf79a42c3b3b77","sha256:9f7191adfbfb039d8f485c03ea6078078a884be90da45c75518dd89cabb15ecb"]
      - values: {"n":21}
        answers: ["sha256:05f537d65449b9b7892860ff5230af8c8a22526ed5213fb18e110a3a16088012","sha256:e7bc97ef1f1a20dfadfa2f663f269e37c3b04e91ded314d4f913e4231de18d75","sha256:ecf58af0aa377372b55dbaf4ba44fb39a499cf526af551ab39e3f4fc8eb21ade"]
      - values: {"n":9}
        answers: ["sha256:837690373e60803046da815028b55cdcc8f5ac354f73c558a4a3a4a67df78081","sha256:6a5af8265609200485fa445d5d46b0dfc54b41a4a2b35573aa46eabe4de5c645","sha256:496e6063fc67ef8198e30b124f8b7a23ea5f52c25ba9fff0df04083156b05be8"]
      - values: {"n":25}
        answers: ["sha256:363c134cfbd583cc51f917bc179b8a0c7b3b73e3b8a4cde612c49f38e49c5b95","sha256:c7f61943359d5b96212d1ab484d8d4358428f9f8265504d91bcef702c09c359f","sha256:a80963fcacd9b7a600a1e24e98f6342d93d171db696fe9c0a621d2ab09a1be7a"]
      - values: {"n":11}
        answers: ["sha256:cfb0aa5a3f8b8297ae485f5e3cf20c1198be18d1b67475218d66f424d853e096","sha256:ad127be4c0c27ae266415ae14554b0a9c493d06eac9cd21c7837e1c854a16bb5","sha256:912278335f837f2b89f1e69501d4f46415df06f4abe6d8002a93f6ade0000340"]
  - id: por-que-se-multiplica-cruzado
    tier: 2
    type: desarrollo
    prompt: |
      **Desarrollo.** Explica por qué, para dividir entre una fracción distinta de $0$ ($c \neq 0$), se multiplica por su inversa:
      $\dfrac ab : \dfrac cd = \dfrac ab \cdot \dfrac dc$. Justifica también que ese cociente es el **único** número que sirve, y por qué hace falta $c \neq 0$.
      (Pista: el cociente es el número que multiplicado por el divisor da el dividendo.) Comprueba tu explicación con $\dfrac34 : \dfrac18$.
    sealed: "gz64:H4sIAAAAAAACCpVUPWsbQRD9K8OxYFsIIcVGmAMVITEkqdLnUuztjsgmezu6/TCWhX5F2jSuQ6p0Tmf9k/ySMHc66SQbmzSCm9mZefPeG62yQDZFQy7Ls7fm2mjjQdxADksBGKBMQUkPaMFt7iv0BKIWEKWFOiGIGopCaYqwhBnciBF89FRiRQEUOU7PoCj03EsFsuzedhGtRF44IQpX71NNRumm8FHdtuw/Xq+0Wq+UXj/1YnIQHLVQXofNr3a3Z4EzN19TiLJCF7HPD9dWyUazsEZJTbAgv2+mtAAt+81Fzr3QgiJluNmocIUbDK6a4ObeGUX5YADBAEVPPR1OBKhULSzrcHKMcUvKbsqwB8ppAksBNAWwkn8PMPJ6dUKG+agvc8mcwgzqk5fUHfEe76RCmEsbJQhWzmENYzEY8EzmKhiOz2AswErgUmU2v90hHEeANyZEHMISpMZqcxd67hu39S45JY/p5QEYIjY9AoixgFNHEBA02x0BXfTI8bMRF5ZWqm+hTtKjaJV4Q9XCUykbXCxF1/78AvJu38nlno3ziw4YB6diBFcOcI4q0nBXPLkUoBEW5vZWgpIlgpgKuEbFbnC9Gb1np9FjAJWkjxQKF8hBQBOAVJTXFM6YHTE9UqKPbHqAUsDfH99H2TDzqfRGZfmnVaa8iegNZXn23kX0C49RsjLMVmiUUVTRi45H21aQZ0G2XxrZeqfUtnj4qdLmzkUZtmszCw9/zhjRIrlIIctfrYcHmBotEpayu9GtzO3Ku38I8eQJHl1g55Dn5n1IIZq5Ue283pWyl9rjhGWT+/Kkz5/dRVqV7A7K1k07yaYClmAJzE6GfrPJ+vP6Hx2RMDS9BQAA"
  - id: r-equivalentes
    tier: 1
    type: opcion
    review: true
    prompt: |
      ¿Qué pareja de fracciones son equivalentes?
    options:
      - |
        $\dfrac{3}{5}$ y $\dfrac{5}{3}$
      - |
        $\dfrac{2}{5}$ y $\dfrac{3}{6}$
      - |
        $\dfrac{4}{6}$ y $\dfrac{10}{15}$
      - |
        $\dfrac{1}{2}$ y $\dfrac{2}{3}$
    answers: ["sha256:464b56aed130bb3ea0e8821c977dd3b5138fe05aca01c9f8785c69e6977b2e6d"]
  - id: r-no-sumar-denominadores
    tier: 1
    type: opcion
    review: true
    prompt: |
      ¿Cuánto vale $\dfrac13 + \dfrac14$?
    options:
      - |
        $\dfrac{2}{7}$
      - |
        $\dfrac{7}{12}$
      - |
        $\dfrac{1}{7}$
      - |
        $\dfrac{2}{12}$
    answers: ["sha256:65fa73cfc731e0217ed3fe6de68ca7c0b922ebdedbb53fa5c202d1b32b00b71b"]
  - id: r-inversa
    tier: 1
    review: true
    prompt: |
      ¿Cuál es la inversa de $\dfrac38$? Respuesta: `p/q`.
    answers: ["sha256:5bdb15b49f6ce00d8f14a9b691a06657c8983dde480ba2a5066d89ff7a5e53a3"]
  - id: r-mayor-que-uno
    tier: 1
    type: opcion
    review: true
    prompt: |
      ¿Cuándo es una fracción positiva mayor que $1$?
    options:
      - |
        Siempre que el numerador sea par
      - |
        Nunca
      - |
        Cuando el denominador es mayor que el numerador
      - |
        Cuando el numerador es mayor que el denominador
    answers: ["sha256:52f5c5cbfeef078c5556d783310bd9a20178dfb251e23f29845929256de8fd63"]
  - id: r-multiplicar-por-fraccion
    tier: 2
    type: opcion
    review: true
    prompt: |
      ¿Cómo es $15 \cdot \dfrac23$ comparado con $15$?
    options:
      - |
        Más pequeño, porque se toma una parte de $15$
      - |
        Más grande, porque multiplicar siempre aumenta
      - |
        Igual
      - |
        Negativo
    answers: ["sha256:cd0c1826a9f76bb69596b95e6f1d86ec93e299c3a76ca141522ead75fe28382a"]
  - id: r-parte-de-parte
    tier: 2
    review: true
    prompt: |
      ¿Qué fracción de una tarta es la mitad de un tercio? Respuesta: `p/q`.
    answers: ["sha256:8f854692d8bc8def84a88d511dd150de9dd8b6bfe000d5a417dde49e4a3d12c2"]
  - id: r-signo-fraccion
    tier: 2
    type: opcion
    review: true
    prompt: |
      Compara $-\dfrac56$, $\dfrac{-5}{6}$ y $\dfrac{5}{-6}$.
    options:
      - |
        Todas distintas
      - |
        Solo las dos primeras son iguales
      - |
        Las tres son iguales
      - |
        Ninguna tiene sentido
    answers: ["sha256:0301dc216841608998200461105a5f2605c841d7ca7b6a91b6facd911a70d8c6"]
---

# Fracciones: significado, equivalencia, comparación y las cuatro operaciones

Una fracción expresa una **parte** de algo: tres cuartos de pizza, dos tercios del trayecto, la mitad del sueldo. También es una
**división** pendiente ($\frac34 = 3 : 4$) y una **razón** entre dos cantidades. Las fracciones son la primera gran dificultad de las
matemáticas escolares y la causa de muchos atascos posteriores en álgebra; por eso este tema va despacio y explica el porqué de
cada regla: por qué para sumar hace falta el mismo denominador, por qué se multiplica «en línea» y por qué para dividir se
multiplica por la inversa.

## Objetivos

Al terminar sabrás:

1. Interpretar una fracción como parte de un todo, como división y como operador («$\frac23$ de $60$»).
2. Reconocer y construir fracciones equivalentes, demostrar el criterio de los productos cruzados y simplificar hasta la irreducible.
3. Comparar, ordenar y representar fracciones en la recta, también negativas.
4. Sumar, restar, multiplicar y dividir fracciones, justificando cada regla.
5. Resolver operaciones combinadas y problemas de partes de partes, de «lo que queda» y de diferencias entre fracciones.

## Qué debes dominar antes

[[mat-divisibilidad]] (mcd y mcm) y [[mat-numeros-enteros]] (signos).

> [!question] Test de entrada
> 1. ¿Cuál es el mcm de $4$ y $6$?
> 2. ¿Cuál es el mcd de $12$ y $18$?
> 3. Si repartes $12$ caramelos entre $3$ personas, ¿cuántos recibe cada una?
>
> Respuestas: $12$; $6$; $4$.

## 1. Para qué sirve

- **En la vida diaria**: recetas («$\frac34$ de taza»), rebajas («un tercio menos»), horarios («un cuarto de hora»), música (corcheas y
  semicorcheas son fracciones del pulso).
- **Azar**: de las $40$ cartas de una baraja española, $4$ son ases: la fracción de casos favorables es $\frac{4}{40} = \frac{1}{10}$
  ([[mat-probabilidad-elemental]]).
- **Álgebra y ciencias**: las proporciones, las escalas, las velocidades y casi todas las fórmulas tienen fracciones.

## 2. Qué significa una fracción

> [!practico]
> Una pizza cortada en $8$ porciones iguales: si te comes $3$, te has comido $\frac38$. El número de abajo (**denominador**) dice
> en cuántas partes iguales se ha cortado; el de arriba (**numerador**), cuántas se toman. Lo importante es que las partes sean
> **iguales**: si cortas mal la pizza, «tres trozos» no son $\frac38$.

**Definición.** En la fracción $\frac ab$ ($a$ y $b$ enteros, $b \neq 0$), $b$ es el **denominador** y $a$ el **numerador**. Tiene tres lecturas,
que dicen lo mismo de tres maneras:

- **Parte de un todo**: la unidad se divide en $b$ partes iguales y se toman $a$. Si $a < b$ (con $a, b$ positivos) es una fracción
  **propia**, menor que $1$; si $a > b$, **impropia**, mayor que $1$: $\frac73$ son siete tercios, es decir, dos unidades enteras ($\frac63$) y un
  tercio, el **número mixto** $2\frac13$. (Para pasar a número mixto se hace la división entera: $7 = 3 \cdot 2 + 1$.)
- **Cociente**: $\frac ab = a : b$. Repartir $3$ pizzas entre $4$ personas da $\frac34$ de pizza a cada una: se parte cada pizza en cuartos y a
  cada persona le toca un cuarto de cada pizza.
- **Operador**: «$\frac23$ de $60$» es dividir $60$ en $3$ partes ($20$ cada una) y tomar $2$: $40$. En general, $\frac ab$ de $N$ es $\frac{a \cdot N}{b}$.

## 3. Fracciones equivalentes y simplificación

> [!practico]
> Media pizza es lo mismo que dos cuartos o que cuatro octavos: el trozo es igual, solo que cortado en más pedazos. Multiplicar
> numerador y denominador por el mismo número es cortar cada porción en más pedazos: la cantidad no cambia.

**Definición.** Dos fracciones son **equivalentes** si representan la misma cantidad. Se obtienen fracciones equivalentes multiplicando
(o dividiendo) numerador y denominador por el mismo número distinto de cero: $\frac23 = \frac46 = \frac{10}{15}$. Si se parte cada uno de los
$b$ trozos en $k$, hay $bk$ trozos, y lo que antes eran $a$ trozos ahora son $ak$: $\frac ab = \frac{ak}{bk}$.

**Criterio de los productos cruzados.** $\dfrac ab = \dfrac cd$ si y solo si $a \cdot d = b \cdot c$. *Ejemplo:* $\frac{6}{14} = \frac{9}{21}$ porque $6 \cdot 21 = 126 = 14 \cdot 9$.

> [!formal] Con rigor: por qué funciona el criterio
> Llevemos las dos fracciones a porciones del mismo tamaño. Multiplicando arriba y abajo de $\frac ab$ por $d$, y de $\frac cd$ por $b$:
> $$
> \frac ab = \frac{ad}{bd}, \qquad \frac cd = \frac{bc}{bd} .
> $$
> Ahora las dos hablan de la misma porción, $\frac{1}{bd}$ de la unidad: la primera toma $ad$ porciones y la segunda $bc$. Son la misma cantidad
> exactamente cuando toman el mismo número de porciones, es decir, cuando $ad = bc$. $\blacksquare$ (Contar porciones exige $b, d > 0$; si algún
> denominador es negativo, primero se pasa el signo al numerador, $\frac{3}{-4} = \frac{-3}{4}$, y el criterio sigue valiendo.)
>
> **Una sola irreducible.** Entre todas las fracciones equivalentes hay **una sola irreducible** con denominador positivo. *Demostración:* si
> $\frac ab = \frac cd$ son irreducibles con $b, d > 0$, por el criterio $ad = bc$. Entonces $b$ divide a $ad$ y no comparte primos con $a$, así que, por la
> factorización única ([[mat-divisibilidad]]), todos sus primos están en $d$: $b$ divide a $d$. Por lo mismo, $d$ divide a $b$. Dos números
> positivos que se dividen mutuamente son iguales: $b = d$, y de $ad = bc$ sale $a = c$. $\blacksquare$ Las demás fracciones de la familia se
> obtienen de ella multiplicando arriba y abajo por un mismo entero ([[mat-conjuntos-numeros]] define así los números racionales).

**Simplificar** es dividir los dos términos por un divisor común. Si se divide por el **máximo común divisor**, se obtiene la
**fracción irreducible**, que ya no se puede simplificar (numerador y denominador quedan primos entre sí): $\frac{12}{18}$, con
$\operatorname{mcd}(12, 18) = 6$, es $\frac23$; $\frac{56}{72}$, con $\operatorname{mcd} = 8$, es $\frac79$. Se puede simplificar en varios pasos (dividir entre $2$, luego
entre $3$…), pero dividir por el mcd lo hace de una vez.

## 4. Comparar y ordenar

> [!practico]
> ¿Qué es más, $\frac45$ o $\frac79$ de una tarta? A simple vista no se sabe. Si cortas las dos tartas en $45$ porciones iguales, $\frac45$ son $36$
> porciones y $\frac79$ son $35$: gana $\frac45$, por poco. Comparar fracciones es ponerlas en las mismas porciones.

- Con el **mismo denominador**, es mayor la de mayor numerador (más porciones del mismo tamaño).
- Con el **mismo numerador** (positivo), es mayor la de **menor** denominador, porque las partes son más grandes: $\frac35 > \frac37$.
- En general, se pasan a **común denominador** (el mcm de los denominadores, o su producto) o se comparan los productos cruzados:
  $$
  \frac ab < \frac cd \iff ad < bc \qquad (b, d > 0).
  $$
  *Por qué:* como en la sección 3, $\frac ab = \frac{ad}{bd}$ y $\frac cd = \frac{bc}{bd}$, con $bd > 0$; con porciones iguales y positivas, tiene menos la que toma
  menos porciones. Por eso hay que poner los denominadores **positivos** antes de aplicar la regla. *Ejemplo:* $\frac45$ y $\frac79$: $4 \cdot 9 = 36 > 7 \cdot 5 = 35$,
  luego $\frac45 > \frac79$.
- También se puede pasar a decimal ($0{,}8 > 0{,}777\ldots$); se estudia en [[mat-decimales]].

**En la recta**: para colocar $\frac ab$ (con $b > 0$) se divide cada unidad en $b$ partes iguales y se cuentan $a$ desde el cero. Las **fracciones
negativas** van a la izquierda del cero; el signo se puede poner delante, arriba o abajo, $-\frac34 = \frac{-3}{4} = \frac{3}{-4}$, porque las tres
dicen «tres cuartos al otro lado del cero» ($(-3) : 4 = 3 : (-4) = -(3 : 4)$, por la regla de los signos). Entre negativas el orden se invierte:
como $\frac45 > \frac79$, $-\frac45 < -\frac79$ (está más lejos del cero, a la izquierda). Con productos cruzados, poniendo el signo arriba:
$(-4) \cdot 9 = -36 < (-7) \cdot 5 = -35$ ✓.

## 5. Suma y resta

> [!practico]
> No se pueden sumar «tercios y cuartos» tal cual, igual que no se suman metros y centímetros sin pasarlos a la misma unidad.
> Primero se cortan las dos fracciones en porciones del mismo tamaño (común denominador) y luego se cuentan las porciones.

**Igual denominador**: se suman o restan los numeradores y se deja el denominador, porque son porciones iguales: $\frac27 + \frac37 = \frac57$.

**Distinto denominador**: se pasan a fracciones equivalentes con un denominador común y después se suman los numeradores. El más
cómodo es el **mcm** de los denominadores, porque da los números más pequeños; el producto de los denominadores sirve siempre:
$$
\frac ab + \frac cd = \frac{ad}{bd} + \frac{bc}{bd} = \frac{ad + bc}{bd} .
$$

*Ejemplo resuelto 1.* $\frac14 + \frac26$: $\operatorname{mcm}(4, 6) = 12$; $\frac14 = \frac{3}{12}$ y $\frac26 = \frac{4}{12}$; la suma es $\frac{7}{12}$.
(Simplificar antes, $\frac26 = \frac13$, también vale.)

*Ejemplo resuelto 2.* $\frac56 - \frac38$: $\operatorname{mcm}(6, 8) = 24$; $\frac{20}{24} - \frac{9}{24} = \frac{11}{24}$. Con la fórmula general:
$\frac{5 \cdot 8 - 6 \cdot 3}{48} = \frac{22}{48} = \frac{11}{24}$, lo mismo tras simplificar.

**El error más común** es sumar numeradores y denominadores: $\frac12 + \frac13 \neq \frac25$. Basta pensar que $\frac25$ es **menos** que $\frac12$, y
al añadirle algo no puede bajar. Lo correcto es $\frac36 + \frac26 = \frac56$.

La suma de fracciones es conmutativa y asociativa, el $0$ es el elemento neutro y cada fracción tiene su opuesta ($\frac ab$ y $-\frac ab$
suman $0$): las mismas propiedades que la suma de enteros, porque al pasar a común denominador se están sumando enteros (los numeradores).

## 6. Producto y cociente

> [!practico]
> Multiplicar por una fracción es «tomar una parte»: $\frac12 \cdot \frac34$ es tomar la mitad de tres cuartos de pizza. Si la pizza está
> dividida en $4$ franjas y tienes $3$, y cada una la partes por la mitad y te quedas con una mitad de cada, tienes $3$ trozos de
> octavo: $\frac38$. Dividir pregunta «cuántas veces cabe»: ¿cuántos sextos caben en dos tercios? Cuatro.

**Producto**: numerador por numerador y denominador por denominador:
$$
\frac ab \cdot \frac cd = \frac{a\cdot c}{b\cdot d} .
$$

> [!formal] Con rigor: el modelo del área
> Tomemos un cuadrado de lado $1$ (área $1$). Se divide el lado horizontal en $b$ partes iguales y el vertical en $d$: el cuadrado queda
> partido en $b \cdot d$ rectángulos iguales, cada uno de área $\frac{1}{bd}$. El rectángulo de lados $\frac ab$ y $\frac cd$ (área: base por altura,
> $\frac ab \cdot \frac cd$) ocupa $a$ columnas y $c$ filas, es decir, $a \cdot c$ de esos rectángulos: su área es $\frac{ac}{bd}$. $\blacksquare$
>
> La misma cuenta dice que «$\frac ab$ de $\frac cd$» es $\frac ab \cdot \frac cd$: tomar $a$ de las $b$ partes de una cantidad que ya son $c$ porciones de $d$.
>
> El dibujo solo vale si las dos fracciones son positivas y menores que $1$ (el rectángulo cabe en el cuadrado). Para **cualquier** fracción
> sirve este argumento: $\frac ab$ es el número que multiplicado por $b$ da $a$. Si $x = \frac ab$ e $y = \frac cd$, entonces $bx = a$ y $dy = c$, y reordenando
> (conmutativa y asociativa) $(xy)\cdot(bd) = (bx)(dy) = ac$: $xy$ es el número que multiplicado por $bd$ da $ac$, es decir, $\frac{ac}{bd}$. $\blacksquare$

Conviene simplificar antes de multiplicar: $\frac35 \cdot \frac{10}{9} = \frac{3 \cdot 10}{5 \cdot 9} = \frac{30}{45} = \frac23$, o mejor, tachando antes el $3$ con el $9$
y el $5$ con el $10$: $\frac{1 \cdot 2}{1 \cdot 3}$. Otro: $\frac47 \cdot \frac{21}{8} = \frac{1 \cdot 3}{1 \cdot 2} = \frac32$ ($4$ con $8$, $7$ con $21$).

**Inversa.** La inversa de $\frac ab$ ($a \neq 0$) es $\frac ba$, porque su producto es $\frac{ab}{ba} = 1$. El $0$ no tiene inversa: nada multiplicado por
$0$ da $1$.

**Cociente.** Dividir es multiplicar por la inversa:
$$
\frac ab : \frac cd = \frac ab \cdot \frac dc .
$$
*Por qué, contando porciones:* con común denominador, $\frac ab = \frac{ad}{bd}$ y $\frac cd = \frac{bc}{bd}$. Preguntar cuántas veces cabe la segunda en la
primera es preguntar cuántas veces caben $bc$ porciones en $ad$ porciones del mismo tamaño: $ad : bc = \frac{ad}{bc}$, que es justo
$\frac ab \cdot \frac dc$. (En el ejercicio de desarrollo se demuestra de otra manera, con la definición de la división.)

*Ejemplos.* $\frac47 : \frac23 = \frac47 \cdot \frac32 = \frac{12}{14} = \frac67$; $\frac23 : \frac16 = \frac23 \cdot 6 = 4$ (en dos tercios caben cuatro sextos).

**Multiplicar un número positivo por una fracción propia lo hace más pequeño** (se toma una parte): $20 \cdot \frac35 = 12 < 20$. Y dividir
entre una fracción propia lo hace más grande: $3 : \frac12 = 6$ (en $3$ pizzas caben $6$ medias pizzas).

**Potencia de una fracción.** Como una potencia es un producto repetido, y en cada producto se multiplican numeradores y denominadores,
$\left(\frac ab\right)^n = \frac{a^n}{b^n}$: $\left(\frac23\right)^3 = \frac{8}{27}$. Con exponente negativo ([[mat-potencias-raices]]), $\left(\frac ab\right)^{-n} = \frac{1}{(a/b)^n} = \frac{b^n}{a^n} = \left(\frac ba\right)^n$
(dividir $1$ entre una fracción es multiplicar por su inversa): $\left(\frac25\right)^{-2} = \left(\frac52\right)^2 = \frac{25}{4}$.

## 7. Operaciones combinadas y problemas

> [!practico]
> En los problemas con fracciones hay que fijarse siempre en **de qué** es cada fracción: «gasta $\frac14$ del dinero» y «gasta $\frac23$ de
> lo que le queda» se refieren a cantidades distintas. Un dibujo de una barra partida, paso a paso, aclara casi cualquier problema.

La jerarquía es la de siempre: paréntesis, productos y cocientes, sumas y restas.

*Ejemplo resuelto 3.* $\frac13 + \frac12 \cdot \frac45 = \frac13 + \frac25 = \frac{5}{15} + \frac{6}{15} = \frac{11}{15}$, pero
$\left(\frac13 + \frac12\right) \cdot \frac45 = \frac56 \cdot \frac45 = \frac{20}{30} = \frac23$. Los paréntesis cambian el resultado.

*Ejemplo resuelto 4 (lo que queda).* Luis gasta $\frac14$ de su paga y después $\frac23$ de lo que le queda. Le quedan $10$ €. ¿Cuánto era la paga?
Tras gastar $\frac14$ le queda $\frac34$. De eso gasta $\frac23$ y le queda $\frac13$ de $\frac34$, es decir, $\frac13 \cdot \frac34 = \frac14$ de la paga. Si $\frac14$
son $10$ €, la paga es $40$ €. *Comprobación:* gasta $10$, quedan $30$; gasta $\frac23$ de $30 = 20$, quedan $10$ ✓.

*Ejemplo resuelto 5 (una diferencia que es una cantidad).* Un depósito estaba lleno hasta $\frac15$ y, tras echar $55$ litros, llega a $\frac34$.
¿Qué capacidad tiene? Los $55$ litros son la diferencia: $\frac34 - \frac15 = \frac{15}{20} - \frac{4}{20} = \frac{11}{20}$ del depósito. Si $11$ veintavos son
$55$ L, un veintavo son $5$ L y el depósito, $20 \cdot 5 = 100$ L. *Comprobación:* $\frac15$ de $100$ es $20$ L, y $20 + 55 = 75$ L, que son $\frac34$ de $100$ ✓.

## 8. Errores típicos

- Sumar numeradores y denominadores ($\frac12 + \frac13 \neq \frac25$).
- Olvidar que las partes deben ser iguales al interpretar una fracción.
- Comparar mirando solo los numeradores o solo los denominadores, o usar productos cruzados con un denominador negativo.
- Al dividir, invertir la primera fracción en vez de la segunda.
- No simplificar el resultado final, o simplificar sumandos («tachar» en una suma: $\frac{2 + 3}{2 + 5} \neq \frac35$).
- En los problemas, aplicar una fracción al total cuando se refiere a lo que queda.

## 9. Resumen

- $\frac ab$: $a$ partes de $b$ iguales; también $a : b$ y operador ($\frac ab$ de $N$ es $\frac{aN}{b}$).
- Equivalentes si $ad = bc$ (mismas porciones con denominador $bd$); simplificar dividiendo por el mcd hasta la irreducible.
- Comparar con común denominador o productos cruzados ($\frac ab < \frac cd \iff ad < bc$ con $b, d > 0$); negativas a la izquierda del cero.
- Suma y resta con común denominador ($\frac ab + \frac cd = \frac{ad + bc}{bd}$; mejor con el mcm); producto en línea (modelo del área);
  cociente por la inversa (cuántas porciones caben).
- Problemas: identificar de qué cantidad es cada fracción; dibujar barras.

## Repaso: lo que debe quedarte dentro de un mes

1. Las tres lecturas de una fracción.
2. Cómo se simplifica y qué es la fracción irreducible.
3. Por qué para sumar hace falta el mismo denominador.
4. Cómo se multiplica y por qué dividir es multiplicar por la inversa.
5. Cómo se resuelve un problema de «lo que queda».

## Siguiente

[[mat-decimales]] (otra forma de escribir las fracciones), [[mat-proporcionalidad]] y [[mat-expresiones-algebraicas]].
