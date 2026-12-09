---
id: mat-ecuaciones-segundo-grado
title: "Ecuaciones de segundo grado y reducibles: fórmula, discriminante, incompletas, suma y producto, bicuadradas, racionales y radicales"
area: matematicas
trunk_level: 3
prerequisites: [mat-ecuaciones-primer-grado, mat-potencias-raices]
academic_sources:
  - "Matemáticas 3.º de ESO (LOMLOE), capítulo 5: «Ecuaciones y sistemas», secciones 2.1-2.6 (ecuaciones de segundo grado completas e incompletas, número de soluciones, suma y producto de raíces, grado superior sencillo) y 4.2 (problemas). Apuntes Marea Verde, rev. 27/08/2022. https://www.apuntesmareaverde.org.es/grupos/mat/LOMLOE/3ESO/05%20Ec%202%20grado%203.pdf"
  - "Hernández, R. (autora); Molero, M. (revisora). Matemáticas 4.º de ESO, opción B (LOMLOE), capítulo 4: «Ecuaciones y sistemas», secciones 1.1-1.5 (segundo grado) y 2.1-2.3 (ecuaciones bicuadradas, racionales y radicales) y 5.1 (problemas). Apuntes Marea Verde. https://www.apuntesmareaverde.org.es/grupos/mat/LOMLOE/4B/04_Ecuaciones_4B.pdf"
hints:
  - "Concepto: si un producto vale 0, alguno de los factores vale 0. Toda ecuación de segundo grado se puede escribir como un cuadrado igual a un número (completando el cuadrado); de ahí sale la fórmula, y el discriminante b² − 4ac dice cuántas soluciones hay."
  - "Herramienta: incompletas sin fórmula (factor común o despejar x²); completas con x = (−b ± √(b² − 4ac)) / 2a; bicuadradas con el cambio t = x²; racionales multiplicando por el mcm (y descartando lo que anula un denominador); radicales aislando la raíz, elevando al cuadrado y COMPROBANDO."
  - "Documentación: Marea Verde 3.º ESO cap. 5 (sección 2); 4.º ESO B cap. 4 (secciones 1 y 2)."
