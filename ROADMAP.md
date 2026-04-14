# 🧠 Build Your Own React — Roadmap de Hiperespecialización

> **Objetivo:** Construir una implementación propia de React para entender a fondo los conceptos críticos del desarrollo web moderno. No es para producción — es para que nunca más uses React (ni ninguna librería) sin entender exactamente qué está pasando debajo.

**Progreso:** `0 / 95 pasos completados`

---

## Cómo usar este roadmap

- Marca cada paso con `[x]` al completarlo
- Cada fase tiene un **concepto clave de la web** que debes poder explicar al terminarla
- Los pasos marcados con 🔑 son puntos críticos — si los saltas, todo lo que viene después será superficial
- Los pasos marcados con ⚡ son puntos de oportunidad — habilidades que muy pocos developers dominan

```
[ ] No iniciado
[~] En progreso
[x] Completado
```

---

## Fase 1 — El Navegador y el DOM Real

> **Concepto clave:** React no es magia. Es una abstracción sobre APIs del navegador que ya existen. Antes de construir la abstracción, debes dominar lo que abstrae.
>
> **Al terminar esta fase deberías poder responder:** ¿Por qué existe React? ¿Qué problema concreto resuelve?

### Fundamentos del DOM

- [ ] **01 — Qué es el DOM y el CSSOM**
  - El navegador parsea HTML → construye el DOM tree. Parsea CSS → construye el CSSOM. Los une en el Render Tree.
  - 🔑 **Crítico:** Todo framework del lado del cliente es una herramienta para manipular el DOM de forma eficiente. Sin entender el DOM, no entiendes nada.
  - _Ejercicio:_ Abre cualquier página, inspecciona `document` en la consola. Navega el árbol de nodos a mano.

- [ ] **02 — `document.createElement` vs `innerHTML`**
  - `innerHTML` parsea strings → vulnerable a XSS, más lento para inserciones repetidas.
  - `createElement` opera sobre objetos JS → más seguro, más predecible.
  - ⚡ **Oportunidad:** Entender por qué React usa el primer enfoque internamente te explica su modelo de seguridad.

- [ ] **03 — Event bubbling, capturing y delegación**
  - Los eventos suben (bubble) del target hasta el root. React usa **un solo event listener en el root** para todos los eventos — delegación de eventos.
  - 🔑 **Crítico:** React 17+ cambió de `document` a `rootElement` para la delegación. Saber por qué es una pregunta de entrevista senior.
  - _Ejercicio:_ Implementa tu propio sistema de delegación de eventos con un solo listener.

- [ ] **04 — Reflow, repaint y composite**
  - **Reflow** (layout): cambias geometría → el navegador recalcula posiciones. Muy caro.
  - **Repaint**: cambias color/visibilidad → redibuja píxeles. Moderado.
  - **Composite**: transforms/opacity → solo la GPU. Barato.
  - ⚡ **Oportunidad:** Saber esto te permite escribir animaciones que nunca dropean frames.

- [ ] **05 — `requestAnimationFrame` (rAF)**
  - Ejecuta un callback justo antes del siguiente paint del navegador (~16ms a 60fps).
  - 🔑 **Crítico:** React Fiber usa una versión de este concepto (via `MessageChannel`) para dividir el trabajo de render en chunks sin bloquear el hilo principal.

- [ ] **06 — `DocumentFragment`**
  - Un nodo contenedor que vive fuera del DOM. Insertas todo ahí, luego lo pones en el DOM real en una sola operación → un solo reflow.
  - _Ejercicio:_ Renderiza 1000 ítems con y sin `DocumentFragment`, mide con `performance.now()`.

- [ ] **07 — `MutationObserver`**
  - Observa cambios en el DOM (nodos añadidos, atributos modificados) de forma asíncrona y eficiente.
  - Útil para entender cómo funcionan las DevTools y algunos sistemas de reactivity.

---

## Fase 2 — Virtual DOM desde Cero

> **Concepto clave:** El Virtual DOM es una representación en memoria (objetos JS) del árbol del DOM real. Comparar dos versiones de este árbol (diffing) es órdenes de magnitud más rápido que leer/escribir el DOM directamente.
>
> **Al terminar esta fase deberías poder responder:** ¿El Virtual DOM hace que React sea más rápido que manipular el DOM directo? (Spoiler: la respuesta es más matizada de lo que crees.)

### Construyendo el núcleo

- [ ] **08 — ¿Qué es un nodo virtual (vNode)?**
  - Un objeto JS plano: `{ type: 'div', props: { className: 'box' }, children: [...] }`
  - El DOM real tiene ~200 propiedades por nodo. Tu vNode tiene 3. Comparar objetos JS es microsegundos vs milisegundos.

