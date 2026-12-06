# Nexo Coworking 

Nexo es una empresa que ofrece espacios de trabajo compartidos para desarrolladores, estudiantes, trabajadores independientes y pequeñas empresas.

## Historias de usuario 

### HU-01

Identidad y navegación

Como visitante, quiero identificar fácilmente la empresa y navegar entre las diferentes secciones del sitio web para encontrar la información que necesito.

Criterios de aceptación
- Logo o identidad textual de la empresa.
- Mínimo cuatro enlaces de navegación funcionales.
- Encabezado semántico.
- Distribución mediante Flexbox.
- Navegación adaptada a dispositivos móviles.
- Estados visuales hover y focus.

### HU-02 

Presentación de la empresa

Como cliente potencial, quiero conocer la propuesta de valor de Nexo para determinar si sus servicios se adaptan a mis necesidades.

Criterios de aceptación
- Sección principal de bienvenida.
- Título, descripción e imagen representativa.
- Botón que dirija a la sección de reservas.
- Jerarquía visual clara.
- Correcta adaptación a diferentes resoluciones.

### HU-03

Consulta de servicios

Como visitante, quiero conocer los servicios disponibles para elegir el espacio de trabajo que mejor se adapte a mis necesidades.

Criterios de aceptación
- Mínimo tres tarjetas de servicios.
- Cada tarjeta debe contener imagen, título, descripción y botón.
- Implementación de la grilla de Bootstrap.
- Tres columnas en escritorio, dos en tablet y una en celular.
- Consistencia visual entre las tarjetas.

### HU-04

Galería de instalaciones

Como cliente potencial, quiero visualizar las instalaciones antes de realizar una reserva.

Criterios de aceptación
- Mínimo seis imágenes.
- Implementación mediante CSS Grid, sin utilizar la grilla de Bootstrap.
- Una columna en celular, dos en tablet y tres en escritorio.
- Separación de 1rem entre elementos.
- Imágenes proporcionadas y sin deformaciones.
- Texto alternativo descriptivo.

### HU-05

Consulta de tarifas

Como cliente, quiero comparar los diferentes planes de trabajo para seleccionar el que mejor se adapte a mi presupuesto.

La empresa proporciona los siguientes datos:
|Plan |Precio |Duración|
|---|---|---|
|Day Pass	|$35.000 |1 día|
|Flexible	|$180.000	|5 días|
|Pro	|$450.000	|1 mes|

Criterios de aceptación
- Presentar los tres planes.
- Destacar visualmente el plan Pro.
- Incluir un botón de reserva por plan.
- Mantener una distribución responsive.
- Demostrar el correcto manejo del modelo de caja.

### HU-06

Solicitud de reserva

Como cliente, quiero diligenciar un formulario para solicitar una reserva en las instalaciones.

Criterios de aceptación
|Campo	|Validación|
|---|---|
|Nombre completo	|Mínimo 3 caracteres|
|Correo electrónico	|Formato válido|
|Celular	|Exactamente 10 dígitos mediante pattern|
|Ciudad	|Lista desplegable|
|Plan	|Selección obligatoria|
|Fecha de reserva	|Campo de fecha|
|Observaciones	|Opcional|
|Términos y condiciones	|Checkbox obligatorio|

Todos los campos, excepto las observaciones, deben ser obligatorios. Cada campo debe contar con su correspondiente etiqueta y el formulario debe utilizar las validaciones nativas de HTML.

### HU-07

Información complementaria

Como visitante, quiero consultar las preguntas frecuentes, los horarios y los medios de contacto de la empresa.

Criterios de aceptación
- Sección de preguntas frecuentes.
- Mínimo cuatro preguntas con sus respuestas.
- Implementar un componente Accordion de Bootstrap.
- Información de contacto.
- Pie de página semántico.
- Enlaces de navegación complementarios.

### HU-08

Experiencia multidispositivo

Como usuario, quiero acceder a todas las funcionalidades del sitio independientemente del dispositivo que esté utilizando.

Criterios de aceptación
- Correcta visualización en 360px, 768px, 1024px y 1440px.
- Ausencia de desbordamiento horizontal.
- Textos legibles.
- Elementos interactivos accesibles mediante teclado.
- Uso de media queries propias.
- Al menos un componente que cambie su distribución de vertical a horizontal dependiendo de la resolución.