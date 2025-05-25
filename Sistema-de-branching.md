# 🚀 Estrategia de Branching (Gestión de Ramas)

## 📌 Objetivo

Establecer una estrategia colaborativa de trabajo con ramas (branches) en GitHub para organizar el desarrollo de manera eficiente, facilitar la integración de código y minimizar conflictos. Buscamos asegurar la estabilidad de la rama principal de producción y permitir un desarrollo paralelo.

---

## 🌿 Ramas Principales

### 1. `master` (o `main`) 🌳
* **Propósito:** Rama principal de producción. Contiene el código estable y listo para despliegue.
* **Actualización:** **Solo se actualiza mediante `merge` desde `dev`** cuando hay una versión estable y probada. **¡No se permiten `commits` directos!**
* **Etiquetado:** Se recomienda usar etiquetas (tags) para versiones (`v1.0.0`).

### 2. `dev` ⚙️
* **Propósito:** Rama de integración y desarrollo. Aquí se consolidan todas las nuevas funcionalidades y correcciones del equipo.
* **Actualización:** Cada integrante hace `merge` de sus ramas personales (`[NombreMiembro]`) aquí.

---

## 🧑‍💻 Ramas de Desarrollo Personales (Feature Branches)

Estas ramas son donde cada miembro del equipo trabaja de forma aislada en sus tareas o funcionalidades específicas.

* `[Christian]` 🧑‍💻
* `[Carolina]` 👩‍💻
* `[Nahuel]` 👨‍💻
* `[Emilio]` 🧑‍💻

**Características:**
* **Propósito:** Desarrollo individual de funcionalidades o correcciones de errores.
* **Trabajo:** Se trabaja de forma local y se suben regularmente a GitHub.
* **Integración:** Una vez que una funcionalidad está completa y probada, se abre un **Pull Request (PR)** desde esta rama personal hacia `dev` para su revisión y `merge`.

---

## 🤝 Flujo de Trabajo (Workflow Resumido)

1.  **Iniciar un Nuevo Trabajo:** Crea tu rama personal (`[NombreMiembro]`) a partir de la rama `dev` (asegúrate de que `dev` esté actualizada: `git pull origin dev`).
2.  **Desarrollo:** Realiza tus cambios y `commits` en tu rama personal. Sube tus cambios (`git push`) regularmente a tu rama en GitHub.
3.  **Integración:** Cuando la funcionalidad está lista, crea un **Pull Request (PR) en GitHub** desde tu rama `[NombreMiembro]` hacia la rama `dev`.
4.  **Revisión y `Merge`:** El PR será revisado por el equipo. Una vez aprobado, se fusiona (`merge`) a `dev`.
5.  **Liberación:** Cuando `dev` contiene las funcionalidades necesarias y está estable, se realiza un `merge` final de `dev` a `master`.

---

## ✅ Buenas Prácticas Esenciales

* **Usar Pull Requests (PRs):** Obligatorio para todas las integraciones a `dev`.
* **Revisión de Código:** Todos los PRs deben ser revisados y aprobados por al menos otro miembro del equipo.
* **Commits Atómicos y Claros:** `Commits` pequeños, bien definidos y con mensajes descriptivos.
* **Eliminar Ramas Limpias:** Una vez que una rama personal ha sido fusionada en `dev`, elimínala (`git branch -d [NombreMiembro]` y `git push origin --delete [NombreMiembro]`).

---