- [ ] **09 — Implementa `createElement` (función `h`)**
  ```js
  function h(type, props, ...children) {
    return { type, props: props || {}, children: children.flat() }
  }
  ```
  - 🔑 **Crítico:** Esta función es exactamente lo que Babel compila de JSX. Toda la magia de JSX es syntactic sugar sobre esto.

- [ ] **10 — `render`: de vNode a DOM real**
  - Convierte tu objeto `{ type, props, children }` en nodos reales del navegador.
  - Maneja: elementos HTML, texto plano, props/atributos, event listeners.
  - _Ejercicio:_ `render(h('div', { id: 'app' }, h('p', null, 'Hola mundo')), document.body)`

- [ ] **11 — Props: atributos vs propiedades**
  - Algunos props van como atributos (`setAttribute`): `class`, `id`, `data-*`.
  - Otros van como propiedades JS: `value`, `checked`, `innerHTML`.
  - `className` → `class` es solo una de varias inconsistencias históricas del DOM.

- [ ] **12 — Event listeners como props**
  - Detecta props que empiezan con `on` → `addEventListener`.
  - `onClick` → `click`, `onInput` → `input`.

- [ ] **13 — Children recursivos**
  - Un hijo puede ser: string, número, otro vNode, o un array de vNodes.
  - Implementa renderizado recursivo que maneje todos estos casos.

- [ ] **14 — Tu primera app: contador sin JSX**
  - Construye un contador completo usando solo `h()` y `render()`.
  - Verás que re-renderizar el árbol entero en cada click es funcional pero destruye el DOM (pierde foco, reset de inputs, etc.). Esto motiva el diff.

- [ ] **15 — Algoritmo de diff básico**
  - Compara el árbol viejo con el nuevo. Aplica solo los cambios mínimos.
  - Casos: mismo tipo → actualiza props. Diferente tipo → reemplaza. Nodo nuevo → crea. Nodo eliminado → remueve.
  - 🔑 **Crítico:** El algoritmo de diff es el corazón de cualquier UI framework moderno. React, Vue, Svelte, y todos los demás lo tienen — solo difieren en cómo lo optimizan.

- [ ] **16 — `keys` en listas**
  - Sin keys, el diff asume que el ítem en la posición 0 vieja == posición 0 nueva.
  - Con keys, puede rastrear nodos por identidad, no por posición.
  - ⚡ **Oportunidad:** Entender esto te explica por qué usar el índice como key es un antipatrón en listas ordenables.

- [ ] **17 — `patch`: aplicar el diff al DOM**
  - El diff genera una lista de operaciones. `patch` las ejecuta en el DOM real.
  - Separa la fase de decisión (diff) de la fase de ejecución (patch) — esto es exactamente la separación render/commit de React Fiber.

---

## Fase 3 — JSX y el Toolchain

> **Concepto clave:** JSX no es HTML. Es syntactic sugar sobre llamadas a funciones JS. Entender la transpilación te hace independiente de la herramienta y te quita el miedo a cualquier build system.
>
> **Al terminar esta fase deberías poder responder:** ¿Qué hace exactamente Babel con JSX? ¿Por qué `import React from 'react'` era necesario antes de React 17?

- [ ] **18 — Qué produce Babel con JSX**
  - `<div className="box">Hola</div>` → `React.createElement('div', { className: 'box' }, 'Hola')`
  - Con el nuevo transform (React 17+): importa `jsx` automáticamente de `react/jsx-runtime`.
  - _Ejercicio:_ Pega JSX en `babeljs.io/repl` y lee el output. Léelo hasta que sea obvio.

- [ ] **19 — Pragma personalizado: apuntar a tu `h`**
  ```js
  /** @jsx h */
  // Ahora Babel compila JSX a h() en lugar de React.createElement()
  ```
  - O configura en `babel.config.js`: `pragma: 'h'`

- [ ] **20 — Implementa `Fragment`**
  - `<>...</>` compila a `h(Fragment, null, ...children)`
  - `Fragment` es simplemente un símbolo/objeto especial que tu renderer detecta y no crea nodo contenedor.

- [ ] **21 — Spread de props en JSX**
  - `<Component {...props} extra="val" />` → `h(Component, { ...props, extra: 'val' })`
  - Nada especial: es solo spread de objeto JS.

- [ ] **22 — Setup de Vite o esbuild apuntando a tu `h`**
  - Configura un proyecto real donde JSX compila a tu función.
  - ⚡ **Oportunidad:** Entender tu build tool te hace el developer más rápido del equipo.

- [ ] **23 — `children` como prop explícito**
  - `props.children` no es magia: es el tercer argumento (o más) de `createElement`, aplanado.
  - Puedes pasarlo explícitamente: `<Component children={<span>Hola</span>} />`

