<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
</p>


# _Integrantes_

## `Matias Borda, Gutierrez Agustin, Natalia Gutierrez, Juan Valladares, Federico Valdes`


## _Expliacion del Codigo_ 

Este código es JavaScript y parece ser parte de una aplicación de comercio electrónico que gestiona un carrito de compras. Aquí está una explicación línea por línea:

1. Selecciona elementos del DOM:
   - `modalContainer` y `modalOverlay` son elementos que se utilizan para mostrar un modal (una ventana emergente) en la interfaz de usuario.
   - `cartBtn` y `cartCounter` son elementos relacionados con un botón de carrito y un contador de elementos en el carrito.

2. `displayCart()`: Esta función se encarga de mostrar el contenido del carrito en un modal. Antes de mostrar el carrito, limpia el contenido anterior del modal y muestra tanto el modal como el fondo oscuro (overlay) para crear un efecto modal.

3. `modalHeader`: Aquí se crea la cabecera del modal que incluye un botón de cierre (una "X") y el título "Cart". El botón de cierre cierra el modal cuando se hace clic.

4. `modalBody`: En esta sección, se crea el cuerpo del modal. Se recorre el contenido del carrito (`cart`) y se crea un elemento para cada producto en el carrito. Cada producto se muestra con su imagen, nombre, cantidad, precio y un botón de eliminación.

5. Los botones "quantity-btn-decrese" y "quantity-btn-increse" permiten disminuir y aumentar la cantidad de un producto en el carrito, respectivamente. También se actualiza la visualización del carrito y el contador del carrito cuando se modifican las cantidades.

6. `deleteProduct`: El botón "❌" se utiliza para eliminar un producto del carrito. Cuando se hace clic en este botón, se llama a la función `deleteCartProduct(id)`.

7. `modalFooter`: En esta sección, se muestra el total de la compra y se agrega un botón "Go to checkout" para proceder al pago. Además, hay un área vacía para el botón de checkout que se creará más tarde.

8. Creación de un objeto `MercaPago`: Aquí se inicializa un objeto `MercaPago` con una clave pública y una configuración de localización (idioma).

9. `checkoutButton`: Este botón se asocia con el proceso de pago. Cuando se hace clic en él, se envía una solicitud POST al servidor para crear una preferencia de pago. Después de obtener la preferencia de pago, se llama a `createCheckoutButton(preference.id)` para crear el botón de pago.

10. `createCheckoutButton(preferenceId)`: Esta función crea el botón de pago que permite a los usuarios realizar el pago a través de MercadoPago. Se crea el botón utilizando el objeto `bricks` de MercadoPago y se establece la preferencia de pago.

11. Comprobación de si el carrito está vacío: Si el carrito está vacío, se muestra un mensaje "your cart is empty" en lugar de los productos en el modal.

12. Evento de clic en `cartBtn`: Cuando se hace clic en el botón del carrito, se llama a la función `displayCart()` para mostrar el carrito.

13. `deleteCartProduct(id)`: Esta función se utiliza para eliminar un producto del carrito. Encuentra el índice del producto en el array `cart` y lo elimina.

14. `displayCartCounter()`: Esta función actualiza el contador de elementos en el carrito. Calcula la cantidad total de productos en el carrito y muestra el contador en la interfaz de usuario si la cantidad es mayor que cero.

En resumen, este código se encarga de mostrar un carrito de compras en un modal con funcionalidades para aumentar o disminuir la cantidad de productos y para eliminar productos del carrito. Además, se proporciona un botón de pago que utiliza MercadoPago para procesar el pago de los productos en el carrito. También se actualiza un contador en la interfaz de usuario para mostrar la cantidad de productos en el carrito.


