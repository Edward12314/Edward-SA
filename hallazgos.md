# Legajo de Hallazgos — Auditoría Web

**Seguridad y Auditoría Informática**
**Caso: (OWASP Juice Shop)**

> **Instrucciones:** por cada prueba que realizaste, llena un hallazgo. En "Evidencia" describe con tus palabras qué hiciste y qué resultado viste (puedes pegar el texto del resultado).

---

## 1. Ficha del equipo

| Campo | Detalle |
| --- | --- |
| Nombres y Apellidos | Fernando Edward Salazar Chavez |
| Sistema auditado | Juice Shop (empresa simulada Cóndor Andino S.A.C.) |
| Fecha de la prueba | 03/12/2026 |
| Entorno (URL) | http://localhost:3000 |

---

## 2. Resumen de hallazgos

*(Completa esta tabla al final.)*

| # | Hallazgo | OWASP | STRIDE | Severidad |
| --- | --- | --- | --- | --- |
| 1 | Inyeccion SQL en el login | A03 Inyeccion | Spoofing | Critica |
| 2 | Vista de usuarios en panel de admin | A01 Control de acceso roto | Information Disclosure	 | Alta |
| 3 | XSS en buscador | A03 Inyección | Tampering | Alta |
| 4 | Documento confidencial en /ftp	 | A05 Configuración incorrecta	 | Information Disclosure	 | Alta |
| 5 | API /api/products expuesta | A01 Control de acceso roto | Information Disclosure	 | Media |
| 6 | Preguntas de seguridad fáciles de adivinar | A07 Fallas de autenticación | Spoofing | Alta |

---

## 3. Ejemplo resuelto (modelo)

### Hallazgo N° 1: Inyeccion SQL en login

**Prueba realizada:** En el campo del login se ingreso a traves de ' OR 1=1-- y en contraseña cualquier valor

**Evidencia (lo que observamos):** El sistema concedio el acceso como administrador sin credenciales

| Elemento | Descripción |
| --- | --- |
| **Condición** | Se entra con 'OR 1=1-- sin credenciales validas |
| **Criterio** | Inyeccion (Inyection), debe usar consultas parametrizadas |
| **Causa** | La entrada del usuario permite concatenar dentro de la consulta SQL |
| **Efecto** | Acceso no autorizado como administrador |
| **Recomendación** | Usar consultas parametrizadas y validacion de entradas |

---

## 4. Tus hallazgos (llena uno por cada prueba)

### Hallazgo N° 2 : Vista de usuarios en panel administrador

**Prueba realizada:** Con una sesion de administrador se navego a localhost:3000/#/administration

**Evidencia (lo que observamos):** Aparecio la lista de todos los usuarios registrados con sus correos

| Elemento | Descripción |
| --- | --- |
| **Condición** | El panel de administrador deja ver los datos de todos los usuario |
| **Criterio** | Falla en el control de acceso: los permisos se deben revisar en el servidor |
| **Causa** | La ruta solo esta escondida en la pagina y no hay una buena revision sel rol de usuario |
| **Efecto** | Se muestran datos personales algo que es ilegal |
| **Recomendación** | Revisar el rol del usuario en el backend y pedir MFA a los administradores |

### Hallazgo N° 3 : XSS en el buscador 

**Prueba realizada:** En el buscador se escribio <iframe src="javascript:alert(xss)">

**Evidencia (lo que observamos):** El navegador ejecuto el codigo, salio la alerta y el sistema marco como resuelto el reto "DOM XSS"

| Elemento | Descripción |
| --- | --- |
| **Condición** | El buscador ejecuta como código lo que la persona escribe |
| **Criterio** | Inyección (XSS): lo que se muestra en pantalla se debe limpiar antes |
| **Causa** | El texto que se busca se pone en la página sin ningún filtro |
| **Efecto** | Un atacante podría robar sesiones o llevar a la gente a páginas peligrosas |
| **Recomendación** | Limpiar y codificar lo que se muestra, y aplicar una política CSP |

### Hallazgo N° 4 : Documento confidencial en /ftp

**Prueba realizada:** Se abrió localhost:3000/robots.txt y después se entró a la ruta /ftp

**Evidencia (lo que observamos):** El archivo robots.txt tenía la línea Disallow: /ftp, y en esa ruta se pudo abrir un documento confidencial

| Elemento | Descripción |
| --- | --- |
| **Condición** | Hay archivos internos que cualquiera puede abrir sin iniciar sesión |
| **Criterio** | Mala configuración: las carpetas no deben estar abiertas al público |
| **Causa** | El archivo robots.txt muestra dónde está la carpeta y además se puede ver la lista de archivos |
| **Efecto** | Se pueden filtrar documentos confidenciales de la empresa |
| **Recomendación** | Sacar los archivos sensibles del servidor y desactivar la lista de archivos de las carpetas |

### Hallazgo N° 5 : API /api/products abierta sin iniciar sesión

**Prueba realizada:** Se entró a localhost:3000/api/products sin haber iniciado sesión

**Evidencia (lo que observamos):** Se mostró todo el catálogo en formato JSON, con datos internos como deluxePrice y deletedAt.

| Elemento | Descripción |
| --- | --- |
| **Condición** | La API entrega información interna a personas que no han iniciado sesión |
| **Criterio** | Falla en el control de acceso: solo se debe mostrar lo necesario |
| **Causa** | El backend envía el registro completo tal como está en la base de datos |
| **Efecto** | Un atacante puede conocer cómo está armado el sistema por dentro |
| **Recomendación** | Mostrar solo los campos necesarios y pedir inicio de sesión en los endpoints |

### Hallazgo N° 6 : Preguntas de seguridad fáciles de adivinar

**Prueba realizada:** En la opción "Forgot Password" se probaron los correos bender@, ciso@ y support@juice-sh.op.

**Evidencia (lo que observamos):** El sistema mostró la pregunta de seguridad de cada usuario (por ejemplo, "Name of your favorite pet?").

| Elemento | Descripción |
| --- | --- |
| **Condición** | Se puede cambiar una contraseña solo con responder una pregunta fácil |
| **Criterio** | Fallas de autenticación: la recuperación de contraseña debe ser segura |
| **Causa** | Se usan preguntas fáciles de adivinar como única forma de verificar a la persona |
| **Efecto** | Robo de cuentas y acceso sin permiso (Ley 30096) |
| **Recomendación** | Mandar un enlace al correo para cambiar la contraseña y sumar MFA |

---

## 5. Lista de cotejo (antes de entregar)

- [ ] Cada hallazgo describe en texto la prueba y lo que se observó
- [ ] Cada hallazgo está clasificado en una categoría OWASP
- [ ] Cada hallazgo tiene una recomendación concreta (un control)
- [ ] Se completó la tabla resumen con la severidad de cada uno
- [ ] Se menciona al menos una implicancia legal (Ley 29733 o 30096)
