<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
</p>

Se comienza trabajando en el Index.js creando un botón llamado buyButton y se establece su texto como "Comprar".
El buyButton se agrega como un hijo del div content, de modo que aparezca junto con la información del producto.
Agrega un objeto al arreglo cart  que contiene información sobre el producto, como su ID, nombre, precio, cantidad y URL de la imagen.
Imprime el contenido actual del arreglo cart en la consola a través de console.log(cart).

luego se crea un Archivo llamado cart.js donde su código  se encarga de crear un modal (una ventana emergente) en una página web cuando se hace clic en un botón con el ID "cart-btn".
Se obtienen referencias a los elementos HTML necesarios en la página:
modalContainer: Un contenedor para el contenido del modal.
modalOverlay: Un elemento que cubre la pantalla detrás del modal para resaltar el modal.
cartBtn: El botón que desencadena la visualización del modal.

Se define una función llamada displayCart que se ejecutará cuando se haga clic en el botón "cartBtn". 
Limpia el contenido actual del modalContainer.
Establece el estilo display de modalContainer y modalOverlay en "block", lo que hace que ambos sean visibles en la pantalla.
Crea un encabezado para el modal (modalHeader) que incluye un botón de cierre (modalClose) y un título (modalTitle).
Se Agrega un evento de clic al botón de cierre (modalClose) que oculta el modal configurando el estilo display de modalContainer y modalOverlay en "none".

El botón "cartBtn" tiene un evento de escucha que llama a la función displayCart cuando se hace clic en él, lo que provoca la visualización del modal en la pantalla.
este código crea un modal de carrito de compras en una página web que se muestra cuando se hace clic en el botón "cartBtn" y se cierra cuando se hace clic en el botón de cierre dentro del modal. El modal muestra un encabezado con el título "Cart" y un botón "❌" para cerrarlo. 
