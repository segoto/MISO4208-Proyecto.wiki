# Estrategia de Pruebas
# Diseño Herramienta
# Funcionalidades Herramienta
# Demos

# Defectos Encontrados
## Habitica Web BDT
Cuando hicimos la prueba para registrarse en la página, dejando todos los campos vacíos, obtuvimos un error en la respuesta que esperaba la prueba. Esto era que el mensaje de error esperado no se estaba mostrando en la página. Por esta razón, decidimos profundizar en este problema y nos dimos cuenta de que cuando el correo está vacío, no se muestran las mismas alertas que utiliza cuando el username o la clave están vacíos (una notificación roja al lado derecho superior de la pantalla), sino las alertas por defecto del browser. En este caso, el defecto fue una falta de consistencia en la forma como se despliegan las notificaciones al usuario.