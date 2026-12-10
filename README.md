# 🎫 HelpDesk IT — Sistema de Tickets de Soporte

Sitio web multipágina para **registrar, organizar y hacer seguimiento de tickets de soporte técnico**. Centraliza en un solo lugar las incidencias de IT de una organización (hardware, software, redes, accesos), evitando los pedidos perdidos entre correos, chats y llamadas.

> **Proyecto Integrador de Cursada** · Programación Web I
> Tecnicatura Universitaria en Programación de Sistemas · **UCES**

---

## 🌐 Enlaces

| | |
|---|---|
| 📦 **Repositorio (código fuente)** | https://github.com/choonaaa/ProyectoWEB |
| 🚀 **Sitio publicado (GitHub Pages)** | https://choonaaa.github.io/ProyectoWEB/ |

---

## ✨ Funcionalidades

- **Página de inicio** con la propuesta de valor y el flujo del ticket (Reportar → Seguir → Resolver).
- **Tablero Kanban interactivo**: las tarjetas se generan dinámicamente desde un arreglo de objetos, con color según su prioridad, y se pueden **mover entre columnas** (Nuevo → En Progreso → Resuelto) y **borrar**.
- **Contador de tickets por columna** (ej: *Nuevo (3)*).
- **Filtros** por categoría y prioridad, y **buscador** de tickets en tiempo real.
- **Alta de tickets** desde el formulario, con **persistencia** en `localStorage`.
- **Formulario accesible** de registro de incidencias con **validación visual en tiempo real** (campos en rojo/verde según sean válidos).
- **Modo oscuro / claro** 🌙 con preferencia recordada.
- **Integración de API pública** (Open-Meteo): panel "Clima actual" con el tiempo en tiempo real (`fetch` + `async/await`).
- **Menú hamburguesa** funcional en dispositivos móviles.
- **Diseño adaptable** (responsive) a escritorio, tablet y celular.

---

## 🛠️ Tecnologías y responsabilidades

El proyecto respeta la **separación de responsabilidades** del desarrollo del lado del cliente:

| Tecnología | Responsabilidad | Dónde |
|------------|-----------------|-------|
| **HTML5** | Estructura y semántica del contenido | `*.html` |
| **CSS3** | Diseño visual y adaptabilidad (Flexbox + Media Queries) | `recursos/style.css` |
| **JavaScript** | Lógica e interactividad (Vanilla JS, sin librerías) | `recursos/funciones.js` |

---

## 📁 Estructura del proyecto

```
.
├── index.html            # Página de inicio (presentación)
├── tablero.html          # Servicios + tablero Kanban interactivo
├── nuevo-ticket.html     # Formulario de registro de incidencias
├── recursos/
│   ├── style.css         # Hoja de estilos unificada
│   └── funciones.js      # Lógica de interactividad
├── imagenes/
│   └── hero-soporte.png  # Recursos multimedia
└── README.md
```

## 🧩 Fases del proyecto

El desarrollo se dividió en tres fases:

1. **Fase 1 — Planificación y HTML5:** análisis funcional, arquitectura cliente-servidor, wireframes y estructura semántica.
2. **Fase 2 — CSS y diseño adaptable:** modelo de caja, maquetación con **Flexbox** y responsive con **Media Queries** (breakpoints de 720px y 480px).
3. **Fase 3 — Interactividad (JS):** menú táctil, validación de formulario en tiempo real y el módulo Kanban (arrays, funciones, condicionales y bucles).

---

## ⚙️ Documentación de las funcionalidades JavaScript

Toda la lógica vive en **`recursos/funciones.js`** (Vanilla JS, sin librerías), cargado antes de cerrar `</body>`. Se respetan las buenas prácticas pedidas:

- **Sin manejadores inline** (`onclick`, `onsubmit`…): todos los eventos se enlazan con `addEventListener`.
- **Carga diferida**: la inicialización corre dentro del evento `window.load`, garantizando que el DOM esté completo antes de manipularlo.

```javascript
window.addEventListener("load", iniciar);

function iniciar() {
    initTema();        // Modo oscuro / claro
    initMenuMovil();   // Menú hamburguesa
    initValidacion();  // Validación del formulario
    initTablero();     // Mini-Kanban de tickets
}
```

### 1. Menú táctil móvil — `initMenuMovil()`
Escucha el `click` sobre el botón hamburguesa y usa **`classList.toggle("abierto")`** para mostrar u ocultar el menú en pantallas chicas. Actualiza `aria-expanded` para accesibilidad.

