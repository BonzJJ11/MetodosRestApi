# Consulta de MetodosRestApi
# Listado de Métodos HTTP

El **Protocolo de Transferencia de Hipertexto (HTTP)** define un conjunto de **métodos o verbos** que indican la acción que el cliente desea realizar sobre un recurso en el servidor.  
Cada método cumple un propósito específico dentro de la comunicación cliente-servidor y es fundamental para el funcionamiento de la web y las APIs.

**En resumen:**  
Cada método HTTP indica **qué tipo de acción** realiza el cliente sobre los recursos del servidor.  
Por ejemplo:  
- `GET` **lee**,  
- `POST` **crea**,  
- `PUT` y `PATCH` **actualizan**,  
- `DELETE` **elimina**.  

---

### 1. **GET**
- **Descripción:** Solicita información de un recurso sin modificarlo.  
- **Uso típico:** Obtener datos, páginas o recursos desde el servidor.  
- **Características:**  
  - No modifica los datos del servidor.  
  - Puede almacenarse en caché.  
  - Es un método seguro e idempotente.

---

### 2. **POST**
- **Descripción:** Envía información al servidor para crear un nuevo recurso.  
- **Uso típico:** Envío de formularios o creación de registros en una API.  
- **Características:**  
  - Modifica el estado del servidor.  
  - No es idempotente (cada solicitud puede producir un resultado diferente).

---

### 3. **PUT**
- **Descripción:** Actualiza un recurso existente reemplazando completamente su contenido.  
- **Uso típico:** Actualizar la información completa de un elemento existente.  
- **Características:**  
  - Es idempotente.  
  - Reemplaza el recurso con la nueva información enviada.

---

### 4. **PATCH**
- **Descripción:** Actualiza parcialmente un recurso existente.  
- **Uso típico:** Modificar solo algunos campos de un recurso.  
- **Características:**  
  - No reemplaza todo el recurso.  
  - No siempre es idempotente.

---

### 5. **DELETE**
- **Descripción:** Elimina un recurso del servidor.  
- **Uso típico:** Borrar datos o eliminar elementos en una API.  
- **Características:**  
  - Es idempotente.  
  - Elimina de forma permanente el recurso.

---

### 6. **OPTIONS**
- **Descripción:** Solicita información sobre los métodos HTTP permitidos para un recurso.  
- **Uso típico:** Verificar la configuración del servidor o compatibilidad CORS.  
- **Características:**  
  - No modifica el recurso.  
  - Es útil para descubrir las capacidades del servidor.

---

### 7. **HEAD**
- **Descripción:** Igual que GET, pero solo obtiene los encabezados de la respuesta sin el cuerpo.  
- **Uso típico:** Verificar la existencia o el estado de un recurso.  
- **Características:**  
  - No transfiere el contenido del recurso.  
  - Es idempotente y seguro.

---

### 8. **CONNECT**
- **Descripción:** Establece un túnel de comunicación con el servidor, generalmente para conexiones seguras HTTPS.  
- **Uso típico:** Configuración de proxies o conexiones cifradas.  
- **Características:**  
  - No se usa comúnmente por los usuarios finales.  
  - Es utilizado por los navegadores para crear conexiones seguras.

---

### 9. **TRACE**
- **Descripción:** Devuelve la solicitud recibida para fines de diagnóstico.  
- **Uso típico:** Depuración y verificación del recorrido de la solicitud HTTP.  
- **Características:**  
  - No debe usarse en producción por motivos de seguridad.  
  - Es idempotente.

---

## Resumen General De Los Metodos

| Método  | Descripción breve                     | Idempotente | Modifica recurso |
|----------|---------------------------------------|--------------|------------------|
| GET      | Obtiene información                  | ✅ Sí         | ❌ No             |
| POST     | Crea un nuevo recurso                | ❌ No         | ✅ Sí             |
| PUT      | Reemplaza un recurso completo        | ✅ Sí         | ✅ Sí             |
| PATCH    | Modifica parcialmente un recurso     | ❌ No         | ✅ Sí             |
| DELETE   | Elimina un recurso                   | ✅ Sí         | ✅ Sí             |
| OPTIONS  | Consulta métodos permitidos          | ✅ Sí         | ❌ No             |
| HEAD     | Obtiene solo encabezados             | ✅ Sí         | ❌ No             |
| CONNECT  | Establece túneles de conexión        | ❌ No         | ❌ No             |
| TRACE    | Devuelve la solicitud para depuración| ✅ Sí         | ❌ No             |

---
# Relación de los métodos HTTP con la arquitectura web

Los métodos HTTP son el lenguaje que permite que las aplicaciones en la web se comuniquen.  
Cada arquitectura —ya sea REST, SOAP u otra— los aprovecha de una forma particular para lograr el intercambio de información entre el cliente y el servidor.

---

## REST: la arquitectura más común

La arquitectura **REST (Representational State Transfer)** usa directamente los métodos HTTP para representar acciones sobre los recursos del sistema.  
En este enfoque, **cada URL representa un recurso** (por ejemplo, un usuario o producto) y los métodos HTTP definen lo que se hace con él.

