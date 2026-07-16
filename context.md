# Contexto del Proyecto — AgentHub

## Qué es AgentHub
Plataforma SaaS que permite a empresas alquilar **agentes de IA**: asistentes preconfigurados que pueden equiparse con distintas *skills* (navegar por la web, leer documentos, gestionar calendarios, etc.) y desplegarse para tareas de negocio específicas.

## Tu rol
Eres el desarrollador frontend freelance contratado para construir el **prototipo HTML del panel de administración interno**. El equipo fundador ya tiene un backend funcional y una idea aproximada de cómo debería verse el panel, pero nadie tiene tiempo de construirlo.

## Usuario objetivo (persona)
El **administrador interno** de AgentHub — no es el cliente final que alquila agentes, sino el equipo operativo de la startup que supervisa usuarios, agentes, skills, contratos y errores de toda la plataforma.

## Objetivo del entregable
Un prototipo HTML **completamente diseñado**, que el equipo pueda revisar, validar y entregar más adelante a los desarrolladores de backend. No requiere lógica de negocio real: todos los datos van hardcodeados.

## Alcance
- 6 secciones: Dashboard, Gestión de usuarios, Gestión de agentes, Skills, Contrataciones de agentes, Log de errores.
- Navegación lateral persistente con indicador de sección activa.
- Modo claro/oscuro conmutable.
- Sin conexión a APIs ni backend en esta etapa.

## Fuera de alcance
- Autenticación real.
- Persistencia de datos.
- Integración con backend real.
- Frameworks JS, build tools o CSS personalizado.

## Metodología
Enfoque **"Vision to Spec"**: se documenta la especificación (`SPECS.md`) antes de escribir una sola línea de código. Este archivo (`context.md`) da el **por qué** de negocio detrás de esa spec, para que cualquier persona (o agente IA) que lo lea entienda el contexto sin tener que preguntar.
