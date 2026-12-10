---
id: mat-sistema-metrico
title: "Sistemas de medida: magnitudes, Sistema Internacional, cambios de unidad, superficie, volumen, capacidad, masa y tiempo"
area: matematicas
trunk_level: 2
prerequisites: [mat-decimales, mat-potencias-raices]
academic_sources:
  - "Suberviola Serrano, P. L. Matemáticas 1.º de ESO (LOMLOE), capítulo 7: «Sistemas de medida», secciones 1 (magnitud y Sistema Internacional), 2.1-2.7 (el metro: longitud, superficie, unidades agrarias, volumen y cambios de unidad), 3.1-3.3 (el litro y su relación con el m³) y 4.1-4.2 (el kilogramo). Apuntes Marea Verde, rev. 11/08/2024. https://www.apuntesmareaverde.org.es/grupos/mat/LOMLOE/1ESO/1%2007%20Unidades%20medida.pdf"
  - "Suberviola Serrano, P. L. Matemáticas 2.º de ESO (LOMLOE), capítulo 5: «Sistemas de medida» (incluido el sistema sexagesimal). Apuntes Marea Verde, rev. 10/08/2024. https://www.apuntesmareaverde.org.es/grupos/mat/LOMLOE/2ESO/2_05_Medida.pdf"
  - "BIPM. The International System of Units (SI Brochure), 9.ª ed., 2019, secciones 2 (unidades básicas) y 3 (prefijos). https://www.bipm.org/en/publications/si-brochure"
hints:
  - "Concepto: en el sistema métrico cada unidad es 10 veces la siguiente en longitud, capacidad y masa; 100 veces en superficie (son dos dimensiones) y 1000 veces en volumen (tres). Un litro es un decímetro cúbico."
  - "Herramienta: dibuja la escalera de unidades (km, hm, dam, m, dm, cm, mm) y cuenta los escalones: bajar multiplica, subir divide. Para el tiempo, recuerda que se cuenta de 60 en 60."
  - "Documentación: Marea Verde 1.º ESO, cap. 7; 2.º ESO, cap. 5; folleto del SI (BIPM), secciones 2 y 3."
