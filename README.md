# panel-desarrollo-infantil.
Este es un sitio web donde pueden entrar y obtener el codigo del feedback en goole forms.
Panel Interactivo: El desarrollo infantil en la era digital

Este proyecto es un panel interactivo diseñado para proporcionar a familias y docentes información, recursos y evidencia sobre la relación entre el desarrollo infantil y el uso de las tecnologías digitales (pantallas).

🚀 Características Principales

El panel se centra en tres áreas clave del desarrollo y una herramienta de consulta en tiempo real.

1. Áreas de Enfoque

Línea de Tiempo y Contexto: Explora la evolución del entorno digital y su impacto en la infancia.

Cognición y Aprendizaje: Analiza los efectos de las pantallas en la atención, memoria y procesos de aprendizaje.

Seguridad Online: Ofrece guías y estrategias para la ciberseguridad y el bienestar emocional digital.

2. ✨ Consultor Experto Digital (Gemini API)

Esta es la característica más destacada. Permite a los usuarios realizar preguntas específicas sobre desarrollo infantil o tecnología, y obtener respuestas concisas, basadas en la evidencia y fundamentadas con búsquedas web en tiempo real (Google Search).

Cómo funciona:

El usuario introduce una pregunta en el modal "Consultor Experto Digital".

La aplicación usa la API de Gemini para buscar información actualizada.

La IA actúa como un experto, consolidando la información y proporcionando una respuesta en español.

Se muestran las fuentes web consultadas para verificar la información.

🛠️ Tecnologías Utilizadas

HTML5: Estructura de la aplicación.

CSS3 (Custom): Estilos personalizados para un diseño limpio, profesional y totalmente responsivo. Utiliza variables CSS y animaciones para una experiencia moderna.

JavaScript (ES6): Manejo de la interactividad, modales y lógica de la API de Gemini.

Gemini API (gemini-2.5-flash-preview-09-2025): Utilizada para generar respuestas fundamentadas y con conexión a Google Search.

⚙️ Uso y Despliegue

El proyecto está diseñado para ser extremadamente sencillo de usar:

Clonar el repositorio: Descarga o clona este repositorio a tu máquina local.

Abrir el archivo: Simplemente abre el archivo index.html en cualquier navegador web moderno (Chrome, Firefox, Edge, etc.).

Nota Importante sobre la IA:

La función del Consultor Experto Digital requiere acceso a la API de Gemini. La clave de API se espera que sea inyectada por el entorno de despliegue (__firebase_config en algunos entornos). Si el entorno no proporciona la clave, la consulta a la IA fallará con un error de conexión (a menos que se añada una clave de API válida directamente en el código JavaScript, lo cual no se recomienda para producción).

📝 Licencia

[Aquí puedes añadir tu información de licencia. Ejemplo: MIT]
© 2024 Equipo de Investigación Educativa.