### 2. Validación visual del formulario — `initValidacion()` / `validarCampo()`
Escucha en tiempo real los eventos **`input`** y **`change`** de cada campo. Usando `checkValidity()`:
- Si el dato es **inválido o está vacío** → aplica la clase `campo-error` (fondo rojo).
- Si es **válido** → aplica `campo-ok` (fondo verde).

Al enviar (`submit`), si hay errores los marca y **evita el envío** (`preventDefault()`); si está todo bien, crea el ticket y muestra un mensaje de éxito. El formulario usa `novalidate` para que la validación la controle íntegramente JavaScript.

### 3. Módulo de lógica — Mini-Kanban de tickets
El corazón de la interactividad. Los tickets se guardan en un **arreglo de objetos** (el "modelo" de datos):

```javascript
var ticketsBase = [
    { id: "TK-001", titulo: "...", categoria: "hardware", prioridad: "alta", estado: "nuevo" },
    // ...
];
```

| Función | Qué hace |
|---------|----------|
| `renderTablero()` | Recorre el arreglo con bucles `for` y **dibuja las tarjetas** en la columna que corresponde a su `estado`. Actualiza el contador de cada columna (ej: *Nuevo (3)*). |
| `crearTarjeta(ticket)` | Construye el elemento DOM de una tarjeta (`createElement`, `appendChild`), con **color según prioridad** y los botones de acción. |
| `moverTicket(ticket, dir)` | Con un **condicional**, cambia el `estado` del ticket (Nuevo → En Progreso → Resuelto) y vuelve a renderizar. |
| `borrarTicket(ticket)` | Pide confirmación y elimina el ticket del arreglo con `splice()`. |
| `pasaFiltros(ticket)` | Decide si un ticket se muestra según los **filtros** (categoría/prioridad) y la **búsqueda** por texto. |

### 4. Crear tickets con persistencia — `crearTicketDesdeFormulario()` + `localStorage`
Al enviar el formulario con datos válidos, se genera un **ID automático** (`generarId()`), se crea el objeto ticket y se guarda en **`localStorage`** del navegador. El tablero lee esos datos al cargar (`cargarTickets()`), por lo que el ticket nuevo aparece en la columna *Nuevo* y **persiste** aunque se cierre la página. Los movimientos y borrados también se guardan (`guardarTickets()`).

> ℹ️ Al ser un sitio estático (sin servidor), los tickets se almacenan en el navegador de cada usuario mediante `localStorage` — la solución estándar para persistencia en el front-end.

### 5. Modo oscuro / claro — `initTema()`
Un botón 🌙 / ☀️ en la cabecera alterna el atributo `data-theme="dark"` en `<html>`. El tema se implementa con **variables CSS** (una sola redefinición de colores cambia todo el sitio) y la preferencia del usuario se recuerda en `localStorage`.

### 6. Consumo de API pública — `initDiagnostico()` / `cargarClima()`
En la página de nuevo ticket, el panel **"Clima actual"** consume el clima en tiempo real desde la API pública **[Open-Meteo](https://open-meteo.com/)** (gratuita y sin API key) usando **`fetch` + `async/await`**:

```javascript
async function cargarClima(contenedor) {
    try {
        var url = "https://api.open-meteo.com/v1/forecast?latitude=" + LAT +
                  "&longitude=" + LON + "&current_weather=true";
        var respuesta = await fetch(url);                      // petición
        if (!respuesta.ok) throw new Error("estado " + respuesta.status);
        var datos = await respuesta.json();                    // procesa el JSON
        var clima = datos.current_weather;
        contenedor.innerHTML =                                 // inyecta en el DOM
            '<li><strong>Ciudad:</strong> ' + CIUDAD + '</li>' +
            '<li><strong>Temperatura:</strong> ' + clima.temperature + ' °C</li>' +
            '<li><strong>Viento:</strong> ' + clima.windspeed + ' km/h</li>' +
            '<li><strong>Estado:</strong> ' + descripcionClima(clima.weathercode) + '</li>';
    } catch (error) {
        contenedor.innerHTML = '<li>No se pudo obtener el clima en este momento.</li>';
    }
}
```

Al cargar la página se hace la petición, se **procesa la respuesta JSON** y se **inyectan dinámicamente en el DOM** la temperatura, el viento y el estado del tiempo. La función `descripcionClima()` traduce el código numérico del tiempo a un texto legible. El bloque `try/catch` maneja los posibles errores (sin conexión o API caída) sin romper la página.

---
