Fragmento de código
# Traccar & Nginx Deployment Configuration

Este repositorio contiene la configuración necesaria para desplegar **Traccar** en el servidor de producción, configurado para operar con Docker, base de datos PostgreSQL externa y Nginx como Proxy Inverso con SSL.

## Estructura del Proyecto
```text
.
├── docker-compose.yml  # Configuración del contenedor de Traccar
├── traccar.xml         # Configuración del motor Traccar (BD, Web, CORS)
└── traccar.conf        # Configuración del Proxy Inverso (Nginx)
🚀 Despliegue de Traccar
1. Requisitos previos
Docker y Docker Compose instalados.

Nginx y Certbot instalados (sudo apt install nginx certbot python3-certbot-nginx -y).

Red Docker externa existente: app-network.

2. Levantar el servicio
Clonar este repositorio en el servidor.

Crear las carpetas de persistencia:

Bash
   mkdir -p logs data
   
Levantar el contenedor:

Bash
   docker compose up -d
   
Verificar que esté activo:

Bash
   docker logs -f traccar
   
🌐 Configuración de Nginx y SSL
Para exponer el servicio de forma segura (HTTPS) y habilitar WebSockets para el Frontend:

Copiar configuración a Nginx:

Bash
   sudo cp traccar.conf /etc/nginx/sites-available/traccar.chilpancingo.gob.mx.conf
   
Habilitar sitio y reiniciar:

Bash
   sudo ln -s /etc/nginx/sites-available/traccar.chilpancingo.gob.mx.conf /etc/nginx/sites-enabled/
   sudo nginx -t
   sudo systemctl restart nginx
   
Instalar Certificado SSL (Let's Encrypt):

Bash
   sudo certbot --nginx -d traccar.chilpancingo.gob.mx
   
(Seleccionar la opción "Redirect" para forzar HTTPS).

🔌 Configuración de Firewall (Puertos)
Asegurar que los siguientes puertos estén abiertos en la consola de Google Cloud (VPC Firewall):

TCP 5027: Tráfico de GPS Teltonika (Directo a contenedor).

TCP 80/443: Tráfico Web/API (A Nginx).

💡 Notas Técnicas
Red: El contenedor está integrado a app-network para comunicación directa con el Backend.

WebSocket: La configuración de Nginx (location /api/socket) es crítica para el rastreo en tiempo real; no eliminar.

Persistencia: Los datos H2 se guardan en la carpeta ./data local.