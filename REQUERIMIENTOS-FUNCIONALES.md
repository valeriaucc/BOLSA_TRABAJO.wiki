# 2. Requerimientos Funcionales (RF)

---

## 2.1 Gestión de Usuarios

### RF1
|Identificador|RF-001|  
|------|------|  
|Nombre|Registro de postulante|  
|Descripción|El sistema debe permitir a los postulantes registrarse proporcionando al menos: nombre completo, correo electrónico, contraseña, número de teléfono y currículum en formato digital (PDF o DOCX).|  
|Criterios de Aceptación|  
- El registro debe validar que el correo no esté registrado previamente.  
- Todos los campos deben ser obligatorios.  
- El currículum debe aceptarse solo en formato PDF o DOCX.  
- El sistema debe mostrar mensajes claros de error o confirmación.  

### RF2
|Identificador|RF-002|  
|------|------|  
|Nombre|Registro de empresa|  
|Descripción|El sistema debe permitir a las empresas registrarse proporcionando: nombre de la empresa, sector de actividad, correo electrónico, contraseña, ubicación y datos de contacto.|  
|Criterios de Aceptación|  
- Los campos obligatorios deben completarse antes de enviar el formulario.  
- El correo debe tener formato válido y no estar duplicado.  
- El sistema debe mostrar un mensaje de éxito tras el registro.  

### RF3
|Identificador|RF-003|  
|------|------|  
|Nombre|Validación de correos electrónicos|  
|Descripción|El sistema debe validar que los correos electrónicos no estén duplicados y tengan un formato válido.|  
|Criterios de Aceptación|  
- El sistema debe detectar correos con formato inválido.  
- No se permitirá registrar un correo existente.  
- Se mostrará un mensaje de error claro si ocurre una duplicidad.  

### RF4
|Identificador|RF-004|  
|------|------|  
|Nombre|Inicio de sesión de usuarios|  
|Descripción|El sistema debe permitir que los usuarios inicien sesión mediante correo y contraseña, validando las credenciales contra la base de datos.|  
|Criterios de Aceptación|  
- El sistema debe validar credenciales correctas antes del acceso.  
- Se deben mostrar mensajes de error en caso de datos incorrectos.  
- El usuario solo podrá acceder si su cuenta está activa.  

### RF5
|Identificador|RF-005|  
|------|------|  
|Nombre|Actualización de datos personales|  
|Descripción|El sistema debe permitir a los usuarios actualizar sus datos personales en cualquier momento.|  
|Criterios de Aceptación|  
- Los cambios deben reflejarse inmediatamente en la base de datos.  
- Se debe validar el formato de los nuevos datos.  
- El usuario debe recibir confirmación del cambio realizado.  

### RF6
|Identificador|RF-006|  
|------|------|  
|Nombre|Eliminación de cuenta|  
|Descripción|El sistema debe permitir a los usuarios eliminar su cuenta, previo mensaje de confirmación.|  
|Criterios de Aceptación|  
- El sistema debe mostrar un mensaje de advertencia antes de eliminar la cuenta.  
- Una vez eliminada, el usuario no podrá acceder nuevamente.  
- Debe generarse un registro del evento de eliminación.  

### RF7
|Identificador|RF-007|  
|------|------|  
|Nombre|Gestión de roles de usuario|  
|Descripción|El sistema debe distinguir entre los roles de Postulante, Empresa y Administrador, asignando permisos específicos a cada uno.|  
|Criterios de Aceptación|  
- Cada rol debe tener acceso solo a sus funcionalidades.  
- El administrador podrá supervisar usuarios y contenido.  
- Las empresas podrán publicar ofertas.  
- Los postulantes podrán buscar y postularse a empleos.  

---

## 2.2 Gestión de Ofertas de Trabajo

### RF8
|Identificador|RF-008|  
|------|------|  
|Nombre|Creación de ofertas de empleo|  
|Descripción|El sistema debe permitir a las empresas crear ofertas de empleo con campos como título, descripción, requisitos, ubicación, modalidad, rango salarial y fecha de publicación. Debe poder guardarse como borrador.|  
|Criterios de Aceptación|  
- Los campos obligatorios deben completarse antes de guardar o publicar.  
- Se debe permitir guardar como borrador.  
- El sistema debe mostrar mensajes de confirmación.  

### RF9
|Identificador|RF-009|  
|------|------|  
|Nombre|Validación de campos obligatorios en ofertas|  
|Descripción|El sistema debe validar que los campos obligatorios de una oferta estén completos antes de publicarla.|  
|Criterios de Aceptación|  
- No se permitirá publicar sin completar los campos requeridos.  
- Los campos incompletos deben resaltarse en el formulario.  

### RF10
|Identificador|RF-010|  
|------|------|  
|Nombre|Modificación de ofertas publicadas|  
|Descripción|El sistema debe permitir a las empresas modificar ofertas previamente publicadas.|  
|Criterios de Aceptación|  
- Solo el creador de la oferta podrá modificarla.  
- Los cambios deben reflejarse de inmediato.  

