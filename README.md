# 🗄️ Sistema de Gestión de Inventario con SQLite (CRUD Completo)

Aplicación modular de consola desarrollada en **Python** con persistencia en **SQLite (`inventario.db`)** para gestionar el catálogo y stock de un comercio. Proyecto correspondiente al **Trabajo Final Integrador (TFI)** de la formación **Iniciación a la Programación con Python – Talento Tech**.

## 🚀 Funcionalidades principales
* **CRUD Completo sobre SQLite:** Alta (`INSERT`), consulta tabular (`SELECT`), edición parcial inteligente (`UPDATE`) y baja confirmada (`DELETE`) de productos.
* **Búsqueda multicriterio:** Localización exacta por **ID** y búsqueda parcial insensible a mayúsculas por **Nombre** o **Categoría** (`LIKE`).
* **Reporte analítico de bajo stock:** Filtrado por umbral definido por el usuario y ordenado por urgencia de reposición (`ORDER BY cantidad ASC`).
* **Seguridad y robustez:** Consultas parametrizadas (`?`) contra inyecciones SQL, validación paso a paso de entradas y manejo de excepciones (`try / except / finally`).
* **Interfaz multiplataforma:** Limpieza automática de pantalla compatible con **Google Colab** y terminales locales (**VS Code / OS**), con soporte visual opcional mediante `colorama`.

## 🛠️ Tecnologías y herramientas
* **Lenguaje:** Python 3
* **Base de datos:** SQLite (`sqlite3`)
* **Módulos estándar y externos:** `sqlite3`, `os`, `time`, `colorama` (opcional)

## ▶️ Cómo probarlo
Podés explorar el código completo y documentado directamente en el archivo `.ipynb` de este repositorio, o hacer clic en el botón **Open in Colab** dentro del cuaderno para ejecutar la aplicación de forma interactiva en tu navegador.
