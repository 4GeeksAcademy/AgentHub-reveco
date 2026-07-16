# Guía de Diseño — AgentHub Admin Panel

## Principios visuales
Panel profesional, limpio, estilo SaaS B2B (referencia: dashboards tipo Stripe/Linear/Vercel). Debe sentirse listo para producción, no un mockup genérico.

## Stack visual
- Tailwind CSS vía CDN — sin CSS personalizado, sin atributos `style` inline.
- Iconos: set consistente (SVG inline tipo Heroicons).
- Interactividad: JavaScript vanilla únicamente — sin frameworks, sin jQuery, sin build tools.

## Paleta de color
- **Modo claro:** fondo `slate-50`/`white`, texto `slate-900`, bordes `slate-200`.
- **Modo oscuro:** fondo `slate-900`, texto `slate-100`, bordes `slate-700` (vía utilidades `dark:`).
- **Acentos por métrica:** ingresos → emerald, pérdidas → rose, agentes activos → blue, agentes fallando → amber.
- **Estados (badges):** activo → verde, inactivo → gris, fallando → rojo.

## Tipografía
- Fuente sans-serif del sistema (default de Tailwind).
- Jerarquía: títulos de sección `text-2xl font-semibold`; subtítulos `text-sm text-slate-500`; cuerpo `text-sm`.

## Layout
- Sidebar fijo a la izquierda (~240–260px), persistente en las 6 secciones, con indicador visual de sección activa.
- Topbar con el toggle de modo oscuro/claro.
- Contenido principal con padding consistente y ancho máximo contenido en pantallas grandes.

## Componentes reutilizables
- **Tarjeta de métrica:** icono + etiqueta + valor, sombra sutil, esquinas redondeadas.
- **Tabla:** encabezado con fondo sutil, filas con hover, alineación consistente por columna.
- **Dropdown de acciones:** botón de tres puntos (⋮), menú flotante, se cierra al hacer clic fuera.
- **Modal:** overlay semitransparente, tarjeta centrada, se cierra con botón X y clic en el backdrop.
- **Badge:** pill de color según estado o tipo.
- **Lista colapsable de skills:** chevron que rota, transición suave (`transition duration-200`).

## Modo oscuro
Se implementa alternando la clase `dark` en `<html>`, combinada con utilidades `dark:` de Tailwind en cada componente. El estado elegido debe conservarse al navegar entre secciones.

## Responsividad
Prioridad en desktop (uso típico de un panel admin), con adaptación razonable a tablet. Mobile-first no es requisito.
