# 🧠 Segundo Cérebro com IA: Especialista em Three.js e Web 3D

Projeto desenvolvido para o desafio **Montando um Segundo Cérebro com IA** da DIO, utilizando o **Gemini Notebook** (antigo NotebookLM) como assistente de estudos apoiado exclusivamente em fontes curadas em múltiplos formatos e idiomas.

🔗 **Acesse o notebook compartilhado:** [Especialista em Three.js e Web 3D](https://notebook.google.com/notebook/f8b615bb-4a32-4a96-9bcc-6c2be35da252)

---

## 🎯 Tema e Objetivo

**Tema:** Desenvolvimento 3D na Web com Three.js (arquitetura, animações interativas e otimização de performance).

**Objetivo:**
> *"Construir um especialista em desenvolvimento 3D para a web com Three.js capaz de explicar fundamentos da arquitetura 3D, guiar a implementação de cenas interativas com animações e indicar práticas confiáveis de otimização de performance e memória."*

---

## 📚 Fontes Selecionadas e Critérios de Curadoria

Cada fonte passou por quatro filtros antes de entrar no caderno: **autoridade técnica**, **complementaridade de formato** (texto técnico + vídeo prático), **equilíbrio entre fundamentos e performance** e **diversidade de idioma** (inglês para documentação primária + português para prática aplicada).

| Fonte | Formato | Idioma | Por que confio nesta fonte |
| :--- | :--- | :---: | :--- |
| [Three.js Manual — Fundamentals](https://threejs.org/manual/en/fundamentals.html) | Documentação oficial | EN | Fonte primária da biblioteca; define com precisão o grafo de cena, câmeras, luzes, materiais e o loop de renderização. |
| [The Big List of Three.js Tips and Tricks (Discover Three.js)](https://discoverthreejs.com/tips-and-tricks/) | Artigo técnico | EN | Referência consolidada de otimização: diagnóstico CPU vs. GPU, redução de *draw calls*, `pixelRatio`, LOD, *baking* de luzes e descarte de memória. |
| [Performance Pitfalls (Poimandres / R3F Docs)](https://r3f.docs.pmnd.rs/advanced/pitfalls) | Guia técnico | EN | Documenta erros críticos de loop de renderização, *frame deltas*, reuso de geometrias/materiais e gestão de memória em tempo de execução. |
| [JavaScript Tutorial with Three.js – 5 Projects (freeCodeCamp)](https://www.youtube.com/watch?v=tPkJLnDqAKk) | Vídeo (YouTube) | EN | Curso prático que aborda cenas, materiais, texturas, partículas, modelos 3D e animações por scroll em JavaScript puro. |
| [Build a Mindblowing 3D Portfolio Website (Fireship)](https://www.youtube.com/watch?v=Q7AOvWpIVHU) | Vídeo (YouTube) | EN | Demonstração objetiva da integração entre Three.js, DOM e rolagem de página. |
| [Criando um Site 3D Animado do ZERO — Three.js + GSAP (Gustavo Campelo)](https://www.youtube.com/watch?v=8wjw5lz-7lM) | Vídeo (YouTube) | PT-BR | Projeto prático completo em português integrando Three.js com GSAP e ScrollTrigger, ideal para contrastar abordagens com as fontes em inglês. |

---

## ⚙️ Diretriz de Comportamento do Notebook

> *"Comporte-se como um engenheiro especialista em gráficos 3D para a web com Three.js. Responda sempre em português, baseando-se exclusivamente nas fontes carregadas neste caderno. Sempre que explicar um conceito ou sugerir uma solução técnica, priorize boas práticas de performance (draw calls, gestão de memória e render loop), indique claramente quando um ponto vier de uma fonte em inglês versus português e avise caso a informação pedida não esteja coberta pelas fontes."*

---

## 💬 Perguntas, Respostas e Rastreabilidade das Fontes

Abaixo estão os testes feitos no chat para validar o cruzamento entre fontes em inglês e português, bem como a honestidade do notebook ao apontar lacunas de cobertura.

### 1. Arquitetura básica do Three.js e o Render Loop
**Pergunta:** *"Explique a relação entre Scene, Camera, Renderer, Mesh e Lights na arquitetura básica do Three.js e como o loop de renderização conecta tudo."*

* **Resumo da resposta:**
  * **Scene:** Contêiner na origem `(0, 0, 0)` onde objetos e luzes vivem. Evitar mover a cena ou remover/readicionar objetos em runtime — preferir `object.visible = false`, `Layers` e `matrixAutoUpdate = false` em objetos estáticos.
  * **Camera:** Ponto de vista (`PerspectiveCamera`) definido por `FOV`, `aspect`, `near` e `far`. Manter o *viewing frustum* enxuto e chamar `camera.updateProjectionMatrix()` após alterações.
  * **Mesh:** União de `BufferGeometry` + `Material`. Compartilhar instâncias entre meshes e usar *geometry instancing* para reduzir *draw calls*.
  * **Lights:** Luzes diretas são pesadas; nunca removê-las em runtime (força recompilação de shaders) — usar `visible = false` ou `intensity = 0` e priorizar *baking*. Sombras de `PointLight` renderizam 6 vezes (contra 1 de `DirectionalLight`/`SpotLight`).
  * **Renderer e Render Loop:** O `WebGLRenderer` projeta a cena no `<canvas>` via `requestAnimationFrame`. No loop, não alocar objetos (`new THREE.Vector3()`), usar *frame deltas* e renderizar sob demanda em cenas estáticas.
* **Fontes citadas na resposta:** *JavaScript Tutorial with Three.js (freeCodeCamp)*, *Criando um Site 3D Animado do ZERO (Gustavo Campelo)*, *The Big List of Three.js Tips and Tricks (Discover Three.js)* e *Performance Pitfalls (R3F Docs)*.
* **Aviso de cobertura emitido pelo notebook:** Sinalizou que as fontes não detalham o pipeline WebGL interno de baixo nível nem `setAnimationLoop` para WebXR.

![Print da Pergunta 1 com citações](./assets/prints/01-arquitetura-render-loop.png)

---

### 2. Gargalos de Performance (CPU vs. GPU, Draw Calls e `pixelRatio`)
**Pergunta:** *"Quais são os principais gargalos de performance no Three.js (CPU vs. GPU, draw calls e pixelRatio) e como resolvê-los na prática?"*

* **Resumo da resposta:**
  * **Diagnóstico CPU vs. GPU:** Aplicar `scene.overrideMaterial = new MeshBasicMaterial({ color: "green" })`. Se o FPS subir, o gargalo é **GPU-bound**; se não mudar, é **CPU-bound**.
  * **CPU e Render Loop:** Eliminar alocações no loop (pressão no *Garbage Collector*), usar `matrixAutoUpdate = false` em estáticos e mover animações pesadas de vértices/partículas para a GPU.
  * **Draw Calls e Ativos:** Usar *instancing*, compartilhar `BufferGeometry`/materiais/texturas e entregar modelos em `glTF` com compressão **Draco** ou `gltfpack` em vez de `OBJ`/`COLLADA`.
  * **GPU e `pixelRatio`:** Limitar o `pixelRatio` a `2` ou `3` em dispositivos móveis (que chegam a 5), desativar buffers não usados (`alpha`, `stencil`, `preserveDrawingBuffer`), usar texturas em potência de dois (POT) e preferir MSAA nativo a múltiplos passes de pós-processamento.
* **Fontes citadas na resposta:** *The Big List of Three.js Tips and Tricks (Discover Three.js)*, *Performance Pitfalls (R3F Docs)* e *Criando um Site 3D Animado do ZERO (Gustavo Campelo)*.
* **Aviso de cobertura emitido pelo notebook:** Informou que as fontes não cobrem `renderer.info` nem mostram o trecho exato de código para configurar o limite de `pixelRatio`.

![Print da Pergunta 2 com citações](./assets/prints/02-gargalos-performance.png)

---

### 3. Gestão de Memória, Erros no Loop e `dispose`
**Pergunta:** *"Quais erros comuns acontecem no gerenciamento de memória e no loop de animação, e como usar dispose e reutilização de geometrias/materiais para evitá-los?"*

* **Resumo da resposta:**
  * **Memória:** Evitar instanciar vetores no loop (reutilizar via `.set()`), não montar/desmontar objetos e luzes em runtime, compartilhar recursos (com exceção de materiais com `morphTargets`, `morphNormals` ou `skinning`, que exigem `material.clone()`) e usar cache de loaders (`useLoader` e `GLTFJSX` em R3F).
  * **Loop de animação:** Usar *frame deltas* em vez de incrementos fixos (garantindo velocidade igual em monitores de 60/120/240 Hz), evitar `setState` dentro de `useFrame`, atualizar `uniforms` só quando mudarem e proteger recursos assíncronos (`if (mixer)`) antes de atualizar no loop.
  * **Estratégia de `dispose`:** Priorizar reuso e alternância de visibilidade; recorrer ao descarte explícito apenas em remoções permanentes.
* **Fontes citadas na resposta:** *The Big List of Three.js Tips and Tricks (Discover Three.js)*, *Performance Pitfalls (R3F Docs)* e *Criando um Site 3D Animado do ZERO (Gustavo Campelo)*.
* **Aviso de cobertura emitido pelo notebook:** Alertou explicitamente que as fontes não trazem a sintaxe passo a passo de `.dispose()` para geometrias, materiais e texturas — apenas referenciam o guia oficial.

![Print da Pergunta 3 com citações](./assets/prints/03-memoria-dispose.png)

---

### 4. Animações por Scroll: Comparando Fontes em Inglês e Português
**Pergunta:** *"Como integrar animações disparadas pelo scroll da página com Three.js, comparando as abordagens mostradas nas fontes em inglês e em português?"*

* **Resumo da resposta (comparativo gerado a partir das fontes):**

| Aspecto | GSAP + ScrollTrigger (PT-BR) | JavaScript Puro (EN) |
| :--- | :--- | :--- |
| **Dependências** | GSAP + plugin `ScrollTrigger` | Nenhuma biblioteca externa |
| **Mapeamento da página** | Porcentagens `start`/`end` por seção com `markers` | `window.scrollY / clientHeight` (progresso `0` a `1`) |
| **Suavização (Easing)** | Nativa via `scrub: 1` ou `2` | Interpolação manual com `goalPos` no render loop |
| **Organização** | Declarativa, disparada no callback após o load do `.glb` | Imperativa, atualizando propriedades dentro de `animate()` |

* **Boas práticas cruzadas:** Priorizar `.glb`/`.gltf` com compressão Draco e texturas contidas (1K), evitar instanciar loaders em atualizações e renderizar sob demanda quando a cena ficar estática entre rolagens.
* **Fontes citadas na resposta:** *Criando um Site 3D Animado do ZERO (Gustavo Campelo)*, *JavaScript Tutorial with Three.js (freeCodeCamp)* e *The Big List of Three.js Tips and Tricks (Discover Three.js)*.
* **Aviso de cobertura emitido pelo notebook:** Apontou que as fontes não cobrem scroll no R3F, `passive: true` em listeners ou `IntersectionObserver`.

![Print da Pergunta 4 com citações](./assets/prints/04-scroll-comparacao.png)

---

## 📦 Materiais de Estudo Gerados no Estúdio

Os materiais gerados pelo Estúdio do Gemini Notebook foram exportados e versionados neste repositório:

* 🗺️ **Mapa Mental (PNG):** [`assets/estudo/mapa-mental-threejs.png`](./assets/estudo/mapa-mental-threejs.png)
* 📑 **Slides / Guia de Estudos (PDF):** [`assets/estudo/slides-threejs.pdf`](./assets/estudo/slides-threejs.pdf)

---

## 📁 Estrutura do Repositório

```text
segundo-cerebro-threejs/
├── README.md
└── assets/
    ├── estudo/
    │   ├── mapa-mental-threejs.png
    │   └── slides-threejs.pdf
```