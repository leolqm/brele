# Santa Biblia - Edición Especial para Brenda 🌷

Una página web hermosa, elegante y completamente responsiva (para móvil y PC) con la **Santa Biblia** (Reina Valera 1960), diseñada con tonos rosados suaves y femeninos. Incluye navegación fluida por todos los libros y capítulos, búsqueda instantánea y un diseño acogedor.

Al abrir la página aparece una portada con la fotografía de tulipanes (`tulipan.png`) de fondo, una Biblia en 3D y pétalos suaves. La Biblia no se mueve sola: salta y se abre **solo cuando haces clic en ella**, y entonces comienza la lectura. Al pie de página, la firma **Brenda** con un tulipán que también salta al hacerle clic.

La lectura conserva el estilo rosado y muestra los **apartados originales de la Reina Valera 1960** (títulos de sección, introducciones de los Salmos, «Selah» y párrafos), además de los títulos por testamento en el índice. La aplicación **recuerda automáticamente el libro, el capítulo y la posición** donde te quedaste la última vez.

---

## 🚀 Cómo subirla a GitHub y Vercel

### Paso 1: Subir a GitHub
1. Crea un nuevo repositorio en [GitHub](https://github.com/new) (por ejemplo, llamado `biblia-brenda`).
2. Sube los archivos de este proyecto (`index.html` y `vercel.json`) a tu repositorio:
   - Puedes arrastrarlos directamente en la página web de GitHub ("upload files").
   - O usando la terminal:
     ```bash
     git init
     git add .
     git commit -m "Mi página de la Biblia para Brenda"
     git branch -M main
     git remote add origin https://github.com/TU_USUARIO/biblia-brenda.git
     git push -u origin main
     ```

### Paso 2: Desplegar en Vercel
1. Entra a [Vercel](https://vercel.com/) e inicia sesión con tu cuenta de GitHub.
2. Haz clic en **Add New...** -> **Project**.
3. Selecciona tu repositorio `biblia-brenda` y haz clic en **Import**.
4. Deja la configuración por defecto y haz clic en **Deploy**.
5. ¡Listo! Vercel te dará un enlace web público para que Brenda pueda leer la Biblia desde cualquier dispositivo con un diseño precioso.
