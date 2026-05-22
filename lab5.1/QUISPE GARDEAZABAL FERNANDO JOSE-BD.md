
---
# Informe Laboratorio 5.1 — Sección 3: Práctica en Grupo
## Integrante 2: Servidor de Base de Datos (MariaDB)

**Nombre:** Fernando Quispe  
**Materia:** SIS313 — Infraestructura, Plataformas Tecnológicas y Redes    
**Docente:** Ing. Marcelo Quispe Ortega  
**Semestre:** 1/2026  

---

## 1. Configuración de Red en Modo Puente

La VM de base de datos fue configurada con adaptador en **modo Puente (Bridge)**, obteniendo conectividad directa en la red del laboratorio con la IP estática `10.85.196.124`.

Se editó el archivo de configuración de red:

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```
> ![Lab5.1](Imagen/Imagen1.png)
> ![Lab5.1](Imagen/Imagen2.png)

Se probó la sintaxis de forma segura antes de aplicar:

```bash
sudo netplan try
sudo netplan apply
```
> ![Lab5.1](Imagen/Imagen3.png)

Se verificó la asignación correcta de la IP:

```bash
ip a show enp0s3
```
> ![Lab5.1](Imagen/Imagen11.png)

---

## 2. Hardening de SSH

Se aplicó endurecimiento al servicio SSH para reducir la superficie de ataque, cambiando el puerto por defecto, deshabilitando el acceso root y forzando autenticación por clave pública.

Se editó el archivo de configuración:

```bash
sudo nano /etc/ssh/sshd_config
```
> ![Lab5.1](Imagen/Imagen4.png)


Las directivas configuradas fueron:

```
Port 2222
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
AllowUsers fernando
```

> ![Lab5.1](Imagen/Imagen10.png)

Se reinició y verificó el servicio:

```bash
sudo systemctl restart sshd
sudo systemctl status sshd
```
> ![Lab5.1](Imagen/Imagen5.png)
> ![Lab5.1](Imagen/Imagen9.png)


---

## 3. Instalación y Hardening de MariaDB

Se instaló el servidor de base de datos y se ejecutó el script de seguridad inicial:

```bash
sudo apt install mariadb-server -y
sudo apt update
sudo apy upgrade
sudo mariadb-secure-installation
```
> ![Lab5.1](Imagen/Imagen8.png)
> ![Lab5.1](Imagen/Imagen12.png)

Durante `mariadb-secure-installation` se respondió `Y` a todas las opciones: cambio de contraseña root, eliminación de usuarios anónimos, deshabilitar acceso root remoto y eliminar la base de datos de prueba.

Se configuró `bind-address` para restringir MariaDB a escuchar únicamente en la IP interna del servidor, evitando exposición en otras interfaces:

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```
> ![Lab5.1](Imagen/Imagen13.png)

```ini
bind-address = 10.85.196.124
```
> ![Lab5.1](Imagen/Imagen14.png)

Se reinició el servicio y se verificó que escucha solo en el puerto 3306 de la IP correcta:

```bash
sudo systemctl restart mariadb
sudo ss -tulnp | grep mariadb
```
> ![Lab5.1](Imagen/Imagen15.png)

---

## 4. Configuración del Firewall UFW (Segmentación de Red)

Se aplicó el principio de **denegar por defecto**, permitiendo únicamente el tráfico estrictamente necesario.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Se permitió SSH desde toda la subred del laboratorio:

```bash
sudo ufw allow from 10.85.196.0/24 to any port 2222 proto tcp
```

Se permitió MariaDB **exclusivamente desde la IP del Servidor Web** (Integrante 1 — Shelen, `10.85.196.219`):

```bash
sudo ufw allow from 10.85.196.219 to any port 3306 proto tcp
```
> ![Lab5.1](Imagen/image.png)

Se activó el firewall y se verificaron las reglas:

```bash
sudo ufw enable
sudo ufw status verbose
```
> ![Lab5.1](Imagen/Imagen16.png)

> **Resultado:** El puerto 3306 solo acepta conexiones provenientes de `10.85.196.219`. Cualquier otro origen es bloqueado silenciosamente por UFW.

---

## 5. Configuración de la Base de Datos

Se accedió a la consola de MariaDB para crear la base de datos, un usuario restringido y los datos del grupo:

```bash
sudo mysql -u root -p
```

