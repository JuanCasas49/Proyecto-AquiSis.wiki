# 📑 Review del Sprint 1

**Proyecto:** AquíSis  
**Período:** 21 de septiembre de 2026 – 14 de octubre de 2026  
**Objetivo del Sprint:** Construcción, diseño e integración del flujo principal del sistema: navegación base, motor de búsqueda de productos y módulo de comparación de precios entre supermercados.

---

## 1. Resumen de Cierre de Historias de Usuario (Sprint Backlog)

| Historias de Usuario / Requerimiento | Responsable | Estado Final | Entrega Demostrable |
| :--- | :--- | :--- | :--- |
| **FR-3:** Estructura y Navegación de la Página Principal | Juan Andrés Rodriguez | **Completado (100%)** | Layout general del sistema, barra de navegación funcional, componentes maquetados e integración completa con las vistas hijas. |
| **FR-4:** Buscador de Productos | Juan Pablo Rodriguez | **Completado (100%)** | Campo e interfaz de búsqueda, validación de términos de entrada, manejo de excepciones/búsquedas vacías e integración directa con la lógica de comparación. |
| **FR-5:** Comparador de Precios por Supermercado | Santiago Parada Vela | **Completado (100%)** | Módulo de visualización de precios y supermercados, estandarización de formatos de moneda/datos y cruce funcional de resultados de búsqueda. |

---

## 2. Trazabilidad Técnica Día a Día (Evolución Modular)

* **Día 1 (21/09/2026): Arquitectura Base y Análisis de Datos**
  * **FR-3 (Juan Andrés):** Inicialización del repositorio de código, configuración de la estructura interna del proyecto y maquetado inicial de la vista *Home*.
  * **FR-4 (Juan Pablo):** Levantamiento técnico del algoritmo del buscador y definición del modelo de datos para el ingreso de palabras clave.
  * **FR-5 (Santiago):** Definición de la estructura de datos requerida para mapear un producto frente a múltiples supermercados y sus variaciones de precios.

* **Día 2 (23/09/2026): Maquetado e Interfaces UI**
  * **FR-3 (Juan Andrés):** Implementación de la barra de navegación principal (*navbar*) y acomodación visual de secciones contenedoras.
  * **FR-4 (Juan Pablo):** Construcción del componente de entrada visual (`<input>`) para la consulta de productos.
  * **FR-5 (Santiago):** Maquetado de la parrilla de componentes encargada de desplegar la comparación de precios.

* **Día 3 (26/09/2026): Lógica de Negocio y Búsquedas**
  * **FR-3 (Juan Andrés):** Ajustes finos al comportamiento visual y pruebas internas de usabilidad en la maquetación.
  * **FR-4 (Juan Pablo):** Lógica del motor de búsqueda operativa; inicio de pruebas de consulta con diferentes filtros de texto.
  * **FR-5 (Santiago):** Vinculación de los precios y cadenas de supermercados asociados al listado de ítems.

* **Día 4 (28/09/2026): Validaciones y Formatos de Presentación**
  * **FR-3 (Juan Andrés):** Corrección de desalineaciones en la navegación y estabilidad responsiva.
  * **FR-4 (Juan Pablo):** Desarrollo de reglas de validación en la búsqueda (prevención de cadenas vacías o caracteres no válidos).
  * **FR-5 (Santiago):** Estandarización de formato para el despliegue numérico/moneda de precios comparados.

* **Día 5 (30/09/2026): Pruebas del Módulo e Integración Inter-componentes**
  * **FR-3 (Juan Andrés):** Disposición de componentes contenedores para recibir las vistas de **FR-4** y **FR-5**.
  * **FR-4 (Juan Pablo):** Conexión lógica entre el término buscado y el envío de parámetros hacia el módulo de precios.
  * **FR-5 (Santiago):** Solución de discrepancias visuales al cargar datos entre diferentes fuentes comerciales.

* **Día 6 (14/10/2026): Pruebas E2E y Cierre del Sprint**
  * **Pruebas integrales de punta a punta (E2E):** Flujo completo verificado: *Inicio ➔ Búsqueda de producto ➔ Despliegue comparativo por supermercado*. Cero bloqueantes encontrados en el entorno de entregables.

---

## 3. Conclusión del Review

Todas las Historias de Usuario planificadas (**FR-3, FR-4, FR-5**) cumplen con la definición de terminado (**Definition of Done - DoD**). El sistema cuenta con su contenedor principal funcional, un buscador robusto con validaciones y la presentación clara de la comparativa de precios.