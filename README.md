# LusaDocs para Perplexity Computer

La **skill** enseña a Perplexity cómo trabajar con LusaDocs. El **conector MCP** permite usar las herramientas con los permisos de tu cuenta. Instalar la guía por sí sola no concede acceso.

## Instalación y vinculación

En Perplexity Computer abre Plugins y busca LusaDocs. Comprueba si ya tienes la skill (guía) y el conector MCP (acceso a tu cuenta), aunque estén en fichas distintas. Si ya están los dos, pasa directamente al paso 4.

1. **Si no tienes ninguno**, elige **Añadir personalizado → Importar plugin o skill desde GitHub**. Pega esta dirección una sola vez y vuelve a comprobar qué se instaló.

   ```text
   https://github.com/edp-pericial-consulting/lusadocs-perplexity
   ```

   Perplexity puede importar la guía sin registrar el conector. Antes de crear uno, revisa todas las fichas instaladas de LusaDocs y comprueba si alguna ya usa la dirección del paso 3.

2. **Si solo falta la skill**, abre [SKILL.md](https://github.com/edp-pericial-consulting/lusadocs-perplexity/blob/main/skills/lusadocs/SKILL.md) y descarga el archivo original con **Download raw file**. Sube únicamente ese archivo en **Añadir personalizado → Subir plugin o skill**. Conserva el conector existente.

3. **Solo si falta el conector**, elige **Añadir personalizado → Añadir conector MCP → Remoto**. Usa **LusaDocs** como nombre, **OAuth** con registro automático, **Streamable HTTP**, **red pública** y esta dirección del servidor.

   ```text
   https://app.espydetectives.com/api/lusagpt/mcp
   ```

4. **Activa la skill**. Si el conector ya está vinculado, úsalo tal cual. Si aparece **Conectar**, púlsalo y revisa en LusaDocs la cuenta, los espacios incluidos y los permisos antes de confirmar. Si solo quieres autorizar un despacho y la pantalla indica que la conexión abarca todos los actuales y futuros, cancela aunque hoy solo tengas uno.

## Comprobar la conexión

En LusaDocs, abre **Ajustes de la cuenta → Herramientas → LusaGPT** y pulsa **Actualizar**. Busca Perplexity en **Autorizaciones** y comprueba el alcance de la conexión.

- **Solo este espacio** limita el acceso a ese despacho o espacio profesional. Las conexiones anteriores conservan su alcance.
- Con **Todos los despachos de tu cuenta**, la conexión abarca tus despachos y espacios profesionales actuales y los que se añadan después. Se aplican tus permisos en cada uno. Si pierdes acceso a un despacho, también dejas de tenerlo en Perplexity.

En una conversación nueva de Perplexity Computer, selecciona LusaDocs y pregunta «¿A qué espacios de LusaDocs tengo acceso con esta conexión?». Si tienes varios, indica el despacho de destino y compruébalo antes de cada operación. Si falta autorización, vuelve a la ficha del conector existente y pulsa **Conectar**. No crees otro.

## Actualizar sin duplicar

Perplexity guarda una copia de la guía. Para actualizar un plugin existente, usa **Más acciones → Reemplazar archivo** con un ZIP que conserve los conectores que ya utilizas. Si el ZIP deja fuera un conector personalizado, puedes perder esa conexión. No vuelvas a importar el repositorio para actualizarlo.

Consulta la documentación de Perplexity sobre [importación y actualización de plugins](https://www.perplexity.ai/help-center/en/articles/2026100802-create-or-upload-a-custom-plugin), [instalación de skills](https://www.perplexity.ai/help-center/en/articles/13914413-how-to-use-computer-skills) y [conectores remotos](https://www.perplexity.ai/help-center/en/articles/13915507-adding-custom-remote-connectors).
