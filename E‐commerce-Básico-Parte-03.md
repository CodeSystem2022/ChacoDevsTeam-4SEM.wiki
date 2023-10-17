<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
</p>

# `Integrantes`

## `Juan Ignacio Valladares,Ivan Matias,Tatiana Gimenez Rios,`


# Explicación del código:

Definición de productos:

En la primera parte del código, se define un array llamado productos que contiene objetos con información sobre productos. Cada objeto tiene propiedades como id, productName, price, quanty (cantidad), e img (ruta de la imagen).
Manejo del carrito:

En el archivo index.js, se inicia un carrito vacío representado por el array cart.

Luego, se itera sobre los productos definidos y se muestra una lista de productos en la página. Cada producto se representa como un elemento HTML con un botón "Comprar".

Cuando se hace clic en el botón "Comprar" de un producto, se verifica si el producto ya está en el carrito. Si ya está en el carrito, se aumenta la cantidad (quanty) del producto en lugar de agregarlo nuevamente.

Botón del carrito:

Se muestra un botón de carrito en la página (representado por el emoji 🛒). Al hacer clic en este botón, se muestra un modal que muestra los productos en el carrito.
Manejo del modal del carrito:

El modal del carrito se crea y se muestra cuando se hace clic en el botón del carrito.

El modal muestra los productos en el carrito, incluyendo su imagen, nombre, cantidad, precio y un botón para eliminar el producto.

También se muestra el precio total de todos los productos en el carrito.

El usuario puede aumentar o disminuir la cantidad de un producto haciendo clic en los botones "+" y "-", respectivamente.

Hay un botón "❌" para eliminar un producto del carrito.

El modal se puede cerrar haciendo clic en una "X" en la esquina superior derecha.

En resumen, este código implementa la funcionalidad de agregar productos a un carrito de compras, ver el carrito y realizar operaciones como eliminar productos y ajustar la cantidad de productos en el carrito. La información de los productos se almacena en un array llamado cart, y se muestra en un modal en la página web.