exercises:
  - id: longitudes
    tier: 1
    type: numero
    sig: 12
    prompt: |
      Expresa ${{x}}\ {{de}}$ en ${{a}}$.
    variants:
      - values: {"x":"4{,}7","de":"\\mathrm{km}","a":"\\mathrm{cm}"}
        answers: ["sha256:c48f7e9dc61249e3c357b32b025815cdb7aa793ea9ca655c69bf1bbe225497dd","sha256:7316643163340679bfff466a2bbd9e786ec625a53f1bb3d23c3f6535b0ba8bce","sha256:f687df4349d6594b68ddd8b62c23acfa1ce415b8d06b8135a3e17e246d08115a"]
      - values: {"x":"485","de":"\\mathrm{mm}","a":"\\mathrm{m}"}
        answers: ["sha256:4385f1e78cfb0fdfed227b42e2d04c92db963dea58a1cfb873412575e06542b0","sha256:844396a616458c6a2e08341a49a73b26402cf389fce7c46f357d176e39fcc658","sha256:debac55351e2d4c0b32611e6dafef84b3f4af76e48950d10cb4bdbb0a57417ff"]
      - values: {"x":"0{,}08","de":"\\mathrm{hm}","a":"\\mathrm{dm}"}
        answers: ["sha256:f1ac6a1bda44030f7bf8aad30fde853f85a5cb1ee61d5f0cd309053cce913a65","sha256:09a861ab96d771a3655add5417ccfb8fd4ec867b2a6659690bd278e8c5174f5e","sha256:2c08915319a077ce8417df58b56ba3bf826b9a3dd8ceae1e396db2a4a7be1ca2"]
      - values: {"x":"12\\,500","de":"\\mathrm{cm}","a":"\\mathrm{km}"}
        answers: ["sha256:d36aba2138865e6688224c0976c61861293a0b560808099f66f682dd8cf31a2d","sha256:847233f1530c468b4a5ab5d2bbbf5b912b1e5dc5a73f761acb04f7f3a6c7a595","sha256:01c88fe6f5530dae323b62f431a7aa5f0f651f94fef0c92cff5d66ba8f34ef5c"]
      - values: {"x":"3{,}04","de":"\\mathrm{dam}","a":"\\mathrm{mm}"}
        answers: ["sha256:9a701a526d0a17a2237879f6bcdd449c664e60493caf5f7ae232dc7c7eea10c5","sha256:8dc0974fb3ab38d9aee84282b16ccba0da45552120272994c846b08913598f11","sha256:aa36a7fd184510fe689ad1c33de371b4c9edb05f80f85a2c4c0855fcb0254f02"]
      - values: {"x":"9","de":"\\mathrm{dm}","a":"\\mathrm{hm}"}
        answers: ["sha256:9ac87630fbc79f0b3874f6e0177732ee0094151189391a599beca4c041305e2c","sha256:d0ee570673c838b7227821aa4d6fb0ff4b55905e503c267e1d9c25105802d909","sha256:a333f398f2fc05f5820f1d02f1728d0387b680d94dc76e95bbe6a2d544916e85"]
  - id: superficies
    tier: 2
    type: numero
    sig: 12
    prompt: |
      Expresa ${{x}}\ {{de}}$ en ${{a}}$ (en superficie, cada escalón vale $100$).
    variants:
      - values: {"x":"3{,}2","de":"\\mathrm{m^{2}}","a":"\\mathrm{cm^{2}}"}
        answers: ["sha256:4f742abf951e8daa34b6ce8cba3e2970efff157295bdb9ae25bf45db276b6cd0","sha256:34042f743073bc83035bc91ad7961c79e47903e26847aff5c4d0b7f70045129a","sha256:3cab44d7d77579cd766faaed8b441c98a7eb5ed5ad259157bdf1e9ae5f72c89f"]
      - values: {"x":"45\\,000","de":"\\mathrm{cm^{2}}","a":"\\mathrm{m^{2}}"}
        answers: ["sha256:5883d6e5d3721b535233f4358f5b88e1cae203b31265a9753a278b9af0981c43","sha256:5dad92f3e9467e881de23549c3dc4a7b8fb8b90b59586b5b7b2f77acc59f4a77","sha256:c4b80d49bfbd211454e12d4ce1b885861eb305e69de8513060fc60dddc82922c"]
      - values: {"x":"0{,}75","de":"\\mathrm{km^{2}}","a":"\\mathrm{dam^{2}}"}
        answers: ["sha256:1a28c354428b6cad21a50fe11e6e41f4db1a591cbf6a9ce8781d64fe38daf592","sha256:344796f0bf30f5daba399ec3d9454ec6b141ca35302b7214e78afc886ec118f4","sha256:aea5384db923fee73ab83fa23d3234e598940f85401a00e60f1b7e36e12f4bd4"]
      - values: {"x":"8","de":"\\mathrm{dm^{2}}","a":"\\mathrm{mm^{2}}"}
        answers: ["sha256:cf19cc5acaf3414d672ee9243b0168e0253fb0fc1206551635288bc57a04fd1a","sha256:61197a20fd62c1cbc1d9c1e532238ccb2db4e1519a960ea285d5b38626653b24","sha256:e5720c60288f70139c893e88ff82dd8aa00f52fc6b08d2a879abb1a79d1c36ff"]
      - values: {"x":"250","de":"\\mathrm{m^{2}}","a":"\\mathrm{hm^{2}}"}
        answers: ["sha256:105926f2dc54ed1a03b903d632cf8cb2e9b16a9e3140671fc37f939e26915157","sha256:76f91ec385d52350f7a559edd7ba49af1e2170e922cecd0d364dfcdb3ee1b618","sha256:c6f333f98410dc42755fe3797066fa5294450c8e58476b170f03ffd832e69ede"]
      - values: {"x":"0{,}006","de":"\\mathrm{hm^{2}}","a":"\\mathrm{dm^{2}}"}
        answers: ["sha256:0be65e2e6049028f7b7709791a6b0c5ab01c0b0fe9551c2904e6b6aa03cf5f4c","sha256:ea6f7c524f7bc65b2659c3e5106fa6ee108145843a1800713f158fd82c3b1aaa","sha256:d82456e9be9449b98ad8f511e0c3a314d079e4247ee0c0b3b1b2b302841b102c"]
  - id: volumenes
    tier: 2
    type: numero
    sig: 12
    prompt: |
      Expresa ${{x}}\ {{de}}$ en ${{a}}$ (en volumen, cada escalón vale $1\,000$).
    variants:
      - values: {"x":"1{,}5","de":"\\mathrm{m^{3}}","a":"\\mathrm{dm^{3}}"}
        answers: ["sha256:a85bba9f4bb8e019d5bfc4f34f40187552b2f85ed747e2b8766aebd8de2625bf","sha256:bccff438e0442fb4d02996b3e35d0e67968a22ee955782dadc63d8d6f10805c4","sha256:445e7ca81c4c7e056d0d6524f529ff7ecef96e6a9dcaeb23e073afcd60b9de6f"]
      - values: {"x":"2\\,500","de":"\\mathrm{cm^{3}}","a":"\\mathrm{dm^{3}}"}
        answers: ["sha256:e9f09a000c663631fe6c3d0c2026586cb4e28a6518ec5498d45a37e105a4e529","sha256:3ea3f5ca788306ea975a947729e5ce9cf0545af1a45bc221f0bb5d347cdb7f35","sha256:957d8d245677d34f63ab4777cb65fced7f77f0b34d849b22e609c4a8400f38f8"]
      - values: {"x":"0{,}02","de":"\\mathrm{dam^{3}}","a":"\\mathrm{m^{3}}"}
        answers: ["sha256:6a7e36ca6b3248d09f33a636366a3eda0b99ac3fe2dc9d86530f09013b8883a0","sha256:b3b067a94e77433dc2f2127a58efbda8bcd3b0581f25d9bfbef5b4ad7227cb80","sha256:095ac97f118bb4d1c399be3224a4996517a980e5196ed3932f259ad50f42128a"]
      - values: {"x":"480\\,000","de":"\\mathrm{mm^{3}}","a":"\\mathrm{cm^{3}}"}
        answers: ["sha256:bf77298946b8c81ea92079958cd45956dba129b5831ccd83f95b91afd1aeb473","sha256:53853a6fd246d7c326cedd3727ccb3882135c1d29a3e4059b45954cc2cb10f75","sha256:dae8eda9a454157bf8187943cd189eeef854a12fff0604c49cfcf6cde262d52b"]
      - values: {"x":"4","de":"\\mathrm{dm^{3}}","a":"\\mathrm{cm^{3}}"}
        answers: ["sha256:142e226719737e80952a59871357faae16a6f0d401f1eedbcb12395bdfc2fe57","sha256:61e27d0c2b9a37241656555e04a4530ea6969456d2a0eb9870f71643a3695f3a","sha256:27a8f351d121ba51f9fdbc8b7a6b053cd8150faec369d274e9a2121ca655570f"]
      - values: {"x":"0{,}3","de":"\\mathrm{m^{3}}","a":"\\mathrm{cm^{3}}"}
        answers: ["sha256:54d5b78d8744d9a58720fb95d172cfdd64d37cf6f864159d78a0e11361a5c9b1","sha256:8086ca26ed32a1d16363d62663af587d6451aa84a24aaf14f89f52b9bccf5e74","sha256:081b2114f91c7e39a5330df1ffd2294afceded5c74a1443042fb7253b4a2f813"]
  - id: capacidades
    tier: 1
    type: numero
    sig: 12
    prompt: |
      Expresa ${{x}}\ {{de}}$ en ${{a}}$.
    variants:
      - values: {"x":"2{,}5","de":"\\mathrm{L}","a":"\\mathrm{mL}"}
        answers: ["sha256:4015f9cc504175570ee4180e226be573f6112d8172db11dab3a21fda7b2c82cf","sha256:509f52b8dafa6504822f9ee2449ef71c73c2fcc39a1acb8705207b28de824306","sha256:97111795842afc9b91bc2eaad66cc46ab9a67f512d940ab2cc97ad1f7266b144"]
      - values: {"x":"350","de":"\\mathrm{cL}","a":"\\mathrm{L}"}
        answers: ["sha256:6e1c727e6ab957bf3b7e8704a8da0a603537a110ada96a2c6e63858badae050c","sha256:ba2519e2415e76e22b27877769fbaf80df9ea7ca67c9bd4117b837d4468a23c2","sha256:0aeba1690c17697106b37c4f8588a8280f6ac599dd45a31ff265330d850f622e"]
      - values: {"x":"0{,}04","de":"\\mathrm{kL}","a":"\\mathrm{dL}"}
        answers: ["sha256:171f2911dc4e3ba834c9bac26708ffa45d6963077f53e3bf452a15334f19450b","sha256:3316000397d6253596a4c7be782083e5c2d3baca0eef64ed7545c5c3a531f156","sha256:67571c10e2f04a724f3d582a225a22d733a30dfb06505c31f613369b43283ba1"]
      - values: {"x":"75","de":"\\mathrm{mL}","a":"\\mathrm{dL}"}
        answers: ["sha256:fa680a329c980c8f5e893b4c518049b4902dc6ee1aac656828d10baf374d442d","sha256:092b93a9a292c0423809cfbd121e98d22403afc34967f6cb3bfd6df779379d05","sha256:c4bfc722367f4a163f2fa4ef71991d88840113cb5a8966ae3ee907e4385e8e15"]
      - values: {"x":"1{,}2","de":"\\mathrm{hL}","a":"\\mathrm{L}"}
        answers: ["sha256:6c1b05b5bd09eb867f13846916a1af5b0f4a4d9f5a077c13924b7f3fb284ce10","sha256:cb72601ec5f102a441cdc1720d0da386900bbd3028a845592a9a992519c943c5","sha256:ed793c26b1fb84b81c4b280cd637fa91f2d1cf0c0ba97fb3ac344d8f9945f1e4"]
      - values: {"x":"900","de":"\\mathrm{dL}","a":"\\mathrm{daL}"}
        answers: ["sha256:db7b9ce6355e275376295917ff374fc6c7edb925f752ef30e45d61840adddfc0","sha256:a78d7d6dc38f27a8958c3a9401d6f136c158a3201558169f3d6550652034fea6","sha256:bcc0a7ef1e1932d2bd1e5c26b9b3da376a0a2787045c516519e978e81641c67d"]
  - id: masas
    tier: 1
    type: numero
    sig: 12
    prompt: |
      Expresa ${{x}}\ {{de}}$ en ${{a}}$.
    variants:
      - values: {"x":"3{,}15","de":"\\mathrm{kg}","a":"\\mathrm{g}"}
        answers: ["sha256:2ce5454fddca2334aeeee87973f0bd768655a4ad05043c10a4b968ea95da4a5a","sha256:ac3ed8cf77c592bc7b93d911573ae9faa4b972c436b0582980add7bd8e799dbc","sha256:d393ab7aac8271488ac1fc561e9c985495eee54e2cd680752a8f0109c7676d90"]
      - values: {"x":"480","de":"\\mathrm{g}","a":"\\mathrm{kg}"}
        answers: ["sha256:e7fcf06da33e24fa90639994538ffd7f66dc57545a16bb76b047ce5a11946c5c","sha256:7de62a0756c973b00a5d2d44affda4234684a19e721357c2a828a5384d011c9f","sha256:7dbfbaee691f861f75b1bc7706f6d425fa0aa11930dd1553629a0da3eede7ae4"]
      - values: {"x":"0{,}6","de":"\\mathrm{hg}","a":"\\mathrm{cg}"}
        answers: ["sha256:3c32facbba100fe7d49b897f2c8c92aa56de2f0088480c71369fbfba6f33f075","sha256:216f92bdf744aaeb7f63e5a021feb8439f1b98d940aeae36f7fda39d54b897de","sha256:2374a0bfbde87291346713e4c6a0ba19b6c850acfedd03c0e2024e245f131395"]
      - values: {"x":"5\\,000","de":"\\mathrm{mg}","a":"\\mathrm{dag}"}
        answers: ["sha256:9a87a6b30489a4ff69f69ebeea31d99541b2382208deb2c1a7212aadfb2b587a","sha256:1f8b1e495e9f75e3ba83c9aea14e3872ab7313340f27895b91a063998f11086f","sha256:d7e5edc3aa12726549b840b554cc8aa3d19de52fe86c7af40a987d5a03ccb429"]
      - values: {"x":"12","de":"\\mathrm{dg}","a":"\\mathrm{g}"}
        answers: ["sha256:9e1149dfba84a1d391c7c9c7f149543065f7c95b1e4478b026c6c7e0cfca5a38","sha256:43d1655b3f0ee289b6c1d763611c8733929e7273d53c471a1e820f24a0bd184d","sha256:9b766160fc7122b9606f46ea84834571e6a5743b8ce54bc0623130f8777bf75c"]
      - values: {"x":"0{,}085","de":"\\mathrm{kg}","a":"\\mathrm{dg}"}
        answers: ["sha256:183f49ad7896c7c6636807d3a95d68823863bc0cd6d32cf656d50859b7631fc7","sha256:f54e551309c4f8c1ed3015970a4105e907618c72b4c5fd178ebe73e81aa36c39","sha256:ac52cf7703a063234a86bf324b3f537cb88dd1141b45caa902ead184f8346f35"]
  - id: unidades-agrarias
    tier: 2
    type: numero
    sig: 12
    prompt: |
      Expresa ${{x}}\ {{de}}$ en ${{a}}$ ($1\ \mathrm{ha} = 1\ \mathrm{hm}^2$, $1\ \mathrm a = 1\ \mathrm{dam}^2$).
    variants:
      - values: {"x":"3{,}25","de":"\\mathrm{ha}","a":"\\mathrm{m^{2}}"}
        answers: ["sha256:8fbcf0f42c5d4b86b291130599134943325b4f81984721401b250a93881eaec1","sha256:426aa1f265bcf209a7c81d6fad77ca631aff2dd3df254c5d91b474f1e109209a","sha256:bd15d4a8e2cfe5ed0da88fd16412580b310d272b8d59db3ee86146ead7f7807e"]
      - values: {"x":"15\\,000","de":"\\mathrm{m^{2}}","a":"\\mathrm{ha}"}
        answers: ["sha256:8a1545505967258eebfa73b01c1fd8ecf132c7cf6896dcb89f553d1db9021ff6","sha256:6abceace52f3a74db00fbe6bc70000b845a483ac4eefe06b6ede8fe3647fe68b","sha256:4c7023b8e21546882b800514af55316c4a2174ec59e5f2d591bf4769581ce34c"]
      - values: {"x":"480","de":"\\mathrm{a}","a":"\\mathrm{ha}"}
        answers: ["sha256:3a48169d4195072d87e52ab4c0e84a704fbb815848645bea27ca40cd518a14a3","sha256:146767eda044de1aa54ab2e311eb98d929487889e590f3c5ede2bf9b95b75036","sha256:f2414acb0b090f167608644dff5fcdbb07e02057724d02a29acdc45bf1a6204b"]
      - values: {"x":"2{,}5","de":"\\mathrm{ha}","a":"\\mathrm{a}"}
        answers: ["sha256:568355a28cced3508f719f6366da1bd61f78949b4de54d9463535812684ea49b","sha256:5d118eb03710afc615db333bea8f171389caa074a10af253e6b1c10fc6c02f4c","sha256:7e5c4741bb04bd4238977e7f3c068026e53759117c40cb1d12f416aed01aac81"]
      - values: {"x":"7","de":"\\mathrm{a}","a":"\\mathrm{m^{2}}"}
        answers: ["sha256:1fd53d8f6d5316658ed19620e89fcbf6fdc3ac63b2c437dd221df2d94152208f","sha256:c13f7f15801c18c92d740da89f157b25730be1269229c1451cd2a93247435517","sha256:4342d482ede6ce4272d61ab85308a98b6d40ac4433dbd4e6e61daccd5b724776"]
      - values: {"x":"0{,}4","de":"\\mathrm{ha}","a":"\\mathrm{m^{2}}"}
        answers: ["sha256:62ab990e4ee30dc355f41af8e3e4448812e417b60ea074e349243967e910b76a","sha256:06bc57a2b8312df64f26491415eee9bc06da9e0654adb5126410bc8b27cbce9c","sha256:e599604e58b599120a2f604dcc86fd843be880e4a7487c9d0842307b5c2aa288"]
  - id: litros-del-deposito
    tier: 2
    type: numero
    sig: 12
    prompt: |
      Un depósito con forma de prisma rectangular mide ${{a}}$ m de largo, ${{b}}$ m de ancho y ${{c}}$ m de alto. ¿Cuántos litros caben?
    variants:
      - values: {"a":"2","b":"1{,}5","c":"0{,}8"}
        answers: ["sha256:e7782da2fa66425afb807f69474dc533d6e6c89eaf3ef0cde4aa100b36ef9120","sha256:dc920f4d86edc0ec9d43bf9ad9f375d1fe8ffe14654a3bc8eb68ec3bf08ce9f8","sha256:7294b64e4a3d72d178a935ec5b34fc4a6533db7f2ee5f2cf362e0a229b3ba87e"]
      - values: {"a":"3","b":"2","c":"1{,}25"}
        answers: ["sha256:5f5bf6c9455434f74729e80e8d0cab5dc366538b4086b0d392d8aa6c94a87229","sha256:429e49d0cdeede937c6873a8776a5b299ccd979bbc1f76b27ebb147063266f68","sha256:4cc8e505f187e27638a0bd6496fa197cd398ef12fae5fb1c41bd9cd19f556649"]
      - values: {"a":"0{,}6","b":"0{,}4","c":"0{,}5"}
        answers: ["sha256:e539d70aab3cf11bdc830d032c852571702c5d406e6951d7278c7a5afe2507a0","sha256:6f0d9396c2b370a7a974ca24e8f8e767becd3369e13d01348e49bc82e8a182da","sha256:94ed76f6edf6a796381fcb51464498d11a88437a831e63ec21271c560f801ebe"]
      - values: {"a":"10","b":"4","c":"1{,}8"}
        answers: ["sha256:03c72e5bf0ec6fa4a0b794bd33257f20f269b0557b916ed8cdf71609632b117b","sha256:47ca5e350f7d9028318f2d5c64cc52b62b9d545fd37686e8e6df386e3f30e913","sha256:538e1cac4bea3008a1e83cc604ceae836c44c0ed8eb91702a47ad099f8465c9c"]
      - values: {"a":"1{,}2","b":"0{,}75","c":"0{,}6"}
        answers: ["sha256:71298316e01f1ec5655fa531d2e3e13cbe26827ba2163d38d91c1ec6e9608475","sha256:778b0a9fed9a6309d5ff6d228234934d8c8b18ce084eb038522ac28b3a7c80ab","sha256:b78d42b310448300972bc66e298f978e8b1245becbb71929c4a813c201a83af8"]
      - values: {"a":"25","b":"12","c":"2"}
        answers: ["sha256:098db32857d2fa1e3380a30f9eb413e08eb0c15747789a9a0a4254106abf37a2","sha256:09513f72eb2d35f42eee2d6bba1f02ef30cd1d3ff15188e6daaca8fa1f66254b","sha256:a4c55a1dee5e94e6ad5945134c0829953affba76bc5cf403f4fd286f6577e8e0"]
  - id: kilos-de-agua
    tier: 2
    type: numero
    sig: 12
    prompt: |
      Una pecera mide ${{a}}$ cm por ${{b}}$ cm de base y ${{c}}$ cm de altura. Llena de agua, ¿cuántos kilogramos de agua contiene?
      ($1$ litro de agua tiene una masa de $1$ kg.)
    variants:
      - values: {"a":"50","b":"30","c":"40"}
        answers: ["sha256:2ee2ac02edba564912f5642299fbfd2fc36a5c6c511fdadcfee1032a927f3bf1","sha256:4675b3252f437b2eeb0319d4e5ec3023ff054a3b2d76fd42b9d509c707e8b639","sha256:0b19c06429319f75626a5d350ef3023969895e325fcf612146713c8336c99215"]
      - values: {"a":"80","b":"35","c":"45"}
        answers: ["sha256:c9f043d8fa3a8db8e03b8220bd27390c2358974c21325bc1b186329516c1ff57","sha256:eaa07ba0c72b1e9b35e66a95b5721d2445d892cc17d96a3deb4e8287cfcb9cc8","sha256:0b85398328f8dc030c2de4427f50c69d08cad1cf2aa590f2d5fbcdf64514e0e4"]
      - values: {"a":"60","b":"25","c":"30"}
        answers: ["sha256:0d69574d7e20d6630e612e88ce95e18447b2417fa955278a707b7bfc72273be0","sha256:7a67abbae20f448f574ff9bbdc6078922223fd9c5ecf7a71f7fefd6866d24e87","sha256:a01caaf4ffb1e6a2e74cfabc807069602722def1af11aed3828a9f9154082a7c"]
      - values: {"a":"100","b":"40","c":"50"}
        answers: ["sha256:81c5603ccf0f14de7a782122e4eff8cb4148a9d5bdc30695097e2441aeec37ab","sha256:4436a70145bc82d0ff92b09440df8201b0826513f15766ec15b69291fcb948dd","sha256:07bf6837edfc245a6789ac5a9cc602eec5c1c071a8eecab2d9d515367420940c"]
      - values: {"a":"45","b":"20","c":"25"}
        answers: ["sha256:5c383c4a6d61b56c69d9c0360bf37cb71dbd92ff5a29f425a027b9c2304d7a9e","sha256:544c35f0ac4eccebb6177a6bc9c7478900683b6c586fb742681d57594e61315d","sha256:b06c6fa7349975eabd8902bf023c5662868a060a51c10c234daafe01dea24b41"]
      - values: {"a":"120","b":"50","c":"60"}
        answers: ["sha256:73d563abb4f119616db1a4fccabdedb71876c9c2a926f226f0f694b7c4d940ba","sha256:33cbd46043f828220213f9a365619a704490bf7f903b7460b93c384bfba4bced","sha256:1f836a8e4380db32ff6a003d9d3d51ba8a60802f600d26385dd420bac6f1a4a4"]
  - id: horas-decimales
    tier: 2
    prompt: |
      Expresa ${{h}}$ horas en horas, minutos y segundos. Respuesta: `h;min;s`.
    variants:
      - values: {"h":"2{,}4"}
        answers: ["sha256:77e969326f3690e29bb80df1f8c534698cf2deeabce37169f60f1c1d88b0c458","sha256:51f7d46f8051ce1112f60948cecbd95f9c1e67221466abcf87356cef75a59bfa"]
      - values: {"h":"1{,}125"}
        answers: ["sha256:3aaa585b962decd28889eb03e54157953fbe1debe9ee5019250f3af599095ffd","sha256:6ecc7b019c85cee92b61b2c8d1fcab2151b5ce00b037157791290e12ea6b7859"]
      - values: {"h":"3{,}65"}
        answers: ["sha256:a5a0fb1ab1578e41533c72df16444a233eeebd73dd8aacd3a5ab39fca3b26595","sha256:c2e1ffec76419140c91ef90c81a7209ab22492cfa6091c9ea61e17c4521efb70"]
      - values: {"h":"0{,}8"}
        answers: ["sha256:42339d207542b624d577b40faaf161943112f9433d17198086105f66f848a421","sha256:dd05a0d7d213f8fbfa2c729eb6266aef8faa77bebddc1aa0194da9b3281cecf7"]
      - values: {"h":"5{,}0125"}
        answers: ["sha256:b117aeb223fc10edb7cc8aa7192f59e43c703b43759d73202402f7bb1beaacdb","sha256:83bdf3277332a1f71c9a0dc2bb916f31679e440c1394bdd41b004e71dfe960de"]
      - values: {"h":"1{,}75"}
        answers: ["sha256:97ae01c5a902d4c6ae35acc8dc9420df8b9e943f7e6d7529e7726a7391dffe34","sha256:90beb6bc10b969350506107b8e6bef3ef282b9751ca4ba721fd62f753b5cce0d"]
  - id: sumar-tiempos
    tier: 1
    prompt: |
      Suma ${{A}}$ y ${{B}}$. Respuesta: `h;min;s` (con minutos y segundos menores que $60$).
    variants:
      - values: {"A":"1\\ \\mathrm h\\ 45\\ \\mathrm{min}\\ 30\\ \\mathrm s","B":"2\\ \\mathrm h\\ 30\\ \\mathrm{min}\\ 45\\ \\mathrm s"}
        answers: ["sha256:597e4f89e00b303c758deffff5e5bdfa3baf2683bda923726896d2702ef68dce"]
      - values: {"A":"0\\ \\mathrm h\\ 50\\ \\mathrm{min}\\ 50\\ \\mathrm s","B":"0\\ \\mathrm h\\ 25\\ \\mathrm{min}\\ 25\\ \\mathrm s"}
        answers: ["sha256:a7600a7da85b2406bc6d90cdb3437b5cf4be65ce4762dce98eca342d89b7cd62"]
      - values: {"A":"3\\ \\mathrm h\\ 15\\ \\mathrm{min}\\ 0\\ \\mathrm s","B":"1\\ \\mathrm h\\ 59\\ \\mathrm{min}\\ 59\\ \\mathrm s"}
        answers: ["sha256:ef31ee8be974866f3e51de80549b99bc7594e217e8718417c38a04b785fccc84"]
      - values: {"A":"2\\ \\mathrm h\\ 0\\ \\mathrm{min}\\ 35\\ \\mathrm s","B":"4\\ \\mathrm h\\ 59\\ \\mathrm{min}\\ 30\\ \\mathrm s"}
        answers: ["sha256:29a5d757bd0f8616a7bdb639ba09de775a3a5163252a374e4c6a0db2e0725e81","sha256:30277efcc864d8cf6d4aa94011bc4afc7a050f4a969c27b6067de7853e208a89"]
      - values: {"A":"0\\ \\mathrm h\\ 0\\ \\mathrm{min}\\ 45\\ \\mathrm s","B":"0\\ \\mathrm h\\ 59\\ \\mathrm{min}\\ 20\\ \\mathrm s"}
        answers: ["sha256:b6655a3ed576a38f7a204bce32c2513b426cb6c3cfdebcbc965d544c237354bf","sha256:074d21bfd1b32325c2fe9d130645ebdff3ab3d3a39080799680690852d3f7b82"]
      - values: {"A":"5\\ \\mathrm h\\ 40\\ \\mathrm{min}\\ 10\\ \\mathrm s","B":"6\\ \\mathrm h\\ 25\\ \\mathrm{min}\\ 55\\ \\mathrm s"}
        answers: ["sha256:44d00ed9724f5c8fd344128c4ca0aa22cd5a50dd2b59c933b630abfe1a3091ff","sha256:2cf156197cf1f2383ff0828338a113a056dbe948fe624562a3f10be9bb103834"]
  - id: kmh-a-ms
    tier: 2
    type: numero
    sig: 12
    prompt: |
      Expresa ${{v}}$ km/h en m/s.
    variants:
      - values: {"v":"90"}
        answers: ["sha256:2a4249ec4b52f4c9b946d971c132cb6372bad7a7b925c143b4c3248f6cd829e7","sha256:4511d7fbc6b4cf9c724160fa4f3fedfa06b4a145cc405ab8d4e0f6d0013be3ca","sha256:fb949dca3ec7f3f6354a56127803a0f8e3ee8617c3b0c5d032bdac00857383d4"]
      - values: {"v":"54"}
        answers: ["sha256:8179b0ebf03d85178dc3bafd54078981ca6f173817a110ea71d820449e9246bd","sha256:267ec78ad1190c94af49375e25d03c7d834881950f836696f03ba494e3ebc0b3","sha256:375d7ca55ef5ae39d3790756f52f23c831f5c7839470e771427566cd6eb75c10"]
      - values: {"v":"108"}
        answers: ["sha256:8aa794f94ebcdcea321f243cc79e992e1ee7736d5d8c4b3e8ee79c830140fc9f","sha256:cf2023d3ffe16c1abebac038746ea1e7a8c1bb55f1e6a36fc86a7586f3bd5b38","sha256:99fa66c396abe384439ddd1d625865a30fff8360bda437820c294cdae905f418"]
      - values: {"v":"36"}
        answers: ["sha256:bebb2259c08a63c7c65aff0edb47b21659a177ee2fc17b69c3743c694a4a908d","sha256:1251b127b325e67f289a57e4f65d73a9cbbcec6c16c0eed74d73cd818cf21df2","sha256:156f3a07e2a4fbf2150dd4435b282206bc1aae4abb4d5889aff22da8faea2241"]
      - values: {"v":"18"}
        answers: ["sha256:af718a3e17eefd0ee26997fbaa52df1277101f0fb33bf9415678b49a3d1f89a9","sha256:65619025f341d4ca1720ef455e780cbfe862b8c94a530cfc80f6f4706400f947","sha256:3917af452f095415c23985cd3a4dccdc517086606aac0f5d3a02d046ff157a14"]
      - values: {"v":"144"}
        answers: ["sha256:44bfe5a3fe2bfdb2ce09f3e928e8a3d56b7d2f5adf8ea912e136566339ccb19f","sha256:da0e2960dd6c19669656fef257c1633cb6438c924d4380a4b0334d2bedb7ce3d","sha256:3ca777e6c77b027d26736912361a81db869f54c3e1e4dd7fb2740f9d9ac66b13"]
  - id: escala-del-mapa
    tier: 2
    type: numero
    sig: 12
    prompt: |
      En un mapa o plano de escala $1 : {{E}}$, dos puntos están a ${{cm}}$ cm. ¿A qué distancia real están, en km?
    variants:
      - values: {"cm":"3{,}5","E":"50\\,000"}
        answers: ["sha256:d6387031b62ad3940e1ad822f5b96365128ecd62a9859fbbbb00da7f9c391061","sha256:e3a60cba24a2a70fc7e897eb24741eda18293c287036d0917e1167b0fb143fb2","sha256:79997f637f560c29af1026afdef45ffa2371123df47d6b2c6d3206daebaaaa76"]
      - values: {"cm":"12","E":"200\\,000"}
        answers: ["sha256:83c7258b75c1ca131030153cb88c2fb052f21f187cc45c73f845425dcc8337d1","sha256:3dab21cf4d4c6adb66255d7b897a1273129683ec6ce8cc663fd5a01c88a431df","sha256:52a3316861466eefd62bd3314befb852a0a7634874e91b4ecc1921d461b25a6b"]
      - values: {"cm":"7{,}2","E":"25\\,000"}
        answers: ["sha256:b83c9645b9ac3851bd72975e5e41255b6a75eadd6baea063dbb06e8a0a2d4b13","sha256:0ee531b4036ef044b200e6e6e336fa31a69d10662fedf121fca6425df0eaf702","sha256:e08f25281511ee9b2f3dcaba1d3118c2118889269a873aeff8b67687dd6942e6"]
      - values: {"cm":"4","E":"1\\,000\\,000"}
        answers: ["sha256:06f5bf0f0ec517382ca4cc9da5caa7f4cfe2dec8cf48c7092f98051aa300a863","sha256:9044d22a067fe484f56d9e5e3dc7ffa6e29a90b29f0a45419fd3517803a682c3","sha256:06ca31cfffbd2107f35fea9fa644a7f22a28d69eeafc7ceb07fb1a9852183fb9"]
      - values: {"cm":"6{,}5","E":"500\\,000"}
        answers: ["sha256:184fef9fa3f0c8b6f963ac4954044111c2ccb658ba508d4ea4050c9f11c2d011","sha256:a23ed35ac246c892b4251469d1070ec864adcd5cde95883bd03087f496cd2da9","sha256:6912a4e7840b42fd642db318e825ad4bc8e5b6c1ca66f651c24de1ff409b09d8"]
      - values: {"cm":"2{,}8","E":"75\\,000"}
        answers: ["sha256:50e16c03ab744c9277d4b910543b3e2c4f5b452eea3beddb64a051e69481c256","sha256:9d45042458278d4d505f245f4369d616e94c4422355a9d55c8f69739c66a47b8","sha256:098f977a2386758031691b357dd7db6fc2cd01afa49aa74f6edfd5b9db8a3f2a"]
  - id: restar-tiempos
    tier: 2
    prompt: |
      Una película dura ${{A}}$ y ya has visto ${{B}}$. ¿Cuánto te queda? Respuesta:
      `h;min;s` (con minutos y segundos menores que $60$).
    variants:
      - values: {"A":"4\\ \\mathrm h\\ 20\\ \\mathrm{min}\\ 15\\ \\mathrm s","B":"1\\ \\mathrm h\\ 35\\ \\mathrm{min}\\ 40\\ \\mathrm s"}
        answers: ["sha256:cae4606211edbea4a8948f77345db0a84e1b719cb8324756a2ac40704fbd924f"]
      - values: {"A":"3\\ \\mathrm h\\ 0\\ \\mathrm{min}\\ 0\\ \\mathrm s","B":"1\\ \\mathrm h\\ 12\\ \\mathrm{min}\\ 45\\ \\mathrm s"}
        answers: ["sha256:ba90554c78a2978f65e75b7c437f34b296e733cca23d6b6b604aaf91641a429c"]
      - values: {"A":"6\\ \\mathrm h\\ 5\\ \\mathrm{min}\\ 20\\ \\mathrm s","B":"2\\ \\mathrm h\\ 50\\ \\mathrm{min}\\ 35\\ \\mathrm s"}
        answers: ["sha256:b8ef9da0afcbc356f05158dbb6413444ccdf51414272e999b0c010003583fa23"]
      - values: {"A":"2\\ \\mathrm h\\ 30\\ \\mathrm{min}\\ 0\\ \\mathrm s","B":"0\\ \\mathrm h\\ 45\\ \\mathrm{min}\\ 50\\ \\mathrm s"}
        answers: ["sha256:45166c918de784ce69a2a38516b8b423a2223e06d4031cd9062cd0b3f33f232b"]
      - values: {"A":"8\\ \\mathrm h\\ 0\\ \\mathrm{min}\\ 10\\ \\mathrm s","B":"3\\ \\mathrm h\\ 25\\ \\mathrm{min}\\ 30\\ \\mathrm s"}
        answers: ["sha256:6bcbf9491edfb024abc009885ae1450fc09291609dd4c807c5abbbb6530986c1"]
      - values: {"A":"1\\ \\mathrm h\\ 15\\ \\mathrm{min}\\ 5\\ \\mathrm s","B":"0\\ \\mathrm h\\ 59\\ \\mathrm{min}\\ 30\\ \\mathrm s"}
        answers: ["sha256:a9f3f328edc4657e4dda805c45673b233f828e5a5b8f7b928ec4b9313708f8ac"]
  - id: area-con-escala
    tier: 2
    type: numero
    sig: 12
    prompt: |
      En un plano de escala $1 : {{E}}$, una zona ocupa ${{A}}\ \mathrm{cm}^2$. ¿Cuál es su superficie real, en $\mathrm m^2$?
    variants:
      - values: {"A":"15","E":"200"}
        answers: ["sha256:0d299e8cd23a561ec8a4b704ed8945751613417fb5379418837096b8a03b1f8c","sha256:ac11a4dfe5e7a56901c318fe8211da6f4b8786fbfa9c5e1e0a738a4a90816d47","sha256:f9ea1a0e8e29830e76fec9ff1c29097af368f457a0ac9bcf331f218885433b9d"]
      - values: {"A":"20","E":"50"}
        answers: ["sha256:a0e4c1d288fcbf4f947ddf923afc8249f04f4642f83f2d4fc33bcf21504d91cb","sha256:bb1fd99610f7f10445da7aec095c925910db9009f377d39ad0425ad86f69d831","sha256:f2c316553a5508605ca959ad8a0d5527e267a330623736d59d8a446e4ac96590"]
      - values: {"A":"8","E":"250"}
        answers: ["sha256:acd4366164afc4d291d1c4f341e6dfd7e38b7fa53856d6898ace1dbca6c357fc","sha256:26a71974c3d115a84906b7b3529b6d685264be7a89a85f8ef3e34c8a7edc2b67","sha256:f5a166979995505452de65ec05f6f8f478e7c9c80bbf914cfd72be081d183f2f"]
      - values: {"A":"3","E":"1\\,000"}
        answers: ["sha256:633143129e96d47d94955577e8a670d00d602a87cadfc6008a5854d18956ca9a","sha256:5f9946a2d7013032a0c30ffe83d1ab9823e3e4f3b3ff426cbfb895cc2f9e7e49","sha256:774419ac16371fe21ae9c1a25da1b160ff393c3b9261886d9e6e7df6b82c3af2"]
      - values: {"A":"7","E":"300"}
        answers: ["sha256:766119d5643bcc7581d030fb6b00496fe503f715b2f2c0898907297d304fcd0c","sha256:20968129b10e1a1d96b792312fae25fe665b6fa3a7fc273bbf502fb1347acaf3","sha256:c2c2dfea8368b623065dfd6c248396f9b30a9f0e1aca98a4b8e98b5390cf6c1c"]
      - values: {"A":"45","E":"20"}
        answers: ["sha256:1be1c1d7ce54ad0b02c91f00b2c91fa69e0757e7c4b065c18a823d56145e096d","sha256:22cc261cf04705b882df775065132f933e498f3f9e5bc93cd4d3c8606cb8a646","sha256:35b4771567e123c9ca10cf8ccfcea5e6569dff0f80d5e61c0528b2d1f5fb4d05"]
  - id: angulos-sexagesimales
    tier: 2
    prompt: |
      Expresa el ángulo ${{g}}°$ en grados, minutos y segundos. Respuesta: `grados;minutos;segundos`.
    variants:
      - values: {"g":"27{,}35"}
        answers: ["sha256:667dc88c13571f1bf9219eebec5932cabb45094cc4526da16c8f5bafc162b417","sha256:33bc6473c55c6e8fabb3538bd9b1fd0775c00007870d6ec509687517130cf514"]
      - values: {"g":"48{,}125"}
        answers: ["sha256:cc9cf8244c182bfa1a1d8fcb034418c833243871714fc097b5b3263af280ebef","sha256:2b863f191bd1e170f9673993692d53139cb20987ea21c196a244a6bfb3314163"]
      - values: {"g":"12{,}6"}
        answers: ["sha256:caf46d4d181817434c0f61a362753f26152d0ac846df5569190f7c194da4c72c","sha256:6f8e079a49518f6b682e594e2860ff96904ba983b9676ee2a1d0f6c0b85c486a"]
      - values: {"g":"65{,}0875"}
        answers: ["sha256:77a303adea90470ded753396988c2e13b87f2651f0147df9c5d6364a9bb477f3","sha256:4348bcc3baa02fd3003bd021f9f5c691aa1044750821e52ae34d23f8e93c4624"]
      - values: {"g":"103{,}45"}
        answers: ["sha256:ce95f0f7783e16a3e6821e47032de4d1687638fa156da44c54b1b0c2235a315f","sha256:4a0eef4a29412508902b83d6d985e984ce2555c4ec212f39edb6be20c305e8f0"]
      - values: {"g":"5{,}2"}
        answers: ["sha256:076f9f3fdf1826ebdcb62bff6b3e605cb1445ca52e3abf7c717a85cc9176e974","sha256:183a343e2f2b28e570dfa5f3a8556c10de9592ccae35433c667f6f7172ae0c81"]
  - id: forma-compleja
    tier: 1
    type: numero
    sig: 12
    prompt: |
      Pasa a metros la medida en forma compleja ${{M}}$.
    variants:
      - values: {"M":"2\\ \\mathrm{km}\\ 4\\ \\mathrm{hm}\\ 35\\ \\mathrm{m}"}
        answers: ["sha256:8477c11dd279430cc6ff3ce21ae6d0e652a59708b4c8e5dce08dbed6701ec4c7","sha256:262d7497a8e3b8d372ab9b0fffaf4d0cbc7da0bcf77be22860bad295a3c728db","sha256:93bab5a70919759db3dffecc503a7937fbea4d2096a5b40a188c8227b7d03a25"]
      - values: {"M":"5\\ \\mathrm{hm}\\ 8\\ \\mathrm{dam}\\ 6\\ \\mathrm{m}"}
        answers: ["sha256:a3098873d8bbb64e60096840e01627f746476d432f4dd0a4671f27d2cee6b2ea","sha256:2bbfba0d4676f06de3142e1d392bdb03415155a2121dd3d6f3451edc1212043b","sha256:f6f912494526f0f2c1855145fcf94d1b4403811cd4719a493e87a23eb088f5df"]
      - values: {"M":"3\\ \\mathrm{km}\\ 9\\ \\mathrm{dam}"}
        answers: ["sha256:69113c169cc4421464234b130241f72e8169a1bc4938d830b81b3caa245a6681","sha256:aa44934241f80e88cc348953ce297240ede575ac366cb6538e7de6d77f59d7fc","sha256:1ebbe244fb26bfdccef661e9e04f8ac24826cbcf3b44ea002b9d68c16a62538d"]
      - values: {"M":"1\\ \\mathrm{km}\\ 2\\ \\mathrm{hm}\\ 7\\ \\mathrm{dam}\\ 4\\ \\mathrm{m}"}
        answers: ["sha256:88645711bc99dab009442c40439f0b42542c2af95b43267f0e4fdf6dc931f04e","sha256:d4692e1cc1f200d7f996c9371e431e17b55ffc5a0e9bebd3100c598cd877ce94","sha256:fd4f273ede46eaaf6d964538e8154c2618199304d0ccdce4c1286a95796ce9f8"]
      - values: {"M":"7\\ \\mathrm{hm}\\ 4\\ \\mathrm{m}"}
        answers: ["sha256:5f2d0b7fdfc203a166e92df79c12c7b5ac6ef7cd50a730e696a2ac1550bc3b16","sha256:4938b4a725b30c55c665c9af7d08d269c3283a614c43e1aad93673b36e4462de","sha256:973c411d300f3f1b534a54920d8778a40d07af2d90793f6486640352bfc42ab7"]
      - values: {"M":"4\\ \\mathrm{km}\\ 6\\ \\mathrm{hm}\\ 7\\ \\mathrm{dam}"}
        answers: ["sha256:7f6f26e84c2baaa9318c3a1c81ce03779b06e0ec53108b5235e3bc3de80667ff","sha256:ab50b8ceca70e07e8aeb1f39b742a59264deda966cc58902370bd223e2bdfdd0","sha256:b14fbad28c17bde38737c9533d48c1cec6da9d885c4ec5de66c29673f984abbe"]
  - id: multiplicar-tiempos
    tier: 2
    prompt: |
      Una tarea dura ${{A}}$ y se repite ${{k}}$ veces seguidas. ¿Cuánto dura en total? Respuesta: `h;min;s` (con minutos y segundos
      menores que $60$).
    variants:
      - values: {"k":4,"A":"0\\ \\mathrm h\\ 35\\ \\mathrm{min}\\ 20\\ \\mathrm s"}
        answers: ["sha256:0f0b44f288799423945c983852f0b3a5214905e82b3993270e37d38ad9f10eef"]
      - values: {"k":3,"A":"2\\ \\mathrm h\\ 40\\ \\mathrm{min}\\ 45\\ \\mathrm s"}
        answers: ["sha256:35778f6dadd44cd258220ea6698922e3311e34a88963c81831877bdccf77250f","sha256:ca9559d4470dc001b74e9362d43960e24c2bbfe148de5c14c948a4b1b4c5eca8"]
      - values: {"k":5,"A":"1\\ \\mathrm h\\ 12\\ \\mathrm{min}\\ 36\\ \\mathrm s"}
        answers: ["sha256:f59c329e032ae4529a7747ec0bbe58b9c0c14239395f92fdcf09fc354101a855","sha256:437a99366dfd62b660cebe32e652195c920a92cdb726ba661eddb9137006dbca"]
      - values: {"k":6,"A":"0\\ \\mathrm h\\ 45\\ \\mathrm{min}\\ 15\\ \\mathrm s"}
        answers: ["sha256:dc4222921b7cfaba3344b669811e3fe4c4bd71249153b6b4b61463825dc115eb"]
      - values: {"k":2,"A":"3\\ \\mathrm h\\ 50\\ \\mathrm{min}\\ 40\\ \\mathrm s"}
        answers: ["sha256:e9af7eb84a6075d4934a985a3f56a73174a3239dcb38620057bd951b49a9253a"]
      - values: {"k":7,"A":"0\\ \\mathrm h\\ 8\\ \\mathrm{min}\\ 35\\ \\mathrm s"}
        answers: ["sha256:b6655a3ed576a38f7a204bce32c2513b426cb6c3cfdebcbc965d544c237354bf","sha256:074d21bfd1b32325c2fe9d130645ebdff3ab3d3a39080799680690852d3f7b82"]
  - id: prefijos-si
    tier: 2
    type: numero
    sig: 12
    prompt: |
      Expresa ${{x}}\ {{de}}$ en ${{a}}$ (usa la tabla de prefijos).
    variants:
      - values: {"x":"350","de":"\\mathrm{\\mu m}","a":"\\mathrm{mm}"}
        answers: ["sha256:ed8cff54f963897ef30ed3418c1bf0c96cf8c62a385e76ce925fbd9c0f3f6402","sha256:c1fe22dc2d1b0bc15d60951c7201e52c66f57b2995368f0e76727e661bb6b9c9","sha256:87ef07915f7bee578bf1df60ebc32ef078c9531d2501ce7a9c9e42035a1a5010"]
      - values: {"x":"2{,}4","de":"\\mathrm{GW}","a":"\\mathrm{MW}"}
        answers: ["sha256:98f8512f5706b7255713ddefe778bae257ec6aba9698a44bfc3ec0b5f4bcc86e","sha256:b59036a338064309e5b52c54e1ec8b40204c30218d20c7f6980f0db219fea844","sha256:950878537d1bcb4d758727fdf15e4ba8979c8f746d2735917ce0f24b2f3f2983"]
      - values: {"x":"0{,}8","de":"\\mathrm{MHz}","a":"\\mathrm{kHz}"}
        answers: ["sha256:aea5ac4b1222d07a4ae64a636d72c93efb44ebd6cd11eb3ac8821e4a79376fb7","sha256:8d708b294a22b8e048b6dfb6d2fe0359ac4ba3b911f7aa2a6e14458178711131","sha256:11169c54e134c98ac78c77dda089fd62222b8f8a63617b0a899a38e6a92ed877"]
      - values: {"x":"45\\,000","de":"\\mathrm{ns}","a":"\\mathrm{ms}"}
        answers: ["sha256:461bea6572fc3ef39100477f471bf4453d82a219969a59ffc951c37cce0454a6","sha256:035c142e0bce0817c5fe176050d4c6e92c61cd8377518f48c38733590e5806c7","sha256:988b3ad7a2c10af3a638c097cfefa0aaa349858ecd28b5038604bd3dc4703eeb"]
      - values: {"x":"3{,}6","de":"\\mathrm{MJ}","a":"\\mathrm{kJ}"}
        answers: ["sha256:123d1f31486f8227d0ba1307480b4b10fe7288cfa9bb97502658a58362b71da3","sha256:0a88d2537859a38f5005252605b32ee499eaab50f1866b71dd14d60d9c454b2e","sha256:84aaa54a39c4b7ed5a11bdde66cb6effd06dc77405f96dbe9cade55af10b4d62"]
      - values: {"x":"7","de":"\\mathrm{nm}","a":"\\mathrm{\\mu m}"}
        answers: ["sha256:16a421bfce9651b2bde5c81f5c7922321f6feb615d73c559c0b89a6189f8f799","sha256:2fa1f1316b8bcd678aab2d2a33d1a83770498034ed6d6cc1866673ef7d97af56","sha256:f1a34c1fb5f839c6e01c6b28413c8f706d09d76fc3922c7a21f063d28ddd9e83"]
  - id: por-que-cien
    tier: 2
    type: desarrollo
    prompt: |
      **Desarrollo.** (a) Demuestra, sin usar la tabla de equivalencias, que $1\ \mathrm{km}^2 = 100\ \mathrm{ha}$ (recuerda: $1$ ha es un cuadrado de
      $100$ m de lado). (b) Una maqueta de un edificio está hecha a escala $1 : 50$. ¿Cuántas veces más pintura hace falta para pintar el edificio
      real que la maqueta? ¿Y cuántas veces más hormigón que el material de la maqueta, si las dos fueran macizas? Justifica los dos números.
    sealed: "gz64:H4sIAAAAAAACCo2TvW7bMBSFX+VA4JAIgiE78GIgU5stQJd2qhrgmrqxWVOkwh8DduCHyQN0abaO9YsVpKLYSTt0Iynq3O+ee/hYeKtjUNYUi6IsL+iyLPHFYNP9/gn2iAYyUuuotWgZYto0VV3XAl3aamrtBB+opbyEZ7Rqq1oGm9e7WGBa17jGtBYIjjrrB6ksU4H88QceIoP1qZbnxvTkwotSjaaRrQ2YDkK1eL16LjYyVZCJKZoXaIE1TXAbeWUzFpqmo7B23eOmO9zNBsnz4zUdxCIB3ZMM1iV9ATbBJX3fGG3NSoXYsgf15FgyyjIawpb36K1Dqzo2Xh2fTVlW6fe7mZg0pjFlebFMHn+2LfkkhjMtx6TZw1sDMa8Ftix5uJQbQ0cPkQPhQmxwjXktLie4JfTKhOgIMi4dw8ee3b2Siqtsa1BsGNmoAcoa9ovsUGOCs/tsUuqiTQPsog6q10pSbiRzELQFGbm22L0/1cFWaZ9tnDVNNa9fybvjkx/pJrjR6CiwU5QWUu0trIw9YWt17NhUCYffYSblqzSg2XyM3kl7ghuDFRt2pCtIa+Bof3w22a6TrWIjquziyRqPLZmhlc3dTGAHbX0COf7q2LAfP12JSVEVLi6dksXi62MhnUot2GJRfHyJun55LWNQg+rY57S/yWiKx5plOD45JuwSrtRxN4Z3TalSH02wvljMDtWbWp+Wwxj/Mronlx7f6HKF79EHda8kmdbm+Ws66/vfafjfyu8GkWuzHueHHdhEI1UGcrzSNLhbnZw8Vfl2+APFgrF4fAQAAA=="
  - id: r-unidad-si-masa
    tier: 1
    type: opcion
    review: true
    prompt: |
      ¿Cuál es la unidad de **masa** del Sistema Internacional?
    options:
      - |
        El gramo
      - |
        La tonelada
      - |
        El kilogramo
      - |
        El litro
    answers: ["sha256:e7c0a626f5d02ee617a4bbfd3fe75195b561230f0256ff353400d4e13797d376"]
  - id: r-litro-dm3
    tier: 1
    type: opcion
    review: true
    prompt: |
      ¿A qué volumen equivale un litro?
    options:
      - |
        $1\ \mathrm{dm}^3$
      - |
        $1\ \mathrm{m}^3$
      - |
        $1\ \mathrm{cm}^3$
      - |
        $10\ \mathrm{cm}^3$
    answers: ["sha256:cc69419df371e0650abdf1d9f2bbacdfae7a4c285f0f881423ad962e76e9fef3"]
  - id: r-ml-cm3
    tier: 1
    type: numero
    review: true
    sig: 6
    prompt: |
      ¿Cuántos cm³ ocupan $250$ mL de agua?
    answers: ["sha256:2b8e8c0a62c83d42c57d730b08f8bc12af29583587f26a07788972a5cd423c92","sha256:3818e46c098b4c4048bfa96233cfe5f3593c7615d928a565fd69622a9abcdbb3","sha256:aef511ad0d61d6d4fa1c9e7201f05d7a18f5936f4644150b7db84c775e5cf5c3"]
  - id: r-escalon-superficie
    tier: 2
    type: numero
    review: true
    sig: 6
    prompt: |
      ¿Por cuánto se multiplica al pasar de m² a cm²?
    answers: ["sha256:8de2eb23678941c97c3a7bd0cd33ae447466614997e2fad419d0e7eeb6a02584","sha256:522b1b218497397c5c448c9c584b4666f8f8578e37912fcd83fc76538703c348","sha256:33d73b434e1e657bc74d625932aa253fce7bc4ecc1ed250e8f2336f3c3306adf"]
  - id: r-minutos-decimales
    tier: 2
    type: numero
    review: true
    sig: 6
    prompt: |
      ¿Cuántos minutos son $0{,}\overline{3}$ horas (un tercio de hora)?
    answers: ["sha256:2b06b69671eb7328eb6a44599ca0028101bfb353ece3cbdc2b2e3f3414647969","sha256:f87de33318215039204edf29e9bca48eb9e9448a0c7cef3c8c70a0275e287092","sha256:a7cc3f4ac353dfd46d517cabce74459f47f901ac898949453368dec78aba5e1b"]
  - id: r-km-m
    tier: 1
    type: numero
    review: true
    sig: 6
    prompt: |
      ¿Cuántos metros son $1{,}25$ km?
    answers: ["sha256:c5debb87eda15e6d1f18e47c3d2cafbecf7e6e0b6f11112f15e355de4270f2b8","sha256:69bf984dbd7ca8f6d2fe8fa169eadfbaef36c94c92c25953b1f98c6a1d42b872","sha256:47bacebfd753eae5599fbd6aa8e453cc7209c55b18c7da6bbfe447cfa1e500cf"]
  - id: r-tonelada
    tier: 1
    type: numero
    review: true
    sig: 6
    prompt: |
      ¿Cuántos kilogramos son $3{,}5$ toneladas?
    answers: ["sha256:dd3242a8aa8a34dac43e276e6900ec0c875bf615fee394d3fba44ca78e37be3b","sha256:2e76e3d63acac7627e19450fc71ff8a1efc9f2f6a8f03ebe95a08ba8ddaa109e","sha256:55a7dacc130d324c47dcd58b4bcbb371f39025a1313e05d27629b3fd34ca74c0"]