### RF11
|Identificador|RF-011|  
|------|------|  
|Nombre|Eliminación de ofertas|  
|Descripción|El sistema debe permitir a las empresas eliminar ofertas de trabajo.|  
|Criterios de Aceptación|  
- Se debe mostrar un mensaje de confirmación antes de eliminar.  
- Una vez eliminada, la oferta no será visible para los postulantes.  

### RF12
|Identificador|RF-012|  
|------|------|  
|Nombre|Visualización de ofertas disponibles|  
|Descripción|El sistema debe permitir a los postulantes visualizar todas las ofertas disponibles en un listado general.|  
|Criterios de Aceptación|  
- Las ofertas deben mostrarse ordenadas por fecha o relevancia.  
- Solo se mostrarán ofertas activas.  

### RF13
|Identificador|RF-013|  
|------|------|  
|Nombre|Búsqueda de ofertas|  
|Descripción|El sistema debe permitir a los postulantes buscar ofertas por filtros: título, empresa, ubicación o modalidad.|  
|Criterios de Aceptación|  
- Los filtros deben aplicarse correctamente.  
- Los resultados deben mostrarse en menos de 2 segundos.  

### RF14
|Identificador|RF-014|  
|------|------|  
|Nombre|Detalle de oferta|  
|Descripción|El sistema debe mostrar a los postulantes el detalle completo de la oferta seleccionada.|  
|Criterios de Aceptación|  
- Debe incluir descripción, requisitos, empresa y rango salarial.  
- El detalle debe cargarse correctamente desde la base de datos.  

---

## 2.3 Gestión de Postulaciones

### RF15
|Identificador|RF-015|  
|------|------|  
|Nombre|Postulación a ofertas|  
|Descripción|El sistema debe permitir a los postulantes postularse a una oferta con un clic, registrando perfil, currículum y fecha/hora de postulación.|  
|Criterios de Aceptación|  
- La postulación debe registrarse correctamente.  
- Se debe evitar postularse dos veces a la misma oferta.  
- Debe generarse confirmación visual.  

### RF16
|Identificador|RF-016|  
|------|------|  
|Nombre|Control de postulaciones duplicadas|  
|Descripción|El sistema debe garantizar que un postulante solo pueda postularse una vez a cada oferta.|  
|Criterios de Aceptación|  
- Si el usuario intenta postularse nuevamente, se mostrará un mensaje de advertencia.  

### RF17
|Identificador|RF-017|  
|------|------|  
|Nombre|Registro de fecha y hora de postulación|  
|Descripción|El sistema debe registrar la fecha y hora exacta de cada postulación.|  
|Criterios de Aceptación|  
- Cada postulación debe incluir un sello de tiempo (timestamp).  

### RF18
|Identificador|RF-018|  
|------|------|  
|Nombre|Visualización de postulaciones por empresa|  
|Descripción|El sistema debe permitir a las empresas visualizar las postulaciones recibidas en cada oferta.|  
|Criterios de Aceptación|  
- Las postulaciones deben mostrarse con información del postulante.  

### RF19
|Identificador|RF-019|  
|------|------|  
|Nombre|Acceso al perfil del postulante|  
|Descripción|El sistema debe permitir a las empresas acceder al perfil del postulante y descargar su currículum.|  
|Criterios de Aceptación|  
- Los archivos deben descargarse correctamente.  
- El acceso debe restringirse solo a empresas con ofertas activas.  

### RF20
|Identificador|RF-020|  
|------|------|  
|Nombre|Historial de postulaciones|  
|Descripción|El sistema debe permitir a los postulantes visualizar el historial de todas sus postulaciones realizadas.|  
|Criterios de Aceptación|  
- El historial debe incluir oferta, fecha y estado.  
- Los datos deben estar ordenados cronológicamente.  

---

## 2.4 Administración del Sistema

### RF21
|Identificador|RF-021|  
|------|------|  
|Nombre|Gestión de cuentas de usuarios|  
|Descripción|El sistema debe permitir al administrador visualizar, activar, desactivar o eliminar cuentas de usuarios y empresas.|  
|Criterios de Aceptación|  
- Solo el administrador podrá realizar estas acciones.  
- Las acciones deben confirmarse mediante mensaje.  

### RF22
|Identificador|RF-022|  
|------|------|  
|Nombre|Supervisión de ofertas|  
|Descripción|El sistema debe permitir al administrador supervisar las ofertas publicadas y eliminarlas en caso de incumplimiento de políticas.|  
|Criterios de Aceptación|  
- El administrador podrá ver todas las ofertas publicadas.  
- Se debe permitir eliminar o suspender una oferta.  

### RF23
|Identificador|RF-023|  
|------|------|  
|Nombre|Generación de reportes administrativos|  
|Descripción|El sistema debe generar reportes básicos para el administrador: número total de usuarios, ofertas activas y postulaciones realizadas. Los reportes podrán visualizarse o exportarse en PDF.|  
|Criterios de Aceptación|  
- Los reportes deben generarse correctamente y exportarse en PDF.  
- Los datos deben actualizarse en tiempo real.  