exercises:
  - id: ecuacion-completa
    tier: 1
    prompt: |
      Resuelve ${{p}} = 0$. Escribe las soluciones de menor a mayor separadas por `;` (con coma decimal si hace falta).
    variants:
      - values: {"p":"x^{2} - 9x + 14"}
        answers: ["sha256:b02d52c90ad05f4ecd1b45485318789bda353f2975ae2cf879dc9a99228f2a85"]
      - values: {"p":"2x^{2} + 5x - 3"}
        answers: ["sha256:aaee3bf5f531081b91fb7e50610a0cf8f965bba2dad40b478249bf4792a21772"]
      - values: {"p":"x^{2} - 2x - 24"}
        answers: ["sha256:05e6d5f03ef2176b07e7c58f65ec40696c3d596dec74525863606f9a35b31f43"]
      - values: {"p":"4x^{2} - 8x + 3"}
        answers: ["sha256:f9525b3c8a3d1d934171eff46f8b1580c6131dee1a75800113d2bdde1bd712e8"]
      - values: {"p":"x^{2} + 9x + 14"}
        answers: ["sha256:6d4b49853a03c44780078d35858b99ce2335a4a4590e41afe888950666320d9b"]
      - values: {"p":"5x^{2} - 2x - 3"}
        answers: ["sha256:1000de3819ae708f0d04656291539ef27aac8f38ebf3afbcccefa877b5823ca6"]
  - id: incompleta-sin-termino-independiente
    tier: 1
    prompt: |
      Resuelve ${{p}} = 0$ sacando factor común. Soluciones de menor a mayor separadas por `;` (con coma decimal si hace falta).
    variants:
      - values: {"p":"3x^{2} - 15x"}
        answers: ["sha256:6cd59efd2eb4c20a7a23989458c7497fec1d7d55d4129fb1d8051265b15f03e8"]
      - values: {"p":"5x^{2} + 10x"}
        answers: ["sha256:cf7658449d48372050528143acb8a1b7ee1ae714c0183ec82d665c157ce5f684"]
      - values: {"p":"2x^{2} - 14x"}
        answers: ["sha256:4fdb3515a4601cad71bf132941cf4ab421f89e1592c19534eee4e7560d04cbfd"]
      - values: {"p":"4x^{2} + 2x"}
        answers: ["sha256:57166449fa2b1a15d5e83d5c5052655cf818dfc47dcc0bb598c18c82765e4ed3"]
      - values: {"p":"6x^{2} - 9x"}
        answers: ["sha256:586e3c0a52e395836ed03657707b94f9d99c7d8cf2d0dac2cd85be101562d2bb"]
      - values: {"p":"x^{2} + 9x"}
        answers: ["sha256:ece9a1c67cfe16ab718cb30ffbb26160c56d34188a0510159d9459c923537770"]
  - id: incompleta-sin-termino-en-x
    tier: 1
    prompt: |
      Resuelve ${{p}} = 0$. Soluciones de menor a mayor separadas por `;` (con coma decimal si hace falta); si no tiene ninguna real,
      responde `ninguna`.
    variants:
      - values: {"p":"2x^{2} - 18"}
        answers: ["sha256:1414789ebe1937eb0117546f99695e50c16d418338ca44b2e904dbfb6dcd1f94"]
      - values: {"p":"5x^{2} - 20"}
        answers: ["sha256:91989f54f40d32cdc575b24f74bcadfdbfe0c6be82319c2714e31cd5e58c7047"]
      - values: {"p":"4x^{2} - 25"}
        answers: ["sha256:824f9618a0b15ffacefa825649189cedb1a604714f97fd4c27ab74ecee27ef44"]
      - values: {"p":"9x^{2} - 9"}
        answers: ["sha256:0fb6cfb21a559369b7285fab68096966b9835b190c99b3918a5b808aca6f04b7"]
      - values: {"p":"x^{2} - 144"}
        answers: ["sha256:db42774c24c6a2aacbc520bd0b10635e28b8f59a4990ca6d530cf5b59e3c84af"]
      - values: {"p":"2x^{2} + 8"}
        answers: ["sha256:308b666bfd216587c69de1a2b90c5ed164a22ca51866e6624a3ac9f0c7bfe560"]
  - id: discriminante
    tier: 1
    type: numero
    sig: 6
    prompt: |
      Sin resolverla, ¿cuántas soluciones reales **distintas** tiene ${{p}} = 0$?
    variants:
      - values: {"p":"9x^{2} - 6x + 1"}
        answers: ["sha256:f11721c9f94f5d1b8437040d1d78882f22f6c042de09c71b5314bf300be53dbd","sha256:ecdf05e5034e11d9ecb648a7dffb897e14048d4f36fbde6720e35a56fde8cc40","sha256:eae0bcfe63e2211c3a49d19e0a0388516a7b7a5338967580633b8d1b60273765"]
      - values: {"p":"2x^{2} + 3x + 5"}
        answers: ["sha256:12b11fc18ad4bfe4a949b7a05dc0fec6e3a74fcb5527c63f5aa56e5eaa663ce8","sha256:6a765aff57118cdc7ed7ad21b0c661775765dcb6ea932c43b0f684b0a18ae05e","sha256:fb5ed239e5a9502533f0ad37ebc03524acb02e7aec3219c2459c430b1ae87e1b"]
      - values: {"p":"3x^{2} - 7x + 2"}
        answers: ["sha256:c8a12c712fd43249650afbffd8f8c608e6ab089dcedc2214b336785d5a33ecf3","sha256:7fb05ce3186c67a510653c0d712a49766d3301632edf6e58d6f4307a64a456d9","sha256:26e292db338daaa273db951b877a7847ba3be2505f7c70d07b47f9e0ff526db9"]
      - values: {"p":"4x^{2} + 4x + 1"}
        answers: ["sha256:3cc55b263a4e3834a7cceaa6928d92ba40431b8b333a87b84ed7c06e70814979","sha256:0f96bd57c0b0871c1d5b367a5aca8ff6ef062522270da7cb4bb2eb154ab967b0","sha256:175939081315479a49c80acc9d2547ceedb6a70b06129de233746b72987716de"]
      - values: {"p":"x^{2} + x + 1"}
        answers: ["sha256:4d741a94b67e90604026af36c62f218abde90c3d8205a1982387938058eddc8e","sha256:e8c7955075007623d64d2d352b772d7d2b1e4dba9a962dac48ccb2b574ef6116","sha256:7dda7c6413f7a3c3077e0632956ac9ceffbda085c40d1deb0afc075fedc7e901"]
      - values: {"p":"5x^{2} - 2x - 1"}
        answers: ["sha256:5ffe6dacfb0316f3c6a5fb85835b7c8111bb19290fd816d6f7062e9af7c284da","sha256:85f93b837a14b81cdd2a24b94890d4f5aca0cb7801c8c4a615d090ba744e9b41","sha256:10cde4464f11c7aa1dccdf4782ca4cf337a8564004606673b4d8b06d5a226ca8"]
  - id: parametro-solucion-doble
    tier: 2
    type: numero
    sig: 10
    prompt: |
      ¿Para qué valor **positivo** de $k$ tiene la ecuación ${{p}} = 0$ una única solución (doble)? Usa el discriminante.
    variants:
      - values: {"p":"x^2 + kx + 16"}
        answers: ["sha256:a5bdf703469bc3d1b28238f0f11c96aaf11bfcfc7896db10edc03bcd593c8bf0","sha256:e9feda45704b23a6c73abd528448ace8cff9a5dafb41060391aa7624cd5ed1f2","sha256:948a2e413b818346dcc73230576daf40a51db8fee468fe724c2fd759e28c0c81"]
      - values: {"p":"2x^2 + kx + 32"}
        answers: ["sha256:c7d02dda5e33874c39ec19d83cc9a2626d12b65ce75cd35f94ed89753a6ef04f","sha256:4823d1827606dab1ffaaaccc2c23eada263a6d5943a6c945ba04b87196a72ab5","sha256:a11b137806a8dc7029eed28621b81febdfb9e99fef641c5bd346859812d3afe4"]
      - values: {"p":"3x^2 + kx + 27"}
        answers: ["sha256:eacd2776814fa18d607fd5fcad9910c2b2f5edf76122613bd8b508f6396f1224","sha256:a6f015152548860509117d4247431b096b66beac4a9b3b4356c2a5eca044bcf7","sha256:17998e0e37ca676cf374a4e5edc4ced4e9091233affd1f2dfeffcf1962606c39"]
      - values: {"p":"5x^2 + kx + 5"}
        answers: ["sha256:561c8516418d53f27baf721455ab90c441398f002548d2994a324f4a6b203349","sha256:0f76b93319a8651aa0fcb71fbe63a05fb7b9853e770a5536b992d6612e220af8","sha256:d492dfc3c28a75a5f51b4e321030889e27a45f21bddb76e0f1e244fcfd93341c"]
      - values: {"p":"4x^2 + kx + 25"}
        answers: ["sha256:32aecfffe1559fb4b69b87034b94133e6cc2edd943e5453988c24672b8ed20e3","sha256:b15cf4740b7cbaee5bedc64bea62f323b2372f6d13b7dbf16de8277bbe9b9932","sha256:d41c4cf21ecabe894a48fb8a2252a10345bd627888d997ce6088bf64925eb79e"]
      - values: {"p":"2x^2 + kx + 18"}
        answers: ["sha256:f527c4552fa173711d7720670bd197c805cae86e15d45f076736e2502ee44a87","sha256:7feac8dac478bb05351c64136d1b1b8720e3d79abcf5de813e7c8d0e3cc163ea","sha256:e2492543d805b6247774320a1ddd214f08b655784bb63fb19636d94ac17a62ab"]
  - id: suma-y-producto
    tier: 2
    prompt: |
      Sin resolver la ecuación ${{p}} = 0$, calcula la suma y el producto de sus soluciones. Respuesta: `suma;producto` (si no son enteros, en decimal, no como fracción).
    variants:
      - values: {"p":"2x^{2} - 10x + 12"}
        answers: ["sha256:fd784e5ada599c9e961ab94431c8551d642c33df00ddaebee2d9fb8a152123e0"]
      - values: {"p":"3x^{2} + 9x - 12"}
        answers: ["sha256:58d1f49b0d4e4a104f05e882ac015efcb35a9b353f110c41689c897b3743ed84"]
      - values: {"p":"4x^{2} - 2x - 6"}
        answers: ["sha256:3b7a86bd786d9db501e84cd2ff7aa92cc86f32aa4546a364710fb78c5a6ab70f"]
      - values: {"p":"5x^{2} + 15x + 10"}
        answers: ["sha256:85855cd78ff369de1bd910dfeab9fe0afaabba6cb580765b74941c1d35bbb774"]
      - values: {"p":"2x^{2} + 7x - 4"}
        answers: ["sha256:ae91cefb30d4564b7b2ddfd0786a3c466269b4769501ae43e9b41c8e83473a8b"]
      - values: {"p":"10x^{2} - 3x - 1"}
        answers: ["sha256:8f4ba024c5d58b62a0e5f6fdb0082f306e68bb58471a19d14931ec57d2709f90"]
  - id: ecuacion-con-raices-dadas
    tier: 2
    prompt: |
      Escribe una ecuación $x^2 + bx + c = 0$ cuyas soluciones sean ${{r}}$ y ${{s}}$. Respuesta: `b;c` (si no son enteros, en decimal, no como fracción).
    variants:
      - values: {"r":"3","s":"8"}
        answers: ["sha256:35af0ba70b5f4fae5259ecf0df0b1f98cdc818fea53196de6f5c6f70b2700435"]
      - values: {"r":"-2","s":"5"}
        answers: ["sha256:1aaba06729e9a5d08e2f4440aba10f52e8eaba1d561a27f001941c1c5d5bb354"]
      - values: {"r":"-4","s":"-6"}
        answers: ["sha256:d68376827257c8bc3575c944d0c8aa3e2909ef8e5c9e458f281d95aca78c477e"]
      - values: {"r":"0{,}5","s":"2"}
        answers: ["sha256:9f29b1dcc374530624a116dd442307e718d4c4878c141e4d368a0164730aece6"]
      - values: {"r":"7","s":"-7"}
        answers: ["sha256:5b58f92ff11ccae06cbec519cfcee120b4c9b79146ec4cff3519b3d377e6a2d2"]
      - values: {"r":"1{,}5","s":"-4"}
        answers: ["sha256:f9c821bc284df78148fd3349d3f4ba43c961b9a99ff2675af7361a8c8ae0692e"]
  - id: parametro-con-una-solucion
    tier: 2
    type: numero
    sig: 10
    prompt: |
      Se sabe que $x = {{r}}$ es solución de $x^2 + kx {{c}} = 0$. ¿Cuánto vale $k$?
    variants:
      - values: {"r":3,"c":"- 6"}
        answers: ["sha256:50b36d11fa24b3a5f1f5d8a6d3067e1ac7b046ba9b8f0600546c2efbf6d83c95","sha256:6bb54e8b033b337fcdbdff14adeea3c7e3a95a1f53fe6debad71efdbb41347d7","sha256:38bf3156b56c2fb99eb27d1b71c6b399f299fb4d5c83f02f470f6a9c1e9320ba"]
      - values: {"r":2,"c":"+ 8"}
        answers: ["sha256:d098e15b2ed5d5ddc34888ee4ad643f5fe9d71552a1827ddf151e2edfc29abea","sha256:2e657fc60945b0f01e79ccb3fe34e69d26cacc005a7341c82c032df1e2ecff29","sha256:f4e962ded53ec39a252581e9c4d83ff7b7c3c11b4facfab87aa3db60240dc6fc"]
      - values: {"r":-4,"c":"+ 12"}
        answers: ["sha256:1e99fd599fea849de4604f873a88b5e443723f8a2c0c65277a6ed0ec3cc6716f","sha256:085ff7f4b2155d399a59e469fed8dce9e4c859ee6596d8e06f0ee95317b4040d","sha256:0fea93872ffed8809f7601ffe82b88814e384c09cc552e26b58133425e920ad8"]
      - values: {"r":5,"c":"- 15"}
        answers: ["sha256:c94e5a16826bf566fda68a919fb1d754b8661e260b9e723f4da2a6d6a7dde118","sha256:46bb60eb437cf919dc84d93c8089f19249751b4674815727d66ab532d497f014","sha256:0dd2b8c4636903df0b9e7331e934f6d74cc08162aa7df4d6938b1f9f360ffcc0"]
      - values: {"r":-1,"c":"- 8"}
        answers: ["sha256:fe8757b23f2a070fc35ed5ea57d816ca25278ebedbc75e804152dc498aaf4025","sha256:8da4298db382716eb6efd4edac0a4a5555a4d8f57b3c66fb8903342b3c6c2f64","sha256:99d715bbd84e3cb668586b1b5f3a43e3ce73f0ee5d9de240b83212d7eb3d7d69"]
      - values: {"r":6,"c":"+ 6"}
        answers: ["sha256:a87268e9b7e6fc0fb4956c1764972894a1a79b41ff4dd7c5c2a7549d5d17c558","sha256:ba47890d612ba046a8cf1acdcc48a36821f55c5c77e1c4de15d2d1931bc6a9c1","sha256:8cd1959570fccb0d8a8372e1173d45bcb18074b31251ec832c7a770b98c405c7"]
  - id: ecuacion-bicuadrada
    tier: 2
    prompt: |
      Resuelve la ecuación bicuadrada ${{p}} = 0$. Escribe todas las soluciones reales de menor a mayor separadas por `;`, o `ninguna`.
    variants:
      - values: {"p":"x^{4} - 13x^{2} + 36"}
        answers: ["sha256:df59ae9f0bc4b7cdbebf9ce0e2bdfeba0c1e96ca0c7f7e7c21fb68731abff1cc"]
      - values: {"p":"x^{4} - 17x^{2} + 16"}
        answers: ["sha256:1e97551c7ff3ddd8c528e7bd2c3c4592ed0cb42960a309fc5f74f29aeeb26f13"]
      - values: {"p":"x^{4} + x^{2} - 20"}
        answers: ["sha256:91989f54f40d32cdc575b24f74bcadfdbfe0c6be82319c2714e31cd5e58c7047"]
      - values: {"p":"x^{4} - 24x^{2} - 25"}
        answers: ["sha256:f2f90a75ea2c0922eaddce9c6f8723528d9000a93ac08ccb22082781ca5f1805"]
      - values: {"p":"x^{4} - 9x^{2}"}
        answers: ["sha256:5dd99d95dcdb05ce144cdf1b04588f1817d7c0cbab58c3e2f00a0ec3eda3d813"]
      - values: {"p":"x^{4} + 9x^{2} + 14"}
        answers: ["sha256:308b666bfd216587c69de1a2b90c5ed164a22ca51866e6624a3ac9f0c7bfe560"]
  - id: ecuacion-racional
    tier: 2
    prompt: |
      Resuelve $x {{k}} = {{m}}$. Soluciones de menor a mayor separadas por `;`.
    variants:
      - values: {"k":"+ \\dfrac{6}{x}","m":5}
        answers: ["sha256:1083d1bbccb71d5ab61b1e29e2dc0fc5c5d89c5659e8ef4a8496761c2659b5f0"]
      - values: {"k":"+ \\dfrac{4}{x}","m":5}
        answers: ["sha256:2192dfe7c072e51bc665f3cf7966dd5260acafe140c94ddbd3e647a592956039"]
      - values: {"k":"- \\dfrac{10}{x}","m":3}
        answers: ["sha256:a51d9b712489823e55107f918de66becfc484639e6adc72b2fdcab25183ffd5b"]
      - values: {"k":"+ \\dfrac{6}{x}","m":-7}
        answers: ["sha256:1602395dccf4e2c49f43d4b4c2cff2625fbfa06a129032a47528ccdb2427b382"]
      - values: {"k":"+ \\dfrac{16}{x}","m":10}
        answers: ["sha256:583c12aae4e6d48b8f11ffb94cdbe8bd5cc05249d4c97508d43dae91200296f8"]
      - values: {"k":"- \\dfrac{12}{x}","m":1}
        answers: ["sha256:682acd6a9ce15dbd8c553f8124cb22bf0afa570b2f9f7b716c37452b819298ab"]
  - id: racional-con-descarte
    tier: 3
    prompt: |
      Resuelve $\dfrac{{{num}}}{{{den}}} = \dfrac{{{q}}}{{{den}}}$. Comprueba qué valores tienen sentido en la ecuación de partida y escribe solo las
      soluciones válidas, de menor a mayor separadas por `;`, o `ninguna`.
    variants:
      - values: {"num":"x^2","q":"9","den":"x - 3"}
        answers: ["sha256:615bdd17c2556f82f384392ea8557f8cc88b03501c759e23093ab0b2a9b5cd48"]
      - values: {"num":"x^2 - 7x","q":"-10","den":"x - 2"}
        answers: ["sha256:ef2d127de37b942baad06145e54b0c619a1f22327b2ebbcfbec78f5564afe39d"]
      - values: {"num":"x^2 - 5x","q":"14","den":"x + 2"}
        answers: ["sha256:7902699be42c8a8e46fbbb4501726517e86b22c56a189f7625a6da49081b2451"]
      - values: {"num":"x^2 - x","q":"6","den":"x - 1"}
        answers: ["sha256:aaee0d07807a079803c3753362a7d79f1a4f0c5819deadc8d22501ea590464e2"]
      - values: {"num":"x^2 + 8x","q":"-15","den":"x + 3"}
        answers: ["sha256:37aa1ccf80e481832b2db282d4d4f895ee1e31219b7d0f6aee8dc8968828341b"]
      - values: {"num":"x^2 - 4x","q":"-4","den":"x - 2"}
        answers: ["sha256:308b666bfd216587c69de1a2b90c5ed164a22ca51866e6624a3ac9f0c7bfe560"]
  - id: sistema-no-lineal
    tier: 2
    prompt: |
      Dos números suman ${{s}}$ y su producto es ${{p}}$. Plantea el sistema $x + y = {{s}}$, $xy = {{p}}$, resuélvelo por sustitución y di
      cuáles son los dos números. Respuesta: `menor;mayor` (con coma decimal si hace falta; si son iguales, repítelo).
    variants:
      - values: {"s":"13","p":"40"}
        answers: ["sha256:ddc5f07acffc1086adab714f524fce9c0a6e827245d94d29e14c56f1d1820838"]
      - values: {"s":"3","p":"-28"}
        answers: ["sha256:8584eb7ce977d25064dccf4eacf0a6805319ee97ebae3ec4762579391f417f3e"]
      - values: {"s":"-9","p":"14"}
        answers: ["sha256:6d4b49853a03c44780078d35858b99ce2335a4a4590e41afe888950666320d9b"]
      - values: {"s":"10","p":"25"}
        answers: ["sha256:98b6417c1c7ba8003e9b2fbd5443a10c00f801f5215e2d7ee13d2543f03a7024"]
      - values: {"s":"2{,}5","p":"1"}
        answers: ["sha256:234b2c367de9aa8a8e70b0ee764f8d9db5a4c13a46ef7dd42cc1eb178996c8fe"]
      - values: {"s":"17","p":"60"}
        answers: ["sha256:fadf064a1cbeb0c0c2636d3829683d8a29136054ed441b5dc0ae00892b4021b9"]
  - id: grado-superior-factorizando
    tier: 2
    prompt: |
      Resuelve ${{e}} = 0$ factorizando (saca factor común o usa que un producto es $0$ si lo es algún factor). Escribe todas las soluciones
      reales distintas, de menor a mayor separadas por `;`.
    variants:
      - values: {"e":"x^3 - 9x"}
        answers: ["sha256:5dd99d95dcdb05ce144cdf1b04588f1817d7c0cbab58c3e2f00a0ec3eda3d813"]
      - values: {"e":"x^3 - 5x^2 + 6x"}
        answers: ["sha256:c79e4aef393efad4c162d6a38818cb07187683c722369d1cd9d27fe816273cb9"]
      - values: {"e":"x^3 + x^2 - 12x"}
        answers: ["sha256:8ca758143e0d79f0f2f2b3ac408301a6df6b077f3b9f18e303e60d0841843719"]
      - values: {"e":"(x + 2)(x^2 - 25)"}
        answers: ["sha256:2cffd5aabe52cee77cbcfe6b8f854ea5e333399604897373986eb4e8e01a5b29"]
      - values: {"e":"x^3 + 4x"}
        answers: ["sha256:5feceb66ffc86f38d952786c6d696c79c2dbc239dd4e91b46729d73a27fb57e9"]
      - values: {"e":"x^4 - 16x^2"}
        answers: ["sha256:d47ff1e35d5a9afbd2f536e66e0fbcc4caf2516556c0746ef51f938188b51a3c"]
  - id: ecuacion-radical
    tier: 3
    prompt: |
      Resuelve $\sqrt{{{iz}}} = {{de}}$. Comprueba las soluciones y escribe solo las válidas, de menor a mayor separadas por `;`.
    variants:
      - values: {"iz":"2x + 10","de":"x + 1"}
        answers: ["sha256:4e07408562bedb8b60ce05c1decfe3ad16b72230967de01f640b7e4729b49fce"]
      - values: {"iz":"3x - 2","de":"x - 2"}
        answers: ["sha256:e7f6c011776e8db7cd330b54174fd76f7d0216b612387a5ffcfb81e6f0919683"]
      - values: {"iz":"3x + 4","de":"x"}
        answers: ["sha256:4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a"]
      - values: {"iz":"2x + 14","de":"x + 3"}
        answers: ["sha256:6b86b273ff34fce19d6b804eff5a3f5747ada4eaa22f1d49c01e52ddb7875b4b"]
      - values: {"iz":"5x - 9","de":"x - 1"}
        answers: ["sha256:e9cc9ba12e19f3d98eadee95dca279f4062d8d873e1c9b10318c20b91a718d73"]
      - values: {"iz":"7x + 32","de":"x + 2"}
        answers: ["sha256:7902699be42c8a8e46fbbb4501726517e86b22c56a189f7625a6da49081b2451"]
  - id: rectangulo-area-perimetro
    tier: 2
    prompt: |
      Un rectángulo tiene ${{A}}$ cm² de área y ${{P}}$ cm de perímetro. ¿Cuánto miden sus lados? Respuesta: `menor;mayor`.
    variants:
      - values: {"A":24,"P":22}
        answers: ["sha256:688f28fc79dc3a786afef03cc18d185e47e71d5c677b4827e3d7ab51a3105338"]
      - values: {"A":40,"P":26}
        answers: ["sha256:ddc5f07acffc1086adab714f524fce9c0a6e827245d94d29e14c56f1d1820838"]
      - values: {"A":60,"P":34}
        answers: ["sha256:fadf064a1cbeb0c0c2636d3829683d8a29136054ed441b5dc0ae00892b4021b9"]
      - values: {"A":18,"P":18}
        answers: ["sha256:b00744b5a50b67c51ba9f6257456807bcf7970df0f191d73e6fd18aaf20646d9"]
      - values: {"A":91,"P":40}
        answers: ["sha256:f768cd7638330fc3a3da12436b9962d1b216ecc12e750f634dc0530ec0cab802"]
      - values: {"A":45,"P":28}
        answers: ["sha256:8ac3c9a91991b05ea547203fb10700a74e8d95b8686d37116686b5acc23f6dc1"]
  - id: consecutivos-producto
    tier: 1
    type: numero
    sig: 10
    prompt: |
      El producto de dos números naturales consecutivos es ${{N}}$. ¿Cuál es el menor?
    variants:
      - values: {"N":156}
        answers: ["sha256:1ee8014ac7fbe82f59b922accb13b58b3fa96a8f574f3c77440e26c24f7c9f2f","sha256:25db3fc70b8e1910ff2d33ae6b7fd77bd427d8ec180b446a1eb7c7c4da334cea","sha256:58c3536004a421ec70024785e7701243f01555cf0794e4d6212de37e4f430911"]
      - values: {"N":306}
        answers: ["sha256:1be36456ce971e19bd5a587aeca570167b688bfe1622390994aa6a784bf3b162","sha256:67549052c42d597d8656307025497caadcb6eeca076454d52b7e557cfa43010d","sha256:cf688b8f174e63c6a4195d0360ab7ac538dcb70fc0610d7f081434d145835a9b"]
      - values: {"N":552}
        answers: ["sha256:a89b0307c51cc8d01c8147da05ab2f96fc18e48761405b441a2f99bd6f0a1609","sha256:21bb612841326889a8498bc1f4d80020d9f59f28bf6349290e9a2fc6f568fd26","sha256:c37145fcb9332bfefc8f284af0c0806376359540f5395b5e58d0a4f76887a9d7"]
      - values: {"N":42}
        answers: ["sha256:ef9ddcff4173d1dd655f52aa76a812802bc98c1cddd820ebc65baf2bcd14f318","sha256:83e59f4b14d2d7fc26fb17162f33077e3643ad4bc8d0858a93f1e21847b19655","sha256:6465d7243dac84fcc917ca439aca35ddb9bc64f7c4755a881727018159e8e277"]
      - values: {"N":930}
        answers: ["sha256:57c162a7133fe2edd70e9ed581b3344461b8de8d6c46d04166abf3ad2825d275","sha256:80f94912a008f18af877487853fde004402f2f3d657eeecabc60648eee7e72a4","sha256:e93d4469cf050813a1f8f576d7c7fa78d45d38a91999c9265263496a401d679d"]
      - values: {"N":1056}
        answers: ["sha256:4df2d9b677f46b20844273f62dbc5073e2b7cd7afcfd1f512092971e4e43c4ea","sha256:c062aa9151d927de3ce69f20f660bfbcd01645668e4b7140cc504ad4896fa285","sha256:1e79dd11d55c07ae49a678dcac65626650f40ec052dac3f532000a68813ca7bf"]
  - id: lanzamiento-vertical
    tier: 3
    type: numero
    sig: 10
    prompt: |
      Se lanza una pelota hacia arriba; tomando la gravedad como $10$ m/s², su altura en metros a los $t$ segundos es $h = {{v}}t - 5t^2$. ¿En qué instante (en segundos) alcanza
      por **primera** vez los ${{H}}$ m de altura?
    variants:
      - values: {"v":30,"H":40}
        answers: ["sha256:e823fddf0a63812aa0462b2bb60f534e509c266c942c1bec7dd82f41472243ff","sha256:a8c10eaf44bda3dfcb7805f9f73fc1fe38e333132bc146734d421b1d6d1b74f6","sha256:1d071c90fcd4ca4db383ee4be17e973899e86b41852e8af1fc3349edac2deb5c"]
      - values: {"v":20,"H":15}
        answers: ["sha256:37976238127fe99f5da7977b8885a83cc52b04d6375f87e40f8b56d77a6614e1","sha256:b0686ff04881aaf50773e7dfab8ff02f69cb49ef9909ef4092d5a8f579d2ab43","sha256:2b16ae27798bf9e753be79251980bb238113a8f84cbefaaa76a95363029f3190"]
      - values: {"v":40,"H":75}
        answers: ["sha256:f822fac8f42f8610d4183b1f8cee2957a0924164b75d6accb47a018f4e1bb7da","sha256:ab4f946f950ba0819ab43eb02fd1cd484a3263c56036f05b8f0c467bed27109f","sha256:ff4101c50031bec9882fe5ace952bf163eb50a8c4077afc4446bbb990e055206"]
      - values: {"v":50,"H":120}
        answers: ["sha256:ca508585aece6319482fe89d9da234cb914c35b92612c9a4dbbe56314f3a0ae7","sha256:b952082da63768cbd4c5ae04b684f0805fa130994171586ff2f61ab369822cb8","sha256:24053f19e956ebd2a022394e10315415d9725056fff49b205f515543363fbcec"]
      - values: {"v":35,"H":50}
        answers: ["sha256:26a6a33d69380471099af1efb575c86d64901f26f7639b1b1a3ac1c194689b18","sha256:0a2e729f1ad8df0b85111e09d1ad17fc7bb37de6eb15b3c855d29ed67c43869c","sha256:f7f0758cbe645d2a943d47bae2085217d5bd630fcd9dffb705463080dd181e58"]
      - values: {"v":45,"H":90}
        answers: ["sha256:a260e7613affac14d88e457941d794bd646f2a10cbbcef5f62a0a0a3d113a6c4","sha256:36bca2f1e4d0f2d97a1367eb067c91becc4102c063bc87b957c691638e9445b6","sha256:9008546721312a2fe758af523f9fa722c15e5456b913303751ef73fc110fa49d"]
  - id: deducir-la-formula
    tier: 3
    type: desarrollo
    prompt: |
      **Desarrollo.** Deduce la fórmula de la ecuación de segundo grado $ax^2 + bx + c = 0$ ($a \neq 0$) **completando el cuadrado**, y explica a
      partir de ella por qué el signo de $b^2 - 4ac$ decide el número de soluciones reales.
    sealed: "gz64:H4sIAAAAAAACCpVTPW/bMBD9Kw8CBxuVjcDIZDRdmixFt45VDZzIi0uE4ikkZcQw9JM6FN2y+o8VlB0rTpB+bDrx3bt3d+92RRTXJSu+WBbXdmONbSSCfQoMRWoJ9bBa4B2q6jaQRk14GCNNuMKFmuOjNAJVVY5v02QE7Op+t6C+qoJdf0/T1QJXeJtuV68W/e6SVotelYhdQ1nKFoFjGj7Va9yy8kpV/p8qv8rG7KyR8R0zXJJ+Qs0PNW4cIq87bwSN5aYOgmTZM9gh2rUXGM4Sr9mlTHfiUZiwg2EvjfVkJEBlYgWOaCXaZDcynVe+8jN8sSPFB1wM83/Z1CC1bY7/qireh7Q7JvUDQpUwEpFXq614jpnl1OCsHvJxzBz7PeTOX+q4elvHhSrRecqV6Fhu/8tjYqR2PD1UnZ0lvaZ/P9B3HrojE8gIEnsT9j8I9x0jcoDnNeUplbBNnljtGFo8/P6x4SARgclxXMJbvz7qOUrJL/OiLEJXB6uL5dddoYNNHKw8OZ5Hu2MLLU3rOFFe60mRlhBYJ2rYJ850beeTxGK56Mszws+O1wT6r3n/ge7moXVWE5xEpMARmmJeLK/3j/658RyMjTrY7LC/SPzUxWRvMyu7vIW2UZiobjiRu8F0MATVnWw2qL7Lptpm/BAeLiMj3IZDAqGqQv5S8AJNTW0H/sCxcymPsJUwFpxiOyxXkyG0FCXfQuANh2G5ZT6lRowMIC+IjNZyMOzhbY5o/5NyNFr8vOVv/W8x0Ape2gQAAA=="
  - id: r-producto-cero
    tier: 1
    review: true
    prompt: |
      Resuelve $(x - 6)(x + 1) = 0$. Soluciones de menor a mayor separadas por `;`.
    answers: ["sha256:5fad9a0ca2d609a69959f8a2492fc9086ae8195614bc7202f81fcbcb50cc2b1a"]
  - id: r-no-dividir-por-x
    tier: 2
    type: opcion
    review: true
    prompt: |
      ¿Por qué no se debe resolver $x^2 = 7x$ dividiendo los dos miembros entre $x$?
    options:
      - |
        Porque $x$ es siempre negativo
      - |
        Porque la ecuación deja de ser de segundo grado
      - |
        Porque si $x = 0$ es solución, se pierde
      - |
        No hay ningún problema
    answers: ["sha256:2897237b4800a6a29088a651d4b7ba05e6b611532f284832a224a56fd4d67b24"]
  - id: r-discriminante-negativo
    tier: 1
    type: opcion
    review: true
    prompt: |
      Si el discriminante de una ecuación de segundo grado es negativo, ¿cuántas soluciones reales tiene?
    options:
      - |
        Ninguna solución real
      - |
        Una solución doble
      - |
        Dos soluciones
      - |
        Infinitas soluciones
    answers: ["sha256:64cb21b464b48b4a6054822f15e07ab0573cdb47e40667131d5e365c0c7f943f"]
  - id: r-comprobar-radical
    tier: 2
    type: opcion
    review: true
    prompt: |
      ¿Por qué es **obligatorio** comprobar las soluciones de una ecuación con raíces cuadradas?
    options:
      - |
        Porque la fórmula falla
      - |
        Porque las raíces cuadradas son siempre enteras
      - |
        Por costumbre
      - |
        Porque elevar al cuadrado puede añadir soluciones falsas
    answers: ["sha256:41b35f5a2103bfc11defcbd68273409e031760566cb9f540c25174e18961ded3"]
  - id: r-cambio-bicuadrada
    tier: 2
    type: opcion
    review: true
    prompt: |
      ¿Qué cambio de variable convierte $x^4 - 29x^2 + 100 = 0$ en una ecuación de segundo grado?
    options:
      - |
        $t = x$
      - |
        $t = x^2$
      - |
        $t = x^4$
      - |
        $t = \sqrt{x}$
    answers: ["sha256:2d8ff9c30827fb1ee23f8115f97b4697780494996ffa0387b7c137255c0709de"]
  - id: r-raiz-doble
    tier: 1
    type: numero
    review: true
    sig: 6
    prompt: |
      La ecuación $x^2 + 10x + 25 = 0$ tiene una solución doble. ¿Cuál es?
    answers: ["sha256:8f3aafe6f82e1a6dad1bbc00af83d204676c81896cfd14f1ba62bd8c814a5a69","sha256:bb5ef07449c4ec1337b3e61b794394357e56c287284dd7ffbaed9a7ecbda6ba1","sha256:3572a6b55b3dcc1f3d97bdb60aa35d28cad628ac70c380a91bdffb96d8c962c8"]
  - id: r-suma-raices
    tier: 2
    type: numero
    review: true
    sig: 6
    prompt: |
      ¿Cuánto suman las soluciones de $3x^2 - 12x + 7 = 0$?
    answers: ["sha256:7cc54d78efbca15410d5d988240f0f11c6730b819e2d6da30f8a28a0b10219c6","sha256:b2aee7605883957904b4696ff92069f590e115293b519c17d8a60705976e70e2","sha256:b387fc928ed403f3dc3c713f6c71dcefca29b40147ddf9b2d42f35d2f49d2357"]