---

# Sistemas de medida: magnitudes, Sistema Internacional, cambios de unidad, superficie, volumen, capacidad, masa y tiempo

Medir es comparar con una unidad: «esta mesa mide $1{,}2$ metros» quiere decir que el metro cabe $1{,}2$ veces en ella. Para que
las medidas sirvan entre personas y países hacen falta unidades comunes; el **Sistema Internacional** las fija, y el **sistema
métrico** las organiza de diez en diez, lo que hace que cambiar de unidad sea correr la coma. Este tema enseña a pasar de unas
unidades a otras sin errores, también en superficies y volúmenes (donde la mayoría se equivoca, y aquí se demuestra por qué), y a
trabajar con el tiempo y los ángulos, que se cuentan de sesenta en sesenta.

## Objetivos

Al terminar sabrás:

1. Distinguir magnitudes y unidades y conocer las unidades básicas del Sistema Internacional y sus prefijos.
2. Cambiar de unidad en longitud, capacidad y masa, y pasar de forma compleja a incompleja.
3. Cambiar de unidad en superficie y volumen, **demostrando** por qué los escalones valen $100$ y $1\,000$.
4. Relacionar volumen, capacidad y masa del agua ($1\ \mathrm{dm}^3 = 1$ L, con una masa de $1$ kg).
5. Sumar, restar, multiplicar y dividir tiempos y ángulos en el sistema sexagesimal, y pasar velocidades de km/h a m/s.
6. Usar escalas de mapas y planos, también para calcular superficies.