---

## Fase 4 — Componentes y Ciclo de Vida

> **Concepto clave:** Un componente es solo una función (o clase) que recibe datos y retorna una descripción de UI. El ciclo de vida es React diciéndote "ahora es seguro hacer efectos secundarios."
>
> **Al terminar esta fase deberías poder responder:** ¿Por qué los componentes de clase están en declive? ¿Qué resuelven los hooks que las clases no podían?

- [ ] **24 — Componentes funcionales**
  - Tu renderer detecta si `type` es una función → la llama con `props` → obtiene vNodes.
  - Una función que recibe props y retorna una descripción de UI. Eso es todo.

- [ ] **25 — Componentes de clase: estructura base**
  - `class MyComp extends Component { render() { return h('div', ...) } }`
  - Implementa la clase base `Component` con `this.props`.

- [ ] **26 — `setState` básico**
  - Mezcla el nuevo estado con el viejo (`Object.assign`), luego dispara un re-render.
  - Sin batching aún: cada `setState` re-renderiza inmediatamente.

- [ ] **27 — Ciclo de vida: `componentDidMount`**
  - Se ejecuta después de que el componente se insertó en el DOM real.
  - 🔑 **Crítico:** "Después del DOM" es exactamente cuándo es seguro hacer fetches, añadir listeners externos, o leer dimensiones.

- [ ] **28 — `componentWillUnmount`**
  - Se ejecuta antes de que el componente se elimine del DOM.
  - Aquí cancelas subscripciones, limpias timers, y evitas memory leaks.

- [ ] **29 — `shouldComponentUpdate`**
  - Retorna `false` → React no re-renderiza ese subárbol. Optimización manual.
  - Base conceptual de `React.memo` y `useMemo`.

- [ ] **30 — `PureComponent`**
  - Implementa `shouldComponentUpdate` con shallow comparison automática.
  - ⚡ **Oportunidad:** Entender qué es y qué no es shallow compare te previene de bugs sutiles con objetos anidados.

- [ ] **31 — Reconciliación por tipo de componente**
  - Si el tipo cambió (de `Div` a `Button`), desmonta y monta de cero.
  - Si el tipo es el mismo, actualiza props.
  - Esta decisión es central para entender por qué no debes definir componentes dentro de render.

- [ ] **32 — Desmontaje limpio**
  - Al remover un nodo del DOM, llama `componentWillUnmount` en todos sus descendientes.
  - Implementa un traversal recursivo del árbol de componentes.

---

## Fase 5 — Hooks desde Cero

> **Concepto clave:** Los hooks son el mecanismo que permite a las funciones "recordar" cosas entre renders. El truco es un array de estado indexado por orden de llamada — simple, pero brillante.
>
> **Al terminar esta fase deberías poder responder:** ¿Por qué los hooks no pueden usarse dentro de condicionales? No "porque las reglas lo dicen" — sino la razón técnica exacta.

### El mecanismo central

- [ ] **33 — ¿Por qué existen los hooks?**
  - Problema 1: Lógica stateful difícil de reutilizar entre componentes de clase (HOCs y render props eran workarounds torpes).
  - Problema 2: Componentes de clase grandes mezclan lógica no relacionada en los mismos lifecycle methods.
  - Los hooks permiten extraer lógica stateful en funciones reutilizables.

- [ ] **34 — 🔑 El cursor de hooks (la idea clave)**
  - Cada componente tiene un array interno de "slots" de estado.
  - Un cursor (índice) avanza con cada llamada a un hook.
  - `useState` en la llamada 1 → slot[0]. `useState` en la llamada 2 → slot[1].
  - 🔑 **Crítico:** Si el orden de las llamadas cambia entre renders (por un `if`), el cursor desincroniza. Ahí está la razón técnica de la regla.
  ```js
  let hooks = []
  let cursor = 0
  
  function useState(initial) {
    const slot = cursor++
    if (hooks[slot] === undefined) hooks[slot] = initial
    const setState = (val) => { hooks[slot] = val; rerender() }
    return [hooks[slot], setState]
  }
  ```

- [ ] **35 — `useState` completo**
  - Acepta valor inicial o función inicializadora (lazy init).
  - El setter acepta valor directo o función updater: `setCount(c => c + 1)`.

- [ ] **36 — Batching de múltiples `setState`**
  - Sin batching: 3 `setState` en un handler → 3 re-renders.
  - Con batching: se acumulan en un microtask/flush y se procesan juntos → 1 re-render.
  - ⚡ **Oportunidad:** Implementar batching correctamente es lo que diferencia a un renderer toy de uno usable.

