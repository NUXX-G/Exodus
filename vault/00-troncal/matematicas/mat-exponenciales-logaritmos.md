---
id: mat-exponenciales-logaritmos
title: "Exponenciales y logaritmos: definición, propiedades, cambio de base, ecuaciones exponenciales y logarítmicas, crecimiento y escalas"
area: matematicas
trunk_level: 3
prerequisites: [mat-potencias-raices, mat-ecuaciones-segundo-grado, mat-porcentajes-finanzas]
academic_sources:
  - "Matemáticas 4.º de ESO, opción B (LOMLOE), capítulo 2: «Potencias y raíces. Logaritmos», secciones 3 (potencias de exponente racional) y 6.1-6.2 (logaritmos: definición y propiedades). Apuntes Marea Verde, autor José Antonio Encabo de Lucas. https://www.apuntesmareaverde.org.es/grupos/mat/LOMLOE/4B/02_POTENCIAS_4B.pdf"
  - "Matemáticas 4.º de ESO, opción B (LOMLOE), capítulo 12: «Funciones exponenciales, logarítmicas y trigonométricas», secciones 1.1-1.3 (crecimiento exponencial, el número e) y 2.1-2.2 (definición, cálculo elemental y propiedades de los logaritmos). Apuntes Marea Verde, autor Miguel Ángel Paz. https://www.apuntesmareaverde.org.es/grupos/mat/LOMLOE/4B/12_Exponencial_4B.pdf"
  - "Matemáticas 4.º de ESO, opción B (LOMLOE), capítulo 4: «Ecuaciones y sistemas», sección 2.4 (ecuaciones logarítmicas y exponenciales). Apuntes Marea Verde. https://www.apuntesmareaverde.org.es/grupos/mat/LOMLOE/4B/04_Ecuaciones_4B.pdf"
  - "Jay Abramson y otros, College Algebra 2e, OpenStax (Rice University), sección 6.3: «Logarithmic Functions» (el logaritmo como exponente, logaritmos decimales y neperianos). https://openstax.org/books/college-algebra-2e/pages/6-3-logarithmic-functions"
  - "Jay Abramson y otros, College Algebra 2e, OpenStax (Rice University), sección 6.5: «Logarithmic Properties» (reglas del producto, del cociente y de la potencia; cambio de base). https://openstax.org/books/college-algebra-2e/pages/6-5-logarithmic-properties"
  - "Jay Abramson y otros, College Algebra 2e, OpenStax (Rice University), sección 6.6: «Exponential and Logarithmic Equations» (igualar bases, tomar logaritmos, soluciones que no valen). https://openstax.org/books/college-algebra-2e/pages/6-6-exponential-and-logarithmic-equations"
hints:
  - "Concepto: el logaritmo es la operación inversa de la potencia: log_b x es el exponente al que hay que elevar b para obtener x. Por eso sus propiedades son las de las potencias leídas al revés: el logaritmo de un producto es la suma de logaritmos, y el de una potencia, el exponente por el logaritmo."
  - "Herramienta: en una ecuación exponencial, intenta escribir los dos miembros como potencias de la misma base; si no se puede, toma logaritmos; si aparecen b^(2x) y b^x, haz el cambio t = b^x. En las logarítmicas, junta los logaritmos en uno solo, quítalos y COMPRUEBA que los argumentos son positivos."
  - "Documentación: Marea Verde 4.º ESO B caps. 2 (sección 6), 12 (secciones 1-2) y 4 (sección 2.4)."
