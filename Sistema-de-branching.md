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
* **Actualización:** Cada integrante hace `merge` de las ramas personales aquí.

---

## 🧑‍💻 Ramas de Desarrollo Personales (Feature Branches)

Estas ramas son donde cada miembro del equipo trabaja de forma aislada en sus tareas o funcionalidades específicas.

* `[Christian]` 🧑‍💻
* `[Carolina]` 👩‍💻
* `[Nahuel]` 👨‍💻
* `[Emilio]` 🧑‍💻
* `[Gastón]` 🧑‍💻

**Características:**
* **Propósito:** Desarrollo individual de funcionalidades o correcciones de errores.
* **Trabajo:** Se trabaja de forma local y se suben regularmente a GitHub.
* **Integración:** Una vez que una funcionalidad está completa y probada, se abre un **Pull Request (PR)** desde esta rama personal hacia `dev` para su revisión y `merge`.

---

## 🤝 Flujo de Trabajo

1.  **Iniciar un Nuevo Trabajo:** Se crean ramas personales a partir de la rama `dev` (asegúrate de que `dev` esté actualizada: `git pull origin dev`).
2.  **Desarrollo:** Se realizan cambios y `commits` en ramas personales. Se suben los cambios (`git push`) regularmente a ramas personales GitHub.
3.  **Integración:** Cuando la funcionalidad está lista, se crea un **Pull Request (PR) en GitHub** desde ramas personales hacia la rama `dev`.
4.  **Revisión y `Merge`:** El PR es revisado por el equipo. Una vez aprobado, se fusiona (`merge`) a `dev`.
5.  **Liberación:** Cuando `dev` contiene las funcionalidades necesarias y está estable, se realiza un `merge` final de `dev` a `master` con la probación de todo el equipo.

---