---

# Ecuaciones de segundo grado y reducibles: fórmula, discriminante, incompletas, suma y producto, bicuadradas, racionales y radicales

«Un terreno rectangular mide $15$ m² y su perímetro es $16$ m. ¿Cuánto miden sus lados?» Al plantearlo aparece $x(8 - x) = 15$, es decir
$x^2 - 8x + 15 = 0$: la incógnita está **al cuadrado** y las reglas de las ecuaciones de primer grado ya no bastan para despejarla. Este
nodo enseña a resolver cualquier ecuación de segundo grado (con una fórmula que se deduce, no solo se memoriza), a saber cuántas
soluciones tiene sin resolverla, a reducir a ella otras ecuaciones más complicadas (bicuadradas, con la incógnita en el denominador o
dentro de una raíz, y sistemas sencillos que no son lineales) y a plantear problemas con ella.

## Objetivos

Al terminar sabrás:

1. Resolver ecuaciones de segundo grado incompletas sin fórmula, y completas completando el cuadrado o con la fórmula general.
2. Deducir la fórmula general y usar el discriminante para saber el número de soluciones reales, también con un parámetro.
3. Usar las relaciones de suma y producto de las soluciones y escribir una ecuación conociendo sus soluciones.
4. Resolver ecuaciones bicuadradas, racionales y radicales, sabiendo por qué y cuándo hay que comprobar las soluciones.
5. Resolver sistemas sencillos en los que una ecuación es de segundo grado.
6. Plantear y resolver problemas que llevan a una ecuación de segundo grado, descartando las soluciones sin sentido.

