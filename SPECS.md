# SPECS.md — AgentHub Admin Panel (Prototipo HTML)

## 1. Descripción del producto

**AgentHub** es una plataforma SaaS donde empresas alquilan agentes de IA — asistentes preconfigurados que pueden equiparse con distintas *skills* (navegar por la web, leer documentos, gestionar calendarios, enviar emails, analizar datos) y desplegarse para tareas de negocio específicas.

Este documento especifica el **panel de administración interno** de AgentHub. El usuario de este panel es el **administrador de la plataforma** (equipo operativo interno de AgentHub), no un cliente final. Su trabajo es supervisar usuarios registrados, agentes activos, el catálogo de skills disponibles, los contratos de alquiler y los errores de ejecución de los agentes en toda la plataforma.

El entregable es un **prototipo frontend estático**: no hay backend ni llamadas a API en esta etapa. Todos los datos que se muestran están hardcodeados directamente en el HTML/JS, usando como referencia de contenido los archivos en `data/*.json` (`users.json`, `agents.json`, `skills.json`, `contracts.json`, `errors.json`, `dashboard.json`).

## 2. Stack tecnológico y restricciones

- **Markup:** HTML5 semántico.
- **Estilos:** Tailwind CSS vía CDN únicamente. Sin archivos CSS propios, sin atributos `style` inline.
- **Interactividad:** JavaScript vanilla únicamente. Sin frameworks (React, Vue, etc.), sin jQuery, sin herramientas de build.
- **Datos:** hardcodeados en el markup/JS. Sin fetch a API, sin backend.
- **Estructura de archivos:** un único `index.html`, o varios HTML enlazados (uno por sección).
- **Modo oscuro:** implementado exclusivamente con utilidades `dark:` de Tailwind, alternando una clase `dark` en `<html>`.

## 3. Especificaciones por sección

### 3.1 Dashboard

1. Cuatro tarjetas de métrica en una cuadrícula responsive 2×2 (colapsa a 1 columna en mobile): **Ingresos totales** (icono de moneda, acento `emerald`), **Pérdida por descuentos/cupones** (icono de porcentaje, acento `rose`), **Agentes activos** (icono de rayo, acento `blue`) y **Agentes fallando** (icono de alerta, acento `amber`). Cada tarjeta tiene icono, etiqueta y valor hardcodeado (ver `dashboard.json`).
2. Las tarjetas usan sombra sutil (`shadow-sm`), esquinas redondeadas (`rounded-lg`) y el color de acento distinto por tipo de métrica descrito arriba.
3. Debajo de las tarjetas, un `div` de ancho completo con borde discontinuo (`border-dashed`) y una etiqueta centrada "Gráfico de actividad semanal" actúa como marcador de posición del gráfico (los datos de `weeklyActivity` en `dashboard.json` quedan disponibles para una futura implementación con librería de gráficos).
4. El grid de tarjetas es responsive: 1 columna en mobile, 2 columnas en tablet, 4 columnas en desktop.

### 3.2 Gestión de usuarios

1. Tabla con al menos 5 usuarios hardcodeados (columnas: nombre, email, plan, estado), basados en `users.json`.
2. El estado se muestra como badge de color: `active`=verde, `inactive`=gris, `suspended`=rojo.
3. Cada fila tiene un dropdown de acciones activado con un botón de tres puntos (⋮), con las opciones "Ver detalle" y "Eliminar".
4. "Ver detalle" abre un modal overlay con el registro completo del usuario (nombre, email, empresa, plan, estado, fecha de alta). El modal se cierra con un botón de cierre (X) y haciendo clic en el backdrop.

### 3.3 Gestión de agentes

1. Listado con al menos 4 agentes hardcodeados (nombre, propietario, badge de estado, lista de skills colapsada), basado en `agents.json`. Estado: `active`=verde, `inactive`=gris, `failing`=rojo.
2. Las skills de cada agente están ocultas por defecto; un control expandible (chevron) las revela con una transición suave (`transition-all duration-200`), y el chevron rota 180° al expandir. Un segundo clic las vuelve a colapsar.
3. Cada agente tiene un dropdown de acciones con "Configurar" y "Eliminar". "Configurar" abre un modal con el `systemPrompt` del agente dentro de un `<textarea>` editable.

### 3.4 Skills

1. Catálogo con al menos 4 skills hardcodeadas (nombre, descripción breve, número de agentes que la tienen habilitada actualmente), basado en `skills.json`, mostradas como tarjetas en una cuadrícula responsive.
2. Un bloque de texto breve dentro de la propia sección explica qué significa una "skill" en el contexto de AgentHub (una capacidad que se puede adjuntar a un agente, como navegar la web o leer documentos).
3. Cada skill tiene un dropdown de acciones con "Ver detalle" y "Eliminar".

### 3.5 Contrataciones de agentes

