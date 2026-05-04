# Guía de Instalación y Configuración de Apache CouchDB

Esta documentación detalla los pasos seguidos para la instalación, configuración y verificación de **Apache CouchDB** en el servidor de desarrollo.

---

## 1. Introducción

Apache CouchDB es una base de datos NoSQL de código abierto, orientada a documentos, que utiliza JSON para almacenar datos y JavaScript para sus índices. Es conocida por su facilidad de replicación y su interfaz HTTP/JSON nativa.

---

## 2. Requisitos del Sistema

- **SO:** Ubuntu 22.04 LTS / Ubuntu 24.04 LTS / Debian 11 o 12
- **Privilegios:** Usuario con acceso a `sudo`
- **Puertos:** Puerto `5984` abierto en el firewall (`ufw` o `iptables`)

---

## 3. Preparación del Repositorio

CouchDB no siempre está actualizado en los repositorios estándar de Linux. Utilizamos el repositorio oficial de Apache para asegurar la versión más reciente y estable.

### Paso 1: Instalar dependencias

```bash
sudo apt update
sudo apt install -y curl software-properties-common apt-transport-https
```

### Paso 2: Importar la llave GPG oficial

```bash
curl https://couchdb.apache.org/repo/keys.asc | gpg --dearmor | sudo tee /usr/share/keyrings/couchdb-archive-keyring.gpg >/dev/null
```

### Paso 3: Agregar el repositorio oficial

```bash
echo "deb [signed-by=/usr/share/keyrings/couchdb-archive-keyring.gpg] https://apache.jfrog.io/artifactory/couchdb-deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/couchdb.list >/dev/null
```

---