exercises:
  - id: logaritmo-por-definicion
    tier: 1
    type: numero
    sig: 10
    prompt: |
      Calcula sin calculadora $\log_{{{b}}} {{N}}$ (puede ser negativo o fraccionario).
    variants:
      - values: {"b":3,"N":"81"}
        answers: ["sha256:8d0536cd62cec8a1e3b3d14f057a313335dcc560bb46851a3e5bdf5d9f8dcdc6","sha256:8165852d1668ffe4602f4d1b2bcd0f68cf45b2792ff96889244440229224c1e9","sha256:fe2e0ecbff0190618fa72507d07bd0aaf6636c2ee18a5925c08ac0ea3f58d730"]
      - values: {"b":5,"N":"\\frac{1}{25}"}
        answers: ["sha256:541011ef9c9600d78b2c9e49b1e670fb2c9a240c94e329db2d980461f7165566","sha256:b9e262738d5038fe10b135e45d71fb79b186281c672f29844f7a33aa0f8c8d8f","sha256:eafc76ee334bb74af86905ada8edc130d999a4056b391a1e106e4c414b70cd74"]
      - values: {"b":2,"N":"\\sqrt{2}"}
        answers: ["sha256:3572db34b7f4a9466582d90135f73bdf538b40667e8c758aa50f3bf9250cce4f","sha256:ce24c33fe918ef911b1d176be9b510fa0db66970346cef50896344d5126ea4c0","sha256:7e502d5f5a4ed423827e81627a71bf521f25bf4e862e62df00ad79dc0d6e8037"]
      - values: {"b":10,"N":"0{,}001"}
        answers: ["sha256:0b78c6c3d81ff5211efd4d8a687a5f8cb105613ee844d667b83d49d30b7a7b5d","sha256:f09c7382ec3d9a246f67f791bb28432008868f43edb56862efa26463ae72057a","sha256:ee5cfe94090988633ee4623eb84904819120c9e627f0a99f52529ad92fbeb07c"]
      - values: {"b":4,"N":"8"}
        answers: ["sha256:647053bf199ba917cd7149a2f506f2c9657fb554673211023614465db7ac2a79","sha256:29fe55c6b73a8e77685e8633d763ec06bc41ae393ae640d040823fe5c981d305","sha256:7d20bf5069724ca4efd330e795f7dd747578247844753d87e3d3b2aeea52f702"]
      - values: {"b":16,"N":"2"}
        answers: ["sha256:364f958395afb4270d3c2ab6c1f5cf59c5c206bbe54444a1c36c8c9f9f599e25","sha256:6bcb7dd8a66e52ffa15b2fc5556d9f372309e7cd6b5b7b972bc4ba1cbd5902a1","sha256:bdb5364366d31572f74c9a7459a41b3b81eeedf74984fa9470436bbd235ead4e"]
  - id: propiedades-de-los-logaritmos
    tier: 1
    type: numero
    sig: 10
    prompt: |
      Calcula sin calculadora, usando las propiedades de los logaritmos: ${{e}}$.
    variants:
      - values: {"e":"\\log 25 + \\log 4"}
        answers: ["sha256:86fc70499f50c7c128c4ae2a4006bb2f91cbb118b03660d33072c55726de1287","sha256:d73282b882d181808cf6d2a6c5c3dab882280b6896395eeda6ee6490efb5c40f","sha256:c815d20350f052b13e1bce81e619215684f98c627719a08221aff694ff4aede4"]
      - values: {"e":"\\log 500 + \\log 2"}
        answers: ["sha256:8ae6d8fca8c55ca295a9b8dde2e1700faacc3ab092d078634e941a68f02372ce","sha256:6b705d018fafb1a70ce10d4541bd71aa6f99583d780d033e7fa08e86e2795783","sha256:749035adb95bfe49ceee2fd0b039bc9e0361ec6f209a7b8436cb44ce54f32896"]
      - values: {"e":"\\log 8\\,000 - \\log 8"}
        answers: ["sha256:a1baa7ad96af584ed9ba3ce85aef2876c42f9ee9619d7eb3f8ede35aab451d3e","sha256:cd564a58d5bc977c94b843a70a5b3b4de96999cdc91e6b624787a66b0c962516","sha256:59fd97f5838224bb3495dc46b64d67118af62080a4be21a556f085e00aaaf009"]
      - values: {"e":"\\log 40 + \\log 250 - \\log 10"}
        answers: ["sha256:40c5001b73611735cf8bfa6e148d858539bda1e3cb5c64d94b74fbee3d899c8c","sha256:365252bcea823fe451c04878fb076ca990f66dd53e3e88fcdbd22954c461d502","sha256:f0da70d295c384e446f551aef45cde06c5b4f29d8b15dd8003ef6734558b5133"]
      - values: {"e":"\\log 2 - \\log 200"}
        answers: ["sha256:ee55ba5672829dd4ba627205b361be196fa0d67c00873df16dcdb0291547996c","sha256:6a31feb5feb2743bca9a445601d65631eab9b75fc04ffd1fd780224e0639dd92","sha256:65cec2584e5aa7a9647560f5857a2cad1bb289a0b7b8057de3bee416b6971646"]
      - values: {"e":"2\\log 50 + \\log 4"}
        answers: ["sha256:67605d2e61a72c9e1fed80b56fcec0fabfe22a035b119140dd46a4a8abec67a9","sha256:74c7f3e478778633decc745985ec60e40a4a2def84725a2fd06f8a607e5efb64","sha256:587f24f5ae6fcf6f646fc4e502d18668d3efaaa322314c02a9be446f72d5ced1"]
  - id: desarrollar-un-logaritmo
    tier: 2
    type: numero
    sig: 10
    prompt: |
      Sabiendo que $\log x = {{A}}$, $\log y = {{B}}$ y $\log z = {{C}}$, calcula ${{e}}$.
    variants:
      - values: {"e":"\\log \\dfrac{x^{2}\\,y}{z^{3}}","A":"0{,}3","B":"0{,}5","C":"0{,}1"}
        answers: ["sha256:4a81490b9868debd3eeee18504915a5bb38db28fce40071aa5a73ae121254668","sha256:b82e4829e925b0913a1bba656df61ff72181bc176de8724709093e16f3159e5e","sha256:c40f0ce703ac269d2cde942fa72c796b8080b8d252f810c2deb62669477ab6d5"]
      - values: {"e":"\\log \\dfrac{x\\,y^{2}}{z}","A":"1{,}2","B":"-0{,}4","C":"0{,}6"}
        answers: ["sha256:309862a9a0ccb1a5ca96afc155beb966f4473cc5d6972a5dee6dd8c754c95242","sha256:6e52994dd2777b934b78486131ea3cca76c2af1cd32d7c15610faf54af2a5e3c","sha256:33aad4ca15cf9891926e2582efc74ab0bb34bd29b04da88df93d4c6ac14b2d1e"]
      - values: {"e":"\\log \\dfrac{x^{3}\\,y}{z^{2}}","A":"0{,}5","B":"1","C":"1{,}5"}
        answers: ["sha256:cb50bd898b98a5583e5b2fd16d4a0fc512aab26b63d8f148d11099d606c1757a","sha256:8e5e6c7176b24be35f9329ff7fd7596de31bcc6885faa7bad5d5dd05f88d25c5","sha256:f0f5cbdbb0af9b60f1ee3ff9bd4e70829954d0990bff93c525800598a0f0078f"]
      - values: {"e":"\\log \\dfrac{x\\,y^{3}}{z^{2}}","A":"-1","B":"0{,}25","C":"0{,}5"}
        answers: ["sha256:a9c5b3ada04aec43eea2487bc15e3ffd74206b989c2de29eabe5905b77215335","sha256:bf354b815c5409f7562b6e06829424dacb85458edf4985f78769da06278c2672","sha256:6042ed8e6197ded726a372e06d9476190a57885d638fd1130bb6e4018956163e"]
      - values: {"e":"\\log \\dfrac{x^{4}\\,y^{2}}{z}","A":"0{,}1","B":"0{,}7","C":"0{,}3"}
        answers: ["sha256:360b5270e311c8f0ee88188714c81bc71521ca3aa92cc294924d3156f92b7807","sha256:b2a3f4f04881b39979e5cadc6c49bad50ec3bb9fe94c03ef30aefcb82db21027","sha256:47522e3c14ead848415dc6957c66733234f973c16bd0d2bd372339f1d594bb21"]
      - values: {"e":"\\log \\dfrac{x^{2}\\,y^{2}}{z^{2}}","A":"1{,}5","B":"0{,}5","C":"2{,}5"}
        answers: ["sha256:f65102151192703bec7e6e3d750349a26c138f87f199f2e3de57901995352aec","sha256:90c850f6fd15cc8e40e1d7fbbf95aedac263e3b8be84ae0d3eacff9e9a1f6ab5","sha256:c1356e4fde2e878d54abee67138938db9177c94b955b7a675d1dec4119eab236"]
  - id: cambio-de-base
    tier: 2
    type: numero
    sig: 4
    prompt: |
      Calcula $\log_{{{b}}} {{N}}$ con la calculadora (usa el cambio de base). Respuesta con al menos cuatro cifras significativas.
    variants:
      - values: {"b":"2","N":50}
        answers: ["sha256:fca25afa914d0cee075c79bca4d256abb2fa39e8f1359c386cb70eb8531d1771","sha256:c8e2dceda18f0e157f0425c2c2a642fd23691b703a5c29508efad48f469dd7b9","sha256:2976b7351c594e75722b4939a455b6168ed39a77fd82a02aa948280ce465359e"]
      - values: {"b":"3","N":10}
        answers: ["sha256:3a5ecd92a9d477d7a0b0c83cbf16c50c29b94ab7a0d528f2481e014cf6523650","sha256:47c51ba952bf7b14a63e148967a4f8ae5a13638d68d4a89a5a911ef146b75da8","sha256:f37e55aaa333adf7332539b58917b2080f45813fb330c50da128ccf6954f1d74"]
      - values: {"b":"7","N":100}
        answers: ["sha256:c9c0ba8e213673e834420566d246dd7cebc392cea436902cc9f4a9fc15aa7ef4","sha256:b15e900d692f761b407713687a237f35fc0df2c3324093066f8d349ee5a5aa8d","sha256:b796fc1478bd3485a4793fe07f9ac2d3f33ba91d9d0df9c6565119027961f399"]
      - values: {"b":"5","N":2}
        answers: ["sha256:0dfb2dc187f4dc5f03e8933d31d9c99c3d97635a94b2a850ba5abd0ae6e3e34b","sha256:850e866164065c618c86cf934f1487e1447856a4a46787e0254703345d7edac0","sha256:56223f1631f68f13d7903b8a91001615ac2594b415cc8024462c5887fa013394"]
      - values: {"b":"1{,}5","N":30}
        answers: ["sha256:213ba5039ed04fa85176d9788049d69b3a6112010324741c047d9845f1dcb043","sha256:a601291f2b48b7aee5375dac662221bf41590f82d28b2653ac01a686c16137fb","sha256:07e53721ae6935ba77a49875eb4ffb959209778003277d4db9c926b580d48ca1"]
      - values: {"b":"0{,}5","N":12}
        answers: ["sha256:560f587dd1544cd9018dabc0a33a2c676624af715ff59bd8dae9c0123e15e5fc","sha256:f17c7dfd2513fcbab049632fc38f82407eacd32dba9ba09ca9447b50e8db7f13","sha256:1b76fbae9c7f42881181b60d88e4a0b2faacebc2360e99e02fd2082bde850fd0"]
  - id: exponencial-misma-base
    tier: 1
    type: numero
    sig: 10
    prompt: |
      Resuelve ${{b}}^{{{ex}}} = {{s}}$ escribiendo los dos miembros como potencias de la misma base.
    variants:
      - values: {"b":2,"ex":"x + 3","s":"64"}
        answers: ["sha256:3e8b9e1d2661decda2e3b30cf8b108fd34e1708721b5db37543c2a47000d022a","sha256:a084b1f0ddd9c1311e8602a5a7dc2362685c1ab08a2ed2a6585ffa299d193628","sha256:c5bae80637a57fdff294e9db83b7cf2cb2160bc3ec4218ccbb05e705cee5d853"]
      - values: {"b":3,"ex":"2x - 1","s":"2\\,187"}
        answers: ["sha256:53a06f3cdd3b1bea31c576967b3536376416f93e16901f74b27aa73932c83058","sha256:da826af9f80e1d4efc4c852475b3b59237d5586d513d4dbd063f43c460dd64b0","sha256:9c87e17e81e439b085be056a682b9d2640aa3eeb09aabbc6fe2171538e5f2818"]
      - values: {"b":5,"ex":"x","s":"\\frac{1}{125}"}
        answers: ["sha256:94d7dbdfd5e153b5237f50addd81c5c8f8ac12c7ba9d7d01448228570ad20265","sha256:10faa1b85047b741c302ab2b3e24d6437a1cd62b772c938e59021f549587530a","sha256:7cdc60fa95152e283e7c15c168dd462a17b391e0357466aac54f06118b133245"]
      - values: {"b":2,"ex":"3x + 1","s":"\\frac{1}{4}"}
        answers: ["sha256:6199a176703111f067bf41b058da74a67163095f8570dc6243c9593434d05258","sha256:c1e1edf71abbf9a45cbba845245f0d7b6a961763255883e7fca5b62e5f797e04","sha256:1a3268185c067ffd5a7ada8b4f1437b51679d9f84a40411f3c71161b08dc2cf9"]
      - values: {"b":10,"ex":"x + 2","s":"0{,}01"}
        answers: ["sha256:e04dcc9e293224a6f4d7d1a7299fe23e87cbedfac4964a440fcecd46c97690c5","sha256:78b1e494bcb078420c0aa883244c96af352545ba139c411741b12ef89b28e427","sha256:617bd73c52acf81547901952ed731229e5c87782a1b27abd5ef5c0891289678c"]
      - values: {"b":9,"ex":"x","s":"27"}
        answers: ["sha256:88af6974127d891e8a8b77caaaeda89b7c4067de584d8623cc436cc92dc2d49c","sha256:9195f3bc51b1878fc364e6b0913abefcc63ecd770f00bb277aa9a71e84011f66","sha256:335d953454409bcb63564d23c4337f1b046e87bc58cd86a29c44f4e99386fbb0"]
  - id: exponencial-con-logaritmos
    tier: 2
    type: numero
    sig: 4
    prompt: |
      Resuelve ${{b}}^x = {{N}}$ tomando logaritmos. Respuesta con al menos cuatro cifras significativas.
    variants:
      - values: {"b":"2","N":"12"}
        answers: ["sha256:9f4eadc40a77b00598ef2f11dc525c1a2c4a09685ce7526a22d731ffd2ad7ccb","sha256:8a3907da65c31157003fa2f48105c95e84a9b9525ea28d5dde5f8cad7d931b8b","sha256:d7ecad04eeb48d308d085a91b39e3ea6fdc3ab0177ca4555ca92769834664067"]
      - values: {"b":"5","N":"40"}
        answers: ["sha256:3ca4f5c7fda8d7d85793eecbe293119712adbc29271ea3442423498ba48ac8be","sha256:5b8dcbdf1c095baefbe883a9c6787768c422a8b9128f9d16a70f87b8b3c86164","sha256:aa58ec6224284d130c72f6dd94dfa22197ba325bb80629f78b396bd10554bb7d"]
      - values: {"b":"1{,}05","N":"2"}
        answers: ["sha256:eb57f0e4e2a8bf851076b2414dcee37d74eddbe6fe2bc5c139268316addc5a46","sha256:97ffe02f4a2e3be3bb89a696359eb0de4b7946f65311641f0f285f325f23f3a6","sha256:b9a57d18ca82ade05c3eaec0b04f74b9cd2ff4ac396cb07b34e7612df2a8d7c7"]
      - values: {"b":"3","N":"0{,}5"}
        answers: ["sha256:6fa24c9febe8e481ad278ec2f1306ce6a8c350119d145628b1ea66eb7c5d71c1","sha256:a173e304315f4577f05d9793dc6ccccf8ffc7a7ba7d5c12b97fd5a4818234960","sha256:92663eb06b0dc7827ecc134670fd4eeca94e41c228b796ece12e350f71e45408"]
      - values: {"b":"10","N":"7"}
        answers: ["sha256:77ad980c611cfefe16bc6deba82833a5eedb06da734722955749750a5ca756b1","sha256:6fcca0eee13bd0bbbc36eadd1a9d1d8b901e0c7bfc20fe3e71bdbfaf24db24b1","sha256:9b9589ff30aa5d8131dd5cc6d12d3e408c32b1f098e2db72b0e366e230a9ef54"]
      - values: {"b":"4","N":"50"}
        answers: ["sha256:2d5680afb3f4fcc548cbd4842a76bbf083cee39e71b57a7c43f823c9e232551c","sha256:c97906c19c89b6d735c7827858ffdd29bd31135cfc22468b5307f2f72ec0bdbd","sha256:f26f0beb412f747903d8886f897c31e83f7ee70e307b187cf2d00e55f222ed95"]
  - id: exponencial-cambio-de-variable
    tier: 3
    prompt: |
      Resuelve ${{B}}^x {{ts}}{{b}}^x {{tp}} = 0$ con el cambio $t = {{b}}^x$ (descarta los valores de $t$ imposibles). Soluciones de menor a
      mayor separadas por `;`.
    variants:
      - values: {"B":4,"b":2,"ts":"- 18 \\cdot ","tp":"+ 32"}
        answers: ["sha256:2192dfe7c072e51bc665f3cf7966dd5260acafe140c94ddbd3e647a592956039"]
      - values: {"B":9,"b":3,"ts":"- 28 \\cdot ","tp":"+ 27"}
        answers: ["sha256:29146eb203a325319fce1b33a3812e9fd3662bf8589143019f76c13a2901b0cf"]
      - values: {"B":4,"b":2,"ts":"- 4{,}5 \\cdot ","tp":"+ 2"}
        answers: ["sha256:08165339490e6089b8c9706d04c057083734242352c1c09d94b9091a87e3c9a1"]
      - values: {"B":9,"b":3,"ts":"- 5 \\cdot ","tp":"- 36"}
        answers: ["sha256:d4735e3a265e16eee03f59718b9b5d03019c07d8b6c51f90da3a666eec13ab35"]
      - values: {"B":9,"b":3,"ts":"- 30 \\cdot ","tp":"+ 81"}
        answers: ["sha256:b4920aa4262beeff689fdaa95a18e8cb1188ca0093a566f759619f97564d47ce"]
      - values: {"B":100,"b":10,"ts":"- 101 \\cdot ","tp":"+ 100"}
        answers: ["sha256:4678a16a156b8b96e70f49eb04791bcbb641f47e8000b01a5abd834c58bf319f"]
  - id: logaritmica-con-dominio
    tier: 3
    type: numero
    sig: 10
    prompt: |
      Resuelve $\log x + \log({{xa}}) = \log {{N}}$ (logaritmos decimales). Descarta las soluciones que no estén en el dominio y da la válida.
    variants:
      - values: {"xa":"x + 2","N":15}
        answers: ["sha256:160f4fde6f9b4730d72a72cef66caea6395ecf101d8bbe4411ad2dea82ec5914","sha256:fc5c63819d290e2b03173be481f42877b5a10f2a3ed7d9c8095622408331a418","sha256:1aef5ec7ea2a30d066c79ef0df9b018917533fc41ee95a246ea3e4e8bdb0d1e4"]
      - values: {"xa":"x + 5","N":14}
        answers: ["sha256:c345f1eea75870683b75e1cc581273b268c423eb577d90784be99f50fa038d2f","sha256:49332aeb72cf2bbcb322d6bdc9cb6ee6f967bd2eee93c5c8f579aa6fb6b0b052","sha256:50fe28f16e81179728b10cc32149f8f4aa76f893bc0f2c22e534267af03b40c7"]
      - values: {"xa":"x - 2","N":8}
        answers: ["sha256:f651ea4446b93f8018abaef7d2e4f159ac11f94c8f32e93d59b1c782f4995eaf","sha256:2bd0d11eed61efaae930c5de4cd3607ede1236b609d1df8432923cf21293b00b","sha256:68ae33379a80d6c6481bd18fc4f3af594980314b05e786eda21ab276f18623d0"]
      - values: {"xa":"x + 3","N":40}
        answers: ["sha256:2683428707bcfdffcbf27deaa34387035ee1b1f3acda125761d89eb8ea15ec08","sha256:15d47f3664b2c9363f34d5a62a06b41d722ad39e18b4eeb2ea7eca8147a69db4","sha256:268e0ad8f5722fd33765f4957347b54538f0f14eeec95b7836b13dfbcf3bf5a2"]
      - values: {"xa":"x + 1","N":12}
        answers: ["sha256:dc846f45a5184973b96816ca0910424354f0bdbc1c144dc7f3bc4185116f6f05","sha256:58efdabab31e6028f2804aad891fc1eff1d52657ecc31c20e93c3bb6514f7424","sha256:4989a98dbf123eb9481da2436166abcd6c4e5114314d15e768b902700cfa9413"]
      - values: {"xa":"x - 4","N":21}
        answers: ["sha256:d90373fcb90dbdb7085476324202cdd3201cfca6be43490aa115a4c32f0c28d7","sha256:bb4ce745702ebe6c279bde9c567e8eb62e1847944b83977d1d364b7d50125fd5","sha256:002834b7a66b2722325e3a83cf23c2942d333b44da3572d53e9772168c74fb36"]
  - id: logaritmo-igual-a-numero
    tier: 1
    type: numero
    sig: 10
    prompt: |
      Resuelve $\log_{{{b}}} ({{arg}}) = {{k}}$.
    variants:
      - values: {"b":2,"arg":"x + 3","k":"5"}
        answers: ["sha256:4890ac1389b21ee13964f014b4ef2fbb5c87d1f681373e8ad07ed990010bcb79","sha256:5d1c73449f71c72224ccba53762a702da63f001cad7b0bc64f02bf346ad04e74","sha256:f96cbfe980264fcdc54396c2297d77b60d4333b612e8df648ad8a93664ec4f66"]
      - values: {"b":3,"arg":"2x - 1","k":"2"}
        answers: ["sha256:bb0f1dc8e495a07a96feff5548666508bbd8f729de641ac827cb15ba179c48eb","sha256:3abdb34a765ba16f00d1d9a2f8f208c38c186d4176781b1215f6e98dd768daec","sha256:fd22f30faa6b7c241809eb8bdf509d4e199a6c8219fb2ed0124ae6ff6238030e"]
      - values: {"b":10,"arg":"x","k":"-1"}
        answers: ["sha256:227d84b5d3635a5c2aaf91004a742e5c14c352244efe6a4aeb2ff168f622e9c9","sha256:b3d909f6dd3cf07a00c57827198b4f75e2e774111b39f7261b15ee5313888510","sha256:4d94fa568cca4817d523c37f0b88aa77a5232fa4d70f843aea972032c506e431"]
      - values: {"b":5,"arg":"3x + 1","k":"2"}
        answers: ["sha256:eff57b8c628b8e5c6c584ccc06dd3341c1459f6483ec7d5c20b4781d2b549d9d","sha256:e944bdb17f802c7a6e63a1437a1e3dbd2cee0778f7be4c9443eeed4c17f4eb03","sha256:4911120b6bcfb94b379ce36d01a62b4f52658d72a3859d1a313ebb7e3d61b931"]
      - values: {"b":2,"arg":"4x","k":"-1"}
        answers: ["sha256:930781e212e8e15cd4c632cefd546d4a05ef552335b68593ee51db50b30b5cdf","sha256:f7cda4f05db17f8ae84be555d3a271b76dc0612deed5d55331cc487fc59ed25a","sha256:9e8a87c85c4fb8b80978d5a78d9f54a3621882f97b67bdc4c81d4a7c52fea22a"]
      - values: {"b":4,"arg":"x - 6","k":"1{,}5"}
        answers: ["sha256:701749b4c6ee004d5892dd0c939ab386529d2da41059b3a21bdaac0b600a8962","sha256:a13806d11b16ceba15262bdff4dcabc49a85f19c35502f098c6407eaed8da8c6","sha256:29182dbbf756d3b30de3c08ff96343901dd42ca7f08f6cf2de825a60c260db23"]
  - id: exponencial-factor-comun
    tier: 2
    type: numero
    sig: 10
    prompt: |
      Resuelve ${{e}}$ sacando factor común la potencia de menor exponente.
    variants:
      - values: {"e":"2^{x + 1} + 2^x = 48"}
        answers: ["sha256:9ad24a6de377d40b363af202e61b847d5a2825e9dc1f7c112c4e71e6f8810ec6","sha256:f4ac4423c7f1e26816c5e075ee4d927ac99a5be00598db8c16b2660f2ba1c008","sha256:006385c78b395a8fcbb7a1eb8082764d02ef99233c2f3998a677ec85ff99207e"]
      - values: {"e":"5^{x + 1} - 5^x = 500"}
        answers: ["sha256:2e852df450f18db4edec35fcd39702746dc3f47d87381cb651ca378b221b0a0b","sha256:ffdabe8abadfc5fc0bf528fac45dedbad09c4d7169bf2f24e94a40c311a52ea7","sha256:be38281f908f77dd04339cea5bea736b81c782dac0715fca4a7097167d0e755e"]
      - values: {"e":"3^{x + 2} - 3^x = 72"}
        answers: ["sha256:21d10bf55efc05fd3fda15c7fd5b05dab143ae7b01f8a47b594ed010cd125deb","sha256:ed73f07e544712431b545035b42b14de5ba59ec2812c58935a39b074edbe3433","sha256:75d8f6ed97b344f671ad3d64a8d52f870c9a7bf42dfc3b55028f04863934fee4"]
      - values: {"e":"2^{x + 3} - 2^x = 56"}
        answers: ["sha256:0b2b96a6a1a3bd5e10e44c46ac8245d0aa55fd5d098542a4b63f7ac8d23c20cb","sha256:2ddbb20d62e4e8c4a0247cf17a928549b52eb5841d6813a9c560b8323b6831ed","sha256:2c8f83a389265be557e4f5b0d3eaddd165f23c8511977786963b9cd03660125e"]
      - values: {"e":"10^{x + 1} + 10^x = 1100"}
        answers: ["sha256:a42846cb0be25188a6002c15d77302598373149e9e40f6f171542b4e44f85588","sha256:9d0c32f599e7ad406e4865002f56b160cfb60f3c81e25106040afa200ea525b8","sha256:bebb708af2ec48b9f5b716c135aed4e3d573bf085d2dbda676e4b04dc89f4259"]
      - values: {"e":"4^{x + 1} + 4^x = 320"}
        answers: ["sha256:42e25a8e05f6f4c5a9854eea0dc5f191cb53127427d4a4e2a1228e01dc900d78","sha256:d0acafb4c1f1f73b6c7b8a965cfaaabb8a71107cdb33713d11619b2375b13141","sha256:2131eea184ec01f48b4af53f8b7b6450e097b982b1a0f80f7e92daa9470f4085"]
  - id: logaritmica-con-potencia
    tier: 3
    type: numero
    sig: 10
    prompt: |
      Resuelve $2\log x = \log({{arg}})$ (logaritmos decimales). Comprueba que existen todos los logaritmos y escribe la solución válida.
    variants:
      - values: {"arg":"2x + 15"}
        answers: ["sha256:3c37845128d17586cb195af8aa336b0ff662b4006640dc6d3ecd1e7d50579c5f","sha256:aa87d4adc0f284184a842f3cdf1d00b8a6d036a88b1d4c1113eb3bed6966e71d","sha256:26522ee2a4c80edc5ce71b3bed84d1a9de083de033223217a53fdf8bcc4fe0ff"]
      - values: {"arg":"x + 12"}
        answers: ["sha256:efa2324c1c6f21efe1507a5d1f08e1e94fd2f993cf85c45bbadcec76c7b30c3a","sha256:06138fb9905ef774fba2072a4c3b2611f27d8d32dd9d995e8fc66c3abc032748","sha256:e91c38ed4140b05f819bf785c62a13ce58f7d609b2886c31b16a53a62ebf784a"]
      - values: {"arg":"5x + 6"}
        answers: ["sha256:2e700435b1e9669cafb706dfc4b218f2ea3719c2c610c586a9b6b636d1fc56d0","sha256:2d14ebf1941cc56153280fc3d8c53b79ae2a4f515b660ec6c3800a72995cfa80","sha256:60d0f3f6e27756a16c20e582803309290b7b5738ccd28565c9d3c66e2ba6ee07"]
      - values: {"arg":"4x + 21"}
        answers: ["sha256:6243ea33c10c3f7ba5924b6b6c3df3ae3d8276f8666a0ce3cb0a66eafd0960f8","sha256:fb9d09eb5c4ae2ba158fbc923cb9f7290351b98bbc1eb0f6dfd9860e4f9ce674","sha256:21aef96d4fd90be8b5879149466198c429f625975b761c3a8b08f1d7af2bf052"]
      - values: {"arg":"-x + 20"}
        answers: ["sha256:57b8feb1b6d10ea995626aa87764e88944ea2ff57a0900b024ee97065578428c","sha256:fc4aebcc9511ff9676439f6c3a4d1d944c59386f2d779e1e752310f44b27ce45","sha256:94ca2ba66c68d5a819b51901bd4c5a5487201b0cc491ff703c4e537f8d077b4d"]
      - values: {"arg":"3x + 28"}
        answers: ["sha256:0981f66f43fa0bc46f0c086e14c7e6136c7f4fe9002d7bc25dd5505cc34f4504","sha256:948c3153bac243566abe9888bcbdf5500c516c9ff56bdfccb5fed92695370c11","sha256:d3c949e00b38215d9659acfad25317ec984d2b23acf646e9c1691960d29f6d39"]
  - id: cifras-de-una-potencia
    tier: 2
    type: numero
    sig: 10
    prompt: |
      Sin calcularla, ¿cuántas cifras tiene ${{b}}^{{{n}}}$? Usa que un entero $N \ge 1$ tiene $\lfloor \log N \rfloor + 1$ cifras.
    variants:
      - values: {"b":2,"n":50}
        answers: ["sha256:e0aabb5b9a738a7ec579b8122d29e162023b4606b20d3dd8adbcc185a3070ad5","sha256:dd7d52759c4b6ac7d87162a77d38355787ecb0c83c78a16b0489ce3a28d75970","sha256:3635527d35990938ff3b99a0da021b9b6a6f94e0e42a7eaacf5a402d39c628f2"]
      - values: {"b":3,"n":40}
        answers: ["sha256:49eaa69e17e6e32a332336a2d796a47473b46622027e43093de28852a81006c1","sha256:a0afc92edb0d81b0e7baf657510047ec56afec9af9c442ebc3234cbaf7dea338","sha256:a914aa29bcde1d94cdb4186fda51740d4b1e957f6b85215de6f7e462c3060d5c"]
      - values: {"b":7,"n":25}
        answers: ["sha256:8289389327f30388052f5b64fa6bf1d3c9faa248d15c7db29ce467651ea52f60","sha256:7dccc0a14955ac6d0bd177405a91d28e403a2d2cf64b39302fe83e80f8d287cc","sha256:de90c5e02a0f2a238c84f7ffbb60c7f85ba34b36b3fb6f0109e36a055fe74a74"]
      - values: {"b":5,"n":60}
        answers: ["sha256:28a3f157a3e6ce93b354a09977f25c9cb43f60886e83c16669191a58b8754c82","sha256:0c2713ba77352bcf52c05880048a776effd1d1302cd309276a9f2747543cb509","sha256:5e51a025bd119c9661a5b9e195f8f3b3770fb7874d74efb626daccfac9acf6f0"]
      - values: {"b":2,"n":200}
        answers: ["sha256:0a81bdcafa91bacf5d257df904bb68eaf0c24a5e3616a9bdc28dfa7edc75175a","sha256:635fe7e4bc2fc9792d350407c136a9b7219ae8825f8891f59a0c6af78964d1b6","sha256:9261ff1634d9ef82b0548667288d1a70c8952c8e0f8d1cd0d28374ee2196cc7c"]
      - values: {"b":9,"n":30}
        answers: ["sha256:ef993e56cb8b6b4f15fd27da5cde8880a4f624df805325e289f0b9fe883de8ea","sha256:8799ed6d858e781f3c4337667eed0b91f2f102e708bd468d49de8853f1be4d57","sha256:64dad0b6c0b885dd86aaf8c3d13fbb92d2fa60d240c53be39e7a138333b52f49"]
  - id: anos-para-crecer
    tier: 2
    type: numero
    sig: 10
    prompt: |
      Una población de ${{P0}}$ individuos crece un ${{r}}\,\%$ cada año. ¿Cuántos años completos tienen que pasar para que **supere** los
      ${{M}}$ individuos?
    variants:
      - values: {"P0":1000,"r":"5","M":2000}
        answers: ["sha256:1351ca1bba9a095762a4deaf34560b6652ea5bd8dcfdd9885ef6bf9ec2cd8a86","sha256:af65ca7e1faca3405eccb9aa82f3f7b84ef27e811b56ec42732afea4b41d56b1","sha256:198574ba8761d63baef23c2274e3488d0fafa5da90f11585c1c77057bd8b762e"]
      - values: {"P0":25000,"r":"2","M":30000}
        answers: ["sha256:3da788b5c057ed03207d0e522e06a684ee33c05a7fdd413b9df686e2b0919234","sha256:d7a2492c037101101b29914e780fefb5dcff03f96be0c171810df3c369a06de9","sha256:f2ac91a24aeb57ce62692a3ba6a1e6ca8aa1ec640c507780f5915ed85c7a7845"]
      - values: {"P0":500,"r":"12","M":3000}
        answers: ["sha256:fed9ded312692bcfd4dc954a76ad06caabaed7a15b06cbe9853015d20157fce2","sha256:0fb66f96a47fef29dc0c61a9c1c1184b04f55c18879aef3bfcc6827fe62fcac5","sha256:747781c90088552bf19c2dc9b14b3a3660da2bce331d04ff24bc722eba2e1d92"]
      - values: {"P0":8,"r":"30","M":100}
        answers: ["sha256:0b73e17d57b583499c9daff7000ca52b8fe37fa686e67c3640c5fce8cd22665c","sha256:6f280647a28068b8dcc1848b56f16b5170f6cd033cca2a29f02ccf381f955b8f","sha256:81b79229a60ca6466de2395b85a64765b6dc36e3d9649a5d31d4f346b1330d01"]
      - values: {"P0":120000,"r":"1{,}5","M":150000}
        answers: ["sha256:adcf02026ef7471531bc1cc61adf044afb8daee7feb740e0d99d2b5d445d710c","sha256:0f1daff5db13990766a8c7dd143a9b369a35ac3270b183e0b4307f41a7942092","sha256:c6a9d354de0b9fb78e68761c26d3f2a90f429154bda5792a4f5638edde3c711c"]
      - values: {"P0":3000,"r":"8","M":10000}
        answers: ["sha256:51c0965a58e2304382bbc3e619dab41b3b1f8f973a742e8576799a646a692b1a","sha256:cf22ca30ce7f79df0e7556c6cd224c5d7a94b99c116381f8ba2633cd3093d87a","sha256:68097082ac67b9ecfaed55e3ab4d0b4c2d48cf23e630a2dacca4d8334419e5e7"]
  - id: semivida
    tier: 3
    type: numero
    sig: 4
    prompt: |
      Un isótopo radiactivo tiene una semivida de ${{T}}$ años (cada ${{T}}$ años queda la mitad). ¿Cuántos años pasan hasta que quede el ${{pc}}\,\%$
      de la cantidad inicial? Respuesta con al menos cuatro cifras significativas.
    variants:
      - values: {"T":"8","pc":"10"}
        answers: ["sha256:102ac5c268c322ab6974ac9cae6d349719a1a25d2ea9773e658b21e289ff8859","sha256:3bc630cfaa2b3532e5049dc4ecacf506ba53a6e582ee6ad6dc6559ca2c2da75a","sha256:0f476430fae051dca6dc9cb6e0d7db23da132ee6d47f4ba685ce6f2970a7bebd"]
      - values: {"T":"30","pc":"25"}
        answers: ["sha256:f6749d1f94095c652ce1d0803e753ae1b3b3414a989ffda12f305feb3fa6a6ab","sha256:da44c7c7ac7ac9970a5ccabdfae5c804348fd1f0ec9e99c37e5486eff80be60b","sha256:aa2d96d43d119fa9c75a30b9d964188348c9ad37ed4756e3e41bfa4fe2ea8bfe"]
      - values: {"T":"1600","pc":"60"}
        answers: ["sha256:3b5a1f39da162ea208047932caeb7c8f95ceef6d54ae6b2be85020c551fe3345","sha256:19220ba181070b52aa382651a33d9827afe1015d97fa6ecb4272533ca4fca052","sha256:f7b2053851a229c9405c93f98180f7223573db762f286b0cb1185fc4ef2f013a"]
      - values: {"T":"5{,}27","pc":"5"}
        answers: ["sha256:0600c4faae72a57d63f9683504d98ed2a2e4542c119f09ad118120ec906da507","sha256:e403a2ab6d006eeab4271ee1b9c7b225fb6fa322ff8bbec06db1c44520938669","sha256:dd5286fb08284a3b463586e259703800dd835b02a10bf96f5abd3efa068b46e7"]
      - values: {"T":"12{,}3","pc":"30"}
        answers: ["sha256:1dc9b6e3f9190749621cccf8ae082f841eed218b53a08bcc485e1ac069af9b11","sha256:9e954eafcba6ba17c2fba1894f441b534caafa0ba574b0f4b0f216036248dbb7","sha256:7d63bf9c8ec2bd1602808d775aa9de2cfbfad3289757174767e69723be43be80"]
      - values: {"T":"24000","pc":"90"}
        answers: ["sha256:0d21042a24e975a483456b2268b4d7b8d04061a03636b56429dd4421a8066e04","sha256:2251cb1e4fbb1dd62b37d2e089c7b9d7cd013f5d03e9e2bb871a117612855598","sha256:938ddeeba548959264d80c0af2df3fd074cfe8816ed9408625c3342b5adf79a6"]
  - id: calcular-ph
    tier: 2
    type: numero
    sig: 4
    prompt: |
      El pH de una disolución es $\text{pH} = -\log [\text{H}^+]$, con la concentración en mol/L. Calcula el pH si $[\text{H}^+] = {{c}}$ mol/L. Respuesta con al menos cuatro cifras significativas.
    variants:
      - values: {"c":"3{,}2 \\cdot 10^{-4}"}
        answers: ["sha256:98b909a6cd989f4b69d8610032245bcf9d5480757a421d12762a1612deaa5bfd","sha256:b60c7714f3c11575691d294e867743845cd0ad8deb932f2b6fde5f5e37bc7ee8","sha256:3fa20bc22d315e4bd5b94cbb2c5ea86efd36e800d12e7e0ef7ef97faee01e021"]
      - values: {"c":"10^{-11}"}
        answers: ["sha256:d81cfab8082dd0679796f9eeb7ecea852de2ce119878bc01420e36ea5ad4df28","sha256:ec802c026fb40804dce9cf5f14b4aa853b60ecdaa7af9d4f7fc0186cd6b9d898","sha256:cfb72899b42d99084d1ca617d7d04b3f7bbcc3b4ef13d9ae0dbc5ac0cb86b09b"]
      - values: {"c":"5 \\cdot 10^{-9}"}
        answers: ["sha256:41fd79bc900a3ebd01bf64100f18efec38dc56bc488f64b1612b8f966265e1c5","sha256:f663160ec5233561f6d06205fa1357f69340a92734838161b03b8721fbe269f2","sha256:cd6dfb6c6b59bcb53c877173dd9435bbbf43698ec2d2334390c9f7e8d30e93cc"]
      - values: {"c":"2{,}5 \\cdot 10^{-3}"}
        answers: ["sha256:802a7c599d04bbc3e46d32b7c2286332af80d4432da5af9ef0e73f4452e9639b","sha256:ddac2faf70b92bcb78ec8d973093a9265e5c3a3012bf9c8217a9dd64bbc05636","sha256:1d2cba0df3158b396352cb002d98488cdac7654ebb7d54ff176840cb4771d4a0"]
      - values: {"c":"7{,}9 \\cdot 10^{-6}"}
        answers: ["sha256:4f9f66fa0e01f17bf9129e9fa781ad985b84126bfff151bc24fb97523123672d","sha256:792dc4c518988ab10775e09425317958d5a80f70313af6b5b383b304202d146f","sha256:76707d10675473ac116be2726fd6d634d4cb44d0957a669bd0d4dea1aa381cbd"]
      - values: {"c":"1{,}6 \\cdot 10^{-12}"}
        answers: ["sha256:11939113889196e355e6341df4ece009b31891316000f82efcbac328d54c85c3","sha256:6773b80ac0fb1cd06c22a6a83141d1b145ccf9f4e71155c69ad0f0ccad890119","sha256:ffcd4bfc2ff3d02b134bebe6a52f07952266a18eb4326028c23d760300bfcb43"]
  - id: logaritmo-de-un-producto
    tier: 3
    type: desarrollo
    prompt: |
      **Desarrollo.** Demuestra a partir de la definición de logaritmo que $\log_b (xy) = \log_b x + \log_b y$ y que $\log_b x^n = n \log_b x$. Explica
      después por qué no existen $\log_b 0$ ni el logaritmo de un número negativo (con $b > 0$, $b \neq 1$), y por qué la base no puede ser $1$.
    sealed: "gz64:H4sIAAAAAAACCn2Tv27bMBDGX+WDwCFxBCPu6MJdmmzZMlZ1QUkXlQB1J5OiIMHwA2XI1C2rXqyg5FhuC3SSRN6f39336Zh4saE1wsk2eSbNUAE7ZJmV6keOXmGA6q5OBvUZjTiU9GLYFGb8xVD5PibNwfk+hg9qjUduhQvyUP2AHWLQfJnvjwF36E4qxfBPtZJgpdLOtLVkrM6Nb/rhFjtMedeAuLtCW+OBLGrja0EtpUD1e8YON/k+3E5v+f7IIfa1gSqButSZbjmOwcvwa9w8aY/GSWOo1CX5mc5nfEH08MKwer6K0dISF0Z7WBrfSu2hLRx146tf32a8jBQXRh5kQX0jTNxSDD0Ewk89TE+y1GkHlSs02mlI3hKTg4psXyWuHl9wr1IUQdtDMOQu/SdZpg6rVSPetKbTq9UWHLjQ6LQlqHsFNgicMY/vNTkBU6Vb00kK7ce3CYJl4lkg42E5voK8+FhIHPk1ng2sRq494SWQ01AblUJtJm9szgO0kypBbWNVT2ikdOPbMhgbrsZ3zljaCHOGGj6E2sRCnbZz0jJzIV7PviQ/1aXeVBS3k2VMB2zUOkkTF3JnimT77ZgUzrTkjCTb5MnqWkemyeoKOgq8WNCnCH5e5pV977pTjC+ECxuGKPziEpRk41cZilZi3yZwKz7Zfjqlf3R+oDqQb53+O336Psv4vwKPfWNNoSNGtJE3FUtMn5WP6ziE8fVDwCvLlhftS7pI7uPfOKPnlmp9BpkUVfMGF5Dvp993l/n8OwQAAA=="
  - id: r-definicion-log
    tier: 1
    type: opcion
    review: true
    prompt: |
      ¿Qué significa $\log_b x = y$?
    options:
      - |
        $x^b = y$
      - |
        $y^x = b$
      - |
        $b^y = x$
      - |
        $b \cdot y = x$
    answers: ["sha256:5f76e0296bdda5346fc0ffa3ae2b7508b2f4358257caac4af2b1839e456b8ffa"]
  - id: r-log-uno
    tier: 1
    type: numero
    review: true
    sig: 6
    prompt: |
      ¿Cuánto vale $\log_7 1$?
    answers: ["sha256:ab07d5764bab0f3239f185706572aaeb89148f971195885f33469689a7cf9412","sha256:80a89065cf61fb0f2f4bca25dc5cd508de065aff28b61592a0dc36dc76347d9a","sha256:19c81863317e2dfe2419e13127e3780a9ca881c1f7362d24ea4df1922ed5acf8"]
  - id: r-log-suma-error
    tier: 2
    type: opcion
    review: true
    prompt: |
      ¿Es cierto que $\log(3 + 4) = \log 3 + \log 4$?
    options:
      - |
        Sí, siempre
      - |
        Sí, pero solo con logaritmos decimales
      - |
        Solo de forma aproximada
      - |
        No: $\log 3 + \log 4 = \log 12$, que no es $\log 7$
    answers: ["sha256:cfc28ecad78540eb48f018daffa6ab84d405f5083b1d001e9968ec193c6aab33"]
  - id: r-exponencial-positiva
    tier: 1
    type: opcion
    review: true
    prompt: |
      ¿Cuántas soluciones reales tiene $3^x = -9$?
    options:
      - |
        Ninguna
      - |
        Una
      - |
        Dos
      - |
        Infinitas
    answers: ["sha256:b021c0c70bb2a56de92716148f995aa495dc46b058ec95375f03aa4161e28312"]
  - id: r-comprobar-logaritmica
    tier: 2
    type: opcion
    review: true
    prompt: |
      ¿Por qué hay que comprobar las soluciones de una ecuación logarítmica?
    options:
      - |
        Porque los logaritmos son aproximados
      - |
        Porque pueden salir valores que hacen negativo o cero el argumento de algún logaritmo
      - |
        Por costumbre
      - |
        Porque la calculadora redondea
    answers: ["sha256:8a2882e2a2b1ded0ddb554e77a9590806548ffc47cc8203c4a75e1c1ab31dbcc"]
  - id: r-potencia-log
    tier: 2
    type: numero
    review: true
    sig: 6
    prompt: |
      Sabiendo que $\log_2 x = 3$, ¿cuánto vale $\log_2 x^2$?
    answers: ["sha256:acb75bad8f3dd11ce937f493513ee9824639caacee069e2a5bb4634fd1301e43","sha256:0bb83df2d7bd50a58d7177772b14a55191497b0a1233aeb16a0fc39c6d500c8a","sha256:e5f1a2bc4605a2f51e5ffe7bceb8a9204420f2f3c21fac6015cf4e40b535b857"]
  - id: r-escala-ph
    tier: 2
    type: numero
    review: true
    sig: 6
    prompt: |
      Si el pH de una disolución baja de $6$ a $3$, ¿por cuánto se multiplica su concentración de $\text{H}^+$?
    answers: ["sha256:88fc76cb816df35bf5d279a0c2606f27c4a95b011a34619450e6f1acf856786d","sha256:d576b14b1882c1277ef4129803774c78d1738025f8d0beee0480a220a8b54e48","sha256:801fedad1d99c194591375dbaa317cfc5e1758a6c5194a21875d53dca6884ede"]
