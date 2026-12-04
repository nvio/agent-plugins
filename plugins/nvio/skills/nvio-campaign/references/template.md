# Construir una plantilla NVIO

El agente escribe la fuente MJML. El compilador usa los mismos bundles GrapesJS y MJML que el editor de NVIO y guarda el proyecto editable y el HTML de envío. Usa componentes sencillos como `mj-section`, `mj-column`, `mj-text`, `mj-image`, `mj-button` y `mj-divider`. Escapa los ampersands de las URLs como `&amp;` en XML. Añade texto alternativo a las imágenes.

Usa los nombres de campos que el usuario confirme para su cuenta. `{{ profile.first_name }}` es un ejemplo de sustitución. Añade un saludo alternativo para perfiles sin ese campo. La primera versión admite condicionales `if` y filtros `default`, `escape`, `lower` y `upper`. Para textos personalizados dentro de HTML añade `| escape`.

Prepara un archivo `plantilla.json` con la fuente y el equivalente de texto.

```json
{
  "name": "Bienvenida",
  "mjml": "<mjml><mj-body><mj-section><mj-column><mj-text>{% if profile.first_name %}Hola, {{ profile.first_name | escape }}.{% else %}Hola.{% endif %}</mj-text><mj-text>Gracias por unirte.</mj-text></mj-column></mj-section></mj-body></mjml>",
  "txt_body": "{% if profile.first_name %}Hola, {{ profile.first_name }}.{% else %}Hola.{% endif %} Gracias por unirte."
}
```

Para compilar sin registrar, ejecuta este comando desde `nvio_ai`. Revisa `template.design`, `template.html_body` y `template.txt_body` del JSON generado. El compilador bloquea las peticiones del navegador, de modo que comprueba la estructura y la conservación de variables. La disponibilidad de cada imagen se comprueba por separado.

```sh
node tools/prepare-campaign.cjs --template < plantilla.json > plantilla-compilada.json
```

Para guardar con el agente local, usa la misma fuente validada. En MCP los argumentos se llaman `clientId`, `name`, `mjml`, `txt_body` y `request_id`. Para revisión humana, muestra `preview_url` como imagen o enlace y ofrece `edit_url` para abrir la plantilla. Para evaluarla como agente, abre la imagen de `preview_url` y revisa la jerarquía, el contraste, la visibilidad del botón y las imágenes. La captura muestra el área visible del render original. Si queda cortada, usa el editor para revisar el cuerpo completo. Si `thumbnail_status` es `pending`, comunica que el alta quedó guardada y que la vista previa está pendiente.

```sh
bin/nvio-poc-agent -client aAaAa -tools register_template -template-file plantilla.json -request-id ID_DE_LA_OPERACION
```

El piloto admite la prueba acordada con el nombre «NVIO AI · prueba GrapesJS» y el ID de operación `pilot-grapesjs-registration` cuando el servidor la habilita. La operación crea una ficha de biblioteca y versiona el primer guardado como `50`. El asunto, el remitente y el preencabezado de entrega se configuran al preparar la campaña.

[Campos y restricciones del editor](https://github.com/nvio/nvio_ai/blob/main/GUIA_PLANTILLAS_GRAPESJS.md).
