# Diseño UML de la Solución

## 1. Diagrama de casos de uso

Actores: **Usuario Registrado** y **Administrador** (que hereda las capacidades del usuario).

```mermaid
flowchart LR
    Usuario((Usuario Registrado))
    Admin((Administrador))

    Usuario --> UC1[Registrarse / Iniciar sesión]
    Usuario --> UC2[Editar perfil]
    Usuario --> UC3[Buscar producto]
    Usuario --> UC4[Comparar precios]
    Usuario --> UC5[Consultar precio más bajo]
    Usuario --> UC6[Gestionar lista de mercado]
    Usuario --> UC7[Calcular valor y ahorro de lista]
    Usuario --> UC8[Registrar precio encontrado]
    Usuario --> UC9[Crear alerta de precio]
    Usuario --> UC10[Gestionar alertas]
    Usuario --> UC11[Consultar supermercados cercanos]
    Usuario --> UC12[Ver mapa de supermercados]

    Admin --> UC1
    Admin --> UC13[Validar precios reportados]

    UC13 -.include.-> UC8
```

## 2. Diagrama de clases

```mermaid
classDiagram
    class Usuario {
        -int id
        -string nombre
        -string correo
        -string contrasenaHash
        -string rol
        -float ubicacionLat
        -float ubicacionLng
        +registrarse()
        +iniciarSesion()
        +editarPerfil()
    }

    class Administrador {
        +validarPrecio(precio, decision)
    }

    class Producto {
        -int id
        -string nombre
        -string marca
        -string categoria
        -string presentacion
        -string imagenUrl
        +buscar(criterio)
    }

    class Supermercado {
        -int id
        -string nombre
        -string direccion
        -float latitud
        -float longitud
        +calcularDistancia(usuario)
    }

    class Precio {
        -int id
        -float valor
        -date fechaActualizacion
        -string estado
        -string evidenciaFoto
        +registrar()
        +aprobar()
        +rechazar()
    }

    class ListaDeMercado {
        -int id
        -string nombre
        -date fechaCreacion
        +agregarProducto(producto, cantidad)
        +eliminarProducto(producto)
        +calcularValorTotal(supermercado)
        +calcularAhorro()
    }

    class ItemLista {
        -int id
        -int cantidad
    }

    class AlertaPrecio {
        -int id
        -float precioObjetivo
        -string estado
        -date fechaCreacion
        +activar()
        +notificar()
    }

    Usuario <|-- Administrador
    Usuario "1" --> "0..*" ListaDeMercado : crea
    Usuario "1" --> "0..*" Precio : reporta
    Usuario "1" --> "0..*" AlertaPrecio : configura
    ListaDeMercado "1" --> "1..*" ItemLista : contiene
    ItemLista "0..*" --> "1" Producto : referencia
    Producto "1" --> "0..*" Precio : tiene
    Supermercado "1" --> "0..*" Precio : ofrece
    Producto "1" --> "0..*" AlertaPrecio : monitorea
```

## 3. Diagrama de secuencia — Comparar precio de un producto

```mermaid
sequenceDiagram
    actor U as Usuario
    participant App as Aplicación (Frontend)
    participant API as API Backend
    participant BD as Base de Datos

    U->>App: Buscar producto (nombre/marca/categoría)
    App->>API: GET /productos?query=...
    API->>BD: Consultar productos
    BD-->>API: Lista de productos
    API-->>App: Resultados de búsqueda
    App-->>U: Muestra productos encontrados

    U->>App: Seleccionar producto
    App->>API: GET /precios?productoId=...
    API->>BD: Consultar precios aprobados por supermercado
    BD-->>API: Lista de precios
    API-->>App: Precios ordenados (menor a mayor)
    App-->>U: Muestra comparación de precios y supermercado más barato
```

## 4. Diagrama de secuencia — Registro y validación de un precio

```mermaid
sequenceDiagram
    actor U as Usuario
    actor A as Administrador
    participant App as Aplicación
    participant API as API Backend
    participant BD as Base de Datos

    U->>App: Registrar precio (producto, supermercado, valor, foto)
    App->>API: POST /precios
    API->>BD: Guardar precio (estado = pendiente)
    BD-->>API: OK
    API-->>App: Confirmación de registro
    App-->>U: "Precio enviado para validación"

    A->>App: Consultar precios pendientes
    App->>API: GET /precios?estado=pendiente
    API->>BD: Consultar pendientes
    BD-->>API: Lista de precios pendientes
    API-->>App: Muestra precios con evidencia
    A->>App: Aprobar o rechazar
    App->>API: PATCH /precios/{id}
    API->>BD: Actualizar estado
    BD-->>API: OK
    API-->>App: Confirmación
    App-->>A: "Precio actualizado"
```

## 5. Notas de arquitectura sugerida

- **Arquitectura en capas / cliente-servidor**: Frontend (web/móvil) ↔ API REST ↔ Base de datos relacional.
- **Patrón sugerido**: MVC en backend, con capa de servicios independiente para reglas de negocio (cálculo de ahorro, validación de alertas).
- **Notificaciones**: se recomienda un servicio asíncrono (cola de mensajes o cron job) que evalúe periódicamente las alertas de precio contra los precios aprobados.
- **Geolocalización**: uso de una API de mapas (ej. Google Maps / OpenStreetMap) para cálculo de distancia y renderizado del mapa.