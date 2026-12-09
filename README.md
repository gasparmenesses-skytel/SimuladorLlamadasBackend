# Simulador de Llamadas

Simulador de entrenamiento para operadores de un banco. El operador atiende y hace llamadas por voz con clientes virtuales generados por IA, que hablan en español rioplatense. Al terminar cada llamada recibe un informe con su evaluación.

| Proyecto | Qué es |
|---|---|
| [`BackendSimulador`](BackendSimulador) | FastAPI. Escenarios de clientes, sesiones de voz con OpenAI GPT-Live o Gemini Live, y evaluación de las llamadas. |
| [`FrontendSimulador`](FrontendSimulador) | React. Softphone estilo call center: estado del agente, llamadas entrantes y salientes, espera, informe e historial. |

El audio va directo del navegador al proveedor de voz, sin pasar por el backend, para tener la menor latencia posible.

## Levantar todo con Docker

1. Completar la API key en `BackendSimulador/.env` (plantilla en `BackendSimulador/.env.example`). Gemini tiene plan gratuito: https://aistudio.google.com/apikey.
2. Desde esta carpeta:

   ```bash
   docker compose up --build
   ```

3. Abrir http://localhost:3000 en Chrome o Edge, con auriculares, y ponerse **Disponible**.

Para desarrollar, ver los README de cada proyecto (backend con `--watch` y frontend con `npm run dev`).

## Comandos útiles

Desde la raíz del proyecto:

| Para… | Comando |
|---|---|
| Levantar todo en segundo plano | `docker compose up --build -d` |
| Ver qué está corriendo | `docker compose ps` |
| Ver los logs | `docker compose logs -f` |
| Bajar todo | `docker compose down` |

## Si no levanta

- **"port is already allocated" o "container name already in use":** algo ya usa el puerto 3000 u 8000, o quedó un contenedor de una versión anterior. Bajá todo con `docker compose down` y volvé a levantar. El compose de la raíz y el de `BackendSimulador` comparten el proyecto `simulador-llamadas`, así que manejan los mismos contenedores.
- **La página no carga:** el frontend está en http://localhost:3000. El 5173 es solo para desarrollo con `npm run dev`.
- **No toma el micrófono:** abrí la página en Chrome o Edge. El navegador integrado de la app de Claude bloquea el micrófono.
- **Cambiaste el `.env`:** se aplica al recrear el contenedor con `docker compose up -d --force-recreate`.
