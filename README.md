# Tutorial WebVR

Este tutorial tem o objetivo de ser o mais simples possível, sem instalar nada, somente escrever código e posteriormente testar em um dispositivo(Quest 2/Quest 3).

O código deste tutorial é o exemplo "webxr_xr_dragging" apresentado na página de exemplos do Three.js: https://threejs.org/examples/?q=webxr#webxr_xr_dragging

## Setup

Começe adicionando uma estrutura html5 básica. Lembre de alterar o titulo da página para WebVR ou qualquer outra coisa que quiser.

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>WebVR</title>
    <style>
      body {
        margin: 0;
      }
    </style>
  </head>
  <body>
  </body>
</html> 
``` 

## Passo 1: Adicione a biblioteca Three.js.

Para incluir Three.js com nosso projeto iremos usar uma técnica que simplifica muito o processo de criar essa aplicação, iremos usar o CDN que foi disponibilizado. Não é a melhor opção para uma aplicacao real, é somente para este tutorial pois não requer instalação, apenas código.

Adicione este snippet dentro da tag head e abaixo da tag style.

```
<script type="importmap">
    {
     "imports": {
         "three": "https://cdn.jsdelivr.net/npm/three@0.179.1/build/three.module.js",
         "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.179.1/examples/jsm/"
     }
    }
</script>
```

Observe a versão: three@0.179.1. Caso quando você esteja seguindo este tutorial após 15 de Setembro, a versão provavelmente terá mudado, então altere o número caso algo não funcione ou caso queira a versão mais recente.


## Passo 2: Criando a cena 3D

O próximo snippet é bem grande, mas já cria 100% da nossa cena 3D. Adicione dentro da tag body. Leia o código e continue para a explicação.

```
<script type="module">
    import * as THREE from 'three';
	import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
	import { XRButton } from 'three/addons/webxr/XRButton.js';
    import { XRControllerModelFactory } from 'three/addons/webxr/XRControllerModelFactory.js';

    let container;
    let camera, scene, renderer;
    let controller1, controller2;
    let controllerGrip1, controllerGrip2;

    let raycaster;

    const intersected = [];

    let controls, group;

    init();

    function init() {

        container = document.createElement( 'div' );
        document.body.appendChild( container );

        scene = new THREE.Scene();
        scene.background = new THREE.Color( 0x808080 );

        camera = new THREE.PerspectiveCamera( 50, window.innerWidth / window.innerHeight, 0.1, 10 );
        camera.position.set( 0, 1.6, 3 );

        controls = new OrbitControls( camera, container );
        controls.target.set( 0, 1.6, 0 );
        controls.update();

        const floorGeometry = new THREE.PlaneGeometry( 6, 6 );
        const floorMaterial = new THREE.ShadowMaterial( { opacity: 0.25, blending: THREE.CustomBlending, transparent: false } );
        const floor = new THREE.Mesh( floorGeometry, floorMaterial );
        floor.rotation.x = - Math.PI / 2;
        floor.receiveShadow = true;
        scene.add( floor );

        scene.add( new THREE.HemisphereLight( 0xbcbcbc, 0xa5a5a5, 3 ) );

        const light = new THREE.DirectionalLight( 0xffffff, 3 );
        light.position.set( 0, 6, 0 );
        light.castShadow = true;
        light.shadow.camera.top = 3;
        light.shadow.camera.bottom = - 3;
        light.shadow.camera.right = 3;
        light.shadow.camera.left = - 3;
        light.shadow.mapSize.set( 4096, 4096 );
        scene.add( light );

        renderer = new THREE.WebGLRenderer( { antialias: true } );
        renderer.setPixelRatio( window.devicePixelRatio );
        renderer.setSize( window.innerWidth, window.innerHeight );
        renderer.setAnimationLoop( animate );
        renderer.shadowMap.enabled = true;
        renderer.xr.enabled = true;
        container.appendChild( renderer.domElement );

        document.body.appendChild( XRButton.createButton( renderer, {
            'optionalFeatures': [ 'depth-sensing' ],
            'depthSensing': { 'usagePreference': [ 'gpu-optimized' ], 'dataFormatPreference': [] }
        } ) );
    }
