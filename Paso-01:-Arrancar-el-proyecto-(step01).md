Si has seguido los pasos de instalación de la "Home" de este taller ya tienes el proyecto funcionando.

Te los recuerdo

````
npx create-next-app@latest
# Te va a preguntar por el nombre de proyecto
# TypeScript: No :|
# EsLint: No (siempre podemos añadirlo después)

cd nombre-del-proyecto

npm run dev
````

Algunas carpetas y ficheros que verás son:


- `pages`: Donde ocurre la magia de Next.js. Incluye un `index.js` que de momento no vamos a borrar.
- `app`: Esta carpeta todavía no está creada. Veremos que esta carpeta tendrá la magia de **Next.js versión 13**
- `public`: Donde están los ficheros que van directamente sin procesar a tu web final
- `styles`: Estilos CSS, otra cosa sería muy sorprendente
- `next.config.js`: Configuraciones expecíficas de Next
- `package.json`: Todas tus dependencias

## 💦 Para que lo resuelvas tú


Crea una nueva página a la que se pueda acceder desde `localhost:3000/about`  (o el servidor local que tengas funcionando, lo importante es el `/about`).

Cuando entres solo necesitamos que aparezca el texto "Hola, este es la típica página de Sobre mi".

Para eso tendrás que crear un fichero con la extensión `js` y un componente de React dentro.

🤫 Y me callo, porque ya lo he desvelado todo ;)

### **Extra 🚀**


Si tienes tiempo implementa una página en la ruta `/about-extra` usando la carpeta `app`.  

El contenido puede ser exactamente el mismo del párrafo anterior.

🔴 Esto es solo para Next.js versión 13 con soporte para la carpeta a`pp

## 🔍 Pistas para resolverlo

- Documentación oficial: [Pages](https://nextjs.org/docs/basic-features/pages) 
- Para Next.js 13: [Pages and Layouts](https://beta.nextjs.org/docs/routing/pages-and-layouts)

## 🏁 Resolución


Puedes verla en la rama `step01`.

⚡️ Ahora ya estás listo para pasar al Paso 02.
