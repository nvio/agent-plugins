---
name: nvio-campaign
description: Usa el MCP de NVIO para consultar campañas, reutilizar o subir imágenes a la galería, redactar correos con el estilo de cada cuenta y preparar borradores y plantillas GrapesJS en MJML.
---

## Conexión a NVIO

- Si el agente ya tiene el MCP configurado, llama a `list_accounts`. Usa un `clientId` concedido y las herramientas que anuncia para esa cuenta. Envía el ID explícitamente en cada operación. Si hay varias cuentas, usa la que el usuario haya indicado para esa operación.
- Si falta la conexión, indica al usuario que habilite el conector NVIO en su aplicación y apruebe en el navegador. Si trabaja desde un checkout del proyecto, puede usar `go run ./cmd/nvio-poc-agent -remote -tools list_accounts`. Consulta la [guía de instalación](https://mcp.nvio.ai/instalar).
- Para consultar campañas usa `list_recent_campaigns`. Sigue `next_after_id` con `after_id` al paginar listas, segmentos y flows. Si NVIO anuncia `get_campaign_stats`, úsala con el ID exacto de la campaña.

## Estilo de la cuenta

Antes de proponer un asunto, texto o diseño de correo, aplica el estilo de la cuenta. Usa la raíz del proyecto y el ID exacto de NVIO para buscar `.nvio/<clientId>/cliente_style.MD`. Si existe y el ID coincide, léelo y aplica sus pautas.

Si falta, ofrece aprender de las últimas diez plantillas, de su web, de ambas fuentes o continuar con las pautas del encargo. Espera la elección antes de proponer el correo. Si el usuario responde con una URL o un dominio, usa la web como fuente elegida. En ese mismo turno aprende de la fuente, guarda y verifica el fichero, e indica su ruta antes de entregar la propuesta. Si el usuario elige continuar con las pautas del encargo, redacta directamente. [Procedimiento y formato](references/cliente-style.md).

## Imágenes de la galería

- Si el usuario se refiere a una imagen de NVIO, búscala con `list_images` en la cuenta elegida. Puedes buscar por título, descripción o nombre del archivo. Usa `next_after_id` aunque la página esté vacía si la búsqueda sigue truncada. `get_image` devuelve por ID la imagen y su URL.
- Si abres una imagen sin descripción y el usuario ha autorizado guardar descripciones, puedes describirla con tu capacidad visual y llamar a `set_image_description`. Añade solo rasgos visibles que ayuden a encontrarla después. La herramienta conserva una descripción que ya exista.
- Si el usuario pide subir una imagen local a NVIO, llama a `upload_image` con su título, la descripción si consta y un `request_id`. Si puedes leer el archivo local, calcula SHA-256 y envíalo como `sha256`. Usa `curl --fail-with-body --upload-file RUTA_DEL_ARCHIVO -H "Authorization: Bearer TOKEN_DE_SUBIDA" URL_DE_SUBIDA` (`curl.exe` en PowerShell), con el archivo local, `upload_token` y `upload_url` de la respuesta. Si careces de terminal, facilita el `browser_url` al usuario para que seleccione el archivo. El permiso dura diez minutos. Admite PNG, JPEG, GIF y WebP de hasta 10 MiB.
- Usa el campo `url` de la imagen guardada como `src` de `<mj-image>`. Conserva todos los parámetros de Firebase Storage y escribe los caracteres `&` como `&amp;` en MJML. Si falla la comunicación, reintenta con el mismo archivo, metadatos y `request_id`.

## Plantillas GrapesJS

1. A partir del encargo, escribe MJML y un cuerpo de texto. Usa imágenes HTTPS y consulta [la guía de campos Gonja, enlaces, carrito y pruebas](references/template.md) antes de incorporar sustituciones. Comprueba qué expresiones admite la vista previa y el guardado del MCP.
2. Si el MCP anuncia `preview_template`, envía el MJML y el texto con el `clientId` elegido. Para probar bucles o campos de envío, añade `additional_data` o `delivery` de ejemplo. Muestra el enlace temporal para que el usuario revise el correo con su sesión de NVIO. Si obtienes `cart_source: example`, indica que se usó un carrito ficticio. Si falta la herramienta, compila localmente con datos de ejemplo.
3. Si el usuario pidió guardarla y la conexión anuncia `register_template`, envía la fuente MJML y el texto con el nombre acordado. Mantén el mismo `request_id` si hay que reintentar la misma alta. Entrega el enlace de edición `edit_url` y la vista previa `preview_url` si la captura está lista. Si el usuario pide una revisión visual, abre la imagen generada y comprueba el resultado. Cuando la herramienta no esté disponible, entrega la plantilla compilada para revisión.

Para modificar una plantilla existente, resuelve su ID con `list_templates` si hace falta. Usa `get_template` para leer el MJML, el texto y la revisión. Aplica los cambios solicitados y, si el usuario ha pedido guardarlos en esa plantilla, llama a `rewrite_template` con `template_id`, la `revision` leída, el nombre, el MJML completo, `txt_body` y un `request_id` nuevo. Conserva los elementos y las sustituciones ajenos al cambio. Si solo se recupera HTML y el cambio exige reconstruir el diseño en MJML, explica la diferencia y pide confirmación antes de reemplazarlo.

Si la revisión ha cambiado, vuelve a leerla y verifica cómo encaja el cambio solicitado. Devuelve `edit_url` y `preview_url` de la nueva versión. Si `thumbnail_status` es `pending`, puedes repetir exactamente la misma operación para completar la miniatura con el mismo `request_id` y la revisión original.

[Contrato de la biblioteca y del editor](https://github.com/nvio/nvio_ai/blob/main/GUIA_PLANTILLAS_GRAPESJS.md), [personalización de NVIO](https://github.com/nvio/nvio_ai/blob/main/GUIA_PLANTILLAS.md).

## Borradores de campaña

- Si el usuario pide guardar una campaña, usa `create_campaign_draft` en la cuenta indicada. Puedes crearla con solo el nombre. Si te da la audiencia, resuelve los IDs de listas y segmentos con el catálogo de esa cuenta y pásalos en `include` y `exclude`.
- Reutiliza el ID exacto de la plantilla en la que se está trabajando. Si todavía no tienes el ID, llama a `list_templates` en esa cuenta y busca por nombre o fecha de edición. Usa `next_after_id` para seguir paginando. Pide confirmación si varias plantillas encajan.
- Para añadir el correo, pasa `delivery` con `template_id` de una plantilla GrapesJS existente de esa cuenta, `subject`, `sender_name`, `sender_email` y, opcionalmente, `preheader`. Si falta alguno de los datos del correo, puedes dejar el borrador listo para completarlo en el editor.
- Usa el mismo `request_id` al reintentar una misma alta. Devuelve el `edit_url` y explica qué falta completar. La programación y el envío se realizan manualmente en NVIO.


## Correo de prueba

Si el usuario solicita enviar una prueba y la cuenta anuncia `send_campaign_test`, usa `clientId`, `campaign_id` y un `request_id` estable. Pasa `delivery_id` si hay varias variantes o si ya lo tienes del alta. NVIO usa una muestra de la cuenta para personalizar el correo y lo dirige al correo verificado de la persona que conectó el agente. `queued` indica encolado. Si el resultado queda sin confirmar, comprueba con el usuario antes de solicitar otra prueba.