- [ ] **37 — `useReducer`**
  - `useState` pero el estado se actualiza via `dispatch(action)` → `reducer(state, action)`.
  - Implementa encima de `useState`: `const [state, dispatch] = useReducer(reducer, initial)`
  - Cuándo preferirlo: cuando el siguiente estado depende del anterior de formas complejas.

- [ ] **38 — `useEffect`: registro de efectos**
  - Después de cada render, ejecuta las funciones registradas con `useEffect`.
  - "Efecto secundario" = cualquier cosa que interactúa con el mundo exterior (fetch, DOM, subscripción).

- [ ] **39 — Array de dependencias en `useEffect`**
  - Sin deps `[]`: corre en cada render.
  - Con `[]` vacío: corre solo al montar.
  - Con `[a, b]`: corre cuando `a` o `b` cambian (shallow compare).
  - Implementa la comparación: recorre el array y compara con `Object.is`.

- [ ] **40 — Cleanup en `useEffect`**
  - Si retornas una función, se ejecuta antes del próximo efecto o al desmontar.
  - 🔑 **Crítico:** Sin cleanup, cada render acumula listeners/subscripciones → memory leak clásico.

- [ ] **41 — `useLayoutEffect`**
  - Igual que `useEffect` pero se ejecuta síncrono después del DOM, antes del paint.
  - Cuándo usarlo: cuando necesitas leer dimensiones del DOM y ajustar UI antes de que el usuario vea nada.

- [ ] **42 — `useRef`**
  - Retorna `{ current: value }` — el mismo objeto en cada render.
  - No causa re-render al mutar `.current`.
  - Dos usos: (1) referenciar nodos del DOM, (2) persistir valores mutables entre renders.

- [ ] **43 — `useMemo`**
  - `useMemo(fn, deps)` → corre `fn`, guarda el resultado. Solo recalcula si `deps` cambian.
  - Cuándo usarlo de verdad: computaciones costosas o para estabilizar referencias de objetos/arrays.

- [ ] **44 — `useCallback`**
  - `useCallback(fn, deps)` === `useMemo(() => fn, deps)`
  - Su único propósito: retornar la misma referencia de función si deps no cambiaron.
  - ⚡ **Oportunidad:** Entender que `useCallback` no "hace funciones más rápidas" elimina el 80% de su mal uso.

- [ ] **45 — `useContext`**
  - Lee el valor del contexto más cercano en el árbol.
  - Re-renderiza el componente cuando el valor del Provider cambia.

- [ ] **46 — Hooks personalizados**
  - Una función que empieza con `use` y llama otros hooks.
  - Implementa: `useLocalStorage`, `useDebounce`, `usePrevious`, `useToggle`.
  - ⚡ **Oportunidad:** La capacidad de extraer y reutilizar lógica stateful es la razón de ser de los hooks.

- [ ] **47 — 🔑 Stale closures: el bug más común de hooks**
  - Un efecto "captura" el valor de una variable en el momento en que se creó.
  - Si el estado cambia pero el efecto no se re-registra, sigue viendo el valor viejo.
  - Solución: incluir la variable en deps, o usar `useRef` para el valor siempre-actual.

---

## Fase 6 — Context, Portals y Patrones Avanzados

> **Concepto clave:** Las APIs avanzadas de React no son features separados — son consecuencias del modelo de árbol. Entender el árbol te explica por qué estas APIs existen y cuándo usarlas.
>
> **Al terminar esta fase deberías poder responder:** ¿Cuándo usar Context y cuándo usar un estado global externo? ¿Por qué los portals no rompen el Context?

- [ ] **48 — `createContext` y `Provider`**
  - El contexto es un objeto con un `Provider` y un valor que "baja" por el árbol sin prop drilling.
  - Implementa: al renderizar, cada componente puede "suscribirse" al contexto actual del árbol.

- [ ] **49 — Propagación eficiente**
  - Un Context Provider solo re-renderiza a los consumidores, no a todos los hijos.
  - 🔑 **Crítico:** Si pones un objeto nuevo como `value` en cada render del Provider, re-renderizas todos los consumidores aunque los datos sean iguales. Solución: `useMemo` en el value.

- [ ] **50 — Context + `useReducer` = estado global simple**
  - Patrón: un Context provee `[state, dispatch]` desde un `useReducer`.
  - Cuándo esto es suficiente vs cuándo necesitas Zustand/Redux.

- [ ] **51 — Portals**
  - Renderiza un subárbol de React en un nodo DOM diferente al padre.
  - Caso clásico: modales, tooltips, dropdowns que necesitan escapar del `overflow: hidden`.
  - 🔑 **Crítico:** Aunque el nodo DOM está en otro lugar, el Portal sigue siendo parte del árbol de React → Context y eventos siguen funcionando normalmente.