---

# Exponenciales y logaritmos: definición, propiedades, cambio de base, ecuaciones exponenciales y logarítmicas, crecimiento y escalas

Si un capital crece un $4\,\%$ al año, ¿cuántos años tarda en duplicarse? Hay que resolver $1{,}04^x = 2$, con la incógnita **en el
exponente**. Ninguna de las operaciones conocidas la despeja: hace falta una nueva, el **logaritmo**, que responde a «¿a qué exponente
hay que elevar $1{,}04$ para obtener $2$?». Los logaritmos aparecen en todo lo que crece o decrece en proporción a lo que ya hay
(poblaciones, intereses, desintegración radiactiva, enfriamiento) y en las escalas que miden cosas de tamaños muy distintos (pH,
decibelios, terremotos). Este nodo los define, demuestra sus propiedades y enseña a resolver ecuaciones con exponentes; al final de la
sección 7 resolverás la pregunta del principio.

## Objetivos

Al terminar sabrás:

1. Calcular logaritmos sencillos por la definición y cualquiera con la calculadora (cambio de base).
2. Usar y demostrar las propiedades de los logaritmos.
3. Resolver ecuaciones exponenciales (misma base, factor común, tomando logaritmos, cambio de variable).
4. Resolver ecuaciones logarítmicas comprobando que existen todos los logaritmos.
5. Resolver problemas de crecimiento y decrecimiento exponencial y entender las escalas logarítmicas.

