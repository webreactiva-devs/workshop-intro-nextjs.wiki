Es el momento de pasar el testigo a Next.js

Lo del paso anterior estuvo bien, pero fue de "mentirijillas".

⚡️ ¡Next saca tu magia!

|

Primero creamos la estructura:

👉 Duplica `/src/pages/products/index.js` en `/src/pages/products/static/index.js`

👉 Duplica `/src/app/products-extra/page.js` en `/src/app/products-extra/static/page.js`

Ahora tendrás lo que hemos hecho para CSR (renderizado en cliente) duplicado tanto el paradigma de `pages` como para `app`.

Lo que vas a hacer es convertir el renderizado en algo que ocurre en el navegador cuando se carga la página a algo que se genera en el servidor en el momento de desplegar la web.

|

🔎 Este paradigma lo verás descrito como SSG (Static Site Generator) y es el que lanzó al Jamstack al estrellato con herramientas como Jekyll o Eleventy.

|

👀 Con `npm run dev` siempre tienes renderizado dinámico. En este paso vemos un detalle **muy importante** para que sepas con qué trabajas.

💦 💦 💦  En este paso hay triple de tu sudor ;)

## 💦 Para que lo resuelvas tú

### 1️⃣ Usa `getStaticProps`  en `pages`

- Extrae la captura de datos de la API de productos para que funcione con el renderizado estático en el archivo `/src/pages/products/static/index.js`

|

### 2️⃣ Repite el proceso en `app`

- Ahora trabajarás en  `/src/app/products-extra/static/page.js`
- En este caso ya no tenemos `getStaticProps` y el método se basa más en `fetch` y una opción concreta de caché.

|

### 3️⃣ Añade las nuevas páginas al menú

- En `/src/components/header.js` tienes un precioso menú donde puedes añadir estas páginas que has creado con el listado de productos.

|

### 4️⃣ Prueba la `build`

- Ejecuta en el terminal el comando `npm run build` y fíjate en lo que se muestra

## 🔍 Pistas para resolverlo

- [getStaticProps](https://nextjs.org/docs/basic-features/data-fetching/get-static-props) (pages)
- [Static Data Fetching](https://beta.nextjs.org/docs/rendering/static-and-dynamic-rendering#static-data-fetching-default) , [options.cache](https://beta.nextjs.org/docs/api-reference/fetch#optionscache) (app)

## 🏁 Resolución

Puedes verla en la rama `step05`.

⚡️ Ahora ya estás lista para pasar al Paso 06.

