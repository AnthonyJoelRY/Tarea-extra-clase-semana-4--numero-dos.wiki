
## 4. Instalación

```bash
sudo apt update
sudo apt install -y couchdb
```
<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/3d6eaa02-702a-464e-8e49-e4ed3961ba03" />

### Opciones del asistente de instalación (interfaz azul en terminal)

Durante la instalación aparecerá un asistente Debconf. Seleccionar según el caso:

| Opción | Valor recomendado |
|---|---|
| General Configuration | `standalone` (nodo único) o `clustered` (varios servidores) |
| Erlang Magic Cookie | Dejar por defecto en `standalone`; en clúster debe ser igual en todos los nodos |
| Bind Address | `127.0.0.1` (solo local) o `0.0.0.0` (acceso remoto) |
| Admin Password | Ingresar y confirmar una contraseña segura |

> ⚠️ La contraseña de administrador es obligatoria para acceder a la base de datos y a Fauxton. No la olvides.

---

## 5. Configuración Post-Instalación

Si necesitas cambiar el puerto o la dirección de escucha después de instalar:

```bash
sudo nano /opt/couchdb/etc/local.ini
```

Buscar la sección `[chttpd]` y modificar según necesidad:

```ini
[chttpd]
port = 5984
bind_address = 0.0.0.0
```

Aplicar cambios reiniciando el servicio:

```bash
sudo systemctl restart couchdb
```

---

## 6. Verificación de la Instalación

### A. Estado del servicio

```bash
sudo systemctl status couchdb
```

Debe aparecer como `active (running)`.
<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/bce82a80-4700-4979-bbff-4f12c04190b8" />

### B. Probar la API con cURL

Reemplazar `<PASSWORD>` por la contraseña configurada:

```bash
curl http://admin:<PASSWORD>@127.0.0.1:5984/
```

Respuesta esperada:

```json
{
  "couchdb": "Welcome",
  "version": "3.5.1",
  "features": ["access-ready", "partitioned", "pluggable-storage-engines", "reshard", "scheduler"],
  "vendor": { "name": "The Apache Software Foundation" }
}
```
<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/69db1afc-1451-44b4-bdb5-e85be30bb7c2" />

E
---