1. Tabla con al menos 4 contratos hardcodeados (cliente, agente alquilado, skills contratadas, fechas de inicio/fin, importe total pagado), basada en `contracts.json`, incluyendo un badge de estado (`active`/`expired`/`cancelled`).
2. Cada fila tiene un dropdown de acciones con "Ver detalle".
3. "Ver detalle" abre un modal con el desglose completo del contrato: cliente, agente, lista desglosada de skills contratadas con su precio individual, rango de fechas e importe total.

### 3.6 Log de errores

1. Registro con al menos 6 entradas hardcodeadas (timestamp, nombre del agente, tipo de error, descripción breve), basado en `errors.json`.
2. Los errores se categorizan visualmente por severidad usando badges con código de color: `low`=azul/gris, `medium`=ámbar, `high`=naranja, `critical`=rojo.
3. Cada entrada tiene un dropdown de acciones con "Ver detalle" (abre un modal con la traza/descripción completa del error) y "Marcar como resuelto" (actualiza visualmente el estado de la entrada en el DOM, sin persistencia real).

## 4. Inventario de componentes reutilizables

| Componente | Descripción | Aparece en |
|---|---|---|
| Sidebar | Navegación lateral persistente con las 6 secciones e indicador de sección activa | Todas las secciones |
| Topbar | Barra superior con título de la vista y el toggle de modo oscuro/claro | Todas las secciones |
| Tarjeta de métrica | Icono + etiqueta + valor, sombra sutil, color de acento | Dashboard |
| Tabla de datos | Encabezado con fondo sutil, filas con hover, columnas alineadas | Usuarios, Contrataciones, Log de errores |
| Dropdown de acciones | Botón ⋮, menú flotante, cierre al clic fuera | Usuarios, Agentes, Skills, Contrataciones, Log de errores |
| Modal | Overlay semitransparente, tarjeta centrada, cierre con botón X y clic en backdrop | Usuarios, Agentes, Contrataciones, Log de errores |
| Badge | Pill de color según estado/severidad/plan | Usuarios, Agentes, Contrataciones, Log de errores |
| Lista colapsable de skills | Chevron rotable, transición suave de expandir/colapsar | Gestión de agentes |
| Toggle de modo oscuro | Alterna clase `dark` en `<html>`, persiste al navegar entre secciones | Topbar (global) |

## 5. Criterios de aceptación

1. Las 6 secciones (Dashboard, Gestión de usuarios, Gestión de agentes, Skills, Contrataciones de agentes, Log de errores) son accesibles desde la sidebar, y la sección activa queda visualmente indicada.
2. El toggle de modo oscuro/claro cambia todos los elementos visibles del panel usando utilidades `dark:` de Tailwind, y el modo elegido se conserva al navegar entre secciones.
3. El Dashboard muestra las 4 tarjetas de métrica con valores hardcodeados y el placeholder del gráfico de actividad semanal.
4. La tabla de usuarios muestra al menos 5 filas, y el dropdown de cada fila abre correctamente con las opciones "Ver detalle" y "Eliminar".
5. Al elegir "Ver detalle" en un usuario se abre un modal con su registro completo; el modal se cierra con el botón de cierre y al hacer clic en el backdrop.
6. El listado de agentes muestra al menos 4 agentes con sus skills colapsadas por defecto; el control expandible las revela con una transición suave y las vuelve a colapsar al hacer clic de nuevo.
7. El dropdown de cada agente permite abrir el modal "Configurar", que muestra el system prompt en un `<textarea>` editable.
8. El catálogo de Skills muestra al menos 4 skills con nombre, descripción y conteo de agentes, junto con la explicación del concepto de "skill" dentro del panel.
9. La tabla de Contrataciones muestra al menos 4 contratos, y el modal "Ver detalle" desglosa las skills contratadas junto a su precio individual.
10. El Log de errores muestra al menos 6 entradas con badges de color según severidad, y la acción "Marcar como resuelto" actualiza visualmente el estado de la entrada.
11. Todos los dropdowns de acciones se cierran automáticamente al hacer clic fuera de su área.
12. Todos los modales se cierran al hacer clic en el backdrop, además de su botón de cierre.
13. Ningún elemento usa CSS personalizado ni atributos `style` inline — todos los estilos se aplican mediante clases de Tailwind cargado vía CDN.
14. Toda la interactividad (dropdowns, modales, colapsables, dark mode) está implementada exclusivamente con JavaScript vanilla, sin frameworks ni librerías externas.

## 6. Fuente de datos de referencia

Los valores hardcodeados en el HTML deben ser consistentes con los datasets de ejemplo en `data/users.json`, `data/agents.json`, `data/skills.json`, `data/contracts.json`, `data/errors.json` y `data/dashboard.json`. Estos archivos no se consumen dinámicamente (no hay fetch) — sirven como fuente de verdad al momento de escribir los datos directamente en el markup.