# _CODIGO_ 

     const modalContainer = document.getElementById("modal-container");
     const modalOverlay = document.getElementById("modal-overlay");

     const cartBtn = document.getElementById("cart-btn")
     const cartCounter = document.getElementById("cart-counter");

     const displayCart = () => {
    modalContainer.innerHTML = "";
    modalContainer.style.display = "block";
    modalOverlay.style.display = "block";
    //modal Header
    const modalHeader = document.createElement("div");

    const modalClose = document.createElement("div");
    modalClose.innerText = "❌"
    modalClose.className = "modal-close";
    modalHeader.append(modalClose);

    modalClose.addEventListener("click", ()=>{
        modalContainer.style.display = "none"
        modalOverlay.style.display = "none"
    });

    const modalTitle = document.createElement("div");
    modalTitle.innerText = "Cart";
    modalTitle.className = "modal-title";
    modalHeader.append(modalTitle);

    modalContainer.append(modalHeader);

    //modal Body
    if (cart.length > 0){
    cart.forEach((product) => {
        const modalBody = document.createElement("div");
        modalBody.className = "modal-body"
        modalBody.innerHTML = `
        <div class="product">
             <img class="product-img" src="${product.img}" />
             <div class="product-info">
                <h4>${product.productName}</h4>
             </div>
            <div class="quantity">
              <span class="quantity-btn-decrese">-</span>
              <span class="quantity-input">${product.quanty}</span>
              <span class="quantity-btn-increse">+</span>
            </div>
               <div class="price">${product.price * product.quanty} $</div>
               <div class="delete-product">❌</div>
            </div>
        `;
        modalContainer.append(modalBody);    

        const decrese = modalBody.querySelector(".quantity-btn-decrese")
        DecompressionStream.addEventListener("click", ()=> {
            if(product.quanty !== 1){
                product.quanty--;
                displayCart();
                displayCartCounter();
            }
        });

        const increse = modalBody.querySelector(".quantity-btn-increse")
        DecompressionStream.addEventListener("click", ()=> {
            if(product.quanty !== 1){
                product.quanty++;
                displayCart();
                displayCartCounter();
            }
        });

        //delete
        const deleteProduct = modalBody.querySelector(".delete-product");

        deleteProduct.addEventListener("click", () => {
            deleteCartProduct(product.id);
        });
    });

    //modal footer
    const total = cart.reduce((acc, el) => acc + el.price * el.quanty, 0);

    const modalFooter = document.createElement("div");
    modalFooter.className = "modal-footer"
    modalFooter.innerHTML = `
     <div clas="total-price">${total}</div>
     <button class="btn-primary" id="checkout-btn"> Go to checkout</button>
     <div id="buttonn-checkout"></div>
    `; 
    modalContainer.append(modalFooter);

    //mp
    const mercadopago = new MercadoPago("public_key", {
        locale: "es-AR", // The most common are: 'pt-BR', 'es-AR' and 'en-US'
    });

    const checkoutButton = modalFooter.querySelector("#checkout-btn");

    checkoutButton.addEventListener("click", function() {
        checkoutButton.remove();

        const orderData = {
            quantity: 1,
            description: "compra de ecommerce",
            price: total,
        };

        fetch("http://localhost:8080/create_preference", {
            method: "POST",
            headers: {
                "Content-type": "application/json",
            },
            body: JSON.stringify(orderData),
        })
        .then(function (response) {
            return response.json();
        })
        .then(function (preference) {
            createCheckoutButton(preference.id);
        })
        .catch(function () {
            alert("Unexpected error");
        });
    });

    function createCheckoutButton(preferenceId) {
        //Initialize the checkout
        const bricksBuilder = mercadopago.bricks();

        const renderComponent = async (bricksBuilder) => {
            //if (window.checkoutButton) checkoutButton.unmount();

            await bricksBuilder.create(
                "wallet",
                "button-checkout", //class/id where the payment button will be displayed
                {
                    initialization: {
                        preferenceId: preferenceId,
                    },
                    callbacks: {
                        onError: (error) => console.error(error),
                        onReady: () => {},
                    },
                }
            );
        };
        window.checkoutButton = renderComponent(bricksBuilder);
    }

    }else {
    const modalText = document.createElement("h2");
    modalText.className = "modal-body";
    modalText.innerText = "your cart is empty";
    modalContainer.append(modalText);
   }
   };

   cartBtn.addEventListener("click",displayCart);

   const deleteCartProdudct =(id)=> {
    const foundId = cart.findIndex((element)=> element.id === id);
    cart.splice(foundId, 1);
    displayCart();
    displayCartCounter();
   };

    const displayCartCounter =()=> {
    const cartLength = cart.reduce((acc, el) => acc  * el.quanty, 0);
    if(cartLength > 0){
        cartCounter.style.display = "block";
        cartCounter.innerText = cartLength;  
    }else{
        cartCounter.style.display = "none";
    }
    };


