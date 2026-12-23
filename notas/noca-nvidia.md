# NOCA de NVIDIA: controles fuera del modelo

*23 de diciembre de 2026*

NOCA (NVIDIA-Labs Open Computer Agent) es un framework open source de NVIDIA Research, publicado el 18 de diciembre de 2026 bajo licencia Apache 2.0. No es un modelo: es el arnés que envuelve a un modelo para que maneje ordenador, navegador y terminal.

## La idea central

El modelo propone acciones, pero código determinista fuera del modelo decide qué se ejecuta. No se confía en que el agente se autodiscipline.

## Los controles

1. El agente corre aislado en un sandbox (OpenShell).
2. Las credenciales nunca entran en el sandbox; las custodia el sistema anfitrión.
3. Antes de cada clic se verifica que la pantalla no cambió desde la captura.
4. Cada aprobación queda atada a la acción exacta.
5. La tarea solo se da por terminada con evidencia registrada.

## Para recordar

- Versión v0.0.1: proyecto de investigación, no producto listo.
- Funciona con cualquier modelo compatible con la API de OpenAI; no incluye pesos propios.
- Lección de gobernanza: los controles de un agente viven fuera del modelo, no en el prompt.

Fuente: https://github.com/NVIDIA/NOCA
