# Uso de IA

En esta práctica, no se ha hecho un uso de la IA como principal actor para la realización de la misma, ya que se han ido siguiendo los pasos propuestos en el documento explicatorio. Se ha hecho uso del chat web de Gemini con el modelo Hydrogen (dudas sobre comandos) y del modelo Big Pickle como modelo agéntico a través de OpenCode (reestructuración y estilización del repositorio).

El uso de la IA se ha enfocado en los siguientes aspectos:

- **Consulta de dudas y errores sobre la ejecución de los comandos utilizados.** Para este fin no se utilizó un prompt específico, sino interacciones de la siguiente forma:
  - Copia del comando y salida en la terminal.
  - Consulta sobre el error.
  - Petición de pasos a seguir.

- **Reestructuración de las carpetas de la práctica y gestión del `.gitignore`.**

- **Estilización del archivo `README.md`**, a través del siguiente prompt:

  > Actúa como un especialista en documentación técnica y DevSecOps. Te voy a proporcionar el borrador actual de mi archivo README.md correspondiente a una práctica sobre seguridad en la cadena de suministro de software (DevSecOps aplicada a ROS 2) y la lista de archivos de mi repositorio.
  >
  > Tu tarea consiste en dejar el README.md listo para su entrega y presentación cumpliendo estrictamente las siguientes reglas:
  >
  > 1. **Formato y presentación:** Mejora la estructura visual utilizando Markdown limpio y profesional (títulos jerárquicos, negritas, listas y bloques de código bien formateados) para que sea fácil de leer y evaluar.
  > 2. **Estructura del repositorio:** Añade una única sección con un árbol de directorios en formato texto (`tree`) que refleje exactamente los archivos y carpetas que te facilito, sin inventar archivos adicionales.
  > 3. **Fidelidad al contenido original:** Adapta ligeramente la redacción para mejorar la fluidez, la ortografía y el tono técnico, pero **NO modifiques ni resumas el contenido, las explicaciones ni los resultados originales**. Mantén mis ideas y estructura intactas.
  > 4. **Detección de errores críticos:** No corrijas por tu cuenta conceptos técnicos ni comandos si crees que están mal; únicamente si detectas errores técnicos o conceptuales **graves**, avísame en una nota aparte al final de tu respuesta indicando exactamente qué habría que revisar.

- **Estilización de este propio archivo**