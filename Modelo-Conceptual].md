<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelo Conceptual</h1>
<p>El modelo conceptual representa las principales entidades del dominio del problema y sus relaciones, sin entrar aún en detalles de implementación técnica (eso se detalla en la página de <strong>Diseño UML</strong>).</p>
<h2>Entidades principales</h2>

Entidad | Descripción
-- | --
Usuario | Persona registrada en el sistema. Puede tener rol de usuario estándar o administrador.
Producto | Artículo que puede ser buscado y comparado (nombre, marca, categoría, presentación, imagen).
Supermercado | Establecimiento comercial donde se venden los productos, con ubicación geográfica.
Precio | Registro del valor de un producto en un supermercado específico, reportado por un usuario y con estado de validación.
ListaDeMercado | Conjunto de productos que un usuario desea comprar.
ItemLista | Producto y cantidad específica dentro de una lista de mercado.
AlertaPrecio | Configuración creada por un usuario para ser notificado cuando un producto alcance cierto precio.


<h2>Diagrama entidad-relación (conceptual)</h2>
<pre><code class="language-mermaid">erDiagram
    USUARIO ||--o{ LISTADEMERCADO : crea
    USUARIO ||--o{ PRECIO : reporta
    USUARIO ||--o{ ALERTAPRECIO : configura
    USUARIO ||--o{ PRECIO : valida

    LISTADEMERCADO ||--o{ ITEMLISTA : contiene
    ITEMLISTA }o--|| PRODUCTO : referencia

    PRODUCTO ||--o{ PRECIO : tiene
    PRODUCTO ||--o{ ALERTAPRECIO : asociado_a

    SUPERMERCADO ||--o{ PRECIO : ofrece
    SUPERMERCADO {
        int id
        string nombre
        string direccion
        float latitud
        float longitud
    }

    USUARIO {
        int id
        string nombre
        string correo
        string contrasena
        string rol
        float ubicacion_lat
        float ubicacion_lng
    }

    PRODUCTO {
        int id
        string nombre
        string marca
        string categoria
        string presentacion
        string imagen_url
    }

    PRECIO {
        int id
        float valor
        date fecha_actualizacion
        string estado
        string evidencia_foto
    }

    LISTADEMERCADO {
        int id
        string nombre
        date fecha_creacion
    }

    ITEMLISTA {
        int id
        int cantidad
    }

    ALERTAPRECIO {
        int id
        float precio_objetivo
        string estado
        date fecha_creacion
    }
</code></pre>
<h2>Reglas de negocio del modelo conceptual</h2>
<ol>
<li>Un <strong>Usuario</strong> puede tener rol <code>usuario</code> o <code>administrador</code>; solo el administrador puede validar precios.</li>
<li>Un <strong>Precio</strong> siempre pertenece a un <code>Producto</code> y a un <code>Supermercado</code>, y es reportado por un <code>Usuario</code>.</li>
<li>Un <strong>Precio</strong> tiene un estado: <code>pendiente</code>, <code>aprobado</code> o <code>rechazado</code>.</li>
<li>Una <strong>ListaDeMercado</strong> pertenece a un único <code>Usuario</code>, pero puede contener múltiples <code>ItemLista</code>.</li>
<li>Una <strong>AlertaPrecio</strong> está asociada a un <code>Producto</code> y a un <code>Usuario</code>, y se activa cuando existe un <code>Precio</code> aprobado igual o menor al precio objetivo.</li>
<li>Un <strong>Supermercado</strong> puede tener múltiples <code>Precio</code> asociados (uno por cada producto que vende).</li>
</ol></body></html><!--EndFragment-->
</body>
</html>