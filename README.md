# Threejs-canvas

Aquesta és una col·lecció d'experiments i exercicis amb **Three.js**. No és una aplicació completa ni una pàgina única: són diversos fitxers HTML independents que creen objectes i escenes 3D i els mostren dins del navegador amb WebGL.

## Com començar

No cal instal·lar paquets ni compilar res. L'única dependència es baixa directament des d'un CDN quan obres un exemple.

Obre directament [`index.html`](index.html) al navegador. Aquesta pàgina funciona com a menú dels exemples.

Els exemples necessiten una connexió a Internet per carregar Three.js i un navegador amb suport de WebGL.

## Com funciona

Cada exemple és una pàgina HTML amb el codi JavaScript a dins. El codi importa Three.js des d'Internet i, als exemples que es dibuixen, prepara tres peces:

- **Escena:** conté els objectes i les llums.
- **Càmera:** determina des de quin punt es veu l'escena.
- **Renderitzador:** dibuixa la vista de la càmera en un canvas del navegador.

Els objectes visibles són malles (`Mesh`), creades combinant una geometria (la forma) i un material (l'aspecte). Als exemples animats, `requestAnimationFrame` repeteix el dibuix i el codi canvia la rotació o la posició entre fotogrames. El primer exemple se centra en les dades de la geometria i les mostra a la consola, sense dibuixar una escena.

## Els exemples

- [`Threejs_tutorial_datastructures.html`](Threejs_tutorial_datastructures.html): exemple bàsic sense renderitzar. Crea un cub i mostra la seva geometria i els seus atributs a la consola. Per què no es veu?
Aquest exemple crea un cub i en mostra la geometria i els vèrtexs a la consola, però no el dibuixa a la pantalla. En Three.js, “renderitzar” vol dir dibuixar l’escena des del punt de vista d’una càmera. Per fer-ho, cal una càmera i cridar renderer.render(escena, càmera). Els altres exemples sí que ho fan.
- [`Threejs_tutorial_camera.html`](Threejs_tutorial_camera.html): mostra una càmera en perspectiva i un cub estàtic. També imprimeix les matrius de la càmera i l'objecte a la consola.
- [`Threejs_tutorial_transforms.html`](Threejs_tutorial_transforms.html): modifica la posició, la rotació i l'escala d'un cub i mostra la seva matriu de transformació a la consola.
- [`Threejs_tutorial_scene.html`](Threejs_tutorial_scene.html): crea una escena amb llum ambient i llum direccional i mostra els objectes i elements de l'escena a la consola.
- [`Threejs_example.html`](Threejs_example.html): mostra un Torus Knot morat que gira contínuament sobre els seus tres eixos.
- [`Threejs_cube&sphere.html`](Threejs_cube%26sphere.html): mostra un cub blanc i una esfera blava; el cub gira i l'esfera es mou de dreta a esquerra.

Cada pàgina té un enllaç per tornar al menú.

## Què conté el repositori

- Fitxers `Threejs_*.html`: les diferents demostracions i exercicis.
- [`index.html`](index.html): pàgina principal amb l'índex i els enllaços als exemples.
- [`GironaFC_Escut_2022.svg`](GironaFC_Escut_2022.svg): recursos gràfic SVG; ara mateix no està referenciat per cap dels exemples HTML.
- [`README.md`](README.md): aquesta informació.

## Recursos

- [Documentació oficial de Three.js](https://threejs.org/)
