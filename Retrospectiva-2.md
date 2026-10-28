# Retrospectiva del Sprint 2 (Starfish Model)

**Proyecto:** AquíSis  
**Período:** 17 de octubre de 2026 – 26 de octubre de 2026  

---

## 1. Indicadores de Desempeño del Equipo

* **Porcentaje de Cumplimiento:** 100% de HUs completadas (**FR-6, FR-7, FR-8**).
* **Bloqueantes Reportados en Dailys:** 0 bloqueantes.
* **Manejo de Complejidad:** Carga de multimedia (imágenes) y lógica de cálculos matriciales resueltos dentro de la estimación de tiempo.

---

## 2. Análisis Dinámico de Retrospectiva

### Mantener (Lo que funcionó bien)
* **Paralelismo eficiente en tareas:** La división de trabajo permitía que la interfaz de listas (**FR-6**) y el motor de cálculo (**FR-7**) progresaran simultáneamente sin interrupciones.
* **Manejo oportuno de archivos:** La inclusión de carga de imágenes para evidencias (**FR-8**) se resolvió rápidamente estableciendo la foto como un atributo opcional desde fases tempranas.
* **Ritmo constante de desarrollo:** Cumplimiento continuo de los objetivos trazados entre cada Daily.

### Aumentar (Lo que debemos potenciar)
* **Validaciones de formularios en el cliente:** Robustecer las reglas de validación en la interfaz antes de enviar el registro de precios (ej. rangos numéricos coherentes).
* **Manejo de estados globales de la aplicación:** Optimizar la sincronización cuando una cantidad se modifica en la lista y los totales deben recalcularse en tiempo real.

### Comenzar a Hacer (Nuevas iniciativas para el siguiente Sprint)
* **Optimización de imágenes enviadas:** Implementar compresión automática en el navegador antes de subir las fotografías de evidencia para reducir consumo de ancho de banda.
* **Muestreo de datos de prueba extensos:** Probar los algoritmos de cálculo de totales con listas de más de 50 ítems para verificar rendimiento de renderizado.

### Reducir (Lo que debemos desacelerar)
* **Verificación manual repetitiva de operaciones matemáticas:** Reducir las comprobaciones manuales de los cálculos de porcentaje mediante la implementación de scripts o pruebas automatizadas.

---

## 3. Plan de Acción (Sprint Action Items)

| # | Acción Correctiva / Mejora | Responsable | Criterio de Aceptación |
| :-: | :--- | :--- | :--- |
| **1** | **Compresión de Imágenes:** Integrar librería/función ligera de compresión previa al envío de archivos. | Santiago Parada Vela | Reducción del tamaño de imagen subida sin pérdida de legibilidad en el comprobante. |
| **2** | **Sincronización Reactiva:** Asegurar que los cambios en las cantidades de **FR-6** actualicen instantáneamente los totales de **FR-7**. | Juan Andrés / Juan Pablo | Recálculo de totales en $ y % sin necesidad de recargar la vista. |
| **3** | **Validación de Entradas:** Agregar restricciones de rango en el formulario de precios (evitar valores negativos o cero). | Santiago Parada Vela | Captura de errores en el formulario antes del envío. |