## Qué debes dominar antes

[[mat-decimales]] (correr la coma al multiplicar por $10$, $100$, $1\,000$…) y [[mat-potencias-raices]] (potencias de $10$, también con
exponente negativo: $10^{-3} = 0{,}001$).

> [!question] Test de entrada
> 1. ¿Cuánto es $3{,}45 \cdot 100$?
> 2. ¿Y $72 : 1\,000$?
> 3. ¿Cuántos minutos hay en $2$ horas y media?
>
> Respuestas: $345$; $0{,}072$; $150$.

## 1. Para qué sirve

- **En casa y en la tienda**: recetas en gramos y mililitros, pintura por metros cuadrados, agua por metros cúbicos en la factura,
  la gasolina en litros.
- **En ciencias**: toda medida física lleva unidad, y un resultado con la unidad equivocada está mal aunque el número sea correcto
  ([[fis-magnitudes-medida]]).
- **Errores famosos**: la sonda Mars Climate Orbiter se perdió en 1999 porque un programa daba los impulsos de los
  propulsores en unidades inglesas y el que los usaba los leía como si estuvieran en unidades del SI: cada valor quedaba unas $4{,}45$ veces
  más pequeño de lo real.

## 2. Magnitudes y el Sistema Internacional

> [!practico]
> Se puede medir lo que se puede comparar con una cantidad fija: la longitud (con una regla), la masa (con una báscula), el
> tiempo (con un reloj). La belleza o la simpatía no son magnitudes: no hay una «unidad de simpatía». Antes cada región tenía
> sus varas, palmos y arrobas; el sistema métrico se inventó en Francia a finales del siglo XVIII para que todo el mundo midiera igual.