**En REST:**
- `GET` obtiene información del recurso.  
- `POST` crea un nuevo elemento.  
- `PUT` reemplaza un recurso completo.  
- `PATCH` actualiza una parte específica.  
- `DELETE` lo elimina del servidor.

Esta organización hace que las APIs REST sean **simples, predecibles y compatibles con cualquier cliente web** (navegadores, móviles o aplicaciones externas).

---

## SOAP: un enfoque más estructurado

**SOAP (Simple Object Access Protocol)** es una arquitectura más formal que también puede funcionar sobre HTTP, aunque no depende directamente de sus métodos.  
En SOAP, las solicitudes se envían como **mensajes XML** dentro del cuerpo de una petición (normalmente `POST`).

🔹 A diferencia de REST, en SOAP:
- La acción no la define el método HTTP, sino el **contenido del mensaje XML**.  
- Usa reglas más estrictas, con **esquemas, validaciones y contratos** definidos.  
- Es común en entornos empresariales y sistemas legados por su robustez.

---

## Otras arquitecturas modernas

Aunque REST y SOAP son las más conocidas, hoy existen nuevas formas de comunicación que también interactúan con HTTP:

### 🔸 GraphQL
- Utiliza el método `POST` para enviar consultas flexibles.  
- El cliente pide exactamente los datos que necesita.  
- Reduce el tráfico y las peticiones repetidas.

### 🔸 gRPC
- Basado en **HTTP/2**, pero utiliza mensajes binarios en lugar de texto.  
- Permite una comunicación más rápida entre servicios.  
- Es común en sistemas distribuidos o microservicios.

### 🔸 WebSockets
- No usa los métodos HTTP tradicionales.  
- Mantiene una conexión abierta y bidireccional entre cliente y servidor.  
- Ideal para aplicaciones en tiempo real (chat, notificaciones, juegos, etc.).

---

| Arquitectura | Uso de métodos HTTP | Características principales |
|---------------|--------------------|------------------------------|
| **REST** | Usa directamente los métodos (GET, POST, PUT, DELETE, etc.) | Simple, flexible y ampliamente adoptada. |
| **SOAP** | Usa HTTP solo como transporte (generalmente POST) | Estructurada, segura y basada en XML. |
| **GraphQL** | Usa POST con consultas personalizadas | Eficiente y centrada en los datos. |
| **gRPC** | Usa HTTP/2 con mensajes binarios | Rápida y óptima para microservicios. |
| **WebSockets** | No usa métodos HTTP | Comunicación en tiempo real. |

---

En conclusión, los métodos HTTP son la **base de la comunicación entre aplicaciones web**,  
pero la **forma en que cada arquitectura los utiliza** depende del propósito:  
- REST los adopta como parte de su diseño,  
- SOAP los encapsula dentro de sus mensajes,  
- y las arquitecturas modernas como GraphQL o gRPC los reinventan para adaptarse a nuevas necesidades.

---
# Ejemplo completo de los métodos HTTP en una API de Contactos

```http
# 1️⃣ GET — Obtener contactos
GET /api/contactos

# Respuesta:
[
  {
    "id": 1,
    "nombre": "Ana Torres",
    "telefono": "3004567890",
    "email": "ana.torres@example.com"
  },
  {
    "id": 2,
    "nombre": "Carlos Pérez",
    "telefono": "3159876543",
    "email": "carlos.perez@example.com"
  }
]

# 2️⃣ POST — Crear un nuevo contacto
POST /api/contactos
Content-Type: application/json

#  Cuerpo enviado:
{
  "nombre": "Laura Gómez",
  "telefono": "3112223344",
  "email": "laura.gomez@example.com"
}

# Respuesta:
{
  "mensaje": "Contacto creado exitosamente",
  "id": 3
}

# 3️⃣ PUT — Actualizar un contacto existente
PUT /api/contactos/2
Content-Type: application/json

#  Cuerpo enviado:
{
  "nombre": "Carlos Pérez Gómez",
  "telefono": "3209998877",
  "email": "carlos.perez@example.com"
}

#  Respuesta:
{
  "mensaje": "Contacto actualizado correctamente",
  "contacto": {
    "id": 2,
    "nombre": "Carlos Pérez Gómez",
    "telefono": "3209998877",
    "email": "carlos.perez@example.com"
  }
}

# 4️⃣ DELETE — Eliminar un contacto
DELETE /api/contactos/1

#  Respuesta:
{
  "mensaje": "Contacto eliminado con éxito"
}

#  Resultado final al volver a hacer GET
GET /api/contactos

#  Respuesta:
[
  {
    "id": 2,
    "nombre": "Carlos Pérez Gómez",
    "telefono": "3209998877",
    "email": "carlos.perez@example.com"
  },
  {
    "id": 3,
    "nombre": "Laura Gómez",
    "telefono": "3112223344",
    "email": "laura.gomez@example.com"
  }
]

