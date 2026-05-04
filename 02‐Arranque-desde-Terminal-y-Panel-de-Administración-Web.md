## Arranque desde Terminal

Para iniciar CouchDB directamente desde la terminal usando Docker:

```bash
# Arranque con Docker
docker run -d --name couchdb-docker -p 5985:5984 \
  -e COUCHDB_USER=admin \
  -e COUCHDB_PASSWORD=password \
  couchdb:latest
```
<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/5277865c-0b27-4e2c-ac22-265efd522a0d" />

### Opciones del comando

| Parámetro | Descripción |
|---|---|
| `-d` | Ejecuta el contenedor en segundo plano |
| `--name couchdb-docker` | Nombre del contenedor |
| `-p 5985:5984` | Mapea el puerto 5985 (host) → 5984 (contenedor) |
| `-e COUCHDB_USER` | Usuario administrador |
| `-e COUCHDB_PASSWORD` | Contraseña del administrador |
| `couchdb:latest` | Imagen oficial de CouchDB |

### Verificar que está corriendo

```bash
# Verificar proceso activo
ps aux | grep couchdb

# Consultar el servidor HTTP
curl http://127.0.0.1:5984/
```
<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/4a70d57f-ae61-418e-8d9c-97391c16e9c1" />

> **Respuesta esperada:**
> ```json
> {"couchdb":"Welcome","version":"3.x.x","git_sha":"..."}
> ```

> **Nota:** El arranque desde terminal es útil para depuración, ya que los logs
> se muestran directamente en consola. Para entornos de producción se recomienda
> usar `systemctl` para gestión automática del servicio.

---
# Panel de Administración Web — Fauxton

CouchDB incluye **Fauxton**, una interfaz web para gestionar bases de datos, documentos, usuarios y replicación.

- **URL:** `http://<IP-DEL-SERVIDOR>:5984/_utils/`
- **Usuario:** `admin`
- **Contraseña:** la definida durante la instalación

![Fauxton Interface](https://github.com/user-attachments/assets/e64d039c-a799-4889-92ab-4f6a0f60ce6f)

---

## Comandos de Gestión del Servicio

| Acción | Comando |
|---|---|
| Iniciar servicio | `sudo systemctl start couchdb` |
| Detener servicio | `sudo systemctl stop couchdb` |
| Reiniciar servicio | `sudo systemctl restart couchdb` |
| Habilitar al arranque | `sudo systemctl enable couchdb` |
| Deshabilitar al arranque | `sudo systemctl disable couchdb` |
| Ver logs en tiempo real | `sudo journalctl -u couchdb -f` |

---

## Referencias

- [Documentación oficial Apache CouchDB](https://docs.couchdb.org)
- [Repositorio oficial APT](https://couchdb.apache.org/repo/install.sh)
- [Fauxton Visual Guide](https://couchdb.apache.org/fauxton-visual-guide/)