</script>
```

### Explicação

A tag script recebe o tipo módulo para que possamos usar a importação definida por ES6, no caso podemos importar modulos npm dentro da tag script como se estivessemos usando um setup feito em Vite ou Webpack, usados para projetos mais complexos e também é o padrão da indústria.

Observação: Algumas partes serão explicadas em ordem diferente do snippet, então no seu projeto copie o código acima e apenas leia os snippets abaixo.

```
<script type="module"></script>
```

Logo após temos todas as importações necessárias: Three.js como THREE, um controle de camera, o botão para iniciar a cena VR, e as configurações para os controles do Quest 2/3 que já faz todo o mapeamento dos botões e transformações 3D para visualização na cena.

```
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { XRButton } from 'three/addons/webxr/XRButton.js';
import { XRControllerModelFactory } from 'three/addons/webxr/XRControllerModelFactory.js';
```

Aqui temos todas as variaveis que iremos usar: 

* container irá conter os controles de câmera quando não estiver em VR.
* camera, scene e renderer são os requisitos minimos para se ter uma cena 3D usando Three.js.
* controller1 e controller2 serão os objetos 3D dos controles do Quest 2/3.
* controllerGrip1 e controllerGrip2 é o rastreamento do estado dos gatilhos dos controles, então isso irá dizer quando pressionamos ou não os gatilhos.
* raycaster é um raio que irá dizer se estamos mirando em um objeto 3D ou não.
* intersected é uma array de quais objetos estão sendo mirados.
* controls é o controle de câmera.
* group será onde ieramos adicionar os objetos 3D para interações.

```
let container;
let camera, scene, renderer;
let controller1, controller2;
let controllerGrip1, controllerGrip2;

let raycaster;

const intersected = [];

let controls, group;
```

Agora vamos para a implementação da função init que é responsável pela criação da nossa cena 3D.

* O container, como explicado irá detectar a controles de câmera. 
* A cena 3D é criada por THREE.Scene() e damos uma cor de fundo para ter um contraste maior entre os objetos 3D e o fundo.
* Utilizamos uma câmera em perspectiva, para que possamos ver profundidade, e a posicionamos atrás da origem(0,0,0) para que os objetos não estejam dentro da câmera.
* Controls define um controle orbital ao redor de um ponto, nesse caso (0, 1.6, 0).
* Renderer é o responsável por fazer a renderização do conteúdo 3D. Todas as contas matemáticas necessárias para transformar objetos 3D em 2D na nossa tela. Ele também chama a função animate, onde conseguimos criar animações para os objetos 3D.
* E na parte final criamos e adicionamos o botão para iniciar a cena VR, com algumas configurações.


Chamo a atenção para a linha `renderer.xr.enabled = true;` que sinaliza que iremos executar uma cena utilizando a API WebXR, estritamente necessário para cenas VR e AR.

```
container = document.createElement( 'div' );
document.body.appendChild( container );

scene = new THREE.Scene();
scene.background = new THREE.Color( 0x808080 );

camera = new THREE.PerspectiveCamera( 50, window.innerWidth / window.innerHeight, 0.1, 10 );
camera.position.set( 0, 1.6, 3 );

controls = new OrbitControls( camera, container );
controls.target.set( 0, 1.6, 0 );
controls.update();

...

renderer = new THREE.WebGLRenderer( { antialias: true } );
renderer.setPixelRatio( window.devicePixelRatio );
renderer.setSize( window.innerWidth, window.innerHeight );
renderer.setAnimationLoop( animate );
renderer.shadowMap.enabled = true;
renderer.xr.enabled = true;
container.appendChild( renderer.domElement );

document.body.appendChild( XRButton.createButton( renderer, {
    'optionalFeatures': [ 'depth-sensing' ],
    'depthSensing': { 'usagePreference': [ 'gpu-optimized' ], 'dataFormatPreference': [] }
} ) );

```

Agora vamos adicionar luzes e um chão na cena. O chão, definido por floor, cria um plano para simular o chão real, tudo abaixo desse plano não irá renderizar porque está "embaixo da terra" e irá criar sombras. A luz irá possibilitar a projeção de sombras em tempo real, que ajuda a criar uma imersão maior, parecendo mais realista, então adicionamos uma HemisphereLight, que uma iluminação global, ela simula um sol indireto, e também adicionamos uma DirectionalLight, que simula um iluminação direta, como uma lanterna.

```
const floorGeometry = new THREE.PlaneGeometry( 6, 6 );
const floorMaterial = new THREE.ShadowMaterial( { opacity: 0.25, blending: THREE.CustomBlending, transparent: false } );
const floor = new THREE.Mesh( floorGeometry, floorMaterial );
floor.rotation.x = - Math.PI / 2;
floor.receiveShadow = true;
scene.add( floor );