## Qué debes dominar antes

[[mat-potencias-raices]] (propiedades de las potencias, exponentes negativos y fraccionarios), [[mat-ecuaciones-segundo-grado]] (para
el cambio de variable) y [[mat-porcentajes-finanzas]] (interés compuesto).

> [!question] Test de entrada
> 1. ¿Cuánto es $2^{-3}$?
> 2. Escribe $\sqrt[3]{5^2}$ como potencia.
> 3. ¿Por cuánto se multiplica un capital al $4\,\%$ en un año?
>
> Respuestas: $\frac18$; $5^{2/3}$; por $1{,}04$.

## 1. Para qué sirve

- **Finanzas**: tiempo necesario para que una inversión o una deuda alcance cierta cantidad ([[mat-porcentajes-finanzas]]).
- **Biología y medicina**: crecimiento de bacterias, eliminación de un fármaco del cuerpo.
- **Física y química**: desintegración radiactiva y datación, enfriamiento, el pH, el nivel sonoro en decibelios
  ([[fis-ondas-sonido]]).
- **Informática**: buscar un dato en una lista ordenada partiéndola por la mitad una y otra vez necesita unos $\log_2 n$ pasos: con un
  millón de datos, unos $20$ ([[prog-algoritmos]]).

## 2. El crecimiento exponencial

