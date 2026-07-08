# Cómo usar el Marketplace en Google Cloud fácil

Este proyecto demuestra cómo utilizar Google Cloud Marketplace para implementar de forma rápida, sencilla y con un solo clic una pila LAMP completa sobre una instancia de Compute Engine, optimizando el tiempo de despliegue de infraestructura web.

## 🍔 ¿Qué es una Pila LAMP? (El Combo Web)
Para que una aplicación web funcione, necesita una estructura sólida. El Marketplace nos permite desplegar este "combo" ya armado:
* **Linux:** El sistema operativo base.
* **Apache:** El servidor HTTP encargado de recibir las peticiones web.
* **MySQL:** La base de datos relacional para almacenar de forma segura la información.
* **PHP:** El marco de desarrollo y lenguaje de programación web.

## 🛠️ Pasos de Implementación

### 1. Búsqueda en el Marketplace
* Entramos al menú de navegación de Google Cloud y seleccionamos **Marketplace**.
* Buscamos `LAMP` y seleccionamos la solución oficial **LAMP Stack (Google Click to Deploy)**.

### 2. Configuración del Hardware (Compute Engine)
Configuramos los "fierros" del servidor virtual con las siguientes especificaciones balanceadas:
* **Zona:** Selección de la zona de despliegue asignada por el laboratorio.
* **Serie de Máquina:** `E2` (Procesadores eficientes y de bajo costo).
* **Tipo de Máquina:** `e2-medium` (2 vCPUs y 4 GB de memoria RAM), ideal para entornos de desarrollo y pruebas rápidas.

### 3. Despliegue 🚀
* Dejamos el resto de las configuraciones por defecto (permitiendo de forma automática el tráfico de red HTTP y HTTPS).
* Habilitamos las APIs necesarias (`Compute Engine API` e `Infrastructure Manager API`).
* Hacemos clic en **Implementar (Deploy)**. ¡El servidor queda corriendo en vivo en menos de 5 minutos!