## Qué debes dominar antes

[[mat-ecuaciones-primer-grado]] (ecuaciones equivalentes, planteamiento de problemas), [[mat-potencias-raices]] (raíces cuadradas) y
los productos notables de [[mat-expresiones-algebraicas]].

> [!question] Test de entrada
> 1. Desarrolla $(x - 4)^2$.
> 2. ¿Qué números al cuadrado dan $49$?
> 3. Saca factor común en $5x^2 - 15x$.
>
> Respuestas: $x^2 - 8x + 16$; $7$ y $-7$; $5x(x - 3)$.

## 1. Para qué sirve

- **Geometría**: áreas de rectángulos, cuadrados y triángulos con un lado desconocido; el teorema de Pitágoras con una incógnita
  ([[mat-triangulos-pitagoras]]).
- **Física**: un objeto lanzado hacia arriba a $v$ m/s está, a los $t$ segundos, a una altura de aproximadamente $h = vt - 5t^2$ metros (el
  $5$ sale de la gravedad terrestre, que frena el objeto restándole unos $10$ m/s de velocidad cada segundo); saber cuándo pasa por cierta altura es una ecuación de
  segundo grado ([[fis-medida-movimiento]]).
- **Economía**: ingresos que primero crecen y luego bajan al subir el precio, porque se vende menos.
- **Matemáticas posteriores**: factorizar polinomios, estudiar parábolas, resolver inecuaciones y sistemas no lineales.