Una **magnitud** es una propiedad que se puede medir (longitud, masa, tiempo, temperatura…); una **unidad** es la cantidad de
referencia con la que se compara (metro, kilogramo, segundo…). Una **medida** es un número y una unidad: $1{,}2$ m.

El **Sistema Internacional de Unidades** (SI) tiene siete unidades básicas: el **metro** (m, longitud), el **kilogramo** (kg, masa), el
**segundo** (s, tiempo), el **amperio** (A, intensidad de corriente eléctrica), el **kelvin** (K, temperatura termodinámica), el **mol**
(mol, cantidad de sustancia) y la **candela** (cd, intensidad luminosa). Las demás se derivan de ellas: el m² de superficie, el m/s de
velocidad… Desde 2019 todas se definen fijando el valor exacto de siete **constantes definitorias** (seis son constantes de la
naturaleza, como la velocidad de la luz; la séptima es un valor fijado para la candela): por ejemplo, el metro es la
distancia que recorre la luz en el vacío en $\frac{1}{299\,792\,458}$ de segundo, y el segundo es la duración de $9\,192\,631\,770$ oscilaciones de una
radiación del átomo de cesio-133. Así, cualquier laboratorio del mundo puede reproducirlas sin depender de un objeto guardado en un museo.
(La temperatura de la vida diaria se da en grados Celsius: una temperatura en kelvin es la de grados Celsius más $273{,}15$.)

