
---
# Informe Laboratorio 5.1 — Sección 3: Práctica en Grupo
## Integrante 1: Servidor Web Seguro (Nginx)

**Nombre:** Melany Shelen Jurado Mamani
**Materia:** SIS313 — Infraestructura, Plataformas Tecnológicas y Redes
**Docente:** Ing. Marcelo Quispe Ortega
**Semestre:** 1/2026
**Dominio Local del Grupo:** `fer-mely.local`

---

### Sección 3: Práctica en Grupo (Red entre Pares)

**Objetivo del Grupo:**
Configurar nuestros servidores con la máxima seguridad posible y proteger la comunicación con encriptación (TLS), de modo que ambas PC anfitrionas puedan comprobar mutuamente que están protegidas contra ataques.

### 1. Roles y Asignación
Nuestro grupo está compuesto por 2 integrantes, distribuidos de la siguiente manera:

| Integrante | Rol Principal | VM Configurada | Requisitos de Red |
| :--- | :--- | :--- | :--- |
| **Integrante 1 (Mi Rol)** | **Servidor Web Seguro** | Máquina virtual con Nginx + TLS + Acceso SSH protegido | Adaptador en modo Puente (Bridge) |
| **Integrante 2** | **Servidor de Base de Datos** | VM con MariaDB + Acceso SSH protegido + Firewall (UFW) | Adaptador en modo Puente (Bridge) |

*Nota: El modo Puente permitió que las máquinas virtuales obtuvieran una dirección IP directamente de la red física del laboratorio para poder conectarnos entre nosotros.*

### 2. Tareas Ejecutadas (Integrante 1 - Servidor Web)
Como responsable de la parte web y de seguridad del proyecto, apliqué las siguientes configuraciones en mi servidor Ubuntu:

* **Configuración de Red:** Conecté la máquina virtual en modo Puente y le asigné una IP estática dentro de la red del laboratorio modificando el archivo Netplan.
* **Protección del Acceso Remoto (SSH):** Cambié el puerto normal (22) por el `2222` para despistar atacantes, bloqueé la entrada al administrador principal (`root`) y quité el uso de contraseñas, permitiendo entrar solo con un archivo de seguridad (llave pública).
* **Instalación de Nginx:** Configuré una página web básica que muestra el nombre de nuestro grupo, nuestros nombres personales y un aviso de que el sitio es seguro.
* **Seguridad de la Comunicación (TLS/SSL):** Creé un certificado digital (con su llave pública y privada) para que nuestro dominio `fer-mely.local` pueda usar HTTPS.
* **Protección de la Página Web:** Obligué al servidor a usar solo conexiones modernas y seguras (TLS 1.2 y 1.3), le agregué escudos al navegador (como evitar que copien nuestra página con *Clickjacking*) e hice que si alguien entra por el puerto inseguro 80, lo mande a la fuerza al puerto seguro 443.
* **Bloqueo con Firewall (UFW):** Encendí el firewall para que actúe como un guardia, dejando pasar solo el tráfico de la web (puertos 80 y 443) y mi administración (puerto 2222), bloqueando a cualquier otro intruso.

---

### 3. Desarrollo de Tareas: Servidor Web Seguro   

A continuación, explico paso a paso lo que hice en mi servidor Ubuntu (`10.85.196.219`) para cumplir con toda la seguridad que pedía el laboratorio.

#### 3.1. Configuración de Red y Asignación de IP Estática
El primer paso fundamental fue darle a mi servidor una dirección IP fija dentro de la red del laboratorio para garantizar que el servidor de base de datos de mi compañero siempre pudiera encontrarme.

**Comando ejecutado:**
```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```
**Acción realizada:** Modifiqué el archivo de configuración de red para desactivar el DHCP (asignación automática) y establecer manualmente mi dirección IP (`10.85.196.219`), mi puerta de enlace y los servidores DNS. Luego, apliqué los cambios con el comando `sudo netplan apply`.

> ![](Imagen/1.png)
> ![](Imagen/2.png)
> ![](Imagen/3.png)

#### 3.2. Nombres de Dominio Locales
Para que nuestros servidores se reconozcan por nombre (como una página web real) y no solo por números IP, modifiqué el archivo que traduce los nombres en el sistema.

**Comando ejecutado:**
```bash
sudo nano /etc/hosts
```
**Configuración aplicada:**
* `10.85.196.219 fer-mely.local www.fer-mely.local`
* `10.85.196.124 db.fer-mely.local db`

> ![](Imagen/4.png)
> ![](Imagen/5.png)