## 2. La idea clave: un producto que vale cero

> [!practico]
> Si multiplicas dos números y te da $0$, uno de los dos tiene que ser $0$: no hay otra forma. Por eso, si consigues escribir una
> ecuación como «algo por algo $= 0$», la partes en dos ecuaciones fáciles. Es el truco que hay detrás de casi todo este nodo. Ojo: solo
> funciona con el $0$. Si un producto vale $6$, los factores pueden ser $2$ y $3$, $1$ y $6$, $12$ y $\frac12$…: infinitas posibilidades.

**Propiedad del producto nulo:** $A \cdot B = 0 \iff A = 0$ o $B = 0$. *Ejemplo:* $(x - 3)(x + 5) = 0$ da $x = 3$ o $x = -5$.

> [!formal] Con rigor: demostración de la propiedad del producto nulo
> Si $A = 0$ o $B = 0$, el producto es $0$. Recíprocamente, supongamos $AB = 0$. Si $A = 0$, ya está. Si $A \neq 0$, existe $\frac1A$ y
> multiplicando la igualdad por él: $B = \frac1A \cdot A \cdot B = \frac1A \cdot 0 = 0$. En los dos casos, $A = 0$ o $B = 0$. $\blacksquare$
>
> La propiedad depende de poder dividir entre cualquier número no nulo; por eso falla, por ejemplo, en el «reloj de $12$ horas», donde
> $3 \cdot 4 = 12$ cuenta como $0$ sin que ni $3$ ni $4$ lo sean.

Una **ecuación de segundo grado** es la que se puede escribir como $ax^2 + bx + c = 0$ con $a \neq 0$ (si $a = 0$, sería de primer grado).
Los números $a$, $b$ y $c$ son sus **coeficientes**. Si $b = 0$ o $c = 0$, es **incompleta**; si los tres son distintos de cero, **completa**.

## 3. Ecuaciones incompletas

> [!practico]
> Cuando falta un término no hace falta ninguna fórmula. Si falta el número suelto, todos los términos llevan $x$ y se saca factor
> común: sale un producto igual a cero. Si falta el término en $x$, se despeja $x^2$ y se buscan los números cuyo cuadrado da eso,
> que son **dos**, uno positivo y otro negativo (o ninguno, si el resultado es negativo).

- **Sin término independiente** ($c = 0$): $ax^2 + bx = 0$. Se saca factor común: $x(ax + b) = 0$, así que $x = 0$ o $x = -\frac ba$.
- **Sin término en $x$** ($b = 0$): $ax^2 + c = 0$. Se despeja $x^2 = -\frac ca$. Si es positivo, hay dos soluciones opuestas,
  $x = \pm\sqrt{-\frac ca}$; si es $0$, solo $x = 0$; si es negativo, ninguna real.

