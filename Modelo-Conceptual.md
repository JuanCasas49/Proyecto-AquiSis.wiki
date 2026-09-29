<html>
<body>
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