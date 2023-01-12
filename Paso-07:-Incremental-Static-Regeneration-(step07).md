🤯 Ahora es cuando te va a explotar la cabeza.

Esta forma de renderizar la web combina conceptos de lo "estático" y "servidor" que hemos visto hasta ahora.

🔥 Os contaré un truco para no tener que renderizar todas las páginas en el despliegue inicial.

**ISR** es un método que permite cachear la primera petición que se hace a una ruta, almacenarla un tiempo determinado y hacer que se regenere

👀 No funciona en todos los hosting. En Vercel sí, claro.

### Creamos un listado "aleatorio"

Para ver como se limpia la caché vamos a retocar un poquito la forma en la que ponemos los datos de la API de productos a disposición de nuestra web.

```javascript
data.products.sort(() ==> Math.random() - Math.random()).slice(0, 3);
```

De esta forma filtramos el resultado extrayendo tres productos de una lista ordenada aleatoriamente.

## 💦 Para que lo resuelvas tú

### 1️⃣  Haz incremental en `pages`

- Duplica lo que tienes en `/src/pages/products/static/index.js` en `/src/pages/products/incremental/index.js`
- Añade la línea que añade una selección aleatoria después de la petición de los productos.
- Añade lo necesario en el `return` del método  `getStaticProps` para que se revalide la caché después de 10 segundos.
- Para poder comprobar la efectividad necesitas `npm run build` y luego `npm run start`

### 2️⃣ Haz incremental en `app`

- Duplica lo que tienes en `/src/app/products-extra/static/page.js` en `/src/app/products-extra/incremental/page.js`
- Añade la línea que añade una selección aleatoria después de la petición de los productos.
- Añade la revalidación.
- Para poder comprobar la efectividad necesitas `npm run build` y luego `npm run start`

### **Extra 🚀**

Estaría bien que completaras tu menú con todas las páginas que vamos creando ;)

## 🔍 Pistas para resolverlo

- [Incremental Static Regeneration](https://nextjs.org/docs/basic-features/data-fetching/incremental-static-regeneration) (pages)
- [Revalidating data](https://beta.nextjs.org/docs/data-fetching/revalidating) (app)

## 🏁 Resolución

Puedes verla en la rama `step07`.

⚡️ Ahora ya estás lista para pasar al Paso 08.

