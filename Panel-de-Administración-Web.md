
## 7. Panel de Administración Web — Fauxton

CouchDB incluye **Fauxton**, una interfaz web para gestionar bases de datos, documentos, usuarios y replicación.

- **URL:** `http://<IP-DEL-SERVIDOR>:5984/_utils/`
- **Usuario:** `admin`
- **Contraseña:** la definida durante la instalación

---

## 8. Comandos de Gestión del Servicio

| Acción | Comando |
|---|---|
| Iniciar servicio | `sudo systemctl start couchdb` |
| Detener servicio | `sudo systemctl stop couchdb` |
| Reiniciar servicio | `sudo systemctl restart couchdb` |
| Habilitar al arranque | `sudo systemctl enable couchdb` |
| Deshabilitar al arranque | `sudo systemctl disable couchdb` |
| Ver logs en tiempo real | `sudo journalctl -u couchdb -f` |

---

## 9. Pruebas Básicas (CRUD vía API)

### Crear una base de datos

```bash
curl -X PUT http://admin:<PASSWORD>@127.0.0.1:5984/prueba_db
```

### Insertar un documento

```bash
curl -X POST http://admin:<PASSWORD>@127.0.0.1:5984/prueba_db \
     -H "Content-Type: application/json" \
     -d '{"nombre": "Proyecto Alfa", "estado": "activo"}'
```

### Listar todas las bases de datos

```bash
curl -X GET http://admin:<PASSWORD>@127.0.0.1:5984/_all_dbs
```

---

## Referencias

- [Documentación oficial Apache CouchDB](https://docs.couchdb.org)
- [Repositorio oficial APT](https://couchdb.apache.org/repo/install.sh)
- [Fauxton Visual Guide](https://couchdb.apache.org/fauxton-visual-guide/)
