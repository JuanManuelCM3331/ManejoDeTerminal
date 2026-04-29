\# DEVOPS DOCKER - ACTIVIDAD SEMANA 01



\## DEUDA TÉCNICA  



\### Código duplicado o poco mantenible  

El código no presenta funciones, bucles ni condicionales duplicados. Cada bloque está correctamente separado y sigue buenas prácticas de programación.  



\### Ausencia de pruebas  

El programa funciona correctamente. Durante el testeo de todos los componentes no se presentó ningún error.  



\### Documentación deficiente  

Faltan comentarios que expliquen ciertas líneas de código que pueden resultar confusas a simple vista.  

Por ejemplo, la variable `tipo`, que maneja estados como `ok` y `err`, controla el color de la caja de mensaje que aparece cuando ocurre algún evento.  

Si falla una validación, se marca como error y el bloque HTML con Tailwind muestra el mensaje junto con el estilo correspondiente.  



\### Configuración manual de ambientes  

No se requiere configuración manual. En caso de ejecutar en desarrollo, se debe utilizar un servidor que ejecute código PHP, como Apache desde XAMPP.  



\### Dependencias desactualizadas  

No es necesario actualizar ni descargar dependencias. Sin embargo, no se tiene certeza sobre posibles incompatibilidades en versiones anteriores de software como Apache o XAMPP.  



\### Despliegues sin control  

El sistema permite despliegues de forma demasiado sencilla, sin control adecuado.  



\### Correcciones directas en producción  

El sistema presenta problemas graves de seguridad:  

\- No cuenta con protección CSRF  

\- No tiene autenticación  

\- El método `confirm()` de JavaScript puede ser evadido fácilmente  

\- Los datos se almacenan en memoria (array), sin persistencia  



Se recomienda el uso de una base de datos, incluso una NoSQL, para mejorar este aspecto.  

