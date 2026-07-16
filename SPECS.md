# SPECS - AgentHub Admin Panel

## 1. Resumen
Este documento especifica el prototipo del panel de administracion interno de AgentHub, segun el contexto funcional, la guia visual, la configuracion tecnica y el estado real implementado en index.html.

## 2. Objetivo del producto
Construir un panel web estatico para uso del equipo operativo de AgentHub, con foco en supervision de:

- Usuarios
- Agentes
- Skills
- Contrataciones
- Errores

No requiere backend ni integraciones externas.

## 3. Usuario objetivo
Administrador interno de AgentHub (equipo de operaciones), no cliente final.

## 4. Alcance funcional
El panel incluye 6 secciones:

1. Dashboard
2. Gestion de usuarios
3. Gestion de agentes
4. Skills
5. Contrataciones
6. Log de errores

Incluye navegacion lateral persistente, topbar con cambio de tema y componentes interactivos en tablas y tarjetas.

## 5. Fuera de alcance

- Autenticacion/autorizacion real
- Persistencia de datos
- Integracion con backend
- Llamadas API
- Frameworks JS o build tools
- CSS personalizado o estilos inline

## 6. Stack y restricciones tecnicas

- Markup: HTML5
- Estilos: Tailwind CSS via CDN
- Script: JavaScript vanilla
- Iconografia: SVG inline

Restricciones:

- `custom_css: false`
- `inline_styles: false`
- `backend: none`
- `api_calls: none`
- `data: hardcoded`
- `build_tools: none`

## 7. Estructura del entregable

- Entrada: index.html
- Aproximacion: single-file prototype con secciones mostradas/ocultas
- Documento de especificacion: SPECS.md

## 8. Diseno y UI

### 8.1 Linea visual
Panel SaaS B2B profesional (estilo dashboards productivos), limpio y listo para validacion.

### 8.2 Layout

- Sidebar fijo en desktop
- Sidebar movil deslizable con overlay
- Topbar sticky con titulo/subtitulo de seccion
- Area principal centrada con ancho maximo y espaciado consistente

### 8.3 Tema claro/oscuro

- Se usa clase `dark` en `<html>`
- Estado persistido en `localStorage` (`agenthub-theme`)
- Cambio de tema via boton en topbar

### 8.4 Paleta y semantica

- Fondo/texto/bordes en escala slate
- Acentos por metrica: emerald, rose, blue, amber
- Badges por estado y severidad

## 9. Datos y origen de contenido
Los datos que representan el dominio se corresponden con:

- users.json
- agents.json
- skills.json
- contracts.json
- errors.json
- dashboard.json (referencia para metricas del dashboard)

Estado actual implementado:

- En index.html los datos de usuarios, agentes, skills, contratos y errores estan embebidos como constantes JS:
  - `usersData`
  - `agentsData`
  - `skillsData`
  - `contractsData`
  - `errorsData`
- Luego se asignan a `state` y se renderizan sin fetch ni promesas.

## 10. Comportamiento por seccion (implementado)

### 10.1 Dashboard

- 4 tarjetas de metrica:
  - Ingresos totales
  - Perdidas por descuentos
  - Agentes activos
  - Agentes fallando
- Bloque de actividad semanal (barras)
- Bloque de resumen rapido

### 10.2 Gestion de usuarios

- Tabla con columnas: Usuario, Empresa, Plan, Estado, Alta, Acciones
- Dropdown por fila (⋮):
  - Ver detalle
  - Eliminar
- Modal de detalle con:
  - Nombre
  - Email
  - Empresa
  - Plan
  - Estado
  - Fecha de alta

### 10.3 Gestion de agentes

- Tarjetas por agente con owner y badge de estado
- Dropdown por tarjeta (⋮):
  - Configurar
  - Eliminar
- Lista de skills colapsable por agente
- Modal "Configurar" con `systemPrompt` en textarea editable

### 10.4 Skills

- Listado de 5 skills
- Texto explicativo de que es una skill en AgentHub
- Dropdown por skill (⋮):
  - Ver detalle
  - Eliminar
- Modal de detalle con descripcion y agentes habilitados

### 10.5 Contrataciones

- Tabla con columnas:
  - Cliente
  - Agente
  - Skills contratadas
  - Periodo
  - Total
  - Estado
  - Acciones
- Dropdown por fila (⋮):
  - Ver detalle
- Modal con:
  - Cliente
  - Agente
  - Fechas
  - Skills contratadas con precio individual
  - Total pagado

### 10.6 Log de errores

- Tabla con 7 entradas
- Columnas: Fecha, Agente, Tipo, Severidad, Estado, Acciones
- Dropdown por fila (⋮):
  - Ver detalle
  - Marcar como resuelto
- Modal de detalle con descripcion completa
- "Marcar como resuelto" actualiza estado visual en tabla

## 11. Reglas globales de interaccion

- Dropdowns cierran al hacer click fuera
- Solo un dropdown abierto a la vez
- Modales cierran con boton de cierre
- Modales cierran con click en backdrop
- Navegacion lateral cambia seccion activa y visibilidad de contenido

## 12. Responsividad

- Prioridad desktop
- Adaptacion mobile/tablet via sidebar movil y overlay
- Sin enfoque mobile-first estricto

## 13. Criterios de aceptacion

1. Existe un panel funcional en index.html sin dependencias de backend
2. Se visualizan y navegan las 6 secciones
3. Tema claro/oscuro funciona y persiste
4. Todos los dropdowns y modales solicitados funcionan
5. Datos de usuarios/agentes/skills/contratos/errores renderizan al cargar
6. No se usan fetch, promesas de carga remota ni llamadas API para datos del dominio
7. Se respeta Tailwind CDN + JS vanilla, sin CSS custom ni inline styles

## 14. Riesgos y notas

- Cambios en JSON del repo no se reflejan automaticamente si no se sincronizan manualmente las constantes embebidas en index.html.
- El prototipo esta orientado a validacion visual/funcional y no incluye persistencia ni seguridad de datos.