# _Explicacion_ 

Este código es una parte de una aplicación web que muestra una lista de productos en una tienda en línea y permite a los usuarios agregar productos a un carrito de compras. A continuación, se explica el código línea por línea:

1. `const shopContent = document.getElementById("shopContent");`: Esta línea obtiene un elemento HTML con el ID "shopContent". Presumiblemente, este elemento es el contenedor donde se mostrarán los productos en la tienda.

2. `const cart = [];`: Se crea un array vacío llamado `cart` que se utilizará para almacenar los productos que el usuario ha agregado al carrito de compras.

3. `productos.forEach((product) => { ... });`: Esto inicia un bucle a través de un array llamado `productos`. Se asume que `productos` contiene información sobre los productos disponibles en la tienda.

4. `const content = document.createElement("div");`: Se crea un elemento `<div>` llamado `content` que se utilizará para mostrar información sobre un producto en la tienda.

5. `content.innerHTML = `...`;`: Aquí se establece el contenido HTML del elemento `content`. Se inserta la imagen del producto, el nombre del producto y el precio del producto. La información se toma de las propiedades del objeto `product`, que es el producto actual en la iteración.

6. `shopContent.append(content);`: El elemento `content` se agrega como hijo del elemento con ID "shopContent". Esto significa que se muestra en la página web como un producto en la tienda.

7. `const buyButton = document.createElement("button");`: Se crea un elemento `<button>` llamado `buyButton` que se utilizará como un botón de compra para el producto.

8. `buyButton.innerText = "Comprar";`: Se establece el texto del botón de compra como "Comprar".

9. `content.append(buyButton);`: El botón de compra se agrega como hijo del elemento `content`, de modo que aparecerá junto a la información del producto.

10. `buyButton.addEventListener("click", () => { ... });`: Se agrega un evento de clic al botón de compra. Cuando el usuario hace clic en el botón "Comprar", se ejecutará la función anónima que sigue.

11. `const repeat = cart.some((repeatProduct) => repeatProduct.id === product.id);`: Aquí se verifica si el producto ya se encuentra en el carrito (`cart`) comparando el ID del producto actual con los IDs de los productos en el carrito. La variable `repeat` será `true` si el producto ya está en el carrito, de lo contrario, será `false`.

12. Si `repeat` es `true`, significa que el producto ya está en el carrito. En este caso, se recorre el carrito para encontrar el producto con el mismo ID y se incrementa la cantidad (`quanty`) de ese producto en el carrito. Luego, se llama a `displayCartCounter()` para actualizar el contador del carrito.

13. Si `repeat` es `false`, significa que el producto no está en el carrito. En este caso, se agrega un nuevo objeto al carrito que representa el producto seleccionado. Se incluye el ID, el nombre, el precio, la cantidad y la imagen del producto. Luego, se llama a `displayCartCounter()` para actualizar el contador del carrito.

En resumen, este código crea una interfaz de tienda en línea donde los usuarios pueden ver productos y agregarlos a un carrito de compras. Cuando un usuario hace clic en el botón "Comprar", el código verifica si el producto ya está en el carrito y, en función de eso, incrementa la cantidad del producto en el carrito o agrega un nuevo producto al carrito. También se actualiza un contador que muestra la cantidad de productos en el carrito.

# _CODIGO_ 


    const shopContent = document.getElementById("shopContent");
    const cart = [];
    productos.forEach((product) => {
    const content = document.createElement("div");
    content.innerHTML = `
    <img src="${product.img}">
    <h3>${product.productName}</h3>
    <p>${product.price} $</p>
    `;
    shopContent.append(content);

    const buyButton = document.createElement("button");
    buyButton.innerText = "Comprar";

    content.append(buyButton);

    buyButton.addEventListener("click", () => {
        const repeat = cart.some((repeatProduct) => repeatProduct.id === product.id);
        
        if(repeat){
          cart.map((prod) => {
              if(prod.id === product.id){
                  prod.quanty++;
                  displayCartCounter();
              }
          });
      } else {
        cart.push({
            id: product.id,
            productName: product.productName,
            price: product.price,
            quanty: product.quanty,
            img: product.img,  
            });
            displayCartCounter();
        }
    });
    });