```sql
-- Crear la base de datos del laboratorio
CREATE DATABASE db_usfx_segura;

-- Crear usuario vinculado exclusivamente a la IP del servidor web
CREATE USER 'user_web'@'10.85.196.219' IDENTIFIED BY 'HardeningSis313!';

-- Otorgar privilegios solo sobre la base de datos del laboratorio
GRANT ALL PRIVILEGES ON db_usfx_segura.* TO 'user_web'@'10.85.196.219';

USE db_usfx_segura;

-- Crear tabla de alumnos del grupo
CREATE TABLE IF NOT EXISTS alumnos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50),
    rol VARCHAR(50)
);

-- Insertar datos del grupo
INSERT INTO alumnos (nombre, rol) VALUES
('Fernando Quispe', 'Base de Datos (Hardened)'),
('Shelen Mely JM', 'Servidor Web (Nginx TLS)');

-- Verificar datos
SHOW TABLES;
SELECT * FROM alumnos;

FLUSH PRIVILEGES;
EXIT;
```
> ![Lab5.1](Imagen/Imagen17.png)
> ![Lab5.1](Imagen/Imagen18.png)


> **Nota de seguridad:** El usuario `user_web` no tiene permisos sobre ninguna otra base de datos y solo puede conectarse desde la IP `10.85.196.219`, no desde localhost ni desde ningún otro origen.

---

## 6. Pruebas de Conectividad y Auditoría

Se registró el dominio local en el archivo hosts para resolución interna:

```bash
sudo nano /etc/hosts
```
> ![Lab5.1](Imagen/Imagen19.png)


Se verificó conectividad hacia el servidor web del compañero:

```bash
ping -c 4 10.85.196.219
```
> ![Lab5.1](Imagen/Imagen20.png)


Se probó localmente que el puerto 3306 responde correctamente en la propia máquina:

```bash
nc -vz 10.85.196.124 3306
```
> ![Lab5.1](Imagen/Image21.png)


---

## 7. Resumen de Seguridad Aplicada

| Medida | Configuración |
|---|---|
| IP del servidor DB | `10.85.196.124` |
| Puerto SSH | `2222` (ofuscado) |
| Autenticación SSH | Solo clave pública |
| bind-address MariaDB | `10.85.196.124` |
| Acceso al puerto 3306 | Solo desde `10.85.196.219` |
| Política UFW | Denegar por defecto |
| Usuario de aplicación | `user_web` (sin privilegios globales) |

---

## 8. Conclusiones

Durante el desarrollo de la práctica grupal como **Integrante 2 (Servidor de Base de Datos)**,
se aplicaron múltiples capas de seguridad siguiendo el principio de **defensa en profundidad**,
logrando una infraestructura de base de datos robusta y correctamente segmentada.

- **Hardening de SSH:** Mover el servicio al puerto `2222`, deshabilitar el acceso root
  y forzar autenticación por clave pública redujo drásticamente la superficie de ataque
  expuesta al exterior, eliminando los vectores de fuerza bruta más comunes.

- **Restricción de bind-address:** Configurar MariaDB para escuchar únicamente en
  `10.85.196.124` garantiza que el servicio de base de datos nunca sea accesible desde
  interfaces no autorizadas, aislando el motor de datos del tráfico externo.

- **Segmentación mediante UFW:** Aplicar la política de denegar por defecto y permitir
  el puerto `3306` exclusivamente desde la IP `10.85.196.219` (servidor web de Shelen)
  demostró ser una medida efectiva de microsegmentación. Cualquier intento de conexión
  desde otra IP es bloqueado silenciosamente, lo cual fue verificado durante las pruebas cruzadas.

- **Principio de mínimo privilegio en la base de datos:** La creación del usuario `user_web`
  vinculado exclusivamente a la IP del servidor web y con acceso restringido únicamente a
  `db_usfx_segura` aplicó correctamente el principio de mínimo privilegio, evitando que
  una eventual compromisión del usuario afecte otras bases de datos o permita acceso administrativo.

- **mariadb-secure-installation:** La ejecución de este script eliminó configuraciones
  inseguras por defecto de MariaDB (usuarios anónimos, base de datos de prueba, acceso
  root remoto), que son vectores de ataque frecuentemente explotados en instalaciones
  sin hardening.

En conjunto, las medidas implementadas garantizan que el servidor de base de datos
sea accesible **únicamente por los servicios autorizados**, operando bajo el principio
de que todo lo que no está explícitamente permitido está prohibido.