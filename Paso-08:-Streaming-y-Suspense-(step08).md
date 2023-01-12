Lo estás viendo todo el rato, cuando cargamos los productos siempre hay un espacio de tiempo en el que no aparece nada en la web.

🔥 En este último paso vamos a trabajar solo con el paradigma de `app` para que veas su potencial.

👀 Esto mismo puedes lograrlo en `pages` con algo más de código utilizando variables como `isLoading`

### Componente loading

Vamos a crear un componente en `/src/app/loading.js`

Este es su código:

```javascript
export default function Loading() {
  return (
    <main>
      <p>Cargando...</p>
    </main>
  );
}
```

Vamos a ponerlo a funcionar en `/src/app/products-extra/server/page.js` .

## 💦 Para que lo resuelvas tú

(Opcional). Extraer el listado de productos en JSX a un componente que acepte los `products` como `props` .

Utiliza el componente `Suspense` de React 18 para mostrar el componente `Loading` mientras se carga la lista de resultados.

Para forzar un tiempo de espera puedes ralentizar la conexión desde el navegador o, simplemente, añadir un `sleep` como este:

```javascript
const sleep = async (milliseconds) => {
  await new Promise((resolve) => {
    return setTimeout(resolve, milliseconds);
  });
};

// await sleep(5000);
```

### **Extra 🚀**

- Disfruta del momento haciendo un commit a tu repositorio para no perder nada!! 🥳

## 🔍 Pistas para resolverlo

- [Streaming and Suspense](https://beta.nextjs.org/docs/data-fetching/streaming-and-suspense) (app)

## 🏁 Resolución

Puedes verla en la rama `step08`.

¡Crack! ¡Has terminado el taller!

![](https://media.tenor.com/rdJjx5rWZvcAAAAM/auction-hunter-allen-haff.gif)

