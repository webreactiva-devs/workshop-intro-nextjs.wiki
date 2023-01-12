¡Empezamos lo bueno!

![](https://media.tenor.com/Dw7VoNFE6AgAAAAd/party-time-dance-moves.gif)

**😅 Vamos a poner un poco de orden en el proyecto**

Una opción de Next.js que cambia-vidas es la de ponder incorporar nuestro código en una misma carpeta sin hacer nada en la configuración.

Mueve  `app` , `components`, `pages`, `styles` y a una nueva carpeta llamada `/src `.

Para el servidor que tienes en `npm run dev` con `Ctrl+C` . Vuélvelo a lanzar.

👀 Si falla, revisa que los ficheros se hayan guardado bien y no hagan los imports de las carpetas incorrectas.

|

🔥 Next.js entiende este cambio por convención, sin tener que configurar nada

|

### Los diferentes tipos de renderizado

Next.js acepta varias combinaciones diferentes para renderizar e hidratar el contenido.

En este taller vamos a ver los siguientes:

- CSR: Client Side Rendering
- SSG, Static o Static Generation
- SSR: Server Side Rendering
- ISR: Incremental Static Regeneration

Por el camino también nos toparemos con un extra de Next.js versión 13

- Cacheado
- Componentes de cliente y de servidor

### Renderizado en el cliente

Es el de toda la vida. En React usaremos `useState` y `useEffect` para cargar los datos.

**🤯 ¿Qué datos?**

Te presento un nuevo juguete que no vas a querer de dejar de utilizar en tus proyectos: [DummyJSON](https://dummyjson.com/)

Varios endpoints de prueba para tener datos que vengan de una API Rest. ¡Justo lo que necesitamos!

Utilizaremos la lista de `products`.

👉 Crea el fichero `/src/pages/products/index.js`

👉 Copia este código allí:

```javascript
import { useEffect, useState } from "react";

function ProductsIndex() {

  const [products, setProducts] = useState([]);

  useEffect(() => {
    fetch("https://dummyjson.com/products")
      .then((response) => response.json())
      .then((data) => {
        setProducts(data.products);
      })
      .catch(error => console.log(error));
  }, []);

  return (
    <main>
      <section>
        {products.map((product) => {
          return (
            <aside key={product.id}>
              <img src={product.thumbnail} />
              <h3>{product.title}</h3>
            </aside>
          );
        })}
      </section>
    </main>
  );
}

export default ProductsIndex;
```

Al cargar la ruta `/products` en tu navegador pasarán varias cosas:

1. Next.js enrutará este fichero que acabas de crear y ejecutará su lógica
2. Usará `useEffect` desde el navegador para conectarse a la API y cargar los datos
3. Con `useState` meterá esos datos en el estado `products` .
4. JSX se encargará de mapear esos datos una vez cargados y generar una lista de productos con foto y título.

¡Ya tienes el CSR en marcha!

## 💦 Para que lo resuelvas tú

Repite esto mismo pero usando el paradigma de la carpeta `app` .

Para no duplicar la ruta usa `/src/app/products-extra` .

🚨 Te anticipo que, de primeras, no te va a funcionar porque te va a faltar un detalle. En la documentación está visible. ;)

### **Extra 🚀**

- En el componente `header.js` tienes un menú con un precioso *dropdown* . Vete incluyendo allí los enlaces a las páginas que estás generando para que sea más fácil navegarlas luego.

## 🔍 Pistas para resolverlo

- [Client side data fetching con useEffect](https://nextjs.org/docs/basic-features/data-fetching/client-side#client-side-data-fetching-with-useeffect)
- [Client Components en Next.js 13](https://beta.nextjs.org/docs/rendering/server-and-client-components#client-components)

![image.png](https://res.craft.do/user/full/8b83ef46-2412-aaa4-5080-fc6e06459419/doc/34e967b9-0911-447d-a876-66ec797ab975/8bb51f3f-9d06-429a-98eb-f4ae6bccf56c)

## 🏁 Resolución

Puedes verla en la rama `step04`.

⚡️ Ahora ya estás lista para pasar al Paso 05.