*Ejemplo resuelto 1.* $3x^2 - 12x = 0 \Rightarrow 3x(x - 4) = 0 \Rightarrow x = 0$ o $x = 4$.

*Ejemplo resuelto 2.* $x^2 - 16 = 0 \Rightarrow x^2 = 16 \Rightarrow x = \pm 4$. En cambio, $x^2 + 16 = 0$ pide $x^2 = -16$, y ningún número real al
cuadrado es negativo: no tiene solución real.

*Ejemplo resuelto 3 (con fracciones).* $4x^2 - 9 = 0 \Rightarrow x^2 = \frac94 \Rightarrow x = \pm\frac32$. Y $5x^2 + 20x = 0 \Rightarrow 5x(x + 4) = 0 \Rightarrow x = 0$ o $x = -4$.

*Ejemplo resuelto 4 (hay que ordenar primero).* $2x^2 + 3 = 3(x^2 - 2)$. Quitando el paréntesis: $2x^2 + 3 = 3x^2 - 6$; pasando todo a la
derecha: $x^2 = 9$, $x = \pm 3$. Comprobación con $x = 3$: $18 + 3 = 21$ y $3 \cdot 7 = 21$ ✓ (con $x = -3$ sale lo mismo).

**Error grave**: en $x^2 = 7x$, dividir entre $x$ da $x = 7$ y **se pierde** la solución $x = 0$. Nunca se divide entre una expresión que
puede valer $0$ ([[mat-ecuaciones-primer-grado]]); se pasa todo a un miembro y se saca factor común: $x^2 - 7x = 0$, $x(x - 7) = 0$.

## 4. Ecuaciones completas: completar el cuadrado y la fórmula

> [!practico]
> En $x^2 - 6x + 9 = 0$ el primer miembro es un cuadrado perfecto, $(x - 3)^2$, y se resuelve al momento: $x = 3$. Cuando no lo es, se
> puede **forzar**: se suma a los dos lados lo que falte para que lo sea. Es como completar un puzle al que le falta una pieza
> cuadrada. Si se hace esto con letras en lugar de números, sale una fórmula que sirve para todas las ecuaciones.

**Completar el cuadrado.** *Ejemplo resuelto 5.* $x^2 + 6x - 7 = 0$. Se pasa el número al otro lado: $x^2 + 6x = 7$. Como
$(x + 3)^2 = x^2 + 6x + 9$, falta un $9$: se suma a los dos lados, $x^2 + 6x + 9 = 16$, es decir, $(x + 3)^2 = 16$. Entonces $x + 3 = 4$ o $x + 3 = -4$:
$x = 1$ o $x = -7$. (El número que se suma es siempre el cuadrado de la mitad del coeficiente de $x$: la mitad de $6$ es $3$, y $3^2 = 9$.)

**La fórmula general.** Haciendo lo mismo con letras (recuadro formal), las soluciones de $ax^2 + bx + c = 0$ ($a \neq 0$) son
$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a} .
$$
El símbolo $\pm$ quiere decir que hay que hacer la cuenta dos veces, una con $+$ y otra con $-$.

*Ejemplo resuelto 6.* $2x^2 - 7x + 3 = 0$: $a = 2$, $b = -7$, $c = 3$; $b^2 - 4ac = 49 - 24 = 25$; $x = \frac{7 \pm 5}{4}$, es decir $x = 3$ o $x = \frac12$.
Comprobación con $x = 3$: $18 - 21 + 3 = 0$ ✓; con $x = \frac12$: $\frac12 - \frac72 + 3 = 0$ ✓.

*Ejemplo resuelto 7 (soluciones irracionales).* $x^2 - 2x - 1 = 0$: $b^2 - 4ac = 4 + 4 = 8$; $x = \frac{2 \pm \sqrt 8}{2} = \frac{2 \pm 2\sqrt 2}{2} = 1 \pm \sqrt 2$, es decir,
$x \approx 2{,}414$ o $x \approx -0{,}414$. Las soluciones exactas son $1 + \sqrt2$ y $1 - \sqrt2$; los decimales son aproximaciones.

*Ejemplo resuelto 8 (coeficiente principal negativo y ecuación sin ordenar).* $(x - 1)(x + 2) = 4$. **No** se puede usar el producto nulo
(el producto vale $4$, no $0$). Se desarrolla y se ordena: $x^2 + x - 2 = 4$, $x^2 + x - 6 = 0$; $b^2 - 4ac = 1 + 24 = 25$; $x = \frac{-1 \pm 5}{2}$:
$x = 2$ o $x = -3$. Comprobación: $1 \cdot 4 = 4$ ✓ y $(-4)(-1) = 4$ ✓. Si al ordenar sale $a < 0$, como en $-x^2 + 5x - 4 = 0$, conviene
multiplicar todo por $-1$ (ecuación equivalente): $x^2 - 5x + 4 = 0$, con soluciones $1$ y $4$.

Antes de aplicar la fórmula, la ecuación tiene que estar en la forma $ax^2 + bx + c = 0$ (todo en un miembro, reducido y sin paréntesis ni
denominadores). Los denominadores numéricos se quitan como en primer grado, multiplicando por su mínimo común múltiplo: en
$\frac{x^2}{3} - \frac x2 = \frac32$, por $6$, queda $2x^2 - 3x = 9$, es decir, $2x^2 - 3x - 9 = 0$; $\Delta = 9 + 72 = 81$ y $x = \frac{3 \pm 9}{4}$:
$x = 3$ o $x = -\frac32$. Comprobación con $x = 3$: $3 - \frac32 = \frac32$ ✓.

> [!formal] Con rigor: de dónde sale la fórmula
> Sea $ax^2 + bx + c = 0$ con $a \neq 0$. Dividiendo entre $a$ (ecuación equivalente), $x^2 + \frac ba x = -\frac ca$. Como
> $\left(x + \frac{b}{2a}\right)^2 = x^2 + \frac ba x + \frac{b^2}{4a^2}$, sumando $\frac{b^2}{4a^2}$ a los dos miembros el primero es un cuadrado perfecto:
> $$
> \left(x + \frac{b}{2a}\right)^2 = \frac{b^2}{4a^2} - \frac ca = \frac{b^2 - 4ac}{4a^2} .
> $$
> Llamemos $\Delta = b^2 - 4ac$. Como $4a^2 > 0$, el segundo miembro tiene el signo de $\Delta$. Si $\Delta \ge 0$, llamando $u = x + \frac{b}{2a}$ y
> $k = \frac{\Delta}{4a^2} \ge 0$, la ecuación es $u^2 = k$, es decir, $u^2 - (\sqrt k)^2 = 0$, o sea $(u - \sqrt k)(u + \sqrt k) = 0$; por la propiedad del producto
> nulo, $u = \sqrt k$ o $u = -\sqrt k$. Y $\sqrt k = \frac{\sqrt\Delta}{2\lvert a\rvert}$, que con el $\pm$ delante es lo mismo que $\pm\frac{\sqrt\Delta}{2a}$ (da igual el signo de $a$).
> Entonces $x + \frac b{2a} = \pm\frac{\sqrt\Delta}{2a}$, que es la fórmula. Si $\Delta < 0$, ningún número real al cuadrado puede valer
> $\frac{\Delta}{4a^2} < 0$, y no hay solución real. Como todos los pasos dan ecuaciones equivalentes, estas son **todas** las soluciones. $\blacksquare$

## 5. El discriminante: cuántas soluciones

> [!practico]
> Lo que hay dentro de la raíz de la fórmula, $b^2 - 4ac$, decide todo antes de hacer más cuentas: si es positivo, la raíz existe y el
> $\pm$ da dos resultados distintos; si es cero, el $\pm 0$ da el mismo resultado dos veces; si es negativo, la raíz no existe entre los
> números reales.

El número $\Delta = b^2 - 4ac$ es el **discriminante** (porque «discrimina», distingue los casos):

- $\Delta > 0$: **dos** soluciones reales distintas.
- $\Delta = 0$: **una** solución doble, $x = -\frac{b}{2a}$ (el primer miembro es $a$ por un cuadrado perfecto: $a\left(x + \frac{b}{2a}\right)^2$).
- $\Delta < 0$: **ninguna** solución real. (Sí las tiene en un conjunto de números más amplio, los complejos: [[mat-numeros-complejos]].)

*Ejemplo resuelto 9.* $x^2 - 6x + 9 = 0$ tiene $\Delta = 36 - 36 = 0$ (solución doble $3$); $x^2 + x + 5 = 0$ tiene $\Delta = 1 - 20 = -19$ (ninguna real);
$3x^2 - x - 2 = 0$ tiene $\Delta = 1 + 24 = 25 > 0$ (dos: $1$ y $-\frac23$).