**Prefijos.** Los múltiplos y submúltiplos se forman con prefijos que indican potencias de $10$:

| prefijo | símbolo | factor | | prefijo | símbolo | factor |
| --- | --- | --- | --- | --- | --- | --- |
| giga | G | $10^9$ | | deci | d | $10^{-1}$ |
| mega | M | $10^6$ | | centi | c | $10^{-2}$ |
| kilo | k | $10^3$ | | mili | m | $10^{-3}$ |
| hecto | h | $10^2$ | | micro | µ | $10^{-6}$ |
| deca | da | $10$ | | nano | n | $10^{-9}$ |

Así, $1$ km $= 10^3$ m $= 1\,000$ m y $1$ mm $= 10^{-3}$ m $= 0{,}001$ m. Para pasar de un prefijo a otro se miran los exponentes: de µs
($10^{-6}$) a ms ($10^{-3}$) hay $3$ posiciones, y como el ms es la unidad mayor, el número se hace $1\,000$ veces más pequeño: $5$ µs $= 0{,}005$ ms.
Al revés, $2$ GHz $= 2\,000$ MHz (de $10^9$ a $10^6$, tres posiciones hacia la unidad menor: $\times 1\,000$).

## 3. Longitud, capacidad y masa: escalones de $10$

> [!practico]
> Imagina una escalera: arriba los kilómetros y abajo los milímetros. Cada escalón hacia abajo multiplica por $10$ (hay diez
> metros en un decámetro, diez decímetros en un metro…) y cada escalón hacia arriba divide por $10$. Cambiar de unidad es
> contar escalones y correr la coma ese número de lugares.