- [ ] **52 — Error Boundaries**
  - Componente de clase con `componentDidCatch` y `getDerivedStateFromError`.
  - Captura errores en el render de sus hijos → muestra fallback en lugar de romper toda la app.
  - ⚡ **Oportunidad:** Son los únicos componentes que deben ser clases aún en React moderno.

- [ ] **53 — `forwardRef`**
  - Por defecto, los refs no pueden pasarse como props a componentes funcionales.
  - `forwardRef` envuelve el componente y expone el ref hacia el nodo interno que quieras.

- [ ] **54 — `useImperativeHandle`**
  - Controla exactamente qué expone un ref hacia el componente padre.
  - Expones una API: `{ focus, reset }` en lugar de el nodo DOM completo.

- [ ] **55 — `React.lazy` y `Suspense` básico**
  - `lazy(() => import('./Component'))` → carga el bundle solo cuando se necesita.
  - `Suspense` muestra un fallback mientras el componente carga.
  - ⚡ **Oportunidad:** Code splitting es una de las optimizaciones de performance más impactantes y menos usadas correctamente.

- [ ] **56 — Compound Components**
  - Patrón: un componente padre gestiona estado, hijos lo consumen via Context.
  - Ejemplo: `<Select>` / `<Select.Option>` / `<Select.Trigger>`.
  - APIs declarativas que parecen "parte del lenguaje".

- [ ] **57 — Render Props**
  - Pasar una función como prop para inyectar UI desde afuera.
  - Pre-hooks era el patrón para reutilizar lógica stateful. Hoy sigue siendo válido en casos específicos.

- [ ] **58 — Higher Order Components (HOC)**
  - Función que recibe un componente y retorna uno nuevo con lógica añadida.
  - `withAuth(Component)`, `withTheme(Component)`.
  - Entiende sus limitaciones (ref forwarding, prop collision) que motivaron los hooks.

- [ ] **59 — Memoización de componentes: `React.memo`**
  - Envuelve un componente funcional. Solo re-renderiza si sus props cambiaron (shallow compare).
  - Cuándo usarlo de verdad vs cuándo es optimización prematura.

---

## Fase 7 — Fiber y Reconciliación Profunda

> **Concepto clave:** Fiber es la reescritura completa del core de React (2017) que hizo posible el renderizado asíncrono. Es una estructura de datos (linked list) que permite pausar, priorizar y reanudar trabajo de render.
>
> **Al terminar esta fase deberías poder responder:** ¿Qué es el "Concurrent Mode" y por qué requirió reescribir React desde cero?

- [ ] **60 — 🔑 La estructura de un Fiber node**
  ```js
  {
    type,           // 'div', MyComponent, etc.
    key,
    child,          // primer hijo
    sibling,        // siguiente hermano
    return,         // padre
    stateNode,      // nodo DOM real o instancia de clase
    memoizedState,  // lista de hooks
    pendingProps,
    memoizedProps,
    flags,          // qué operaciones hacer en commit
    lanes,          // prioridad del trabajo
  }
  ```
  - El árbol se recorre como un linked list, no como recursión. Esto permite pausarlo.

- [ ] **61 — `beginWork` y `completeWork`**
  - `beginWork`: procesa un Fiber, crea/diff sus hijos, retorna el primer hijo.
  - `completeWork`: un Fiber sin más hijos por procesar. Crea/actualiza el nodo DOM.
  - El work loop alterna entre bajar (`beginWork`) y subir (`completeWork`).

- [ ] **62 — Render phase vs Commit phase**
  - **Render phase**: construye el "work in progress" tree. Puede pausarse/cancelarse. Es puro (sin side effects).
  - **Commit phase**: aplica los cambios al DOM. No puede interrumpirse. Llama lifecycle methods y effects.
  - 🔑 **Crítico:** Este es el motivo por el que el cuerpo de un componente debe ser puro — puede ejecutarse múltiples veces antes de que React decida "commitear".

- [ ] **63 — Work loop y time slicing**
  - React divide el trabajo en unidades. Después de cada unidad, verifica si el navegador necesita hacer algo urgente.
  - Si hay trabajo urgente, pausa el render → el navegador atiende el evento → React continúa.
  - Implementación real: usa `MessageChannel` (en lugar de `setTimeout`) para dar control al navegador entre chunks.

- [ ] **64 — Priority lanes (simplificado)**
  - No todo trabajo es igual de urgente. Un click del usuario es más urgente que una actualización de fondo.
  - React asigna "lanes" (prioridades) a cada actualización.
  - Actualizaciones de alta prioridad pueden interrumpir las de baja prioridad.

