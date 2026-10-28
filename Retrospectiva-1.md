# 🔄 Retrospectiva del Sprint 1 (Starfish Model)

**Proyecto:** AquíSis  
**Período:** 21 de septiembre de 2026 – 14 de octubre de 2026  

---

## 1. Indicadores de Desempeño del Equipo

* **Porcentaje de Cumplimiento:** 100% de HUs completadas.
* **Bloqueantes Reportados en Dailys:** 0 bloqueantes explícitos.
* **Cadencia de Trabajo:** Trabajo constante en la misma línea funcional sin reescrituras de código o cambios drásticos de alcance.

---

## 2. Análisis Dinámico de Retrospectiva

### Mantener (Lo que funcionó bien)
* **Claridad en la asignación de responsabilidades:** Cada integrante asumió un área clara (**FR-3 Layout/UX**, **FR-4 Motor de Búsqueda**, **FR-5 Lógica de Datos/Comparación**), evitando la superposición de tareas.
* **Fluidez constante sin impedimentos:** La ausencia de bloqueantes técnicos reflejó un buen entendimiento previo de los requerimientos y de la arquitectura tecnológica seleccionada.
* **Evolución gradual del código:** Se respetó el ciclo de desarrollo (*Análisis ➔ Maquetación ➔ Lógica ➔ Validación ➔ Integración*).

### Aumentar (Lo que debemos potenciar)
* **Integración continua temprana:** La integración definitiva del buscador (**FR-4**) con la tabla de comparación (**FR-5**) se concentró en los días finales (Día 5 y Día 6). Se debe buscar acoplar componentes desde fases previas utilizando datos simulados (*mocks*).
* **Documentación interna de componentes:** Generar documentación rápida en los componentes creados para facilitar el soporte cruzado entre miembros del equipo.

### Comenzar a Hacer (Nuevas iniciativas para el Sprint 2)
* **Pruebas unitarias automáticas:** Incorporar suites de pruebas (`Jest`, `React Testing Library` o equivalente) para validar las funciones del buscador sin depender exclusivamente de pruebas manuales.
* **Estrategia de ramas en Git (GitFlow formal):** Definir normas estrictas de Pull Requests (PR) y revisiones de código cruzadas (*Code Reviews*) antes de fusionar a la rama principal.

### Reducir (Lo que debemos desacelerar)
* **Dependencia de validaciones manuales al final del Sprint:** Concentrar las pruebas de integración en el último día incrementa el riesgo ante sorpresas de compatibilidad.

---

## 3. Plan de Acción (Sprint Action Items)

| # | Acción Correctiva / Mejora | Responsable | Criterio de Aceptación |
| :-: | :--- | :--- | :--- |
| **1** | **Estrategia de Mocks Previos:** Crear contratos de datos JSON simulados desde el día 2 del Sprint. | Santiago Parada / Juan Pablo | Permitir que el frontend visualice datos antes de que el backend o la lógica de búsqueda esté terminada. |
| **2** | **Criterios de Merge (PRs):** Exigir al menos 1 aprobación de un compañero para integrar código a la rama principal. | Juan Andrés Rodriguez | Registro de *Reviewers* obligatorio en el repositorio de GitHub. |
| **3** | **Cobertura de Pruebas:** Implementar pruebas unitarias básicas para los módulos de validación de entradas. | Juan Pablo Rodriguez | Pruebas automáticas pasando exitosamente en el módulo de búsqueda. |