> [!practico]
> Un papel doblado por la mitad tiene $2$ capas; doblado otra vez, $4$; luego $8$, $16$… Al doblarlo $10$ veces tiene $1\,024$ capas.
> Cuando algo se multiplica siempre por el mismo número en cada paso, crece «exponencialmente»: al principio despacio y después
> de forma explosiva. Si el número es menor que $1$ (por ejemplo, se queda la mitad cada vez), decrece cada vez más despacio, sin
> llegar nunca a $0$.

Una cantidad que en cada unidad de tiempo se multiplica por un factor $a > 0$ vale, al cabo de $t$ unidades, $C(t) = C_0 \cdot a^t$, donde $C_0$ es la
cantidad inicial. Si $a > 1$ **crece** (con un $r\,\%$ anual, $a = 1 + \frac{r}{100}$); si $0 < a < 1$ **decrece** (con una semivida $T$, el tiempo en que queda
la mitad, $a^T = \frac12$). Las potencias $a^t$ con $a > 0$ son **siempre positivas**.

*Ejemplo resuelto 1 (crecimiento).* Un cultivo empieza con $500$ bacterias y se duplica cada hora: $C(t) = 500 \cdot 2^t$. A las $6$ horas hay
$500 \cdot 64 = 32\,000$ bacterias.