- [ ] **65 — `useTransition` y `startTransition`**
  - Marca una actualización como "no urgente" (baja prioridad).
  - UI permanece responsive durante la transición.
  - `isPending` → puedes mostrar un spinner sin bloquear el input.
  - ⚡ **Oportunidad:** Saber cuándo y por qué usar esto separa a los developers que entienden concurrent React de los que no.

- [ ] **66 — Batching automático (React 18)**
  - React 17: batching solo en event handlers síncronos.
  - React 18: batching en todo — Promises, setTimeout, eventos nativos.
  - Por qué importa: menos re-renders sin hacer nada.

- [ ] **67 — `useDeferredValue`**
  - Difiere la actualización de un valor hasta que el navegador esté libre.
  - Alternativa a `useTransition` cuando no controlas el código que dispara la actualización.

- [ ] **68 — Hydration: reconciliar HTML del servidor**
  - El servidor envía HTML estático. React lo "hidrata": toma el DOM existente y lo adopta como su árbol.
  - En lugar de borrar y recrear, React reconcilia — preserva el HTML del servidor.
  - Base de Next.js, Remix, y cualquier framework SSR.

- [ ] **69 — 🔑 Stale closures a fondo: `useRef` como solución**
  - El problema: un efecto registrado en el render 1 siempre ve el estado del render 1.
  - La solución: guardar el valor actual en un ref y leer `ref.current` dentro del efecto.
  - Patrón para event listeners que necesitan el estado más reciente.

- [ ] **70 — El Scheduler de Fiber**
  - Fiber implementa su propio scheduler de tareas.
  - Usa `requestIdleCallback` donde está disponible, con polyfill via `MessageChannel`.
  - Implementa una versión simplificada: cola de tareas con prioridades y tiempo límite por frame.

---

## Fase 8 — Proyecto Final e Integración

> **Concepto clave:** La prueba real de entender algo es poder construir las herramientas que otros usan sin pensar. Esta fase conecta todo lo anterior con el ecosistema real.
>
> **Al terminar esta fase deberías poder responder:** ¿Cómo funciona Next.js por dentro? ¿Qué hace Zustand que `useReducer` + Context no hace bien?

### Extiende tu React con el ecosistema

- [ ] **71 — Mini router: History API**
  - `window.history.pushState` cambia la URL sin recargar la página.
  - `popstate` event detecta navegación hacia atrás/adelante.
  - Implementa `<Router>`, `<Route>`, `<Link>`, y `useNavigate` sobre esto.
  - ⚡ **Oportunidad:** Entender la History API hace que React Router, Next.js/app router, y TanStack Router sean completamente transparentes.

- [ ] **72 — Mini estado global (tipo Zustand)**
  - Un store es un objeto con estado, un setter, y un sistema de subscripción.
  - Los componentes se subscriben al store y re-renderizan cuando cambia el estado relevante.
  - Diferencia clave vs Context: el store vive fuera del árbol de React → no causa re-renders en cascada.
  ```js
  function createStore(initialState) {
    let state = initialState
    const listeners = new Set()
    return {
      getState: () => state,
      setState: (updater) => {
        state = updater(state)
        listeners.forEach(l => l())
      },
      subscribe: (listener) => {
        listeners.add(listener)
        return () => listeners.delete(listener)
      }
    }
  }
  ```

- [ ] **73 — `useSyncExternalStore` (React 18)**
  - El hook oficial para subscribirse a stores externos de forma segura con Concurrent Mode.
  - Entiende por qué el patrón manual de subscribe + forceUpdate tenía bugs con Fiber.

- [ ] **74 — Server Components: el concepto**
  - Un Server Component se renderiza en el servidor → produce un "payload" serializable.
  - El cliente recibe ese payload y lo hidrata sin necesidad de re-ejecutar el componente.
  - Sin estado, sin efectos, sin JS enviado al cliente.
  - 🔑 **Crítico:** RSC no es SSR. SSR renderiza HTML. RSC serializa el árbol de React.

- [ ] **75 — Implementa un renderer alternativo**
  - `react-reconciler` permite crear renderers para cualquier target, no solo DOM.
  - Implementa un renderer que genere JSON, strings, o canvas.
  - ⚡ **Oportunidad:** React Native, React Three Fiber, Ink (CLI) son todos renderers alternativos.

- [ ] **76 — Testing de tu reconciler**
  - Escribe tests unitarios para: `createElement`, `render`, `diff`, `patch`, hooks.
  - Usa Jest + JSDOM para simular el navegador.
  - Una función bien testeada es una función bien entendida.