$$
\mathrm{km} \xrightarrow{\times10} \mathrm{hm} \xrightarrow{\times10} \mathrm{dam} \xrightarrow{\times10} \mathrm m \xrightarrow{\times10} \mathrm{dm} \xrightarrow{\times10} \mathrm{cm} \xrightarrow{\times10} \mathrm{mm}
$$

*Ejemplos:* $3{,}5$ km $= 3\,500$ m (tres escalones abajo: $\times 1\,000$); $365$ mm $= 0{,}365$ m (tres escalones arriba: $: 1\,000$).
La **capacidad** (kL, hL, daL, **L**, dL, cL, mL) y la **masa** (kg, hg, dag, **g**, dg, cg, mg) siguen la misma escalera:
$750$ mL $= 0{,}75$ L; $2{,}35$ kg $= 2\,350$ g. Además, la **tonelada** es $1\,000$ kg: $2{,}5$ t $= 2\,500$ kg.

**Forma compleja e incompleja.** Una medida con varias unidades, como $3$ km $6$ hm $25$ m, está en **forma compleja**; pasarla a una sola
unidad es escribirla en **forma incompleja**: $3$ km $= 3\,000$ m, $6$ hm $= 600$ m, así que $3$ km $6$ hm $25$ m $= 3\,625$ m $= 3{,}625$ km. Al revés,
$3{,}625$ km se lee cifra a cifra en la escalera: $3$ km, $6$ hm, $2$ dam, $5$ m.

## 4. Superficie: escalones de $100$

> [!practico]
> Un metro cuadrado es un cuadrado de $1$ m de lado. Como $1$ m son $10$ dm, ese cuadrado se puede llenar con $10$ filas de $10$
> cuadraditos de $1$ dm²: $100$ dm². Al medir superficies, el factor de longitud se aplica dos veces (largo y ancho), y por eso
> cada escalón vale $100$.

$$
\mathrm{km}^2 \xrightarrow{\times100} \mathrm{hm}^2 \xrightarrow{\times100} \mathrm{dam}^2 \xrightarrow{\times100} \mathrm m^2 \xrightarrow{\times100} \mathrm{dm}^2 \xrightarrow{\times100} \mathrm{cm}^2 \xrightarrow{\times100} \mathrm{mm}^2
$$

En la práctica, cada escalón corre la coma **dos** lugares: $2{,}4\ \mathrm m^2 = 24\,000\ \mathrm{cm}^2$ (dos escalones, $\times 10\,000$);
$0{,}35\ \mathrm{km}^2 = 350\,000\ \mathrm m^2$ (tres escalones, $\times 1\,000\,000$).

**Unidades agrarias.** Para terrenos se usan la **hectárea** ($1$ ha $= 1\ \mathrm{hm}^2 = 10\,000\ \mathrm m^2$), el **área** ($1$ a $= 1\ \mathrm{dam}^2 = 100\ \mathrm m^2$)
y la **centiárea** ($1$ ca $= 1\ \mathrm m^2$). Para hacerse una idea: un campo de fútbol de $105 \times 68$ m tiene $7\,140\ \mathrm m^2$, así que una
hectárea es aproximadamente $1{,}4$ campos ($10\,000 : 7\,140 \approx 1{,}40$).

