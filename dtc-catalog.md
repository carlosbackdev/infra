# Despliegue del catálogo DTC

1. Actualiza los repositorios del backend, el panel y la infraestructura. Desde el directorio de infraestructura, carga las guías en MySQL antes de arrancar la versión nueva del backend:

   ```sh
   docker compose exec -T mysql sh -c 'MYSQL_PWD="$MYSQL_PASSWORD" mysql --default-character-set=utf8mb4 -u "$MYSQL_USER" "$MYSQL_DATABASE"' < ../drop-shop-back/db/seed-dtc-catalog.sql
   ```

   El script crea únicamente la tabla `dtc_guides` y conserva las ediciones que ya existan al repetir una carga.

2. Reconstruye y levanta los servicios:

   ```sh
   docker compose up -d --build dropshop-back admin-front
   ```

3. Añade `limit_req_zone` al contexto `http` de Nginx y la ubicación exacta del catálogo del archivo `motogaer.conf` al bloque **HTTPS activo** de `api.motogear.es`. Conserva la configuración TLS, el certificado y la redirección HTTP existentes. El backend escucha en la interfaz local del servidor.

   ```sh
   sudo nginx -t
   sudo systemctl reload nginx
   curl -i https://api.motogear.es/api/v1/dtc/catalog
   ```

4. Comprueba que la petición pública devuelve las nueve guías iniciales, que repetirla con `If-None-Match` devuelve `304`, y que `/api/dtc/admin` requiere una sesión de administrador. En el panel, abre **Catálogo DTC** y comprueba la guía P1103.
5. Publica la app después de tener disponible el catálogo en HTTPS. Verifica una primera descarga con Internet y después vuelve a abrir la app conectado solo al Wi‑Fi del ECU Reader. La app muestra las guías guardadas y sigue mostrando los códigos brutos incluso antes de la primera descarga.