- [ ] **77 — Conecta a React DevTools**
  - React DevTools busca `window.__REACT_DEVTOOLS_GLOBAL_HOOK__` al cargar.
  - Si lo encuentras, puedes registrar tu renderer y obtener el inspector de componentes gratis.
  - ⚡ **Oportunidad:** Muy pocos developers saben que esto existe. Hacerlo funcionar es impresionante.

- [ ] **78 — Benchmark vs React real**
  - Mide tu implementación vs React en: render inicial de 1000 nodos, actualizaciones de listas, renders anidados profundos.
  - Usa `performance.now()` y Chrome DevTools Performance panel.
  - El objetivo no es ganar — es entender dónde y por qué React es más rápido.

- [ ] **79 — Lee el source de React**
  - Repositorio: `github.com/facebook/react`
  - Archivos clave: `packages/react/src/ReactHooks.js`, `packages/react-reconciler/src/ReactFiber.js`, `packages/react-dom/src/client/ReactDOMRoot.js`
  - 🔑 **Crítico:** Leer código de producción de alto nivel es una habilidad que se entrena. Empieza aquí.

- [ ] **80 — Profiling y flamegraphs**
  - React DevTools Profiler: graba renders, muestra qué componentes re-renderizaron y por qué.
  - Chrome Performance panel: flamegraph completo incluyendo el trabajo de Fiber.
  - ⚡ **Oportunidad:** Saber leer un flamegraph es la habilidad #1 de performance que menos developers tienen.

---

## Fase 9 — Conceptos Web Críticos Transversales

> Estos conceptos no son específicos de React pero son fundamentales para cualquier developer senior. Los incluyo aquí porque construir React desde cero los toca naturalmente.

- [ ] **81 — El Event Loop a fondo**
  - Call stack, task queue (macrotasks), microtask queue (Promises), y el render step.
  - Por qué los microtasks (`.then`, `queueMicrotask`) tienen prioridad sobre los macrotasks (`setTimeout`).
  - 🔑 **Crítico:** El batching de React, los efectos, y el scheduling de Fiber son consecuencias directas del Event Loop.

- [ ] **82 — Memory management en JS**
  - Mark and sweep: el GC recorre el grafo de referencias desde el root y libera lo inalcanzable.
  - Memory leaks clásicos: listeners no removidos, closures que retienen grandes estructuras, referencias en Sets/Maps.
  - Cómo usar el Memory panel de Chrome DevTools.

- [ ] **83 — Web Workers**
  - JS es single-threaded. Los Web Workers corren en un hilo separado.
  - Communicación via `postMessage` (structured clone del state).
  - Por qué React no puede correr en un Worker (necesita acceso al DOM), pero sí puede hacer trabajo de diff ahí.

- [ ] **84 — `WeakMap` y `WeakRef`**
  - `WeakMap` permite asociar datos a objetos sin prevenir su garbage collection.
  - React usa `WeakMap` internamente para guardar Fiber data asociada a nodos DOM.
  - ⚡ **Oportunidad:** Entender referencias débiles es raro en el ecosistema JS.

- [ ] **85 — Módulos ES: estático vs dinámico**
  - `import` estático: el bundler puede hacer tree shaking.
  - `import()` dinámico: carga lazy, retorna Promise — la base de `React.lazy`.
  - Qué es tree shaking y por qué los side effects en módulos lo rompen.

- [ ] **86 — HTTP/2 y loading de assets**
  - HTTP/1.1: 6 conexiones paralelas por dominio. Los bundles grandes eran necesarios.
  - HTTP/2: multiplexing → múltiples recursos en una conexión. Code splitting se vuelve más viable.
  - Por qué el tamaño de bundle sigue importando aunque sea HTTP/2.

- [ ] **87 — Core Web Vitals**
  - LCP (Largest Contentful Paint): velocidad de carga percibida.
  - FID/INP (Interaction to Next Paint): responsividad a interacciones.
  - CLS (Cumulative Layout Shift): estabilidad visual.
  - ⚡ **Oportunidad:** Optimizar React apps para CWV requiere entender hydration, Suspense, y Fiber a fondo.

- [ ] **88 — Accesibilidad y el árbol de accesibilidad**
  - El navegador construye un árbol de accesibilidad paralelo al DOM.
  - `aria-*` attributes, roles semánticos, gestión de foco.
  - Por qué los frameworks que generan `<div>` para todo son un problema real.

- [ ] **89 — Content Security Policy (CSP)**
  - Qué bloquea: scripts inline, eval, recursos de orígenes no autorizados.
  - Por qué `dangerouslySetInnerHTML` es peligroso y cuándo es la única opción.
  - Cómo los frameworks SSR y los styled-components chocan con CSP estricto.

