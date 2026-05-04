# Instalación de CouchDB con Docker

> **Semana 4 · Bases de Datos NoSQL**

---

## 1. Requisitos previos

- Docker instalado y en ejecución
- Acceso a internet (Docker Hub)

---

## 2. Levantar el contenedor

```bash
docker run -d \
  --name mi-couchdb \
  -p 5984:5984 \
  -e COUCHDB_USER=admin \
  -e COUCHDB_PASSWORD=123 \
  couchdb:latest
```
<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/3f6917d3-16a0-4571-bab3-62f6ff748350" />

### Parámetros explicados

| Parámetro | Descripción |
|---|---|
| `-d` | Ejecuta en segundo plano (detached mode) |
| `--name mi-couchdb` | Nombre personalizado para el contenedor |
| `-p 5984:5984` | Mapea el puerto 5984 del host al contenedor |
| `-e COUCHDB_USER` | Usuario administrador |
| `-e COUCHDB_PASSWORD` | Contraseña del administrador |
| `couchdb:latest` | Imagen oficial en su última versión |

Docker retorna el ID completo del contenedor al crearlo:

```
adb7f0920cd91eb1c03c811cb6fc5f93b73704025dd6b8a987745c0714b3a4e0
```

---

## 3. Verificar el contenedor

```bash
docker ps -a
```

```
CONTAINER ID   IMAGE            CREATED        STATUS       NAMES
adb7f0920cd9   couchdb:latest   34 hours ago   Exited (0)   mi-couchdb
```

---

## 4. Probar la conexión

```bash
curl http://127.0.0.1:5984/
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

---

## 5. Interfaz web — Fauxton

Abrir en el navegador: **http://127.0.0.1:5984/_utils/**

- Usuario: `admin`
- Contraseña: la configurada en `-e COUCHDB_PASSWORD`

---

## 6. Comandos útiles

| Comando | Descripción |
|---|---|
| `docker start mi-couchdb` | Iniciar el contenedor |
| `docker stop mi-couchdb` | Detener el contenedor |
| `docker restart mi-couchdb` | Reiniciar el contenedor |
| `docker logs mi-couchdb` | Ver logs |
| `docker rm mi-couchdb` | Eliminar el contenedor |

---

## Referencias

- [Imagen oficial en Docker Hub](https://hub.docker.com/_/couchdb)
- [Documentación oficial Apache CouchDB](https://docs.couchdb.org)