#### 3.3. Configuración del Firewall (UFW)
Le di la orden al firewall de rechazar cualquier conexión desconocida y solo abrir las tres puertas que realmente necesitamos usar.

**Comandos ejecutados:**
```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 2222/tcp
sudo ufw enable
sudo ufw status
```

> ![](Imagen/6.png)
> ![](Imagen/7.png)
> ![](Imagen/8.png)
> ![](Imagen/9.png)
> ![](Imagen/10.png)

#### 3.4. Protección del Acceso Remoto (SSH)
Para evitar que algún bot o atacante adivine mi contraseña, edité la configuración del servicio SSH. También borré algunos archivos extra de Ubuntu (`50-cloud-init.conf`) que estaban estorbando mis reglas.

**Comando ejecutado:**
```bash
sudo nano /etc/ssh/sshd_config
```
**Reglas de seguridad aplicadas:**
* `Port 2222`: Cambié la puerta de entrada para despistar.
* `PermitRootLogin no`: Nadie puede entrar como superusuario.
* `PasswordAuthentication no`: Apagué por completo las contraseñas escritas.
* `PubkeyAuthentication yes`: Solo se puede entrar teniendo el archivo de la llave autorizada.
* `MaxAuthTries 3`: Si alguien falla 3 veces, el servidor le corta la conexión.
* `AllowUsers mely_jm`: Solo mi usuario tiene permiso de intentar entrar.

> ![](Imagen/11.png)
> ![](Imagen/12.png)

#### 3.5. Creación del Certificado de Seguridad
Para que la página web muestre el "candadito" de sitio seguro, generé un certificado de seguridad propio usando la herramienta OpenSSL.

**Comandos ejecutados:**
```bash
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/ssl/fer-mely.key -out /etc/nginx/ssl/fer-mely.crt
```

> ![](Imagen/13.png)
> ![](Imagen/14.png)

#### 3.6. Configuración y Seguridad de Nginx
Creé el archivo que controla cómo se comporta nuestra página web, asegurándome de aplicar todas las restricciones de seguridad.

**Comando ejecutado:**
```bash
sudo nano /etc/nginx/sites-available/fer-mely.local
```
**Reglas que le puse al archivo:**
* **Redirección automática:** Si alguien entra por `http`, el servidor le responde con un código `301` y lo manda a `https`.
* **Conexión moderna:** Apagué las versiones viejas de seguridad y dejé solo TLS 1.2 y TLS 1.3.
* **Escudos extra:** Le puse reglas al servidor para que le avise a los navegadores que se protejan a sí mismos al visitar mi página.
* **Invisibilidad:** Usé `server_tokens off;` para esconder qué versión exacta de Nginx estoy usando, para no darle pistas a los hackers.
+
> ![](Imagen/15.png)
> ![](Imagen/16.png)
> ![](Imagen/17.png)

#### 3.7. Pruebas Finales para Demostrar la Seguridad
Por último, hice las pruebas necesarias para comprobar que nadie podía saltarse las reglas que configuré.

**1. Prueba de que la web te obliga a usar conexión segura:**
Usé el comando `curl` pidiendo la página insegura, y el servidor me rechazó demostrando que me redirige obligatoriamente.
```bash
curl -I http://fer-mely.local
```
> ![](Imagen/18.png)

**2. Prueba de que nadie puede adivinar contraseñas:**
Intenté entrar a mi servidor desde Windows. Como mi Windows no tenía la llave de seguridad, el servidor me cerró la puerta en la cara mostrando un error de "Permiso denegado".
```powershell
ssh -p 2222 mely_jm@10.85.196.219
```
> ![](Imagen/19.png)

### 4. Conclusión

La realización de esta práctica de laboratorio demostró la eficacia de implementar seguridad en capas para proteger una infraestructura de red frente a múltiples amenazas. Al combinar un control estricto del tráfico mediante el firewall UFW, el endurecimiento del acceso remoto bloqueando contraseñas y exigiendo autenticación por llaves públicas en un puerto SSH personalizado, y la encriptación de la comunicación web forzando protocolos modernos como TLS 1.2/1.3 junto con cabeceras de seguridad, se redujo drásticamente la superficie de ataque del servidor. Las pruebas cruzadas realizadas confirmaron que estas barreras conjuntas no solo garantizan la confidencialidad e integridad de los datos, sino que neutralizan efectivamente intentos de accesos no autorizados y ataques automatizados, cumpliendo con éxito los objetivos de seguridad y conectividad de la red entre pares.