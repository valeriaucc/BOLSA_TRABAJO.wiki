---

## 1. Plataforma y Arquitectura

### RNF1
|Identificador|RNF-001|  
|------|------|  
|Nombre|Tecnología Backend|  
|Descripción|El sistema debe desarrollarse en Java utilizando Spring Boot para la capa backend.|  

### RNF2
|Identificador|RNF-002|  
|------|------|  
|Nombre|Base de datos|  
|Descripción|El sistema debe emplear MongoDB para almacenar la información, con tiempos de respuesta ≤ 1.5 segundos.|  

### RNF3
|Identificador|RNF-003|  
|------|------|  
|Nombre|Arquitectura MVC|  
|Descripción|El sistema debe seguir el patrón de arquitectura MVC (Modelo-Vista-Controlador).|  

### RNF4
|Identificador|RNF-004|  
|------|------|  
|Nombre|Servicios RESTful|  
|Descripción|El backend debe exponer sus funcionalidades mediante servicios RESTful con operaciones CRUD.|  

---

## 2. Seguridad

### RNF5
|Identificador|RNF-005|  
|------|------|  
|Nombre|Seguridad en credenciales|  
|Descripción|El sistema debe validar credenciales antes del acceso y almacenar contraseñas con algoritmos de hash seguros (bcrypt o SHA-256).|  

### RNF6
|Identificador|RNF-006|  
|------|------|  
|Nombre|Validación de formularios|  
|Descripción|Los formularios deben validar que no existan campos vacíos o datos inválidos.|  

---

## 3. Rendimiento

### RNF7
|Identificador|RNF-007|  
|------|------|  
|Nombre|Tiempo de respuesta|  
|Descripción|El sistema debe responder en menos de 2 segundos bajo condiciones normales (máximo 50 usuarios concurrentes).|  

---

## 4. Usabilidad y Documentación

### RNF9
|Identificador|RNF-009|  
|------|------|  
|Nombre|Interfaz intuitiva|  
|Descripción|El sistema debe presentar una interfaz web sencilla e intuitiva.|  

### RNF10
|Identificador|RNF-010|  
|------|------|  
|Nombre|Mensajes de error claros|  
|Descripción|El sistema debe mostrar mensajes de error comprensibles en caso de fallos.|  

### RNF11
|Identificador|RNF-011|  
|------|------|  
|Nombre|Documentación técnica|  
|Descripción|El sistema debe contar con documentación de endpoints mediante Swagger o Postman Collection.|  

---

## 5. Mantenibilidad

### RNF12
|Identificador|RNF-012|  
|------|------|  
|Nombre|Convenciones de código|  
|Descripción|El código debe seguir convenciones básicas de Java con nombres descriptivos y comentarios.|  

### RNF13
|Identificador|RNF-013|  
|------|------|  
|Nombre|Facilidad de extensión|  
|Descripción|El sistema debe permitir incorporar nuevas funcionalidades sin afectar las existentes, sin reescribir más del 30% del código afectado.|  
