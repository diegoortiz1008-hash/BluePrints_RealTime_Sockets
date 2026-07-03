# Lab P5 – BluePrints en Tiempo Real
 
**Escuela Colombiana de Ingeniería – Arquitecturas de Software**
**Estudiante:** Diego Ortiz
 
API del Lab 4 (Spring Boot + PostgreSQL) extendida con colaboración en tiempo real usando **STOMP** y **Socket.IO**, con un frontend en React que permite alternar entre ambas tecnologías.
 
---
 
## Arquitectura
 
```
React (Vite, puerto 5173)
 ├─ HTTP REST ────────────────> API Spring Boot (puerto 8080) → PostgreSQL
 ├─ STOMP ────────────────────> Spring WebSocket (puerto 8080)
 └─ Socket.IO ────────────────> Servidor Node.js (puerto 3001)
```
 
Cada plano se identifica como canal/sala con el formato `blueprints.{author}.{name}`.
 
---
 
## Puesta en marcha
 
### 1. Base de datos
```bash
docker compose up -d
```
 
### 2. Backend Spring (REST + STOMP)
```bash
mvn spring-boot:run
```
Expone puerto 8080.
 
### 3. Backend Socket.IO (Node.js)
En el repo `example-backend-socketio-node-`:
```bash
npm install
npm run dev
```
Expone puerto 3001.
 
### 4. Frontend
En el repo del frontend:
```bash
npm install
npm run dev
```
Abre [http://localhost:5173](http://localhost:5173).
 
---
 
## Cómo probar la colaboración
 
1. Abre dos pestañas en `http://localhost:5173`
2. En ambas selecciona la misma tecnología (STOMP o Socket.IO), autor y plano
3. Haz clic en el canvas de una pestaña — los puntos aparecen en tiempo real en la otra
<img width="1917" height="967" alt="image" src="https://github.com/user-attachments/assets/718716ec-fd2d-4637-9732-197cb88a6102" />

 
---
 
## Endpoints y protocolos
 
### REST (Spring)
- `GET /api/v1/blueprints/{author}/{name}` — estado inicial del plano
- `POST /api/v1/blueprints` — crear plano
### STOMP (Spring, puerto 8080)
- Endpoint WS: `/ws-blueprints`
- Publicar punto: `/app/draw`
- Suscripción: `/topic/blueprints.{author}.{name}`
### Socket.IO (Node, puerto 3001)
- Evento entrada: `draw-event` con `{ room, author, name, point }`
- Evento salida: `blueprint-update` con `{ author, name, points }`
- Unirse a sala: `join-room`
---
 
## Comparativa STOMP vs Socket.IO
 
| Aspecto | STOMP | Socket.IO |
|---------|-------|-----------|
| Ecosistema | Java / Spring | Node.js |
| Integración con la API | En el mismo backend | Backend separado |
| Modelo | Publicación / suscripción a tópicos | Emisión de eventos a salas |
| Reconexión | Manual | Incluida |
| Ideal para | Sistemas empresariales Java | Apps rápidas en JavaScript |
 
En este proyecto ambos ofrecen la misma experiencia al usuario. STOMP tiene la ventaja de integrarse directamente al backend existente sin necesidad de un servidor adicional, mientras que Socket.IO es más liviano y fácil de configurar cuando el stack ya es JavaScript.
 
---
 
## Decisiones técnicas
 
- **Persistencia:** solo el backend Spring persiste los puntos en PostgreSQL. El servidor Socket.IO retransmite pero no guarda estado.
- **Aislamiento por plano:** cada combinación `author/name` es una sala/tópico independiente.
- **`@Transactional` en el handler STOMP:** necesario para evitar `LazyInitializationException` al acceder a los puntos del blueprint después de agregarlo.
- **CORS:** configurado para permitir peticiones desde `localhost:5173` durante desarrollo.
---
 
## Troubleshooting
 
- **No hay broadcast:** verifica que ambas pestañas están en la misma sala/tópico (mismo autor y nombre de plano).
- **404 al cargar puntos iniciales:** el plano debe existir en la BD; créalo con `POST /api/v1/blueprints`.
- **CORS bloqueado:** revisa que la configuración de CORS permite el origen del frontend.
- **WebSocket 400:** confirma que el frontend usa SockJS (`webSocketFactory`) y no `brokerURL` directo.