scene.add( new THREE.HemisphereLight( 0xbcbcbc, 0xa5a5a5, 3 ) );

const light = new THREE.DirectionalLight( 0xffffff, 3 );
light.position.set( 0, 6, 0 );
light.castShadow = true;
light.shadow.camera.top = 3;
light.shadow.camera.bottom = - 3;
light.shadow.camera.right = 3;
light.shadow.camera.left = - 3;
light.shadow.mapSize.set( 4096, 4096 );
scene.add( light );

group = new THREE.Group();
scene.add( group );
```
        
Vamos adicionar alguns objetos para interagirmos com os controles. Criamos nosso grupo que irá conter todos os objetos passíveis de interação, então tudo fora desse grupo não podemos mexer com os controles.

Criamos o grupo usando THREE.Group() e aqui irei explicar algo importante: scene.add(group), isso define o que está dentro do group ou não, você pode perceber que nos snippets acima usamos scene.add para adicionar coisas na cena, como as luzes e o próprio grupo, então criamos uma hierarquia:

cena -> grupo -> objeto

Utilizando essa estrutura conseguimos separar o que pode ter interações ou não. E se algo não está na cena, esse algo não existe, mas se algo está no grupo, também está na cena pois o grupo está na cena.

Continuando, criamos algumas geometrias, caixas, cilindros, cones e algumas outras. Essas geometrias definem as formas dos nossos objetos, então um objeto com geometria de caixa será um paralelepípedo podendo variar suas dimensões.

Em seguida criamos nossos objetos. Em Three.js um objeto 3D é conhecido como Mesh, essas meshes são construidas de geometrias e materiais, como explicado, as geometrias são as formas, e o material são as propriedades visuais, sendo cor, refletividade, aspereza, dentre outras.

No final damos uma posição e rotação aleatória a cada mesh/objeto e adicionamos no grupo.

```
group = new THREE.Group();
scene.add( group );

const geometries = [
    new THREE.BoxGeometry( 0.2, 0.2, 0.2 ),
    new THREE.ConeGeometry( 0.2, 0.2, 64 ),
    new THREE.CylinderGeometry( 0.2, 0.2, 0.2, 64 ),
    new THREE.IcosahedronGeometry( 0.2, 8 ),
    new THREE.TorusGeometry( 0.2, 0.04, 64, 32 )
];

for ( let i = 0; i < 50; i ++ ) {
    const geometry = geometries[ Math.floor( Math.random() * geometries.length ) ];
    const material = new THREE.MeshStandardMaterial( {
        color: Math.random() * 0xffffff,
        roughness: 0.7,
        metalness: 0.0
    } );

    const object = new THREE.Mesh( geometry, material );

    object.position.x = Math.random() * 4 - 2;
    object.position.y = Math.random() * 2;
    object.position.z = Math.random() * 4 - 2;

    object.rotation.x = Math.random() * 2 * Math.PI;
    object.rotation.y = Math.random() * 2 * Math.PI;
    object.rotation.z = Math.random() * 2 * Math.PI;

    object.scale.setScalar( Math.random() + 0.5 );

    object.castShadow = true;
    object.receiveShadow = true;

    group.add( object );
}
```

No snippet abaixo criamos os controles 1 e 2, e também a detecão de gatilho para cada um deles. Essa parte sempre será igual em todos seus projetos em WebVR pois ela usa funcionalidade que vem da API, então a não ser que você esteja fazendo algo muito específico, ela não irá mudar, e observe que adicionamos na cena também! Outro ponto importante para notar é que temos as linhas contendo `.addEventListener` essas linhas criam ouvintes para eventos, ou seja elas identificam quando eventos foram ativados e executam uma função para receber aquele evento, para os controles ouvimos quando uma seleção começa, ou seja, quando apertamos os gatilhos, iremos usar isso para manipular os objetos 3D.

Após os controles criamos uma linha 3D e a clonamos para cada controle. Essa linha é a nossa mira, ela irá indicar em que estamos mirando.

E no final criamos um raycaster, que irá dizer se a nossa mira está em cima de um objeto e a qual distância, e adicionamos um ouvidor de eventos, neste caso ele verifica se a janela do navegador foi redimencionada(mudou de tamanho).

```
controller1 = renderer.xr.getController( 0 );
controller1.addEventListener( 'selectstart', onSelectStart );
controller1.addEventListener( 'selectend', onSelectEnd );
scene.add( controller1 );