*Ejemplo resuelto 2 (decrecimiento).* El cuerpo elimina cada hora el $20\,\%$ de un fármaco, así que queda el $80\,\%$: de $400$ mg quedan
$400 \cdot 0{,}8^t$ mg. A las $3$ horas, $400 \cdot 0{,}512 = 204{,}8$ mg. Nunca llega exactamente a $0$, aunque pronto es despreciable.

Un caso especial es la base $e = 2{,}71828\ldots$, el **número $e$**. Si un banco diera un $100\,\%$ anual pero lo repartiera en $n$ pagos, al final
del año cada euro valdría $\left(1 + \frac1n\right)^n$: con $n = 1$, $2$; con $n = 10$, $2{,}5937\ldots$; con $n = 100$, $2{,}7048\ldots$; con $n = 1\,000$, $2{,}7169\ldots$ Los
valores se acercan cada vez más a $e$, sin pasarlo. Aparece en todo crecimiento continuo y se estudia en [[mat-sucesiones-progresiones]] y
en el cálculo.

## 3. Qué es un logaritmo

> [!practico]
> Preguntar «¿cuánto es $2^5$?» da $32$. El logaritmo hace la pregunta al revés: «¿a qué número tengo que elevar $2$ para que salga $32$?».
> La respuesta, $5$, es el logaritmo en base $2$ de $32$. Un logaritmo es siempre **un exponente**.

Para $b > 0$, $b \neq 1$ y $x > 0$:
$$
\log_b x = y \iff b^y = x .
$$

*Ejemplo resuelto 3.* $\log_2 8 = 3$ porque $2^3 = 8$; $\log_{10} 1\,000 = 3$; $\log_3 \frac19 = -2$ porque $3^{-2} = \frac19$; $\log_4 2 = \frac12$ porque $4^{1/2} = 2$;
$\log_{1/2} 8 = -3$ porque $\left(\frac12\right)^{-3} = 8$.

**Notación:** $\log x$ es el logaritmo **decimal** (base $10$) y $\ln x$ el **neperiano** (base $e$), las dos teclas de la calculadora.

**Consecuencias inmediatas:** $\log_b 1 = 0$, $\log_b b = 1$, $\log_b b^k = k$ y $b^{\log_b x} = x$. No existen $\log_b 0$ ni logaritmos de negativos,
porque $b^y$ siempre es positivo. Se excluye $b = 1$ porque $1^y = 1$ para todo $y$: no serviría para obtener otros números.

