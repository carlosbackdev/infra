# Despliegue del catálogo DTC

1. Si vas a activar la clave compartida, consulta primero la sección final para coordinar el despliegue con las builds móviles. Actualiza los repositorios del backend, el panel y la infraestructura. Desde el directorio de infraestructura, carga las guías en MySQL antes de arrancar la versión nueva del backend:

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
   ```

4. Comprueba que la app con la clave correcta recibe las nueve guías iniciales y que `/api/dtc/admin` requiere una sesión de administrador. En el panel, abre **Catálogo DTC** y comprueba la guía P1103.
5. Verifica en la app una primera descarga con Internet y después vuelve a abrirla conectado solo al Wi‑Fi del ECU Reader. La app muestra las guías guardadas y sigue mostrando los códigos brutos incluso antes de la primera descarga.

## Activar la clave compartida de la app

Para una instalación nueva, prepara estas variables antes de publicar la app y arrancar el backend. Si el catálogo público ya está en uso, instala o publica primero la compilación con clave y despliega después el backend que la exige.

1. Genera una clave dedicada con `openssl rand -hex 32`. Guarda el valor en el entorno **production** del proyecto Expo como `EXPO_PUBLIC_DTC_CATALOG_KEY` (visibilidad **Sensitive**) y en el `.env` privado del VPS como `DTC_CATALOG_KEY`. Usa el mismo valor en los dos sitios. Esta clave se incorpora en la compilación y solo autoriza la lectura del catálogo.
2. Genera las builds de Android e iOS con el perfil **production**. La app envía la clave en `X-MotoGear-Catalog-Key` y conserva la última copia local válida. La anterior versión de la app puede seguir mostrando su copia local después del cierre, pero necesita actualizarse para volver a sincronizar.
3. En Cloudflare, crea una Cache Rule con **Bypass cache** para la ruta exacta `/api/v1/dtc/catalog` en `api.motogear.es`. Purga esa URL al completar el despliegue para retirar cualquier copia pública anterior.
4. Actualiza el backend y el Compose en el VPS. Desde la carpeta de infraestructura, ejecuta `docker compose up -d --no-deps --build dropshop-back`. Con la clave vacía o ausente, Spring deniega la descarga móvil.
5. Comprueba que `curl -sS -o /dev/null -w '%{http_code}\n' https://api.motogear.es/api/v1/dtc/catalog` devuelve `403` sin clave. Abre Diagnóstico en una build con clave y verifica que descarga el catálogo. Las peticiones válidas ofrecen `ETag` y `Cache-Control: no-store, private`. El panel sigue usando su sesión de administrador.
