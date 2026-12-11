# 🎬 Jellyfin Docker - Sistema de medios autohospedado

[![GitHub](https://img.shields.io/badge/GitHub-jellyfin%2Fjellyfin-181717?logo=github)](https://github.com/jellyfin/jellyfin)
[![Docker](https://img.shields.io/badge/Docker-jellyfin%2Fjellyfin-2496ED?logo=docker)](https://hub.docker.com/r/jellyfin/jellyfin)
[![License](https://img.shields.io/badge/License-GPL--2.0-orange)](https://github.com/jellyfin/jellyfin/blob/master/LICENSE)

## 📋 Descripción general

Jellyfin es un sistema de medios de software libre que te permite controlar la gestión y el streaming de tu contenido multimedia. Nacido como alternativa a soluciones propietarias como Emby y Plex, Jellyfin desciende de la versión 3.5.2 de Emby y fue portado a la plataforma .NET para ofrecer soporte completo multiplataforma. No existen licencias premium, funciones ocultas ni agendas comerciales: solo un equipo que busca construir una mejor solución de forma colaborativa. El proyecto se distribuye bajo licencia GPL-2.0 y cuenta con una comunidad activa que contribuye al desarrollo, traducción y soporte. Jellyfin pone al usuario en control total de su biblioteca multimedia sin depender de servicios en la nube ni suscripciones.

## ✨ Características principales

- **Software libre y sin restricciones** - Licencia GPL-2.0, sin funciones premium, sin licencias de pago y sin telemetría obligatoria. El código fuente es completamente abierto y auditable.
- **Multiplataforma nativo** - Desarrollado en C# sobre .NET, funciona en Linux, Windows, macOS y contenedores Docker. Arquitectura única para todos los sistemas operativos soportados.
- **Interfaz web y API REST** - Incluye cliente web accesible por navegador en el puerto 8096 por defecto y documentación de API mediante Swagger en `/api-docs/swagger/index.html`.
- **Transcodificación por hardware** - Soporte para ffmpeg (incluyendo jellyfin-ffmpeg) con aceleración de hardware para transcodificar formatos no compatibles con el dispositivo cliente.
- **Ecosistema de clientes** - Aplicaciones oficiales para Android, iOS, Android TV, Fire TV, Roku, Kodi, y clientes de terceros para múltiples plataformas.
- **Gestión de metadatos automática** - Descarga automática de metadatos, imágenes, subtítulos y información de medios desde múltiples proveedores configurables.
- **Soporte para TV en vivo y DVR** - Integración con sintonizadores de red (HDHomeRun, M3U, XMLTV) para televisión en vivo y grabación de programas (DVR).
- **Sincronización offline** - Permite sincronizar contenido para reproducción sin conexión en dispositivos móviles.

## 📋 Requisitos del sistema

- **Sistema operativo**: Linux, Windows, macOS o contenedor Docker
- **Runtime**: .NET 10 (para compilación desde código fuente)
- **ffmpeg** instalado en el sistema (para transcodificación)
- **Puerto 8096** disponible para la interfaz web (configurable)
- **Espacio en disco** para biblioteca multimedia y metadatos
- **Memoria RAM**: mínimo 2 GB recomendados para transcodificación

## 🐳 Instalación

### Docker Compose (recomendado para producción)

```yaml
version: '3.8'

services:
  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    network_mode: host
    volumes:
      - /ruta/config:/config
      - /ruta/cache:/cache
      - /ruta/media:/media
    environment:
      - TZ=Europe/Madrid
      - JELLYFIN_PublishedServerUrl=https://tu-dominio.com
    restart: unless-stopped
    devices:
      - /dev/dri:/dev/dri  # Para aceleración de hardware (Intel/AMD)
      - /dev/vcsm:/dev/vcsm  # Para Raspberry Pi
      - /dev/vchiq:/dev/vchiq  # Para Raspberry Pi
```

### Docker CLI

```bash
docker run -d \
  --name jellyfin \
  --network host \
  -v /ruta/config:/config \
  -v /ruta/cache:/cache \
  -v /ruta/media:/media \
  -e TZ=Europe/Madrid \
  -e JELLYFIN_PublishedServerUrl=https://tu-dominio.com \
  --device /dev/dri:/dev/dri \
  --restart unless-stopped \
  jellyfin/jellyfin:latest
```

### Compilación desde código fuente (desarrollo)

```bash
git clone https://github.com/jellyfin/jellyfin.git
cd jellyfin

# Obtener cliente web (compilar o copiar de instalación existente)
# Requiere jellyfin-web compilado o descargado por separado

dotnet run --project Jellyfin.Server --webdir /ruta/absoluta/jellyfin-web/dist
```

## ⚙️ Configuración

1. **Volúmenes persistentes** - Configura las rutas de montaje para `/config` (base de datos, configuración, claves), `/cache` (imágenes, metadatos) y `/media` (biblioteca multimedia)
2. **Red host** - Usa `network_mode: host` para descubrimiento DLNA y mejor rendimiento, o mapea el puerto 8096 explícitamente
3. **Aceleración de hardware** - Monta dispositivos `/dev/dri` (Intel/AMD) o `/dev/vcsm` y `/dev/vchiq` (Raspberry Pi) para transcodificación por hardware
4. **Variables de entorno** - Configura `TZ` para zona horaria y `JELLYFIN_PublishedServerUrl` para acceso remoto
5. **Proxy inverso** - Configura Nginx/Traefik/Caddy con WebSocket support para acceso seguro mediante HTTPS

## 🚀 Primeros pasos

1. **Despliega el contenedor** usando `docker compose up -d` o el comando `docker run` correspondiente
2. **Accede a la interfaz web** en `http://localhost:8096` (o la IP de tu servidor)
3. **Completa el asistente de configuración inicial**:
   - Crea tu usuario administrador
   - Configura las bibliotecas de medios (películas, series, música, fotos)
   - Selecciona los proveedores de metadatos preferidos
4. **Configura el acceso remoto** mediante proxy inverso con HTTPS (ver sección Acceso remoto seguro)
5. **Instala aplicaciones cliente** en tus dispositivos (Android, iOS, TV, etc.) desde las tiendas oficiales
6. **Habilita la transcodificación por hardware** en Panel de control → Reproducción → Transcodificación si tu hardware lo soporta

## 💡 Casos de uso

- Servidor multimedia personal autohospedado para películas, series, música y fotos
- Alternativa privada a Plex/Emby sin dependencia de cuentas en la nube
- Streaming local y remoto con transcodificación adaptativa
- Gestión de biblioteca familiar con control parental y perfiles de usuario
- Televisión en vivo y grabadora DVR con sintonizadores de red compatibles
- Sincronización de contenido para viajes o conexiones limitadas
- Backend para aplicaciones de terceros mediante API REST documentada

## 🔒 Acceso remoto seguro

Para exponer Jellyfin de forma segura a Internet:

1. **Proxy inverso con HTTPS** - Usa Nginx, Traefik o Caddy con certificados Let's Encrypt
2. **Autenticación adicional** - Configura Authelia, Authentik o Cloudflare Access delante del proxy
3. **Red privada virtual** - Accede mediante WireGuard, Tailscale o OpenVPN sin exponer puertos
4. **Configura `JELLYFIN_PublishedServerUrl`** - Establece la URL pública para generación correcta de enlaces
5. **Habilita HTTPS en el cliente web** - Fuerza conexiones seguras desde la configuración del servidor

Ejemplo configuración Nginx:
```nginx
server {
    listen 443 ssl http2;
    server_name jellyfin.tu-dominio.com;
    
    ssl_certificate /etc/letsencrypt/live/tu-dominio.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/tu-dominio.com/privkey.pem;
    
    location / {
        proxy_pass http://localhost:8096;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

## 🛠️ Gestión y mantenimiento

### Actualización de contenedor Docker

```bash
docker pull jellyfin/jellyfin:latest
docker stop jellyfin
docker rm jellyfin
# Ejecutar docker run original con mismos volúmenes
docker compose up -d
```

### Copias de seguridad

```bash
# Respalda configuración y caché (base de datos, metadatos, claves)
tar -czf jellyfin-backup-$(date +%F).tar.gz /ruta/config /ruta/cache

# La biblioteca multimedia (/media) se respalda según tu estrategia de datos
```

### Logs y diagnóstico

```bash
# Ver logs en tiempo real
docker logs -f jellyfin

# Inspeccionar archivos de log en el host
ls -la /ruta/config/log/
```

Los logs se escriben en `/config/log` dentro del contenedor. Nivel de detalle configurable desde la interfaz web en Panel de control → Registro.

## 📝 Licencia

Este proyecto se distribuye bajo la **licencia GPL-2.0**. Consulta el archivo [LICENSE](https://github.com/jellyfin/jellyfin/blob/master/LICENSE) en el repositorio oficial para más detalles.

---

> 📖 **Artículo original**: [Jellyfin: Sistema de medios de software libre autohospedado](https://genbyte.blogspot.com/2026/11/jellyfin-sistema-de-medios-de-software.html)  
> 🎥 **Vídeo tutorial**: [Canal GENBYTE en YouTube](https://www.youtube.com/@GENBYTE)  
> 💬 **Comunidad**: [Matrix #jellyfinorg:matrix.org](https://matrix.to/#/#jellyfinorg:matrix.org)