controller2 = renderer.xr.getController( 1 );
controller2.addEventListener( 'selectstart', onSelectStart );
controller2.addEventListener( 'selectend', onSelectEnd );
scene.add( controller2 );

const controllerModelFactory = new XRControllerModelFactory();

controllerGrip1 = renderer.xr.getControllerGrip( 0 );
controllerGrip1.add( controllerModelFactory.createControllerModel( controllerGrip1 ) );
scene.add( controllerGrip1 );

controllerGrip2 = renderer.xr.getControllerGrip( 1 );
controllerGrip2.add( controllerModelFactory.createControllerModel( controllerGrip2 ) );
scene.add( controllerGrip2 );

//

const geometry = new THREE.BufferGeometry().setFromPoints( [ new THREE.Vector3( 0, 0, 0 ), new THREE.Vector3( 0, 0, - 1 ) ] );

const line = new THREE.Line( geometry );
line.name = 'line';
line.scale.z = 5;

controller1.add( line.clone() );
controller2.add( line.clone() );

raycaster = new THREE.Raycaster();

//

window.addEventListener( 'resize', onWindowResize );
```
## Passo 3: Criando funcionalidades

Agora iremos implementar as funções que irão possibilitar a renderização da cena, redimencionamento do canvas e a interação com os objetos 3D. Copie o snippet abaixo:

```
function onWindowResize() {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();

    renderer.setSize( window.innerWidth, window.innerHeight );
}

function onSelectStart( event ) {
    const controller = event.target;

    const intersections = getIntersections( controller );

    if ( intersections.length > 0 ) {

        const intersection = intersections[ 0 ];

        const object = intersection.object;
        object.material.emissive.b = 1;
        controller.attach( object );

        controller.userData.selected = object;
    }
    controller.userData.targetRayMode = event.data.targetRayMode;
}

function onSelectEnd( event ) {
    const controller = event.target;

    if ( controller.userData.selected !== undefined ) {

        const object = controller.userData.selected;
        object.material.emissive.b = 0;
        group.attach( object );

        controller.userData.selected = undefined;
    }
}

function getIntersections( controller ) {
    controller.updateMatrixWorld();

    raycaster.setFromXRController( controller );

    return raycaster.intersectObjects( group.children, false );
}

function intersectObjects( controller ) {
    if ( controller.userData.targetRayMode === 'screen' ) return;
    if ( controller.userData.selected !== undefined ) return;

    const line = controller.getObjectByName( 'line' );
    const intersections = getIntersections( controller );

    if ( intersections.length > 0 ) {

        const intersection = intersections[ 0 ];

        const object = intersection.object;
        object.material.emissive.r = 1;
        intersected.push( object );

        line.scale.z = intersection.distance;

    } else {
        line.scale.z = 5;
    }
}

function cleanIntersected() {
    while ( intersected.length ) {
        const object = intersected.pop();
        object.material.emissive.r = 0;
    }
}

function animate() {
    cleanIntersected();

    intersectObjects( controller1 );
    intersectObjects( controller2 );

    renderer.render( scene, camera );
}
```

### Explicação

Temos 7 funções dividas em 4 funcionalidades diferentes:

* Redimencionar o canvas caso a janela mude de tamanho
* Identificar em que os controles estão mirando 
* Selecionar objetos 3D para interação
* Renderizar e atualizar a cena


Essa primeira função irá redimencionar o canvas caso a janela mude de tamanho, mas por que isso é importante? Isso indica para o renderizador onde desenhar os pixels, se não fizermos isso podemos ter vários efeitos como bordas onde nada foi desenhado, imagens sobrepostas e imagens distorcidas.

```
function onWindowResize() {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();

    renderer.setSize( window.innerWidth, window.innerHeight );
}
```

As próximas funções são responsáveis por selecionar objetos e identificar onde os controles estão mirando.

`getIntersections()`:
Essa função é responsável por atualizar o raycaster, mas aqui é definido que somente os objetos dentro do `group` serão verificados. Então aqui atualizamos a posição e rotação do controle em `updateMatrixWorld()` e falamos que o raycaster sai do controle. Na próxima função iremos explicar o que é o raycaster.

`intersectObjects()`:
Essa função tem a funcionalidade de identificar qual o objeto está na mira do controle. Como explicado antes, agora temos um controle com sua posição e rotação atualizados, então sabemos qual direção ele está apontando, com isso, atiramos um laser da ponta do controle até o infinito, esse laser é o que vai dizer o que foi selecionado caso tenha algo na frente dele. Imagine um laser vermelho, daqueles para apresentações ou para brincar com gatos, onde a ponta vermelha estiver é o objeto selecionado.

`clearIntersected()`:
Essa função limpa a seleção caso o controle aponte para outro objeto.

```
function getIntersections( controller ) {
    controller.updateMatrixWorld();

    raycaster.setFromXRController( controller );

    return raycaster.intersectObjects( group.children, false );
}