*Ejemplo resuelto 10 (con un parámetro).* ¿Para qué valores de $k$ tiene $x^2 + kx + 9 = 0$ una solución doble? Hace falta $\Delta = k^2 - 36 = 0$,
es decir, $k = 6$ o $k = -6$. Con $k = 6$, la ecuación es $(x + 3)^2 = 0$ y la solución doble es $-3$; con $k = -6$, es $(x - 3)^2 = 0$ y es $3$. Para
$\lvert k\rvert > 6$ hay dos soluciones, y para $\lvert k\rvert < 6$, ninguna.

Un truco útil: si $a$ y $c$ tienen **signos distintos**, $-4ac > 0$ y $\Delta = b^2 - 4ac > 0$ seguro: hay dos soluciones sin calcular nada más.

## 6. Suma y producto de las soluciones

> [!practico]
> En $x^2 - 5x + 6 = 0$ las soluciones son $2$ y $3$: suman $5$ y multiplican $6$, justo los números de la ecuación (el $5$ con el signo
> cambiado). No es casualidad, y permite resolver de cabeza muchas ecuaciones sencillas, comprobar soluciones o escribir una ecuación
> con las soluciones que se quieran.

Si $x_1$ y $x_2$ son las soluciones de $ax^2 + bx + c = 0$ (iguales si $\Delta = 0$), entonces
$$
x_1 + x_2 = -\frac{b}{a}, \qquad x_1 \cdot x_2 = \frac{c}{a},
$$
y el polinomio se **factoriza** como $ax^2 + bx + c = a(x - x_1)(x - x_2)$. En particular, la ecuación con soluciones $r$ y $s$ (y coeficiente
principal $1$) es $x^2 - (r + s)x + rs = 0$; por ejemplo, con $4$ y $-1$: $x^2 - 3x - 4 = 0$.

> [!formal] Con rigor: demostración
> Sea $\Delta \ge 0$ y $x_{1,2} = \frac{-b \pm \sqrt\Delta}{2a}$. Sumando, las raíces se cancelan: $x_1 + x_2 = \frac{-2b}{2a} = -\frac ba$. Multiplicando, es una
> suma por diferencia: $x_1 x_2 = \frac{(-b)^2 - (\sqrt\Delta)^2}{4a^2} = \frac{b^2 - (b^2 - 4ac)}{4a^2} = \frac{4ac}{4a^2} = \frac ca$. Entonces
> $$
> a(x - x_1)(x - x_2) = a\left[x^2 - (x_1 + x_2)x + x_1 x_2\right] = a\left[x^2 + \frac ba x + \frac ca\right] = ax^2 + bx + c . \qquad \blacksquare
> $$

*Ejemplo resuelto 11 (de cabeza).* $x^2 - 7x + 10 = 0$: se buscan dos números que sumen $7$ y multipliquen $10$: son $2$ y $5$. Así que
$x^2 - 7x + 10 = (x - 2)(x - 5)$ y las soluciones son $2$ y $5$.

*Ejemplo resuelto 12 (sin resolver).* En $2x^2 - 6x - 5 = 0$, sin calcular las soluciones, su suma es $\frac{6}{2} = 3$ y su producto $-\frac52$. Las dos
soluciones existen ($a = 2$ y $c = -5$ tienen signo distinto, así que $\Delta > 0$), y como su producto es negativo, una es positiva y la
otra negativa.

*Ejemplo resuelto 13 (factorizar).* $3x^2 - x - 2 = 0$ tiene soluciones $1$ y $-\frac23$ (ejemplo 9), así que $3x^2 - x - 2 = 3(x - 1)\left(x + \frac23\right) = (x - 1)(3x + 2)$.
Comprobación: $(x - 1)(3x + 2) = 3x^2 + 2x - 3x - 2 = 3x^2 - x - 2$ ✓.

## 7. Ecuaciones que se reducen a segundo grado

> [!practico]
> Muchas ecuaciones que a primera vista no son de segundo grado lo son «disfrazadas». Si aparece $x^4$ junto a $x^2$, basta llamar a
> $x^2$ con otra letra. Si hay $x$ en un denominador, se multiplica por él para quitarlo. Si hay $x$ dentro de una raíz, se deja la raíz
> sola y se eleva al cuadrado. En los dos últimos casos el disfraz deja trampas, y hay que **comprobar** las soluciones al final.

**Bicuadradas**: $ax^4 + bx^2 + c = 0$. Con el cambio $t = x^2$ queda $at^2 + bt + c = 0$; de cada solución $t > 0$ salen dos valores
$x = \pm\sqrt t$, de $t = 0$ sale $x = 0$, y las $t < 0$ se descartan (ningún $x^2$ es negativo).

*Ejemplo resuelto 14.* $x^4 - 10x^2 + 9 = 0 \Rightarrow t^2 - 10t + 9 = 0 \Rightarrow t = 1$ o $t = 9 \Rightarrow x = \pm 1, \pm 3$ (cuatro soluciones).

*Ejemplo resuelto 15.* $x^4 + 3x^2 - 4 = 0 \Rightarrow t^2 + 3t - 4 = 0 \Rightarrow t = 1$ o $t = -4$. Solo vale $t = 1$: $x = \pm 1$ (dos soluciones). Una bicuadrada puede
tener $4$, $3$, $2$, $1$ o $0$ soluciones reales.

**De grado mayor que dos, factorizando**: si se puede sacar factor común o la ecuación ya viene como un producto, el producto nulo la
parte en ecuaciones de grado $1$ o $2$.

*Ejemplo resuelto 16.* $x^3 - 4x = 0 \Rightarrow x(x^2 - 4) = 0 \Rightarrow x = 0$ o $x^2 = 4$: soluciones $-2$, $0$ y $2$. Y $(x - 1)(x^2 - 9) = 0$ da $x = 1$ o
$x = \pm 3$. Con $x^3 - 2x^2 - 3x = 0$: $x(x^2 - 2x - 3) = 0$, y la de segundo grado da $3$ y $-1$; soluciones $-1$, $0$ y $3$. Las técnicas generales para
factorizar polinomios de cualquier grado están en [[mat-polinomios-factorizacion]].

**Racionales** (incógnita en el denominador): se multiplica todo por el mínimo común múltiplo de los denominadores y se resuelve; al
final se **descartan** los valores que anulan algún denominador, porque para ellos la ecuación de partida no tiene sentido (multiplicar
por una expresión que vale $0$ puede crear soluciones falsas: [[mat-ecuaciones-primer-grado]], sección 3).

*Ejemplo resuelto 17.* $x + \frac2x = 3$; multiplicando por $x$: $x^2 - 3x + 2 = 0$, $x = 1$ o $x = 2$ (ninguno anula el denominador).

*Ejemplo resuelto 18.* $\dfrac{3}{x} + \dfrac{x}{x + 2} = 2$. El mcm de los denominadores es $x(x + 2)$; multiplicando: $3(x + 2) + x^2 = 2x(x + 2)$,
$3x + 6 + x^2 = 2x^2 + 4x$, $x^2 + x - 6 = 0$, $x = 2$ o $x = -3$. Ninguno anula $x$ ni $x + 2$. Comprobación: $\frac32 + \frac24 = 2$ ✓ y $-1 + \frac{-3}{-1} = 2$ ✓.

*Ejemplo resuelto 19 (una solución falsa).* $\dfrac{x}{x - 1} + \dfrac1x = \dfrac{1}{x(x - 1)}$. Multiplicando por $x(x - 1)$: $x^2 + (x - 1) = 1$,
$x^2 + x - 2 = 0$, $x = 1$ o $x = -2$. Pero $x = 1$ anula el denominador $x - 1$: se descarta. La única solución es $x = -2$ (comprobación:
$\frac{-2}{-3} - \frac12 = \frac16$ y $\frac{1}{(-2)(-3)} = \frac16$ ✓).

**Radicales** (incógnita dentro de una raíz): se aísla la raíz en un miembro, se elevan los dos miembros al cuadrado y se resuelve.
Elevar al cuadrado **no** da una ecuación equivalente, así que pueden aparecer soluciones falsas: **es obligatorio comprobar**.

*Ejemplo resuelto 20.* $\sqrt{x + 7} = x + 1$; al cuadrado, $x + 7 = x^2 + 2x + 1$, $x^2 + x - 6 = 0$, $x = 2$ o $x = -3$. Comprobando:
$\sqrt 9 = 3 = 2 + 1$ ✓; $\sqrt 4 = 2 \neq -3 + 1$ ✗. Solo vale $x = 2$.

*Ejemplo resuelto 21 (aislar antes).* $\sqrt{2x + 1} + 1 = x$. Se aísla la raíz: $\sqrt{2x + 1} = x - 1$. Al cuadrado: $2x + 1 = x^2 - 2x + 1$,
$x^2 - 4x = 0$, $x = 0$ o $x = 4$. Comprobando en la **inicial**: con $0$, $\sqrt1 + 1 = 2 \neq 0$ ✗; con $4$, $\sqrt9 + 1 = 4$ ✓. Solo $x = 4$.

