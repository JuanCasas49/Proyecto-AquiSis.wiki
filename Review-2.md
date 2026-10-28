**Proyecto:** AquíSis  
**Período:** 17 de octubre de 2026 – 26 de octubre de 2026  
**Objetivo del Sprint:** Desarrollo del módulo de gestión de listas de mercado personalizadas, motor de cálculo de totales y ahorro (moneda y porcentaje), y sistema de registro/validación participativa de precios con evidencia fotográfica.

---

## 1. Resumen de Cierre de Historias de Usuario (Sprint Backlog)

| Historias de Usuario / Requerimiento | Responsable | Estado Final | Entrega Demostrable |
| :--- | :--- | :--- | :--- |
| **FR-6:** Creación y Gestión de Listas de Mercado | Juan Andrés Rodriguez | **Completado (100%)** | Formulario e interfaz para creación de múltiples listas, adición/eliminación de ítems, modificación dinámica de cantidades y persistencia de datos. |
| **FR-7:** Cálculo de Totales y Comparativa de Ahorro | Juan Pablo Rodriguez | **Completado (100%)** | Algoritmo de sumatoria por supermercado, despliegue de ahorro en valores absolutos ($) y porcentuales (%), e integración directa con las listas creadas. |
| **FR-8:** Registro de Precios y Carga de Evidencia Fotográfica | Santiago Parada Vela | **Completado (100%)** | Formulario de captura de precios por supermercado, módulo de adjunción/almacenamiento de fotografías y flujo de estado "Pendiente de Validación". |

---

## 2. Trazabilidad Técnica Día a Día (Evolución Modular)

* **Día 1 (17/10/2026): Levantamiento y Modelado de Datos**
  * **FR-6 (Juan Andrés):** Definición de la estructura de datos para listas de mercado y modelo entidad-relación de los productos contenidos.
  * **FR-7 (Juan Pablo):** Definición de la fórmula matemática para calcular diferencias de precios entre supermercados económicos y costosos.
  * **FR-8 (Santiago):** Arquitectura del formulario de registro colaborativo de precios y definición de parámetros para almacenamiento de archivos multimedia (evidencias).

* **Día 2 (19/10/2026): Construcción de UI y Componentes Base**
  * **FR-6 (Juan Andrés):** Implementación de la vista interactiva para crear múltiples listas con nombres personalizados.
  * **FR-7 (Juan Pablo):** Maquetado de la vista analítica de totales por supermercado.
  * **FR-8 (Santiago):** Maquetado del formulario de ingreso de precios y selección de tienda origen.

* **Día 3 (21/10/2026): Lógica de Operaciones y Archivos**
  * **FR-6 (Juan Andrés):** Funciones para agregar/eliminar productos dentro de una lista seleccionada.
  * **FR-7 (Juan Pablo):** Programación del motor de suma acumulada por carrito/lista de compras.
  * **FR-8 (Santiago):** Integración del selector de imágenes para carga de comprobantes visuales e implementación lógica del estado "Pendiente de Validación".

* **Día 4 (24/10/2026): Lógica Avanzada y Reglas de Negocio**
  * **FR-6 (Juan Andrés):** Habilitación de actualización reactiva de cantidades de productos y manejo de estado.
  * **FR-7 (Juan Pablo):** Cálculo automatizado de indicadores de ahorro ($ y %) comparando extremos de precios por establecimiento.
  * **FR-8 (Santiago):** Manejo de casos de borde: registro de precios con y sin foto opcional adjunta.

* **Día 5 (26/10/2026): Pruebas de Integración y Validación**
  * **FR-6 (Juan Andrés):** Pruebas del CRUD completo de listas (Crear, Leer, Actualizar, Eliminar) y acople con el catálogo global.
  * **FR-7 (Juan Pablo):** Verificación de precisión numérica en cálculos de ahorro e integración directa con las listas del usuario.
  * **FR-8 (Santiago):** Pruebas de carga de imágenes, persistencia en BD y verificación del flujo de aprobación diferida.

---

## 3. Conclusión del Review

Todas las Historias de Usuario del ciclo (**FR-6, FR-7, FR-8**) alcanzaron el estado de completado según los criterios de la **Definition of Done (DoD)**. El sistema ofrece una gestión fluida de listas de mercado con visibilidad inmediata del ahorro generado y un mecanismo para que la comunidad aporte evidencia de precios.