function intersectObjects( controller ) {
    if ( controller.userData.targetRayMode === 'screen' ) return;
    if ( controller.userData.selected !== undefined ) return;

    const line = controller.getObjectByName( 'line' );
    const intersections = getIntersections( controller );

    if ( intersections.length > 0 ) {

        const intersection = intersections[ 0 ];

        const object = intersection.object;
        object.material.emissive.r = 1;
        intersected.push( object );

        line.scale.z = intersection.distance;

    } else {
        line.scale.z = 5;
    }
}

function cleanIntersected() {
    while ( intersected.length ) {
        const object = intersected.pop();
        object.material.emissive.r = 0;
    }
}
```

Agora que sabemos qual objeto está na mira dos controles podemos identificar se o usuário quer controlar aquele objeto. Para isso usamos as seguintes funções:

`onSelectStart(event)`: Esta função será ativada quando o usuário apertar o gatilho do controle, indicando que quer selecionar, então verificamos o que está na mira do controle e adicionamos aquele objeto ao controler. Lembra que usamos `.add` para adicionar ao grupo? Agora usamos `.attach` para indicar que queremos mudar a hieraquia:

Antes `cena -> grupo -> objeto`
Agora `cena -> controle -> objeto`

Desse modo o objeto irá seguir as transformações do controle(posição, rotação e escala).

Quando o usuário solta o gatilho, isso indica que não quer mais controlar aquele objeto, então usamo a função `onSelectEnd(event)` para reverter o que a `onSelectStart` fez, mas mantendo a nova posição, rotação e escala.

```
function onSelectStart( event ) {
    const controller = event.target;

    const intersections = getIntersections( controller );

    if ( intersections.length > 0 ) {

        const intersection = intersections[ 0 ];

        const object = intersection.object;
        object.material.emissive.b = 1;
        controller.attach( object );

        controller.userData.selected = object;
    }
    controller.userData.targetRayMode = event.data.targetRayMode;
}

function onSelectEnd( event ) {
    const controller = event.target;

    if ( controller.userData.selected !== undefined ) {

        const object = controller.userData.selected;
        object.material.emissive.b = 0;
        group.attach( object );

        controller.userData.selected = undefined;
    }
}
```

Pronto! Temos uma aplicação WebVR onde usamos os controles para posicionar objetos 3D! Nos próximos passos iremos aprender a testar e executar no headset.

## Passo 4: Testando a aplicação

Para testarmos se está tudo ok com a renderização e se estamos criando os objetos corretamente, abra o arquivo `index.html` em um navegador, de preferência no Chrome. Caso faça alterações no código será necessário atualizar a página(F5) para ver as mudanças. 

Observação: Testar no computador é diferente de testar no headset. Caso não tenha um headset, recomendo instalar a extensão [Immersive Web Emulator](https://chromewebstore.google.com/detail/immersive-web-emulator/cgffilbpcibhmcfbgggfhfolhkfbhmik).

## Passo 5: Testando no headset

Para testar no headset será preciso hospedar o index.html, você pode usar qualquer método ou ferramenta para isso, mas, para manter a simplicidade, recomendo usar o Github para hospedar. É bem simples, crie um repositório, faça upload do `index.html`, vá nas configurações, depois páginas e na sessão `Branch` selecione `main` ou o branch em que o arquivo está. E pronto, so esperar o deploy e abrir o link no navegador dentro do Quest 2/3.
