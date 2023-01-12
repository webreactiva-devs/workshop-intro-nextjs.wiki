Vamos a repetir los pasos anteriores para que afecten a nuestra carpeta `app` donde, como sabes, buscaremos conocer las funcionalidades nuevas de Next.

Mantenemos la *Home* de nuestro sitio con la carpeta `pages`. Ahora vamos a trabajar en `/app/about-extra` .

De hecho si cargas esa página `/about-extra` verás como los cambios del paso anterior no han surgido efecto. Eso es porque el layout por defecto es diferente.

### Jerarquías por carpetas

En el paso anterior aprendimos lo que era el componente `Head`. Bueno, en la carpeta `app` esto se comporta de una manera diferente, pero similar.

👉 En `/app/head.js` cambia el title y escribe algo así:

```javascript
<title>Taller Malandriner de Next.js</title>
```

Si cargas la página `/about-extra` en tu navegador verás ese `title` en la pestaña del navegador.

👉 Crea  `/app/about-extra/head.js` y copia este código allí:

```javascript
export default function Head() {
  return (
    <>
      <title>Este es mi title!</title>
    </>
  );
}
```

Si cargas la página `/about-extra` en tu navegador de nuevo, verás que el title ha cambiado.

👀 En el paradigma de la carpeta `app` de Next.js 13 los layouts siguen una jerarquía de carpetas donde hay un comporamiento general en la carpeta raíz que se puede sobreescribir en cada subcarpeta.

🟥 Esta es una de mas mejoras más 🔝 de Next.js 13

## 💦 Para que lo resuelvas tú

1️⃣ Añade los componentes `<Header>` y `<Footer>`  que tienes del paso anterior a tu layout general de la carpeta `app`

🔥 Los componentes sson compatibles entre los dos paradigmas, ¡yeah!

### **Extra 🚀**

Juega creando una nueva carpeta dentro de `app` para comprobar como se comportan los layouts.

## 🔍 Pistas para resolverlo

- [Pages and Layouts](https://beta.nextjs.org/docs/routing/pages-and-layouts)

## 🏁 Resolución

Puedes verla en la rama `step03`.

⚡️ Ahora ya estás lista para pasar al Paso 04.

