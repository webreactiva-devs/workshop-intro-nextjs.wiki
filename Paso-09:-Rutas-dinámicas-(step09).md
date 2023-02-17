Hasta ahora hemos sacado un pequeño provecho a la conversión de ficheros y carpetas a rutas de la web de Next.js.

— ¿Cómo que “pequeño”?

— Claro, nos falta “lo mejor”

— Eso lo decía mi abuela con lo de rebañar la cazuela…

### Rutas dinámicas

> Son las rutas en las que el nombre del fichero o carpeta indica que nuestra lógica depende de un parámetro que vamos a pasar por la ruta.

Por ejemplo, en nuestro caso, `/src/pages/products/static/[id].js` va a indicar que la ruta `/products/static/33` hace que nuestro componente de página sepa que  `id=33`.

👀 Id es un parámetro que elegimos nosotros, no tiene que ser siempre ese.

Para el paradigma de la carpeta `app` el concepto cambia un poco y sería `/src/app/products/static/[id]/page.js` para la ruta  `/products-extra/static/33` 

Por cierto, en la documentación no aparecen como “dynamic routes” si no como “dynamic segments”


## 💦 Para que lo resuelvas tú

Te dejo aquí el componente que muestra la ficha de producto en la página dinámica dentro de `pages`.

<details><summary>Ver código</summary>

```js
function ProductDetailStaticIndex({ product }) {
  return (
    <main>
      <h1>{product.title}</h1>
      <article>
        <aside>
          <p>
            {product.brand} / {product.category}
          </p>
        </aside>
      </article>
      <section>
        <aside>
          <img alt={product.title} src={product.thumbnail} height="150" />
          <h3>{product.title}</h3>
          <p>{product.description}</p>
          <header>
            <h2>{product.price}€</h2>
            <p>
              <a href="#">
                <em>Comprar ↗</em>
              </a>
            </p>
          </header>
        </aside>
      </section>
    </main>
  );
}
```

</details>

### 1. Crea la ruta dinámica en `pages`

1. Arriba ya hemos comentado donde estaría el fichero.
2. Ahora en la lógica de `[id].js` debes resolver dónde está el `id` para pasárselo al componente.  
	— Pista: `export async function getStaticProps({params})`
3. Tendrás que crear otra función en tu nueva página que ayuda a Next.js a saber cuáles son las rutas válidas. Se llama `getStaticPaths`. Es un “generador de parámetros estáticos”

### 2. Crea la ruta dinámica en `app`

1. Arriba ya te dije dónde debías crear el fichero del componente de la página
2. El `params` que esconde el `id` que necesitas lo encontrarás directamente como un _prop_ del componente
3. También necesitas un  `getStaticPaths`

### 3. Volvemos a la carpeta `pages`

La función `getStaticPaths` además de devolver rutas también indica cómo deben generarse gracias al `fallback` Juega con ese parámetro para ver como se comporta la aplicación.

🔥 Puedes conseguir no declarar todos los parámetros pero que las páginas se rendericen en el servidor al “estilo tradicional”.

### 4. Añade enlaces en el catálogo

En el listado de `products/static` y `products-extra/static` añade enlaces a las rutas dinámicas con el detalle del producto.

## 🔍 Pistas para resolverlo

- [Dynamic Routes en carpeta pages](https://nextjs.org/docs/routing/dynamic-routes)
- [getStaticPaths y fallback](https://nextjs.org/docs/api-reference/data-fetching/get-static-paths#fallback-false)
- [Dynamic Segments en carpeta app](https://beta.nextjs.org/docs/routing/defining-routes#dynamic-segments)


## 🏁 Resolución

Puedes verla en la rama `step09`.

⚡️ Adelante hacia el Paso 10.