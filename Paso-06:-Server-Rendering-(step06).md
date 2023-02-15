Después del paso más difícil, viene el más fácil.

![](https://media.tenor.com/Rc_frq7gU3wAAAAj/%E6%A5%BD%E5%8B%9D-%E7%B0%A1%E5%8D%98.gif)

Vamos a ejecutar un pequeño cambio para que la renderización de la web se haga en el Servidor en el momento en el que se realice la petición.

🔎 Todo esto lo verás escrito en muchos sitios como SSR o Server Side Rendering y es el paradigma más habitual en la web hasta hace unos años. El que utilizan los CMS o los lenguajes de servidor como PHP o Node.js aunque tiene una diferencia fundamental: Next.js se apropia del control de lo generado en el cliente a través del JavaScript que lanza para hidratar el HTML que estás viendo.

👉 Te cuento este proceso de renderizado en detalle aquí: http://premium.danielprimo.io/podcast/premium/spa-mpa-ssg-ssr-isr-islands

## 💦 Para que lo resuelvas tú

### 1️⃣ Usa `getServerSideProps`  en `pages`

- Duplica lo que tienes en `/src/pages/products/static/index.js` en `/src/pages/products/server/index.js`
- Cambia el "estático" por el "servidor".

### 2️⃣ Cambia estático por servidor en `app`

- El cambio es aún más sencillo que en el caso del paradigma de `pages`
- Duplica lo que tienes en `/src/app/products-extra/static/page.js` en `/src/app/products-extra/server/page.js`

### **Extra 🚀**

- Analiza de nuevo la salida de `npm run build` para ver como ha cambiado tras incorporar el renderizado en el servidor.
- Lanza, después del `build` un `npm run start` para ver como se comporta la web después de "construirse" con el *build.*

## 🔍 Pistas para resolverlo

- [getServerSideProps](https://nextjs.org/docs/basic-features/data-fetching/get-server-side-props) (pages)
- [Data fetching fundamentals](https://beta.nextjs.org/docs/data-fetching/fundamentals) (app)

## 🏁 Resolución

Puedes verla en la rama `step06`.

⚡️ Ahora ya estás lista para pasar al Paso 07.