## 5. Volumen: escalones de $1\,000$, y su relación con la capacidad

> [!practico]
> Un metro cúbico es un cubo de $1$ m de arista. Si lo llenas de cubitos de $1$ dm de lado, caben $10$ a lo largo, $10$ a lo ancho
> y $10$ a lo alto: $1\,000$ cubitos. Cada uno de esos cubitos de $1$ dm³ es exactamente un litro, como un brik de leche.

$$
\mathrm{m}^3 \xrightarrow{\times1000} \mathrm{dm}^3 \xrightarrow{\times1000} \mathrm{cm}^3 \xrightarrow{\times1000} \mathrm{mm}^3
$$

Cada escalón corre la coma **tres** lugares. **Relación con la capacidad:** $1\ \mathrm{dm}^3 = 1$ L, luego $1\ \mathrm m^3 = 1\,000$ L y
$1\ \mathrm{cm}^3 = 1$ mL. *Ejemplo:* $0{,}045\ \mathrm m^3 = 45\ \mathrm{dm}^3 = 45$ L. Para el agua, además, $1$ L tiene una masa de casi exactamente $1$ kg
(a $4$ °C, $0{,}999\,97$ kg; para los cálculos se toma $1$ kg).

*Ejemplo resuelto 1.* Un acuario de $60$ cm $\times$ $30$ cm $\times$ $40$ cm tiene un volumen de $72\,000\ \mathrm{cm}^3 = 72\ \mathrm{dm}^3 = 72$ L, y
lleno de agua, unos $72$ kg de agua. *Atajo:* pasar las medidas a dm antes de multiplicar ($6 \cdot 3 \cdot 4 = 72$ dm³).

> [!formal] Con rigor: por qué el factor se eleva a la dimensión
> Si una unidad de longitud $u$ equivale a $k$ unidades $v$ ($u = k\,v$), un cuadrado de lado $u$ se divide en $k$ filas de $k$ cuadrados de lado
> $v$: su área es $u^2 = k^2 v^2$. Un cubo de arista $u$ se divide en $k$ capas de $k \cdot k$ cubitos: $u^3 = k^3 v^3$. Con $k = 10$ salen los factores $100$
> y $1\,000$; con $k = 100$ (de m a cm), $10^4$ y $10^6$. Para cualquier figura, no solo cuadrados y cubos, vale lo mismo; aquí solo lo justificamos
> (la demostración completa necesita la definición de área de un nivel posterior): el área y el volumen se aproximan tanto como se quiera
> sumando cuadraditos y cubitos cada vez más pequeños, y cada uno cambia por el factor $k^2$ o $k^3$. Es la misma razón por la que, en una semejanza de razón $k$, las
> áreas se multiplican por $k^2$ y los volúmenes por $k^3$ ([[mat-semejanza-tales]]). $\blacksquare$

## 6. El tiempo y los ángulos: el sistema sexagesimal

> [!practico]
> El reloj no es decimal: $60$ segundos hacen un minuto y $60$ minutos una hora (herencia de los babilonios, que contaban de $60$
> en $60$). Por eso $2{,}5$ horas no son $2$ horas y $50$ minutos, sino $2$ horas y $30$ minutos: el «$0{,}5$» es media hora.

$1$ h $= 60$ min $= 3\,600$ s. Los ángulos usan el mismo sistema: $1°$ (grado) $= 60'$ (minutos) y $1' = 60''$ (segundos).

**De decimal a sexagesimal.** Se multiplica la parte decimal por $60$ (minutos), y la parte decimal de los minutos otra vez por $60$
(segundos): $2{,}75$ h $= 2$ h y $0{,}75 \cdot 60 = 45$ min. Con ángulos: $35{,}42° = 35°$ y $0{,}42 \cdot 60 = 25{,}2'$, es decir, $25'$ y $0{,}2 \cdot 60 = 12''$:
$35{,}42° = 35°\,25'\,12''$.

**De sexagesimal a decimal.** Cada minuto es $\frac{1}{60}$ de hora y cada segundo $\frac{1}{3\,600}$:
$3$ h $12$ min $36$ s $= 3 + \frac{12}{60} + \frac{36}{3\,600} = 3 + 0{,}2 + 0{,}01 = 3{,}21$ h.

**Sumar y restar.** Se opera columna a columna (segundos con segundos, minutos con minutos). Al sumar, cada $60$ se lleva una unidad a
la columna siguiente: $1$ h $50$ min $+ 25$ min $= 1$ h $75$ min $= 2$ h $15$ min. Al restar, si arriba hay menos, se **pide prestada** una unidad
de la columna siguiente, que vale $60$ en esta:

| | h | min | s |
| --- | ---: | ---: | ---: |
| | $5$ | $10$ | $0$ |
| $-$ | $2$ | $45$ | $30$ |

Como $0 < 30$, se pasa $1$ min a $60$ s: $5$ h $9$ min $60$ s. Como $9 < 45$, se pasa $1$ h a $60$ min: $4$ h $69$ min $60$ s. Ahora,
$60 - 30 = 30$ s, $69 - 45 = 24$ min y $4 - 2 = 2$ h: **$2$ h $24$ min $30$ s**. Comprobación: $2$ h $24$ min $30$ s $+ 2$ h $45$ min $30$ s $= 4$ h $69$ min $60$ s
$= 5$ h $10$ min ✓.

**Multiplicar y dividir por un número.** Se multiplica cada columna y después se pasan los excesos de $60$:
$3 \cdot (1\ \mathrm h\ 25\ \mathrm{min}\ 50\ \mathrm s) = 3$ h $75$ min $150$ s $= 3$ h $77$ min $30$ s $= 4$ h $17$ min $30$ s. Para dividir, se empieza por la
unidad mayor y lo que sobra se pasa a la siguiente multiplicado por $60$: $(5\ \mathrm h\ 20\ \mathrm{min}) : 4$: $5 : 4 = 1$ h y sobra $1$ h $= 60$ min,
que con los $20$ son $80$ min; $80 : 4 = 20$ min. Resultado: $1$ h $20$ min.

**Velocidades.** Para pasar de km/h a m/s se multiplica por $\frac{1\,000}{3\,600} = \frac{5}{18}$ (o se divide entre $3{,}6$), porque $1$ km $= 1\,000$ m y
$1$ h $= 3\,600$ s: $72$ km/h $= 72 \cdot \frac{5}{18} = 20$ m/s.

## 7. Escalas

> [!practico]
> Un mapa es un dibujo «encogido»: en una escala $1 : 50\,000$, cada centímetro del mapa son $50\,000$ cm reales, es decir, $500$ m.
> Para saber una distancia real se mide en el mapa, se multiplica por el número de la escala y se pasa a la unidad cómoda.

En una escala $1 : E$, una longitud $d$ en el plano corresponde a $d \cdot E$ en la realidad (con la misma unidad). *Ejemplo:* $3$ cm en un
mapa $1 : 50\,000$ son $150\,000$ cm $= 1{,}5$ km.

**Superficies a escala.** Las superficies reales son las del plano multiplicadas por $E^2$, no por $E$: cada uno de los dos lados se multiplica
por $E$ (sección 5). *Ejemplo:* en un plano $1 : 100$, una habitación de $6\ \mathrm{cm}^2$ ocupa en realidad $6 \cdot 100^2 = 60\,000\ \mathrm{cm}^2 = 6\ \mathrm m^2$.
Comprobación con lados: si en el plano mide $2$ cm por $3$ cm, en la realidad mide $2$ m por $3$ m, $6\ \mathrm m^2$ ✓.

## 8. Errores típicos

- Usar escalones de $10$ en superficie o volumen ($1\ \mathrm m^2 \neq 100\ \mathrm{cm}^2$).
- Confundir capacidad y volumen sin pasar por $1\ \mathrm{dm}^3 = 1$ L.
- Leer $2{,}5$ h como $2$ h $50$ min.
- Al restar tiempos, pedir prestadas $10$ unidades en vez de $60$.
- Multiplicar una superficie del plano por $E$ en vez de por $E^2$.
- Mezclar unidades en una misma operación (sumar metros con centímetros sin convertir).
- Olvidar la unidad en la respuesta, o dar un número absurdo sin comprobarlo (una piscina de $3$ litros).

## 9. Resumen

- Magnitud y unidad; siete unidades básicas del SI, definidas con siete constantes definitorias; prefijos de giga a nano.
- Longitud, capacidad y masa: escalones de $10$; superficie: de $100$; volumen: de $1\,000$ (el factor se eleva a la dimensión).
- $1$ ha $= 10\,000\ \mathrm m^2$; $1\ \mathrm{dm}^3 = 1$ L; $1\ \mathrm{cm}^3 = 1$ mL; $1$ L de agua $\approx 1$ kg; $1$ t $= 1\,000$ kg.
- Tiempo y ángulos de $60$ en $60$: pasar a decimal y al revés, sumar llevando, restar pidiendo $60$; km/h $\times \frac{5}{18}$ = m/s.
- Escala $1 : E$: longitudes por $E$, áreas por $E^2$.

## Repaso: lo que debe quedarte dentro de un mes

1. La escalera de unidades y cuántos lugares se corre la coma en cada tipo de magnitud.
2. Por qué en superficie el escalón vale $100$.
3. La relación litro-decímetro cúbico-kilogramo de agua.
4. Cómo se pasan horas decimales a horas y minutos, y cómo se restan tiempos.
5. Cómo se usa una escala, para longitudes y para áreas.

## Siguiente

[[mat-proporcionalidad]] (las conversiones y las escalas son proporciones) y [[mat-cuerpos-geometricos]] (volúmenes de cuerpos).
