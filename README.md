# LusaDocs para Perplexity Computer

Versión preliminar. La conexión con LusaDocs estará operativa cuando se active la compatibilidad con Perplexity en producción.

1. Abre **Plugins → Añadir personalizado → Importar plugin o skill desde GitHub** en Perplexity.
2. Pega la dirección de este repositorio y comprueba que aparece la skill de LusaDocs. En la prueba de importación, Perplexity copió la skill y el manifiesto, pero omitió el conector remoto.
3. Cuando la integración esté activa, pulsa **Conectar** si aparece el conector. Si falta, abre **Plugins → Añadir personalizado → Añadir conector MCP → Remoto** y usa el nombre `LusaDocs` y la URL `https://app.espydetectives.com/api/lusagpt/mcp`. Selecciona OAuth, registro automático, Streamable HTTP y red pública. El acceso sigue los permisos de tu cuenta de LusaDocs.
4. En Perplexity Computer, selecciona el plugin LusaDocs y pide una consulta o prepara un cambio. Confirma los cambios en LusaDocs.

El conector consulta el servidor de LusaDocs cada vez que se usa. La skill forma parte del paquete que Perplexity importa. La instalación conserva una copia del paquete importado. En la prueba, recargar Perplexity no incorporó el último cambio de GitHub. Para actualizar una instalación, Perplexity documenta la opción **Más acciones → Reemplazar archivo**. El enlace de GitHub sirve para instalar el paquete sin descargar un archivo.

[Documentación de instalación de Perplexity](https://www.perplexity.ai/help-center/en/articles/2026100802-create-or-upload-a-custom-plugin)
