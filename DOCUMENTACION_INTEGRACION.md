# Documentación de Integración: OpenLDAP y Apache HTTP Server

**Autora:** Katherine Galadriel Alemán Cárdenas  
**Dominio base:** `katherine.test` (`dc=katherine,dc=test`)  
**Repositorio:** `practica-ldap`

---

## 1. Arquitectura e Infraestructura de Red

El entorno de laboratorio se ha desplegado mediante **Vagrant** y **VirtualBox** utilizando imágenes base `debian/bookworm64` interconectadas a través de una red privada (`192.168.57.0/24`):

| Nodo | Hostname | Dirección IP | Función |
| :--- | :--- | :--- | :--- |
| **DNS** | `dns.katherine.test` | `192.168.57.5/24` | Resolución de nombres de la zona `katherine.test` |
| **Negocio (Web)** | `negocio.katherine.test` | `192.168.57.7/24` | Servidor web Apache con área `/privado` protegida |
| **LDAP** | `ldap.katherine.test` | `192.168.57.8/24` | Servidor de directorio OpenLDAP (`slapd`) |

---

## 2. Estructura Lógica del Árbol de Directorio (DIT)

El directorio se ha estructurado mediante ficheros LDIF almacenados en `files/ldif/` con saltos de línea UNIX (`LF`):

* **Unidades Organizativas (`files/ldif/unidades_organizativas.ldif`):**
  * `ou=Usuarios,dc=katherine,dc=test`: contiene las cuentas de usuario del sistema.
  * `ou=Grupos,dc=katherine,dc=test`: contiene los grupos POSIX para autorización.
* **Grupo de autorización (`files/ldif/grupos.ldif`):**
  * `cn=webusers,ou=Grupos,dc=katherine,dc=test` (`objectClass: posixGroup`, `gidNumber: 2000`), con el atributo `memberUid: jdoe`.
* **Usuario de prueba (`files/ldif/usuarios.ldif`):**
  * `uid=jdoe,ou=Usuarios,dc=katherine,dc=test` (`inetOrgPerson`, `posixAccount`, `shadowAccount`), con contraseña cifrada mediante hash `{SSHA}` generado con `slappasswd`.
* **Cuenta de consulta para Apache (`files/ldif/ldap-reader.ldif`):**
  * `cn=ldap-reader,dc=katherine,dc=test` (`organizationalRole`, `simpleSecurityObject`), dedicada exclusivamente a realizar búsquedas de lectura desde el servidor web sin exponer ni utilizar la cuenta administradora `cn=admin`.

---

## 3. Configuración de Apache y Parámetros de Integración

En el servidor `negocio` se habilitaron los módulos `ldap` y `authnz_ldap` (`a2enmod ldap authnz_ldap`) y se definió la directiva `<Location "/privado">` en `/etc/apache2/conf-available/ldap-auth.conf` (con permisos restrictivos `600` y excluido del control de versiones por contener credenciales de enlace en texto claro):

* **URL de conexión (`AuthLDAPURL`):**  
  `ldap://192.168.57.8:389/ou=Usuarios,dc=katherine,dc=test?uid?sub?(objectClass=inetOrgPerson)`
  * **Servidor y puerto:** `192.168.57.8:389` (protocolo LDAP estándar).
  * **Base de búsqueda:** `ou=Usuarios,dc=katherine,dc=test`.
  * **Atributo identificador:** `uid` (coincide con el identificador introducido en la autenticación HTTP Basic).
  * **Alcance (`scope`):** `sub` (búsqueda en todo el subárbol de `ou=Usuarios`).
  * **Filtro:** `(objectClass=inetOrgPerson)`, limitando la búsqueda a entradas de tipo persona/usuario.
* **Cuenta de enlace (`AuthLDAPBindDN`):**  
  `cn=ldap-reader,dc=katherine,dc=test` realiza el *bind* inicial para localizar el DN completo del usuario antes de validar sus credenciales.
* **Autorización por grupo:**  
  * `AuthLDAPGroupAttribute memberUid` y `AuthLDAPGroupAttributeIsDN off` indican a Apache que compruebe el `uid` en texto plano dentro del atributo `memberUid` del grupo POSIX, en lugar de buscar un DN completo.
  * `Require ldap-group cn=webusers,ou=Grupos,dc=katherine,dc=test` restringe el acceso al recurso exclusivamente a los miembros del grupo `webusers`.

---

## 4. Pruebas de Validación

1. **Verificación de la entrada raíz tras configurar `slapd` (`cap1.png`):**  
   Consulta inicial mediante `sudo ldapsearch -Q -LLL -Y EXTERNAL -H ldapi:/// -b "dc=katherine,dc=test"` confirmando la creación de la base del directorio `dc=katherine,dc=test` para `Empresa S.A.`.  
   ![Verificación de la base DN inicial](img/cap1.png)

2. **Importación de Unidades Organizativas y Grupo POSIX (`cap2.png`):**  
   Carga de los ficheros `unidades_organizativas.ldif` (`ou=Usuarios`, `ou=Grupos`) y `grupos.ldif` (`cn=webusers`, `gidNumber: 2000`) mediante `ldapadd`.  
   ![Carga de OUs y grupo webusers](img/cap2.png)

3. **Generación de hash `{SSHA}` para credenciales de usuario (`cap3.png`):**  
   Cifrado de la contraseña mediante `sudo slappasswd` antes de almacenarla en `usuarios.ldif`.  
   ![Generación de hash SSHA con slappasswd](img/cap3.png)

4. **Alta del usuario `jdoe` y prueba directa de autenticación (`cap4.png`):**  
   Importación de `usuarios.ldif` y validación de identidad (`LDAP Bind`) con `ldapwhoami -x -D "uid=jdoe,ou=Usuarios,dc=katherine,dc=test" -W`, devolviendo el DN autenticado.  
   ![Alta de jdoe y validación con ldapwhoami](img/cap4.png)

5. **Comprobación del árbol completo del directorio (`cap5.png`):**  
   Ejecución de `ldapsearch -x -b "dc=katherine,dc=test"` verificando las 6 entradas activas: dominio base, OUs `Usuarios` y `Grupos`, grupo `webusers`, usuario `jdoe` y cuenta de consulta `cn=ldap-reader`.  
   ![Árbol completo del directorio LDAP](img/cap5.png)

6. **Acceso autorizado a `/privado/` en Apache (`cap6.png`):**  
   Petición `curl -i -u jdoe http://192.168.57.7/privado/` con credenciales válidas, obteniendo respuesta `HTTP/1.1 200 OK` y el contenido protegido (`Acceso validado mediante LDAP.`).  
   ![Acceso autorizado HTTP 200 OK](img/cap6.png)

7. **Rechazo de acceso no autorizado a `/privado/` (`cap7.png`):**  
   Petición `curl -i -u jdoe http://192.168.57.7/privado/` con contraseña incorrecta, bloqueada por Apache con código `HTTP/1.1 401 Unauthorized` (`Basic realm="Acceso LDAP"`).  
   ![Acceso denegado HTTP 401 Unauthorized](img/cap7.png)

---

## 5. Estructura del Repositorio

```text
practica-ldap/
├── .gitignore
├── Vagrantfile
├── DOCUMENTACION_INTEGRACION.md
├── files/
│   └── ldif/
│       ├── unidades_organizativas.ldif
│       ├── grupos.ldif
│       ├── usuarios.ldif
│       └── ldap-reader.ldif
└── img/
    ├── cap1.png
    ├── cap2.png
    ├── cap3.png
    ├── cap4.png
    ├── cap5.png
    ├── cap6.png
    └── cap7.png

```    