> [!formal] Con rigor: por qué el logaritmo está bien definido
> La definición necesita dos hechos sobre las potencias de base $b > 0$, $b \neq 1$, con exponente real $y$. (Con $y$ irracional, $b^y$ es el número al
> que se acercan las potencias $b^q$ cuando el exponente racional $q$ se acerca a $y$: $2^{\sqrt2}$ es el número al que se acercan $2^{1}$, $2^{1{,}4}$, $2^{1{,}41}$,
> $2^{1{,}414}$… Que así queda bien definido y que conserva todas las reglas de las potencias se admite aquí; se justifica en
> [[mat-funciones-exponencial-logaritmica]]. Las demostraciones de esta sección y de la siguiente usan esas reglas.) (a) son **estrictamente monótonas**: si
> $b > 1$ e $y < y'$, entonces $b^y < b^{y'}$ (porque $b^{y'} = b^y \cdot b^{y' - y}$ y una potencia de base mayor que $1$ con exponente positivo es mayor que $1$); si
> $0 < b < 1$, el orden se invierte; (b) **toman todos los valores positivos**. El hecho (a) da la **unicidad**: dos exponentes distintos dan
> potencias distintas, así que $b^u = b^v \Rightarrow u = v$. El hecho (b) da la **existencia**: para cada $x > 0$ hay un $y$ con $b^y = x$. El (b) se demuestra
> con la continuidad, al estudiar estas expresiones como gráficas en [[mat-funciones-exponencial-logaritmica]]; aquí lo admitimos. $\blacksquare$

*Ejemplo resuelto 4 (estimar sin calculadora).* Como $2^{10} = 1\,024 \approx 1\,000 = 10^3$, tomando logaritmos decimales, $10 \log 2 \approx 3$ y
$\log 2 \approx 0{,}3$ (el valor real es $0{,}30102\ldots$). Y como $\log 8 = \log 2^3$, $\log 8 \approx 0{,}9$: $8$ está casi a la altura de $10$ en «escala de
exponentes».

## 4. Propiedades

> [!practico]
> Al multiplicar potencias de la misma base, los exponentes se suman: $10^2 \cdot 10^3 = 10^5$. Como los logaritmos **son** exponentes,
> el logaritmo de un producto es la suma de los logaritmos. Esa es toda la magia: los logaritmos convierten multiplicaciones en
> sumas (por eso, antes de las calculadoras, se usaban tablas de logaritmos para multiplicar números grandes).

Para $x, y > 0$:
$$
\log_b(xy) = \log_b x + \log_b y, \qquad \log_b \frac xy = \log_b x - \log_b y, \qquad \log_b x^n = n \log_b x .
$$
En particular, $\log_b \frac1x = -\log_b x$ y $\log_b \sqrt[n]{x} = \frac1n \log_b x$.

**¡Cuidado!** No hay propiedad para el logaritmo de una **suma**: $\log(x + y) \neq \log x + \log y$ (con $x = y = 1$: $\log 2 \approx 0{,}301$, pero $\log 1 + \log 1 = 0$).

> [!formal] Con rigor: demostración y cambio de base
> Sean $u = \log_b x$ y $v = \log_b y$, es decir, $b^u = x$ y $b^v = y$. **Producto:** $xy = b^u b^v = b^{u + v}$, luego, por definición, $\log_b (xy) = u + v$.
> **Cociente:** $\frac xy = \frac{b^u}{b^v} = b^{u - v}$, luego $\log_b \frac xy = u - v$. **Potencia:** $x^n = (b^u)^n = b^{nu}$, luego $\log_b x^n = nu$ (vale para cualquier
> exponente real $n$). **Cambio de base:** si $y = \log_b x$, entonces $b^y = x$; tomando logaritmos en otra base $c$ y usando la propiedad de la
> potencia, $y \log_c b = \log_c x$. Como $b \neq 1$, $\log_c b \neq 0$ y se puede dividir:
> $$
> \log_b x = \frac{\log_c x}{\log_c b} . \qquad \blacksquare
> $$

*Ejemplo resuelto 5.* $\log 2 + \log 5 = \log 10 = 1$; $\log_2 48 - \log_2 3 = \log_2 16 = 4$; $2\log 5 + \log 4 = \log(25 \cdot 4) = \log 100 = 2$.

*Ejemplo resuelto 6 (desarrollar).* $\log \frac{x^2 y}{z} = 2\log x + \log y - \log z$, y $\log \sqrt{\frac{a^3}{10}} = \frac12(3\log a - 1)$.

*Ejemplo resuelto 7 (con datos).* Con $\log 2 \approx 0{,}3010$ y $\log 3 \approx 0{,}4771$: $\log 12 = \log(2^2 \cdot 3) \approx 2 \cdot 0{,}3010 + 0{,}4771 = 1{,}0791$, y
$\log 1{,}5 = \log \frac32 \approx 0{,}4771 - 0{,}3010 = 0{,}1761$.

*Ejemplo resuelto 8 (cambio de base).* $\log_2 10 = \frac{\log 10}{\log 2} = \frac{1}{0{,}30102\ldots} = 3{,}3219\ldots$; con la tecla $\ln$ sale lo mismo:
$\frac{\ln 10}{\ln 2} = \frac{2{,}302585\ldots}{0{,}693147\ldots} = 3{,}3219\ldots$

*Ejemplo resuelto 9 (cuántas cifras).* Un entero $N$ con $k$ cifras cumple $10^{k-1} \le N < 10^k$, así que $k - 1 \le \log N < k$: tiene $k = \lfloor \log N \rfloor + 1$
cifras, donde $\lfloor\ \rfloor$ es la parte entera. Para $2^{100}$: $\log 2^{100} = 100 \log 2 = 30{,}10\ldots$, así que tiene $31$ cifras, sin calcularlo.

## 5. Ecuaciones exponenciales

> [!practico]
> Una ecuación exponencial tiene la incógnita arriba, en el exponente. La estrategia es siempre bajarla: si los dos lados son
> potencias de la misma base, se comparan los exponentes; si no, se toman logaritmos, que convierten el exponente en un factor.

Cuatro técnicas:

1. **Misma base**: si se pueden escribir los dos miembros como potencias de la misma base, se igualan los exponentes (porque
   $b^u = b^v \Rightarrow u = v$, sección 3).
2. **Factor común**: si aparecen $b^{x + 1}$, $b^x$, $b^{x - 1}$…, se escriben como $b \cdot b^x$, $b^x$, $\frac{b^x}{b}$ y se saca $b^x$ factor común.
3. **Tomando logaritmos** en los dos miembros, cuando no hay una base común.
4. **Cambio de variable**: si aparecen $b^{2x}$ y $b^x$, se llama $t = b^x$ (con $b^{2x} = t^2$). Las soluciones $t \le 0$ se descartan ($b^x$ nunca lo es).

*Ejemplo resuelto 10 (misma base).* $2^{x - 1} = \frac18 = 2^{-3} \Rightarrow x - 1 = -3 \Rightarrow x = -2$. Y $8^x = 4$: $8 = 2^3$, $4 = 2^2$, así que $2^{3x} = 2^2$, $x = \frac23$.

*Ejemplo resuelto 11 (factor común).* $3^{x + 1} + 3^x = 36$: $3 \cdot 3^x + 3^x = 4 \cdot 3^x = 36$, $3^x = 9 = 3^2$, $x = 2$. Comprobación: $27 + 9 = 36$ ✓.

*Ejemplo resuelto 12 (logaritmos).* $3^x = 20 \Rightarrow x \log 3 = \log 20 \Rightarrow x = \frac{\log 20}{\log 3} = 2{,}7268\ldots$ Con bases distintas en los dos lados:
$5 \cdot 2^x = 3^x$; tomando logaritmos, $\log 5 + x \log 2 = x \log 3$, $x(\log 3 - \log 2) = \log 5$, $x = \frac{\log 5}{\log 1{,}5} = 3{,}9693\ldots$

*Ejemplo resuelto 13 (cambio de variable).* $4^x - 6 \cdot 2^x + 8 = 0$. Como $4^x = (2^2)^x = (2^x)^2$, con $t = 2^x$: $t^2 - 6t + 8 = 0$, $t = 2$ o $t = 4$, luego
$x = 1$ o $x = 2$.

*Ejemplo resuelto 14 (con descarte).* $4^x + 2^x - 6 = 0$. Con $t = 2^x$: $t^2 + t - 6 = 0$, $t = 2$ o $t = -3$. Como $2^x = -3$ es imposible, solo queda
$2^x = 2$, $x = 1$. Comprobación: $4 + 2 - 6 = 0$ ✓.

## 6. Ecuaciones logarítmicas

> [!practico]
> Una ecuación logarítmica tiene la incógnita dentro de un logaritmo. Se juntan los logaritmos con las propiedades hasta tener
> uno solo a cada lado, y entonces se «quitan». La trampa: las propiedades se aplican como si todos los logaritmos existieran, y
> al final puede salir un número para el que alguno no existe. Por eso **siempre** se comprueba.

Se usan las propiedades para dejar un solo logaritmo en cada miembro, $\log_b A = \log_b B$, y se pasa a $A = B$ (si $\log_b A = \log_b B = y$, por la definición
$A = b^y$ y $B = b^y$, así que $A = B$); o, si queda $\log_b A = k$, se pasa a $A = b^k$ por la definición. Como la ecuación inicial solo tiene
sentido si **todos los argumentos son positivos**, hay que **comprobar** cada solución en la ecuación de partida.

