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

El MCP admite condicionales `if`, bucles `for` sobre listas de datos y los filtros `default`, `escape`, `lower` y `upper`. Un bucle como `{% for item in additional_data.items %}…{% endfor %}` requiere que el envío aporte una lista `items`. Para probarlo, pasa esa lista de ejemplo en `additional_data` de `preview_template`. También puedes pasar `delivery` y `campaign_id` de ejemplo. La vista usa los campos solicitados del perfil de muestra y de la cuenta autorizada, y valores de prueba para `system` y el carrito. En texto interpolado dentro de HTML termina cada expresión con `| escape`, con la excepción del marcador de bloque de carrito.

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

La ruta de baja directa aplica la baja general del perfil en la cuenta. Las rutas de confirmación y baja directa cambian datos del perfil. Comprueba su estructura con datos ficticios sin abrir las URLs.

El MCP admite estas variables en `href` con un dominio HTTPS fijo. El resto de los atributos, como `src`, usan URLs fijas. Para el checkout, usa `{{ abandoned_cart_url }}` como valor completo de `href`. En la vista previa, los enlaces están desactivados y el destino renderizado se puede inspeccionar en el título del enlace.

### Carrito abandonado

- `{{ abandoned_cart }}` inserta el bloque HTML de productos, con título, precio e imagen cuando está disponible.
- `{{ abandoned_cart_url }}` devuelve la URL de recuperación del checkout. Úsala como destino del botón de recuperación; el bloque de productos carece de ese botón.

El listener detecta cada marcador por separado en el cuerpo HTML. Conserva las expresiones exactas, sin filtros. Un marcador usado solo en texto plano no activa la carga de datos. En el diseño usa `<mj-text>{{ abandoned_cart }}</mj-text>` para los productos y `<mj-button href="{{ abandoned_cart_url }}">Recuperar carrito</mj-button>` para el botón. `preview_template` muestra productos y enlace ficticios e indica `cart_source: example`. Valida el recorrido de envío con un carrito de prueba cuando el usuario lo solicite.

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
