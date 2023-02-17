Las rutas de API te van a colocar en el “edge”, en el borde.

> Interpretación libre: Es como si tuvieras un servidor de Node.js funcionando en tu aplicación web.

Aquí estamos ante el lugar ideal para “conectarnos desde el backend”. Si tienes que acceder con claves secretas o leer datos de una base de datos, las rutas de la API son el lugar adecuado.

👀 En el momento de crear este taller las rutas de API solo están disponibles en `/src/pages/api`

## 💦 Para que lo resuelvas tú

Crea una ruta `src/pages/api/product-image-random.js`

Coloca dentro este código:

```js
export default async function handler(req, res) {
  const { id } = req.query;
  const response = await fetch(`https://dummyjson.com/products/${id}`);
  const data = await response.json();
  const { images, thumbnail } = data;
  if(!images.length) {
    res.status(200).json({ image: thumbnail });
  }
  const image = images.sort(() => Math.random() - Math.random()).slice(0, 1)[0];
  res.status(200).json({ image })
}

```

¿Qué hace? ¿No podríamos hacer esto directamente en el componente? Imagina que DummyJSON necesita una clave privada secretísima…

Accede a `api/product-image-random` y mira el resultado.

### Tu misión

En cualquiera de las páginas de detalle de producto que creamos en el paso 9 sustituye la imagen que viene en el producto por una que puedas cargar desde la ruta de arriba



## 🔍 Pistas para resolverlo

- [API Routes](https://nextjs.org/docs/api-routes/introduction)

## 🏁 Resolución

Puedes verla en la rama `step11`.

⚡️ Solo te queda el último paso!!