*Ejemplo resuelto 15.* $\log_5(x - 2) = 2 \Rightarrow x - 2 = 5^2 = 25 \Rightarrow x = 27$. Comprobación: $\log_5 25 = 2$ ✓.

*Ejemplo resuelto 16.* $\log x + \log(x - 3) = 1$. Entonces $\log[x(x - 3)] = \log 10$, $x^2 - 3x - 10 = 0$, $x = 5$ o $x = -2$. Con $x = -2$ no existe $\log x$:
se descarta. Solución: $x = 5$ (comprobación: $\log 5 + \log 2 = \log 10 = 1$ ✓).

*Ejemplo resuelto 17 (con potencias).* $2\log x = 2\log(x - 1) + \log 4$. Con la propiedad de la potencia: $\log x^2 = \log\left[4(x - 1)^2\right]$, así que
$x^2 = 4(x - 1)^2$. Entonces $x = 2(x - 1)$ o $x = -2(x - 1)$, es decir, $x = 2$ o $x = \frac23$. Con $x = \frac23$, $x - 1 < 0$ y no existe $\log(x - 1)$: se descarta.
Solución: $x = 2$ (comprobación: $2\log 2 = \log 4$ y $2\log 1 + \log 4 = \log 4$ ✓).

> [!formal] Con rigor: de dónde salen las soluciones falsas
> Las propiedades del producto y de la potencia valen solo para argumentos positivos. Al pasar de $\log x + \log(x - 3)$ a $\log[x(x - 3)]$, la nueva
> expresión existe también cuando $x$ y $x - 3$ son **los dos negativos** (su producto es positivo), y ahí la original no existe. Así se cuela
> $x = -2$: es solución de $\log[x(x - 3)] = 1$, pero no de la ecuación de partida. Igual, $\log x^2$ existe para $x < 0$ y $2\log x$ no. El paso
> $\log_b A = \log_b B \Rightarrow A = B$ es correcto (si los dos valen $y$, $A = b^y = B$), pero **no tiene vuelta atrás**: $A = B$ también puede
> cumplirse con $A = B \le 0$, donde los logaritmos no existen. Así, $\log(x - 3) = \log(2x - 1)$ lleva a $x - 3 = 2x - 1$, $x = -2$, que daría $\log(-5)$:
> la ecuación no tiene solución. Por eso se comprueba siempre en la ecuación de partida. $\blacksquare$

*Ejemplo resuelto 18 (inecuación exponencial).* $2^x > 20$. Como la base es mayor que $1$, las potencias crecen con el exponente (sección 3):
$2^x > 2^{\log_2 20}$ equivale a $x > \log_2 20 = \frac{\log 20}{\log 2} = 4{,}3219\ldots$ Con base menor que $1$ el sentido **se invierte**, porque las potencias
decrecen: $\left(\frac12\right)^x > \frac18 = \left(\frac12\right)^3 \iff x < 3$ (con $x = 0$: $1 > \frac18$ ✓).

*Ejemplo resuelto 19 (inecuación logarítmica).* $\log(x - 1) < 2$. Primero, el logaritmo tiene que existir: $x - 1 > 0$. Como $10^y$ crece con $y$,
$\log(x - 1) < 2 = \log 100$ equivale a $x - 1 < 100$. Juntando las dos condiciones: $1 < x < 101$, el intervalo $(1, 101)$.

*Ejemplo resuelto 20 (sistema con logaritmos).* $\log x + \log y = 3$, $\log x - \log y = 1$. Con $u = \log x$ y $v = \log y$ es un sistema lineal
([[mat-sistemas-dos-incognitas]]): $u + v = 3$, $u - v = 1$; sumando, $2u = 4$, $u = 2$ y $v = 1$. Por la definición, $x = 10^2 = 100$ e $y = 10$.
Comprobación: $\log 100 + \log 10 = 3$ ✓ y $\log 100 - \log 10 = 1$ ✓ (los dos números son positivos, así que los logaritmos existen).

## 7. Problemas y escalas logarítmicas

**Tiempo para alcanzar un valor.** De $C_0 \left(1 + \frac r{100}\right)^t = M$, tomando logaritmos:
$$
t = \frac{\log(M / C_0)}{\log\left(1 + \frac r{100}\right)} .
$$
Si $t$ cuenta años completos, se redondea hacia arriba.

*Ejemplo resuelto 21 (la pregunta del principio).* $1{,}04^x = 2 \Rightarrow x = \frac{\log 2}{\log 1{,}04} \approx \frac{0{,}30103}{0{,}017033} \approx 17{,}67$: el capital se duplica a
lo largo del año $18$ (con $17$ años, $1{,}04^{17} \approx 1{,}948$; con $18$, $1{,}04^{18} \approx 2{,}026$). Una regla rápida conocida, la «regla del $72$», dice que con un
$r\,\%$ anual el capital se duplica en unos $\frac{72}{r}$ años: $\frac{72}{4} = 18$. Funciona porque $\ln 2 = 0{,}693\ldots$ y, para porcentajes pequeños,
$\ln\left(1 + \frac r{100}\right)$ es casi $\frac r{100}$ (con $r = 4$, $\ln 1{,}04 = 0{,}0392$): sale $t \approx \frac{69{,}3}{r}$, y se usa $72$ porque tiene muchos divisores y corrige
en parte la aproximación.

*Ejemplo resuelto 22.* $5\,000$ € al $4\,\%$ anual compuesto, ¿cuándo llegan a $8\,000$ €? $t = \frac{\log 1{,}6}{\log 1{,}04} = 11{,}98\ldots$: hacen falta $12$ años.

**Semivida.** Si queda la mitad cada $T$ años, la cantidad es $C_0 \left(\frac12\right)^{t/T}$, y queda una fracción $f$ al cabo de $t = T \cdot \frac{\log f}{\log \frac12}$ años.

*Ejemplo resuelto 23.* Un isótopo radiactivo (una variedad de un elemento químico cuyos átomos se van transformando
en otros con el tiempo) tiene una semivida de $30$ años. ¿Cuándo queda el $10\,\%$? $t = 30 \cdot \frac{\log 0{,}1}{\log 0{,}5} = 30 \cdot \frac{-1}{-0{,}30103} \approx 99{,}66$ años.

*Ejemplo resuelto 24 (datación).* El carbono 14 tiene una semivida de unos $5\,730$ años. Si a un hueso le queda la cuarta parte del carbono 14
que tenía, han pasado dos semividas: unos $11\,460$ años. (Si quedara una fracción que no sea una potencia de $\frac12$, se usa la fórmula.)

**Escalas logarítmicas.** Cuando las cantidades van de muy pequeñas a enormes, se mide su logaritmo:

- El **pH** es $-\log[\text{H}^+]$, donde $[\text{H}^+]$ es la concentración de iones hidrógeno en moles por litro. El agua pura a $25$ °C tiene pH $7$;
  bajar una unidad de pH significa multiplicar por $10$ la concentración de $\text{H}^+$. *Ejemplo:* con $[\text{H}^+] = 10^{-3}$, pH $= 3$: un líquido ácido, con una
  concentración de $\text{H}^+$ diez mil veces mayor que la del agua pura ($10^{-3} / 10^{-7} = 10^4$).
- El **nivel sonoro** en decibelios es $L = 10 \log \frac{I}{I_0}$, con $I_0$ la intensidad más débil que se oye. Sumar $10$ dB es multiplicar la intensidad
  por $10$, y sumar unos $3$ dB es duplicarla ($10 \log 2 = 3{,}01$).
- La **magnitud** de un terremoto sube $1$ cuando la amplitud de las ondas registradas se multiplica por $10$; la energía liberada se
  multiplica entonces por unos $32$ ($10^{1{,}5} = 31{,}6\ldots$).

## 8. Errores típicos

- Escribir $\log(x + y) = \log x + \log y$, o $\frac{\log x}{\log y} = \log \frac xy$.
- Olvidar que el argumento de un logaritmo tiene que ser positivo (y no comprobar las soluciones).
- En $b^x = N$, «despejar» $x = \frac Nb$.
- Confundir $\log x^2 = 2\log x$ (cierto para $x > 0$) con $(\log x)^2$.
- En el cambio de variable, no descartar las $t$ negativas o deshacer mal el cambio.
- Redondear hacia abajo un tiempo que tiene que contarse en años completos.

## 9. Resumen

- Crecimiento exponencial $C_0 a^t$; las potencias de base positiva son siempre positivas; el número $e$.
- $\log_b x = y \iff b^y = x$, bien definido porque $b^y$ es estrictamente monótona y toma todos los valores positivos; $\log$ decimal, $\ln$ neperiano.
- Producto $\to$ suma, cociente $\to$ resta, potencia $\to$ producto; cambio de base $\log_b x = \frac{\log x}{\log b}$.
- Exponenciales: misma base, factor común, logaritmos o cambio de variable.
- Logarítmicas: juntar, quitar logaritmos y comprobar que existen todos.
- Escalas logarítmicas: pH, decibelios, magnitud de los terremotos.

## Repaso: lo que debe quedarte dentro de un mes

1. La definición de logaritmo como exponente.
2. Las tres propiedades y su demostración a partir de las potencias.
3. La fórmula del cambio de base.
4. Las técnicas para ecuaciones exponenciales.
5. Por qué hay que comprobar las soluciones de una ecuación logarítmica.

## Siguiente

[[mat-algebra-secundaria]] repasa el bloque de álgebra; después empieza la geometría con
[[mat-rectas-angulos]].
