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

Pronto! Temos uma aplicação WebVR onde usamos os controles para posicionar objetos 3D! Nos próximos passos iremos aprender a testar e executar no headset.

## Passo 4: Testando a aplicação

Para testarmos se está tudo ok com a renderização e se estamos criando os objetos corretamente, abra o arquivo `index.html` em um navegador, de preferência no Chrome. Caso faça alterações no código será necessário atualizar a página(F5) para ver as mudanças. 

Observação: Testar no computador é diferente de testar no headset. Caso não tenha um headset, recomendo instalar a extensão [Immersive Web Emulator](https://chromewebstore.google.com/detail/immersive-web-emulator/cgffilbpcibhmcfbgggfhfolhkfbhmik).

## Passo 5: Testando no headset

Para testar no headset será preciso hospedar o index.html, você pode usar qualquer método ou ferramenta para isso, mas, para manter a simplicidade, recomendo usar o Github para hospedar. É bem simples, crie um repositório, faça upload do `index.html`, vá nas configurações, depois páginas e na sessão `Branch` selecione `main` ou o branch em que o arquivo está. E pronto, so esperar o deploy e abrir o link no navegador dentro do Quest 2/3.