- [ ] **90 — CORS y el modelo de seguridad del navegador**
  - Same-origin policy: por qué `fetch` a otro dominio falla sin cabeceras CORS.
  - Preflight requests, credenciales, y por qué confundir CORS con autenticación es un bug de seguridad.

---

## Fase 10 — Puntos de Oportunidad: El 1%

> Estos son los conceptos que separan a un developer muy bueno de uno excepcional. La mayoría de teams no tiene a nadie que los entienda.

- [ ] **91 — Implementa `Suspense` para data fetching**
  - El patrón "throw a Promise": si un componente necesita datos que no están listos, lanza una Promise.
  - Suspense la captura y muestra el fallback hasta que se resuelve.
  - La base de React Query, SWR, y el data fetching en RSC.

- [ ] **92 — Streaming SSR**
  - En lugar de esperar a que todo el HTML esté listo, envía chunks al cliente conforme se generan.
  - `renderToPipeableStream` de React + HTTP chunked transfer encoding.
  - Cómo Suspense en el servidor determina qué se puede streamear primero.

- [ ] **93 — Islands Architecture**
  - La mayoría del HTML es estático. Solo los componentes interactivos ("islands") necesitan JS.
  - Por qué frameworks como Astro, Fresh, y Marko usan este modelo.
  - Cómo implementarlo encima de tu propio renderer.

- [ ] **94 — Signals (el modelo alternativo)**
  - Solid.js, Preact Signals, Vue 3: reactividad granular sin Virtual DOM.
  - Una Signal re-renderiza exactamente el nodo que la consume, no el componente entero.
  - Compara el modelo de React (re-render del componente completo + reconciliación) vs Signals (actualización quirúrgica).
  - ⚡ **Oportunidad:** El debate React vs Signals es el más importante en frontend 2024-2025. Entenderlo requiere haber construido ambos.

- [ ] **95 — Contribuye al ecosistema**
  - Documenta lo que aprendiste: escribe un blog post, un repo, o un video.
  - Abre un issue o PR en una librería que uses y que ahora entiendes.
  - La hiperespecialización vale el doble cuando puedes transferirla a otros.

---

## Recursos Clave

### Source code que leer (en este orden)

| Recurso | Por qué |
|---|---|
| [preact/src](https://github.com/preactjs/preact/tree/main/src) | Implementación de React en ~3KB. Ideal para empezar |
| [react/packages/react-reconciler](https://github.com/facebook/react/tree/main/packages/react-reconciler) | El corazón del diff algorithm y Fiber |
| [react/packages/scheduler](https://github.com/facebook/react/tree/main/packages/scheduler) | El scheduler de tareas de Fiber |
| [buildyourownreact.com](https://pomb.us/build-your-own-react/) | Tutorial de referencia (Pomber) — léelo después de tener tu propia versión |

### Artículos fundamentales

| Artículo | Concepto |
|---|---|
| "React Fiber Architecture" — Andrew Clark | La motivación y diseño de Fiber |
| "A deep dive into React Fiber" — Max Koretskyi | Internals detallados |
| "The how and why on React's usage of linked list in Fiber" | La estructura de datos |
| "Making sense of React Hooks" — Dan Abramov | La filosofía detrás de los hooks |

### Herramientas de debugging

| Herramienta | Uso |
|---|---|
| React DevTools Profiler | Qué componente re-renderizó y cuánto tomó |
| Chrome Performance panel | Flamegraph completo del work loop de Fiber |
| Chrome Memory panel | Detectar memory leaks en tu implementación |
| `why-did-you-render` | Detecta re-renders innecesarios |

---

## Checklist de Conceptos Dominados

Al terminar el roadmap, deberías poder explicar estos conceptos **sin googlear** y con ejemplos concretos:

- [ ] Qué es el Virtual DOM y por qué no siempre es "más rápido"
- [ ] Cómo funciona el algoritmo de diff y por qué las keys son críticas
- [ ] Por qué los hooks no pueden usarse en condicionales (razón técnica)
- [ ] Qué es un Fiber node y cómo el linked list permite pausar renders
- [ ] La diferencia entre render phase y commit phase
- [ ] Qué es un stale closure y cómo prevenirlo con `useRef`
- [ ] Cuándo usar Context, cuándo un store externo, y cuándo `useState` local
- [ ] Cómo funciona la delegación de eventos de React
- [ ] Qué hace `React.memo` y cuándo es optimización prematura
- [ ] Por qué `useEffect` con `[]` no es `componentDidMount`
- [ ] Qué es hydration y cómo difiere de SSR tradicional
- [ ] Cómo el Event Loop afecta el comportamiento de hooks y efectos

---

> _"No entiendes algo de verdad hasta que puedes construirlo."_ — Richard Feynman (adaptado)