*Ejemplo resuelto 22 (dos raíces).* $\sqrt{x + 5} - \sqrt x = 1$. Se aísla una: $\sqrt{x + 5} = 1 + \sqrt x$. Al cuadrado: $x + 5 = 1 + 2\sqrt x + x$, es
decir, $2\sqrt x = 4$, $\sqrt x = 2$, $x = 4$. Comprobación: $\sqrt9 - \sqrt4 = 3 - 2 = 1$ ✓. Con dos raíces se eleva al cuadrado dos veces si hace
falta, aislando cada vez una raíz.

> [!formal] Con rigor: por qué elevar al cuadrado añade soluciones
> Si $A = B$, entonces $A^2 = B^2$. Pero al revés no: $A^2 = B^2 \iff A^2 - B^2 = 0 \iff (A - B)(A + B) = 0 \iff A = B$ o $A = -B$. La ecuación
> elevada al cuadrado tiene las soluciones de $A = B$ **y además** las de $A = -B$. En el ejemplo 20, $x = -3$ es solución de
> $\sqrt{x + 7} = -(x + 1)$ ($2 = 2$), no de la ecuación de partida.
>
> La equivalencia exacta es: $\sqrt{A} = B \iff \left(A = B^2 \text{ y } B \ge 0\right)$. *Prueba:* si $\sqrt A = B$, entonces $B \ge 0$ (una
> raíz cuadrada nunca es negativa) y, elevando, $A = B^2$. Recíprocamente, si $A = B^2$ con $B \ge 0$, entonces $A \ge 0$ y $\sqrt A$ es el
> único número no negativo cuyo cuadrado es $A$; como $B$ es no negativo y $B^2 = A$, $\sqrt A = B$. $\blacksquare$ Así la comprobación
> deja de ser un tanteo: basta resolver $A = B^2$ y quedarse con las soluciones en las que $B \ge 0$ (en el ejemplo 20, $x + 1 \ge 0$ deja
> $x = 2$ y descarta $x = -3$).

## 8. Sistemas en los que una ecuación es de segundo grado

> [!practico]
> Un **sistema** son dos ecuaciones con dos incógnitas, $x$ e $y$, que tienen que cumplirse **a la vez**: una solución es una pareja
> de valores $(x, y)$ que cumple las dos. Cuando una de ellas tiene un producto de las incógnitas o un cuadrado, se usa el método de
> **sustitución** (el mismo de los sistemas lineales, [[mat-sistemas-dos-incognitas]]): se despeja una incógnita en la ecuación más
> sencilla y se sustituye esa expresión en la otra, que queda con una sola incógnita. La novedad es que sale una ecuación de segundo grado, así que puede haber **dos** soluciones.

*Ejemplo resuelto 23.* $\left\{\begin{array}{l} x + y = 7 \\ xy = 12 \end{array}\right.$ De la primera, $y = 7 - x$; en la segunda, $x(7 - x) = 12$, $x^2 - 7x + 12 = 0$,
$x = 3$ o $x = 4$. Si $x = 3$, $y = 4$; si $x = 4$, $y = 3$. Soluciones: $(3, 4)$ y $(4, 3)$. (Es la sección 6 al revés: $3$ y $4$ son los números que
suman $7$ y multiplican $12$.)

*Ejemplo resuelto 24.* $\left\{\begin{array}{l} x^2 + y^2 = 25 \\ x - y = 1 \end{array}\right.$ De la segunda, $y = x - 1$; en la primera, $x^2 + (x - 1)^2 = 25$,
$2x^2 - 2x - 24 = 0$, $x^2 - x - 12 = 0$, $x = 4$ o $x = -3$. Soluciones: $(4, 3)$ y $(-3, -4)$. Comprobación: $16 + 9 = 25$ y $4 - 3 = 1$ ✓; $9 + 16 = 25$ y
$-3 + 4 = 1$ ✓. Gráficamente, $x^2 + y^2 = 25$ es una circunferencia de radio $5$ ([[mat-conicas]]) y la recta la corta en dos puntos.

## 9. Problemas

> [!practico]
> El planteamiento es el de siempre; la novedad es que salen dos soluciones y hay que **decidir** cuáles tienen sentido en el
> enunciado: una longitud o una edad negativas se descartan, pero a veces las dos valen y describen situaciones distintas.

*Ejemplo resuelto 25 (geometría).* Rectángulo de perímetro $16$ m y área $15$ m². Si un lado mide $x$, el otro mide $8 - x$; $x(8 - x) = 15$,
$x^2 - 8x + 15 = 0$, $x = 3$ o $x = 5$: los lados miden $3$ y $5$ m (las dos soluciones dan el mismo rectángulo, girado).

*Ejemplo resuelto 26 (Pitágoras).* En un triángulo rectángulo, el lado opuesto al ángulo recto mide $13$ cm y,
de los otros dos lados, uno mide $7$ cm más que el otro. Por el teorema de Pitágoras (el cuadrado del lado opuesto al ángulo recto es la
suma de los cuadrados de los otros dos), con $x$ el lado menor: $x^2 + (x + 7)^2 = 13^2$, $2x^2 + 14x + 49 = 169$, $x^2 + 7x - 60 = 0$, $x = 5$ o $x = -12$.
Se descarta $-12$: esos dos lados miden $5$ y $12$ cm ($25 + 144 = 169$ ✓).

*Ejemplo resuelto 27 (números).* Dos números impares consecutivos tienen cuadrados que suman $130$. Con $x$ el menor: $x^2 + (x + 2)^2 = 130$,
$2x^2 + 4x - 126 = 0$, $x^2 + 2x - 63 = 0$, $x = 7$ o $x = -9$. Las dos valen: $7$ y $9$, o $-9$ y $-7$ ($49 + 81 = 130$ ✓). Si el enunciado dijera
«naturales», solo valdría la primera.

*Ejemplo resuelto 28 (lanzamiento vertical).* Una pelota sale hacia arriba a $25$ m/s: $h = 25t - 5t^2$. ¿Cuándo está a $20$ m? $25t - 5t^2 = 20$,
$5t^2 - 25t + 20 = 0$, $t^2 - 5t + 4 = 0$, $t = 1$ s o $t = 4$ s. Las dos tienen sentido: pasa por los $20$ m **subiendo**, al segundo, y **bajando**,
a los $4$ segundos. ¿Y la altura máxima? Para una altura $H$, la ecuación $5t^2 - 25t + H = 0$ tiene solución solo si $\Delta = 625 - 20H \ge 0$,
es decir, $H \le 31{,}25$ m. La pelota llega como máximo a $31{,}25$ m, y lo hace en un solo instante (solución doble): $t = 2{,}5$ s.

## 10. Errores típicos

- Aplicar la fórmula sin pasar todo a un miembro ni ordenar, o usar el producto nulo con un producto que no vale $0$.
- Equivocarse de signo con $-b$ cuando $b$ es negativo, o calcular $b^2$ como $-b^2$ (con $b = -7$, $b^2 = 49$).
- Dividir solo un término entre $2a$: en $\frac{-b \pm \sqrt\Delta}{2a}$ se divide todo el numerador.
- Dividir entre $x$ y perder la solución $x = 0$.
- Dar una sola solución en $x^2 = 16$ (también $-4$).
- No comprobar en las radicales, o no descartar los valores que anulan denominadores en las racionales.
- En las bicuadradas, olvidar el $\pm$ al deshacer el cambio o no descartar $t < 0$.
- En los problemas, quedarse con las dos soluciones sin mirar si tienen sentido, o descartar una que sí lo tiene.

## 11. Resumen

- $A \cdot B = 0 \iff A = 0$ o $B = 0$ (solo con el $0$).
- Incompletas: factor común o despejar $x^2$.
- Completas: completar el cuadrado o $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$, que se deduce completando el cuadrado.
- Discriminante $\Delta$: $>0$ dos, $=0$ una doble, $<0$ ninguna real.
- $x_1 + x_2 = -\frac ba$, $x_1 x_2 = \frac ca$, $ax^2 + bx + c = a(x - x_1)(x - x_2)$.
- Bicuadradas ($t = x^2$), racionales (mcm y descartar), radicales (aislar, elevar, **comprobar**).
- Sistemas con una ecuación de segundo grado: sustitución.

## Repaso: lo que debe quedarte dentro de un mes

1. Por qué un producto igual a cero se parte en dos ecuaciones (y por qué no funciona con otro número).
2. La fórmula general y de dónde sale.
3. Qué dice el discriminante.
4. Cómo se escribe una ecuación conociendo sus soluciones y cómo se factoriza un polinomio de segundo grado.
5. Por qué hay que comprobar las soluciones de una ecuación radical y de una racional.

## Siguiente

[[mat-polinomios-factorizacion]] (factorizar polinomios usando sus raíces) e [[mat-inecuaciones]] (desigualdades con la incógnita).
