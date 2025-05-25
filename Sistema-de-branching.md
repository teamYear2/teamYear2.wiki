🌵 Sistema de Branching (Estrategia de Ramas)
📌 Objetivo
Establecer una estrategia colaborativa de trabajo con ramas para organizar el desarrollo de manera eficiente y evitar conflictos, asegurando la estabilidad del proyecto en GitHub.

🌿 Ramas Principales
master:

Propósito: Rama principal de producción. Contiene el código estable y listo para despliegue.
Actualización: Solo se actualiza mediante merge desde dev cuando hay una versión estable y probada. No se permiten commits directos.
dev:

Propósito: Rama de integración y desarrollo. Aquí se consolidan todas las nuevas funcionalidades y correcciones.
Actualización: Cada integrante hace merge de sus ramas personales aquí.
🧑‍💻 Ramas de Desarrollo Personales
[Christian]: Rama personal de desarrollo.
[Carolina]: Rama personal de desarrollo.
[Nahuel]: Rama personal de desarrollo.
[Emilio]: Rama personal de desarrollo.
Propósito: Ramas donde cada miembro trabaja de forma aislada en sus tareas.
Trabajo: Se trabaja de forma local y se sube a GitHub.
Integración: Una vez completada una funcionalidad, se crea un Pull Request (PR) desde esta rama personal hacia dev para su revisión y merge.
🤝 Flujo Clave
Inicio: Cada desarrollador crea su rama personal ([NombreMiembro]) a partir de la rama dev (asegurándose que dev esté actualizada).
Desarrollo: Trabajo local y commits en la rama personal. Push regular a GitHub.
Integración: Cuando una funcionalidad está lista, se abre un Pull Request (PR) de [NombreMiembro] a dev.
Revisión y Merge: El PR es revisado por el equipo y, una vez aprobado, se fusiona a dev.
Liberación: Cuando dev está estable y lista, se realiza un merge final de dev a master.
✅ Buenas Prácticas
Usar Pull Requests para todas las integraciones a dev.
Realizar revisiones de código (Code Review) en los PRs.
Mantener los commits pequeños y descriptivos.
Eliminar las ramas personales después de que hayan sido fusionadas en dev.