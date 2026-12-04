# Construir una plantilla NVIO

El agente escribe la fuente MJML. El compilador usa los mismos bundles GrapesJS y MJML que el editor de NVIO y guarda el proyecto editable y el HTML de envío. Usa componentes sencillos como `mj-section`, `mj-column`, `mj-text`, `mj-image`, `mj-button` y `mj-divider`. Escapa los ampersands de las URLs como `&amp;` en XML. Añade texto alternativo a las imágenes.

## Personalización al enviar

NVIO usa Gonja. Escribe `{{ expresión }}` para insertar un valor y `{% ... %}` para controlar el render. Los nombres distinguen mayúsculas de minúsculas.

| Contexto | Campos y ejemplos |
| --- | --- |
| `client` | `client.Name` (nombre de cuenta), `client.Id` (ID), `client.Domain` (dominio) y `client.Currency` (moneda). Ejemplo `{{ client.Name }}`. |
| `profile` | `profile.email`, `profile.first_name`, `profile.last_name` y `profile.id`, en minúsculas. Usa los campos adicionales que existan en la cuenta, por ejemplo `profile.full_name`. |
| `system` | `system.mail_id` y `system.server`, disponibles en el listener de envío. |
| `delivery` y `additional_data` | Datos del envío y de la integración. Usa las propiedades que aporte el flujo concreto. |

El listener admite condicionales y bucles. Un bucle como `{% for item in additional_data.items %}…{% endfor %}` requiere que ese envío aporte una lista `items`. El MCP actual de vista previa y guardado admite `if` y los filtros `default`, `escape`, `lower` y `upper`. Su vista previa aporta el contexto `profile`. Los datos de cuenta, sistema, carrito y seguimiento corresponden al envío y requieren validación en ese recorrido. En texto interpolado dentro de HTML termina cada expresión con `| escape`.

### Ejemplos con Gonja

Los siguientes casos usan un objeto `profile` con los datos indicados. Son ejemplos de texto plano.

```text
1. {"full_name":"John Doe"}
   Hello {{ profile.full_name }}
   → Hello John Doe

2. {"first":"John","last":"Doe"}
   Hello {{ profile.first }}
   → Hello John

3. {"name":"John Doe"}, campo firste ausente
   Hello {{ profile.firste | default('John') }}
   → Hello John

4. {"name":""}
   Hello {{ profile.name | default('John') }}
   → Hello [seguido de un espacio]

5. {"nameR":"Perex"}, profileBAD y namex ausentes
   Hello {{ profileBAD | default(namex | default('John')) }}
   → Hello John

6. {"name":"Perez"}, profileBAD ausente
   Hello {{ profileBAD | default(profile.name | default('John')) }}
   → Hello Perez

7. {"first_name":"John","last_name":""}
   {% if profile.last_name %}Hello {{ profile.last_name }}{% else %}Hello no last_name{% endif %}
   → Hello no last_name

8. {"first_name":"John","last_name":"Yes"}
   La misma expresión del caso 7
   → Hello Yes
```

`default('John')` cubre un campo ausente y conserva una cadena vacía existente. Usa un `if` cuando quieras cubrir ambos casos.

### Enlaces dinámicos en NVIO

Para enlaces personalizados usa un destino HTTPS de confianza con dominio fijo. Las variables documentadas para enlaces son `{{ client.Id }}` o `{{ c }}` para la cuenta, `{{ profile.id }}` o `{{ p }}` para el perfil, `{{ k }}` para el origen del envío (ID de campaña en campañas) y `{{ tms }}` para su marca de tiempo en milisegundos. Por ejemplo, `https://encuestas.nvio/myform/{{c}}/{{k}}/{{p}}` ilustra la estructura. Verifica el dominio y la ruta de destino para el encargo. El redireccionador de seguimiento sustituye `c`, `p` y `k` en la ruta externa. Si necesitas `tms` en un enlace externo con seguimiento, ponlo en la consulta para que lo renderice el listener, por ejemplo `?t={{tms}}`.

| URL documentada | Efecto |
| --- | --- |
| `https://fl.nvio.ai/cr/{{c}}/{{p}}/{{tms}}` | Confirma el consentimiento comercial (doble opt-in). |
| `https://fl.nvio.ai/u/{{c}}/{{p}}` | Abre la gestión de la baja. NVIO añade su enlace de gestión al pie del correo comercial. |
| `https://fl.nvio.ai/u/{{c}}/{{p}}?confirmed=true` | Ejecuta la baja general del perfil. |

La baja de una lista con `?confirmed=true&list=…` era una propuesta. El código de la ruta aplica la baja general del perfil en esa cuenta, con independencia del parámetro `list`. Las rutas de confirmación y baja directa cambian datos del perfil. Comprueba su estructura con datos ficticios sin abrir las URLs.

El compilador MCP exige URLs fijas en los atributos MJML, incluido `href`. Para diseñar una plantilla con enlaces dinámicos, entrega las expresiones al usuario para configurarlas en el editor de NVIO. Conserva los enlaces dinámicos de una plantilla existente al preparar cambios y avisa si el guardado por MCP los rechaza.

### Carrito abandonado

- `{{ abandoned_cart }}` inserta el bloque HTML de productos, con imagen, título y precio, en un envío con carrito asociado al perfil.
- `{{ abandoned_cart_url }}` inserta la URL para recuperar el checkout. La forma `abandoned_cart_utl` es una errata de la guía anterior.

El listener detecta estos marcadores literalmente en el cuerpo HTML. Conserva las expresiones exactas. El guardado por MCP exige `| escape` para las sustituciones HTML, así que el bloque de carrito literal se configura en el editor de NVIO. Valida el recorrido con un carrito de prueba cuando corresponda.

## Compilar y revisar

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

Revisa el HTML y CSS, las imágenes, los enlaces y la versión de texto. Prueba perfiles ficticios con valores presentes, ausentes y vacíos. Antes del envío real, revisa también asunto, preencabezado y sustituciones que dependan del listener. Solicita un correo de prueba cuando el usuario lo pida.

Para guardar con el agente local, usa la misma fuente validada. En MCP los argumentos se llaman `clientId`, `name`, `mjml`, `txt_body` y `request_id`. Para revisión humana, muestra `preview_url` como imagen o enlace y ofrece `edit_url` para abrir la plantilla. Para evaluarla como agente, abre la imagen de `preview_url` y revisa la jerarquía, el contraste, la visibilidad del botón y las imágenes. La captura muestra el área visible del render original. Si queda cortada, usa el editor para revisar el cuerpo completo. Si `thumbnail_status` es `pending`, comunica que el alta quedó guardada y que la vista previa está pendiente.

```sh
bin/nvio-poc-agent -client aAaAa -tools register_template -template-file plantilla.json -request-id ID_DE_LA_OPERACION
```

El piloto admite la prueba acordada con el nombre «NVIO AI · prueba GrapesJS» y el ID de operación `pilot-grapesjs-registration` cuando el servidor la habilita. La operación crea una ficha de biblioteca y versiona el primer guardado como `50`. El asunto, el remitente y el preencabezado de entrega se configuran al preparar la campaña.

[Campos y restricciones del editor](https://github.com/nvio/nvio_ai/blob/main/GUIA_PLANTILLAS_GRAPESJS.md).
