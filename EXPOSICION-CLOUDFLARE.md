# Exponer el stack completo a internet con Cloudflare Tunnel (temporal)

Guía para levantar `docker-compose.full.yml` en una máquina Windows y publicarlo temporalmente en internet con **Cloudflare Quick Tunnels** (gratis, sin cuenta ni dominio). Probado el 2026-11-14.

> Úsalo para pruebas y demos. Las URLs `*.trycloudflare.com` son aleatorias, cambian cada vez que reinicias el túnel y no tienen garantía de disponibilidad.

---

## 1. Requisitos

- Docker Desktop.
- Las imágenes ya construidas, o los repos hermanos clonados junto a este (ver `DESPLIEGUE.md`).
- `cloudflared`:

```powershell
winget install --id Cloudflare.cloudflared -e
cloudflared --version      # probado con 2026.11.0
```

Se instala en `C:\Program Files (x86)\cloudflared\cloudflared.exe`. Si el comando no se encuentra, abre una terminal nueva para que cargue el PATH.

---

## 2. Levantar el backend

1. Abre Docker Desktop y espera a que `docker info` responda.
2. Desde `Edifika-IoT-Platform/`, levanta el stack:

```powershell
# sin --build si las imágenes ya están compiladas
docker compose -f docker-compose.full.yml up -d
```

Los servicios `edge-gateway` y `notification` son opcionales: requieren `GATEWAY_API_KEY` y `FIREBASE_CREDENTIALS`, respectivamente.

### Pagos: simulados o con Culqi

Sin `CULQI_SECRET_KEY`, el compose arranca payment con el proveedor simulado (`PAYMENT_GATEWAY_PROVIDER=simulated` por defecto): los pagos no pasan por Culqi y la app manda tokens `sim_<número de tarjeta>`. Para cobros reales define en `.env`:

```
PAYMENT_GATEWAY_PROVIDER=culqi
CULQI_SECRET_KEY=sk_...
```

### Verificación local

```powershell
docker ps --format '{{.Names}}\t{{.Status}}'
foreach ($p in 8081..8090) { try { "$p -> " + (Invoke-WebRequest "http://localhost:$p/actuator/health" -TimeoutSec 3 -SkipHttpErrorCheck).StatusCode } catch { "$p -> DOWN" } }
```

Un 401 o 403 significa que el servicio está vivo y exige autenticación. El gateway (8080) devuelve 404 en `/actuator/health` porque no expone esa ruta. Postgres, RabbitMQ y Mosquitto deben aparecer como `healthy`.

---

## 3. Abrir los túneles

Abre un túnel por servicio, cada uno en su propia terminal:

```powershell
cloudflared tunnel --no-autoupdate --url http://localhost:8080    # API Gateway
cloudflared tunnel --no-autoupdate --url http://localhost:15672   # RabbitMQ Management
cloudflared tunnel --no-autoupdate --url tcp://localhost:1883     # MQTT (Mosquitto)
```

Cada comando imprime en su salida una URL `https://<palabras>.trycloudflare.com`.

| Servicio | Puerto local | Tipo de túnel | Cómo se usa |
|---|---|---|---|
| API Gateway | 8080 | HTTP | Directo por la URL HTTPS |
| RabbitMQ Management | 15672 | HTTP | Directo por la URL (usuario `edifika` / `edifika-dev`) |
| MQTT | 1883 | TCP | El cliente debe usar `cloudflared access tcp` (ver abajo) |

No expongas Postgres (5432) ni AMQP (5672): basta con que sean accesibles en local.

### Conectarse a MQTT desde otra máquina

Un túnel TCP no acepta conexiones MQTT directas. En la máquina cliente hay que correr:

```powershell
cloudflared access tcp --hostname <host-mqtt>.trycloudflare.com --url localhost:1883
```

Con eso, el cliente MQTT se conecta a `localhost:1883`.

Un dispositivo que no puede correr cloudflared, como un ESP32, no puede usar este método. Las alternativas son:

- un listener WebSocket en Mosquitto, expuesto por un túnel HTTP;
- un servicio que exponga TCP puro.

---

## 4. Pruebas de conectividad realizadas

```powershell
# API pública: se espera 401 (el gateway pide token Bearer)
Invoke-WebRequest https://<host-api>.trycloudflare.com/api/v1/iot/gateways -SkipHttpErrorCheck

# RabbitMQ UI pública: se espera 200
Invoke-WebRequest https://<host-rabbit>.trycloudflare.com/ -SkipHttpErrorCheck

# MQTT a través del túnel: publicar y recibir
cloudflared access tcp --hostname <host-mqtt>.trycloudflare.com --url localhost:11883
docker run --rm eclipse-mosquitto:2 sh -c "mosquitto_sub -h host.docker.internal -p 11883 -t edifika/test -C 1 -W 15 & sleep 2; mosquitto_pub -h host.docker.internal -p 11883 -t edifika/test -m ping; wait"
```

| Prueba | Resultado |
|---|---|
| API Gateway por la URL pública | 401 (OK) |
| RabbitMQ UI por la URL pública | 200 (OK) |
| MQTT publicar/suscribir por el túnel | Se recibió el mensaje (OK) |
| Microservicios locales 8081–8090 | Todos responden |

---

## 5. Consideraciones de seguridad

- **MQTT abierto:** Mosquitto tiene `allow_anonymous true`. Cualquiera que conozca el hostname puede publicar y suscribirse.
- **Credenciales de desarrollo:** el stack usa las credenciales y el `JWT_SECRET` por defecto. No lo dejes expuesto mucho tiempo.
- **CORS:** si un frontend en otro dominio va a llamar al API, agrega la URL del túnel a `CORS_ALLOWED_ORIGINS`.
- **URL fija:** para tener una URL permanente usa un *Named Tunnel*. Necesitas una cuenta gratuita de Cloudflare y un dominio gestionado en Cloudflare:

```powershell
cloudflared tunnel login
cloudflared tunnel create edifika
cloudflared tunnel route dns edifika api.tudominio.com
cloudflared tunnel run --url http://localhost:8080 edifika
```

---

## 6. Apagar todo

```powershell
Get-Process cloudflared | Stop-Process                         # cierra los túneles
docker compose -f docker-compose.full.yml down                 # detiene contenedores (conserva volúmenes)
# docker compose -f docker-compose.full.yml down -v            # borra también los datos
```

Por último, cierra Docker Desktop si ya no lo necesitas.
