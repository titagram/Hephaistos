# Three.js r187

Documentazione locale per persone e LLM, basata sulla release ufficiale **r187** (`three@0.187.0`). Le pagine ufficiali sono in inglese. L’indice e la guida di consultazione sono in italiano.

| Obiettivo | Dove cercare |
| --- | --- |
| Dare a un LLM il punto di partenza e poche istruzioni | [llms.txt](llms.txt) |
| Scegliere renderer e import, trovare le pagine pertinenti o diagnosticare un problema | [Guida di consultazione](GUIDA-LLM.md) |
| Studiare un argomento o seguire una procedura | [Manuale ufficiale](manual/INDEX.md) |
| Verificare firme, proprietà, valori, ereditarietà e import | [Riferimento API](api/API-INDEX.md) |
| Scrivere shader a nodi, materiali TSL o operazioni compute | [Guida TSL](tsl/INDEX.md) e [riferimento delle funzioni TSL](api/TSL.md) |
| Cercare il codice di una demo | [Esempi](examples/INDEX.md) |
| Indicizzare automaticamente le pagine | [Catalogo JSONL](catalog.jsonl) |
| Risalire alla versione, al commit e agli indici originali | [Provenienza](sources.json) e [licenza MIT](LICENSE) |

## Consultazione rapida

```bash
rg --files api | rg '/(WebGPURenderer|RenderPipeline|GLTFLoader)\.md$'
rg -n '^### .*setAnimationLoop' api/WebGLRenderer.md api/Renderer.md
rg -n -i 'depthWrite|alphaTest' manual/transparency.md api/Material.md
rg -n '"kind": "tsl"' catalog.jsonl
```

Per un sistema RAG, usa `path` per recuperare il file, `kind` e `section` come metadati e `source` per citare il commit. Ogni riga del catalogo rappresenta una pagina o un esempio. Le voci `gallery` hanno `path: null` e collegano il sorgente remoto della demo. Dividi i documenti lunghi per titolo Markdown, conserva la gerarchia e mantieni interi i blocchi di codice e le tabelle. Indicizza `examples/` quando serve cercare codice d’esempio.

Il corpus si legge in locale. Le demo interattive, le immagini e alcuni asset rimandano al sito o al repository. I file HTML e JavaScript degli esempi del manuale sono disponibili per leggerne il sorgente. Per eseguirli con le dipendenze e gli asset, usa i collegamenti alle demo o il checkout ufficiale della release.

Fonti ufficiali: [release r187](https://github.com/mrdoob/three.js/releases/tag/r187), [manuale](https://threejs.org/manual/), [riferimento API](https://threejs.org/docs/), [guida TSL](https://threejs.org/tsl/), [guida alle migrazioni](https://github.com/mrdoob/three.js/wiki/Migration-Guide).
