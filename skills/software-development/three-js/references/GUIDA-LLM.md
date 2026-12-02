# Consultare Three.js con un LLM

1. **Identifica la versione effettiva.** Usa il lockfile o l’import map del progetto. Questo corpus è fissato a `three@0.187.0`. Quando il progetto usa una release diversa, verifica i cambiamenti fra le due release nella [guida ufficiale alle migrazioni](https://github.com/mrdoob/three.js/wiki/Migration-Guide).
2. **Identifica il renderer.** Cerca `WebGLRenderer` o `WebGPURenderer` nel punto in cui viene inizializzata l’applicazione. Controlla se usa addon, shader GLSL, materiali a nodi o una pipeline di post-processing.
3. **Parti dal problema.** Apri la pagina del manuale e quelle API dei simboli usati. Controlla anche la classe base quando il membro è ereditato. Un metodo del renderer può avere requisiti di inizializzazione, unità o comportamenti diversi secondo il backend.
4. **Verifica il codice.** Ricava l’import dall’API, tieni core e addon alla stessa release, controlla il ciclo di vita delle risorse e consulta un esempio ufficiale con lo stesso renderer. Distingui nel risultato i passaggi provati nel progetto dai frammenti illustrativi.
5. **Cita la pagina pertinente.** Il collegamento `Fonte` in ogni pagina fissa il commit. Per un risultato utile bastano le pagine che coprono le decisioni e le API effettivamente usate.

## Renderer e import

| Scenario | Punto di ingresso e pagine |
| --- | --- |
| Pipeline WebGL | `import * as THREE from 'three'`. Controlla [WebGLRenderer](api/WebGLRenderer.md) e [compatibilità WebGL](manual/webgl-compatibility-check.md). |
| Pipeline WebGPU o materiali a nodi | `import * as THREE from 'three/webgpu'`. Verifica l’inizializzazione asincrona con `await renderer.init()` prima del rendering esplicito, i requisiti del backend e le capacità richieste dall’effetto. Vedi [guida](manual/webgpurenderer.md) e [API](api/WebGPURenderer.md). |
| Espressioni shader a nodi | Importa le funzioni da `three/tsl`. Controlla il materiale in [NodeMaterial](api/NodeMaterial.md), gli operatori nel [riferimento TSL](api/TSL.md) e gli esempi nella [guida](tsl/INDEX.md). |
| Controlli, loader ed exporter aggiuntivi | Usa il percorso `three/addons/...` con l’estensione `.js` come indicato dalla pagina API, ad esempio `three/addons/controls/OrbitControls.js`. Vedi [Installazione](manual/installation.md) e [OrbitControls](api/OrbitControls.md). |
| Post-processing | Per WebGL consulta [EffectComposer](api/EffectComposer.md) e il [manuale](manual/how-to-use-post-processing.md). Per WebGPU consulta [RenderPipeline](api/RenderPipeline.md) e il [manuale WebGPU](manual/webgpu-postprocessing.md). |

## Dal problema alla pagina giusta

| Sintomo o obiettivo | Controlli e riferimenti |
| --- | --- |
| Canvas vuoto | Dimensioni effettive del canvas, posizione e proiezione della camera, visibilità nel frustum, presenza degli oggetti nella scena, illuminazione del materiale. [Prima scena](manual/creating-a-scene.md), [camera](manual/cameras.md), [materiali](manual/materials.md). |
| Immagine deformata oppure sfocata al resize | Dimensioni CSS e drawing buffer, rapporto della camera, `camera.updateProjectionMatrix()` e costo di rendering su schermi ad alta densità. [Responsive Design](manual/responsive.md), [PerspectiveCamera](api/PerspectiveCamera.md). |
| Oggetto posizionato nel sistema di riferimento sbagliato | Relazioni genitore–figlio, `matrixWorld`, `localToWorld()` e `worldToLocal()`. [Scenegraph](manual/scenegraph.md), [trasformazioni](manual/matrix-transformations.md), [Object3D](api/Object3D.md). |
| Modello glTF invisibile o fuori inquadratura | Caricamento e dipendenze del file, dimensioni del modello tramite `Box3`, camera e luce ambientale o environment map. [glTF](manual/load-gltf.md), [GLTFLoader](api/GLTFLoader.md), [Box3](api/Box3.md). |
| Animazione importata ferma | Verifica `gltf.animations`, la radice del mixer, l’avvio di `clipAction()` e il delta in secondi passato a `mixer.update()`. [Sistema di animazione](manual/animation-system.md), [AnimationMixer](api/AnimationMixer.md). |
| Colori slavati o texture con valori errati | Distingui texture di colore e texture dati. Verifica spazio colore, tone mapping e conversione in uscita nel renderer o nella pipeline. [Color Management](manual/color-management.md), [Texture](api/Texture.md). |
| Ombre assenti o artefatti | Controlla `shadowMap.enabled` del renderer, `castShadow` e `receiveShadow`, tipo di luce, area della shadow camera e bias. [Shadows](manual/shadows.md), [LightShadow](api/LightShadow.md). |
| Il puntatore seleziona l’oggetto sbagliato | Converti le coordinate del puntatore rispetto al rettangolo del canvas in NDC. Verifica camera, oggetti candidati, gerarchia e ordine delle intersezioni. [Picking](manual/picking.md), [Raycaster](api/Raycaster.md). |
| Geometria modificata a runtime | Aggiorna gli attributi GPU con `needsUpdate`, verifica l’indice e ricalcola bounds o normali quando dipendono dalle modifiche. [BufferGeometry](api/BufferGeometry.md), [BufferAttribute](api/BufferAttribute.md), [How to update things](manual/how-to-update-things.md). |
| Troppe draw call o memoria in crescita | Controlla contatori del renderer, risorse condivise, instancing e ownership al momento del `dispose()`. [Ottimizzazione](manual/optimize-lots-of-objects.md), [InstancedMesh](api/InstancedMesh.md), [dispose](manual/how-to-dispose-of-objects.md), [cleanup](manual/cleanup.md). |
| Avvio di una sessione XR | Controlla supporto della modalità, attivazione da parte dell’utente, ciclo tramite `setAnimationLoop()` e API dei controller. [WebXR Basics](manual/webxr-basics.md), [WebXRManager](api/WebXRManager.md). |

## Per richieste puntuali

Carica prima una pagina. Per una richiesta su `OrbitControls.enableDamping`, cerca `enableDamping` e `update()` in [OrbitControls](api/OrbitControls.md) e apri le classi base solo per i membri ereditati. Per una richiesta su `GLTFLoader` con compressione, controlla nella stessa pagina `setDRACOLoader()`, `setKTX2Loader()` e `setMeshoptDecoder()`, poi apri le pagine dei decoder effettivamente necessari. Per un problema di post-processing, identifica il renderer prima di scegliere una catena di passaggi.
