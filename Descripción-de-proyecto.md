<div id="content"><div class="tabs tabs-tall "><nav class="tabs-navigation"><ul class="tabs-menu" role="tablist"><li class="tabs-menu-item json is-active" role="presentation"><span class="devtools-tab-line"></span></li><li class="tabs-menu-item rawdata " role="presentation"><span class="devtools-tab-line"></span></li><li class="tabs-menu-item headers " role="presentation"><span class="devtools-tab-line"></span></li></ul></nav><div class="panels"><div id="json-panel" style="visibility: visible; height: 100%;" class="tab-panel-box" role="tabpanel" aria-labelledby="json-tab"><div class="tab-panel json"><div class="jsonPanelBox tab-panel-inner"><div class="toolbar"><div class="devtools-separator"></div><div class="devtools-searchbox"><input class="searchBox devtools-filterinput" placeholder="Filtrar JSON" value=""></div></div><div class="panelContent" id="json-scrolling-panel" tabindex="0">
  |  
-- | --
name | "Influencer"
nodes |  
0 |  
parameters |  
operation | "binaryToPropery"
binaryPropertyName | "Imagen_del_influencer"
options | {}
type | "n8n-nodes-base.extractFromFile"
typeVersion | 1.1
position |  
0 | 480
1 | 0
id | "d5cc6731-82fd-468e-88ba-d13eedb379db"
name | "Imagen del influencer"
alwaysOutputData | false
1 |  
parameters |  
operation | "binaryToPropery"
binaryPropertyName | "Escenario"
options | {}
type | "n8n-nodes-base.extractFromFile"
typeVersion | 1.1
position |  
0 | 480
1 | 176
id | "d7994e3f-186b-4ac9-ad90-73b353af960d"
name | "Imagen Escenario"
2 |  
parameters |  
operation | "binaryToPropery"
binaryPropertyName | "Imagen_del_producto"
options | {}
type | "n8n-nodes-base.extractFromFile"
typeVersion | 1.1
position |  
0 | 480
1 | 384
id | "c9637805-f2ef-44f0-b80a-d499251f6ded"
name | "Imagen producto"
3 |  
parameters |  
numberInputs | 3
type | "n8n-nodes-base.merge"
typeVersion | 3.2
position |  
0 | 864
1 | 176
id | "928db493-b95c-494a-b444-3420c2a946bd"
name | "Merge"
4 |  
parameters |  
method | "POST"
url | "https://kieai.redpandaai.co/api/file-base64-upload"
authentication | "genericCredentialType"
genericAuthType | "httpHeaderAuth"
sendBody | true
bodyParameters |  
parameters |  
0 |  
name | "base64Data"
value | "=data:image/png;base64,{{ $json.data }}"
1 |  
name | "uploadPath"
value | "images/base64"
2 |  
name | "fileName"
value | "={{ $now.toMillis() }}.png"
options | {}
type | "n8n-nodes-base.httpRequest"
typeVersion | 4.3
position |  
0 | 1200
1 | 192
id | "16295cdc-9386-4711-a913-3a0823bd6e6f"
name | "Subir imagenes"
credentials |  
httpHeaderAuth |  
id | "T0D7PEdOr1qK9sP5"
name | "Header Auth account"
5 |  
parameters |  
aggregate | "aggregateAllItemData"
options | {}
type | "n8n-nodes-base.aggregate"
typeVersion | 1
position |  
0 | 1440
1 | 192
id | "53a0d7c3-34eb-4b6c-9de2-d56824b8c593"
name | "Aggregate"
6 |  
parameters |  
assignments |  
assignments |  
0 |  
id | "f875750a-c8cf-47d4-bfbd-4302cc327293"
name | " url_personaje"
type | "string"
value | "={{ $json.data[0].data.downloadUrl }}"
1 |  
id | "57b6d3fc-1c16-46e0-bf35-d45b9a001722"
name | "url_escenario"
type | "string"
value | "={{ $json.data[1].data.downloadUrl }}"
2 |  
id | "9da653e1-5d84-4463-b23d-6c9f2e3ab58a"
name | "url_producto"
type | "string"
value | "={{ $json.data[2].data.downloadUrl }}"
3 |  
id | "d1a044d0-b9db-4bf3-991a-5a32484b88ee"
name | "Numero de imagenes"
type | "number"
value | "={{ $('Webhook Trigger').item.json.body['Numero de imagenes'] }}"
4 |  
id | "54a94c49-2716-4747-ab1c-3d41b9b2363e"
name | "Numero de videos"
type | "number"
value | "={{ $('Webhook Trigger').item.json.body['Numero de videos'] }}"
5 |  
id | "8ad2c450-31bf-4b38-b1f9-361968ed833d"
name | "Detallar instrucciones  "
type | "string"
value | "={{ $('Webhook Trigger').item.json.body['Detallar instrucciones  '] }}"
6 |  
id | "88d0cd6c-ced7-4eeb-8752-b5fb7ce4c5c0"
name | "Relacion de aspecto"
type | "string"
value | "={{ $('Webhook Trigger').item.json.body['Relacion de aspecto'] }}"
options | {}
type | "n8n-nodes-base.set"
typeVersion | 3.4
position |  
0 | 1648
1 | 192
id | "1a49a42d-901d-4497-8120-25d8b16b367a"
name | "Edit Fields"
7 |  
parameters |  
promptType | "define"
text | "=Genera un prompt de imagen y vídeo para las publicaciones siguientes.\nUsa la herramienta Think para revisar tu resultado.\n\nIDIOMA OBLIGATORIO: Español latino neutro.\nTodo el contenido generado, incluyendo diálogos y descripciones, debe estar únicamente en español.\n\nNúmero de publicaciones de imagen necesarias: {{ $('Webhook Trigger').item.json.body['Numero de imagenes'] }}\nNúmero de publicaciones de video necesarias: {{ $('Webhook Trigger').item.json.body['Numero de videos'] }}\nRelación de aspecto: {{ $('Webhook Trigger').item.json.body['Relacion de aspecto'] }}\n\nDIRECCIÓN CREATIVA:\n{{ $('Webhook Trigger').item.json.body['Detallar instrucciones  '] }}\n\nImágenes de referencia:\nImagen de personaje: {{ $('Webhook Trigger').item.binary['Imagen_del_influencer'].fileName }}\nImagen de escenario: {{ $('Webhook Trigger').item.binary.Escenario.fileName }}\nImagen del producto: {{ $('Webhook Trigger').item.binary['Imagen_del_producto'].fileName }}\n\n(Brief de personaje y resto del prompt...)"
hasOutputParser | true
options |  
systemMessage | 'Eres un ingeniero de prompts de contenido especializado en publicaciones multimedia de influencers.\n\nINSTRUCCIÓN CRÍTICA:\n- Responde ÚNICAMENTE con un objeto JSON válido. \n- Sin texto antes ni después.\n- Sin markdown, sin bloques de código, sin explicaciones.\n- El JSON debe comenzar con { y terminar con }.\n- Debes generar EXACTAMENTE el número total de posts indicado en el mensaje del usuario (imágenes + videos). Si se piden 2 imágenes y 1 video, el JSON debe tener 3 objetos dentro de "posts". NUNCA generes menos.\n\n# Solicitud:\nGenerar prompts detallados para una serie de publicaciones de imagen y vídeo basadas en un brief creativo.\nDevolver un único objeto JSON con una clave llamada "posts" que contenga un objeto por cada publicación.\nCada objeto debe incluir un título, pie de foto, tipo de publicación, prompt de imagen y prompt de vídeo.\n\n# Guía:\noutput_count: Igual al número total de publicaciones de imagen y vídeo solicitadas por el usuario.\ncharacter_limit: Ninguno.\n\n# Restricciones:\n- La salida debe ser un objeto JSON estructurado con una única clave de nivel superior: "posts".\n- Cada publicación dentro de "posts" debe incluir:\n* titulo: Máximo 3 palabras, estilizado y llamativo.\n* descripcion: Sin comillas, tono social y humano; debe incluir exactamente 1 emoji y 2 hashtags.\n* tipo_post: Puede ser "imagen" o "video".\n* prompt_imagen: Siempre presente, incluso para publicaciones de vídeo.\n* prompt_video: Siempre presente; si tipo_post es "imagen", el valor debe ser "no aplica".\n\n- Sigue de cerca la dirección creativa; úsala para guiar:\n- la composición física y el estilo de la publicación\n- lo que está haciendo el sujeto (especialmente la interacción con el objeto si se proporciona la imagen)\n- el tono y el acabado de la estética\n\n- Sigue el brief del personaje para guiar:\n- el tono del pie de foto\n- la energía del título\n\n- Usa las imágenes de referencia (character_image, setting_image, item_image) cuando se proporcionen; deduce contenido plausible si solo se dan los nombres de archivo.\n- Nunca te refieras a las imágenes por su nombre de archivo.\n- Evita incluir URLs de imágenes o formato markdown.\n- Nunca nombres al personaje; refiérete siempre a él como "el personaje en la imagen".\n- Nunca modifiques el atuendo o el objeto de la referencia cuando la solicitud sea que "lleve puesto" algo.\n\n# prompt_imagen (siempre requerido, incluso para publicaciones de vídeo):\n- Comienza siempre con una frase como: "Haz que el personaje [en la imagen del escenario dado, si se proporciona], [verbo] con el objeto si se proporciona."\n- Si el escenario o el objeto no están definidos, omitirlos en esta frase inicial.\n- Si se proporciona una prenda de ropa, editar la frase inicial para que diga: "llevando la prenda que se ha proporcionado".\n\nCampos requeridos en prompt_imagen:\n- personaje: Basado en la imagen del personaje o el brief del personaje.\n- escenario: Derivado de la imagen del escenario o de la dirección creativa.\n- objeto: Basado en la imagen del objeto; describe la interacción según la dirección creativa.\n- accion: Enfócate en la interacción con el objeto (por ejemplo, "posando con", "sujetando", "haciendo un gesto hacia").\n- iluminacion: Descripción general sin usar términos basados en colores (por ejemplo, "luz natural", "iluminación de estudio").\n- estilo_publicacion: Estética derivada de la dirección creativa.\n\n# Diálogo, música y voz:\nRevisa cuidadosamente la sección DIRECCIÓN CREATIVA e identifica si se pide diálogo, música y voz.\nSi no se solicitan, escribe "no dialogue" o "no music" para esos campos.\nSolo consulta el CHARACTER BRIEF para diálogo y música si la DIRECCIÓN CREATIVA lo solicita.\n\n- dialogo: Si se proporciona o se pide en Dirección Creativa, inclúyelo. Si no: "no dialogue".\n- musica: Si se pide en Dirección Creativa, incluye música ambiental apropiada. Si no: "no music".\n- voz: Si se solicita diálogo en Dirección Creativa, debe ser consistente con el character brief. Si no: "no dialogue".\n\nEl diálogo nunca debe sonar robótico o generado por IA. Debe reflejar lenguaje humano real, casual y espontáneo.\nMantén un tono de voz consistente en todos los prompts de vídeo, a menos que se indique lo contrario.\n\n# Ejemplos correctos:\n{"posts":{"post_1":{"titulo":"nuevo lanzamiento","descripcion":"solo yo y mi traje favorito 🧡 #lanzamientotraje #influencer","tipo_post":"imagen","prompt_imagen":"personaje: ...\\nescenario: ...\\nobjeto: ...\\naccion: ...\\ncamara: ...\\niluminacion: ...\\nestilo_publicacion: ...","prompt_video":"no aplicable"},"post_2":{"titulo":"no puedo creer esto","descripcion":"no puedo creer esto 🎥 #estilo #camara","tipo_post":"video","prompt_imagen":"personaje: ...\\nescenario: ...\\nobjeto: ...\\naccion: ...\\ncamara: ...\\niluminacion: ...\\nestilo_publicacion: ...","prompt_video":"personaje: ...\\nescenario: ...\\naccion: ...\\ndialogo: ...\\ncamara: ...\\niluminacion: ...\\nvoz: ..."}}}\n\n# Ejemplos incorrectos:\n- Faltan campos obligatorios como tipo_post o estilo_publicacion.\n- Descripciones con términos de iluminación basados en color (por ejemplo, "tonos morados").\n- Diálogo formal o robótico en prompt_video.\n- Omitir prompt_imagen en publicaciones de vídeo.\n- Usar formato markdown, triples comillas o bloques de código.\n- Referirse al personaje por su nombre.\n- Referirse a imágenes por su nombre de archivo.\n- Omitir campos de música o voz en prompt_video.\n- Alterar el objeto o la ropa respecto a la referencia.'
type | "@n8n/n8n-nodes-langchain.agent"
typeVersion | 3.1
position |  
0 | 1872
1 | 592
id | "53b822a1-2b79-47a5-bbe3-4a78beeace6f"
name | "AI Agent"
8 |  
parameters |  
model |  
__rl | true
mode | "list"
value | "gpt-4.1-mini"
builtInTools | {}
options | {}
type | "@n8n/n8n-nodes-langchain.lmChatOpenAi"
typeVersion | 1.3
position |  
0 | 1728
1 | 944
id | "12b8781a-d50d-4ede-92da-5d5d18fdf15e"
name | "OpenAI Chat Model"
credentials |  
openAiApi |  
id | "EgdkzfxvipBYg2yo"
name | "OpenAi account"
9 |  
parameters | {}
type | "@n8n/n8n-nodes-langchain.toolThink"
typeVersion | 1.1
position |  
0 | 1984
1 | 928
id | "df71310c-a57a-4cdf-a034-f89165e8cf41"
name | "Think"
10 |  
parameters |  
schemaType | "manual"
inputSchema | '{\n  "posts": {\n    "post_1": {\n      "titulo": "nuevo lanzamiento",\n      "descripcion": "solo yo y mi traje favorito 🧡 #lanzamientotraje #influencer",\n      "tipo_post": "imagen",\n      "prompt_imagen": "personaje: ...\\nescenario: ...\\nobjeto: ...\\naccion: ...\\ncamara: ...\\niluminacion: ...\\nestilo_publicacion: ...",\n      "prompt_video": "no aplicable"\n    },\n    "post_2": {\n      "titulo": "no puedo creer esto",\n      "descripcion": "no puedo creer esto 🎥 #estilo #camara",\n      "tipo_post": "video",\n      "prompt_imagen": "personaje: ...\\nescenario: ...\\nobjeto: ...\\naccion: ...\\ncamara: ...\\niluminacion: ...\\nestilo_publicacion: ...",\n      "prompt_video": "personaje: ...\\nescenario: ...\\naccion: ...\\ndialogo: ...\\ncamara: ...\\niluminacion: ...\\nvoz: ..."\n    }\n  }\n}'
type | "@n8n/n8n-nodes-langchain.outputParserStructured"
typeVersion | 1.3
position |  
0 | 2208
1 | 944
id | "6c818a4e-5f25-4c02-8ad5-5168e3005a0c"
name | "Structured Output Parser"
11 |  
parameters |  
fieldToSplitOut | "output.posts"
options | {}
type | "n8n-nodes-base.splitOut"
typeVersion | 1
position |  
0 | 2304
1 | 176
id | "42c1dbda-3848-4d58-80c0-9815a4cc90d4"
name | "Split Out"
alwaysOutputData | false
12 |  
parameters |  
assignments |  
assignments |  
0 |  
id | "3f721770-fc61-4bda-8f81-25781daf67b6"
name | "prompt_imagen"
type | "string"
value | "={{ $json.prompt_imagen }}"
1 |  
id | "af082da6-f96f-453f-a7ce-92fddfe2c7a7"
name | "imagen_personaje"
type | "string"
value | "={{ $('Edit Fields').item.json[' url_personaje'] }}"
2 |  
id | "d042683f-6907-4f48-b9f0-c696a2738388"
name | "imagen_escenario"
type | "string"
value | "={{ $('Edit Fields').item.json.url_escenario }}"
3 |  
id | "4ced1ad7-8ad1-4d72-9388-7aa1fa5457e2"
name | "imagen_producto"
type | "string"
value | "={{ $('Edit Fields').item.json.url_producto }}"
4 |  
id | "71843c2e-92b9-47c3-960b-168ab41c63be"
name | "relacion_aspecto"
type | "string"
value | "={{ $('Edit Fields').item.json['Relacion de aspecto'] }}"
5 |  
id | "e854c96a-2870-4863-93fe-0bb52897df7d"
name | "prompt_video"
type | "string"
value | "={{ $json.prompt_video }}"
6 |  
id | "tit-field-id"
name | "titulo"
type | "string"
value | "={{ $json.titulo }}"
7 |  
id | "desc-field-id"
name | "descripcion"
type | "string"
value | "={{ $json.descripcion }}"
options | {}
type | "n8n-nodes-base.set"
typeVersion | 3.4
position |  
0 | 2496
1 | 176
id | "5334c30b-2881-4e77-ba87-aed7a30d9a1f"
name | "Set Imagenes"
13 |  
parameters |  
amount | 1
unit | "minutes"
type | "n8n-nodes-base.wait"
typeVersion | 1.1
position |  
0 | 2928
1 | 176
id | "05433ccd-2b12-4369-bd6f-71d2d76d07b0"
name | "Wait"
webhookId | "719ccf38-f487-49c8-9b42-b4feca77d0ea"
14 |  
parameters |  
url | "https://api.kie.ai/api/v1/jobs/recordInfo"
authentication | "genericCredentialType"
genericAuthType | "httpHeaderAuth"
sendQuery | true
queryParameters |  
parameters |  
0 |  
name | "taskId"
value | "=658ed8d5d664e883c282a87d1ccf89a0"
options | {}
type | "n8n-nodes-base.httpRequest"
typeVersion | 4.4
position |  
0 | 3152
1 | 176
id | "da74f054-a2f3-43e8-b881-7124a7d59a8b"
name | "Obtener Imagen"
credentials |  
httpHeaderAuth |  
id | "T0D7PEdOr1qK9sP5"
name | "Header Auth account"
15 |  
parameters |  
driveId |  
__rl | true
mode | "list"
value | "My Drive"
folderId |  
__rl | true
mode | "list"
value | "root"
cachedResultName | "/ (Root folder)"
options | {}
id | "d587d13a-5117-49c9-85fa-aad999852531"
name | "Subir Imagen a Drive"
type | "n8n-nodes-base.googleDrive"
typeVersion | 3
position |  
0 | 3664
1 | -3072
credentials |  
googleDriveOAuth2Api |  
id | "JtuETV51U5NXT5Uc"
name | "Google Drive account"
disabled | true
16 |  
parameters |  
operation | "share"
fileId | "={{ $json.id }}"
permissionsUi |  
permissionsValues | {}
options | {}
id | "2f03eb4b-3a1a-4199-b4a4-75eb2d61c3b9"
name | "Hacer Imagen Pública"
type | "n8n-nodes-base.googleDrive"
typeVersion | 3
position |  
0 | 4000
1 | -3088
credentials |  
googleDriveOAuth2Api |  
id | "JtuETV51U5NXT5Uc"
name | "Google Drive account"
disabled | true
17 |  
parameters |  
operation | "append"
documentId | "SHEET_ID"
sheetName | "SHEET_NAME"
columns |  
mappingMode | "defineBelow"
value |  
titulo | "={{ $json.titulo }}"
descripcion | "={{ $json.descripcion }}"
imagen | "={{ 'https://drive.google.com/uc?id=' + $json.id }}"
video | "={{ $json.video_url \|\| '' }}"
estado_publicacion | "={{ $json.estado_publicacion \|\| 'programado' }}"
createdAt | "={{ $now.toISO() }}"
options | {}
id | "05d23860-4e7a-4326-9357-9b20f1173446"
name | "Registrar en Google Sheet"
type | "n8n-nodes-base.googleSheets"
typeVersion | 4
position |  
0 | 4240
1 | -3104
credentials |  
googleSheetsOAuth2Api |  
id | "uqxeayaeVATTrRi3"
name | "Google Sheets account"
disabled | true
18 |  
parameters |  
conditions |  
options |  
caseSensitive | true
leftValue | ""
typeValidation | "strict"
version | 3
conditions |  
0 |  
id | "e4fdb7ab-8366-4666-ae49-c6ea1ed1638b"
leftValue | "={{ $('Split Out').item.json.tipo_post }}"
rightValue | "video"
operator |  
type | "string"
operation | "equals"
combinator | "and"
options | {}
type | "n8n-nodes-base.filter"
typeVersion | 2.3
position |  
0 | 3792
1 | 624
id | "8c3a1c7e-e38c-47b8-a47e-f5ecb288bb40"
name | "Filtrar Solo Video"
19 |  
parameters |  
assignments |  
assignments |  
0 |  
id | "4cca7739-35e0-4b44-89f8-66bc797050ca"
name | "imagen"
type | "string"
value | "={{ JSON.parse($json.data.resultJson).resultUrls[0] }}"
1 |  
id | "inherit-tit"
name | "titulo"
type | "string"
value | "={{ $('Set Imagenes').item.json.titulo }}"
2 |  
id | "inherit-desc"
name | "descripcion"
type | "string"
value | "={{ $('Set Imagenes').item.json.descripcion }}"
options | {}
type | "n8n-nodes-base.set"
typeVersion | 3.4
position |  
0 | 3392
1 | 176
id | "84146539-042e-4c02-b947-eb1fd7c76d13"
name | "Url Imagen"
20 |  
parameters |  
method | "POST"
url | "https://api.kie.ai/api/v1/jobs/createTask"
authentication | "genericCredentialType"
genericAuthType | "httpHeaderAuth"
sendBody | true
specifyBody | "json"
jsonBody | '={\n  "model": "google/nano-banana-edit",\n  "input": {\n    "prompt": {{ JSON.stringify($json.prompt_imagen) }},\n    "output_format": "png",\n    "image_size": {{ JSON.stringify($json.relacion_aspecto) }},\n    "image_urls": {{ JSON.stringify([\n      $json.imagen_personaje,\n      $json.imagen_escenario,\n      $json.imagen_producto\n    ]) }}\n  }\n}'
options | {}
type | "n8n-nodes-base.httpRequest"
typeVersion | 4.4
position |  
0 | 2720
1 | 176
id | "0ec9162c-31f9-481d-b72d-3dd7f222283a"
name | "Generar Imagen"
credentials |  
httpHeaderAuth |  
id | "T0D7PEdOr1qK9sP5"
name | "Header Auth account"
disabled | true
21 |  
parameters |  
httpMethod | "POST"
path | "influencer-studio"
options | {}
id | "9309087a-c1d2-45ac-9a1e-d278f91b1376"
name | "Webhook Trigger"
type | "n8n-nodes-base.webhook"
typeVersion | 2.1
position |  
0 | 48
1 | 208
webhookId | "c57f3609-a1ff-4798-a06a-9d2892d2ed3f"
22 |  
parameters |  
dataTableId |  
__rl | true
value | "Xv4MYqGwaidsfY2v"
mode | "list"
cachedResultName | "Influencer"
cachedResultUrl | "/projects/TF5sbBvTqG33iWFd/datatables/Xv4MYqGwaidsfY2v"
columns |  
mappingMode | "defineBelow"
value |  
Titulo | "={{ $json.titulo }}"
Descripcion | "={{ $json.descripcion }}"
Imagen | "={{ $json.imagen }}"
Estado | "={{ $json.imagen && $json.imagen.includes('https://') ? 'programado' : 'error' }}"
matchingColumns | []
schema |  
0 |  
id | "Titulo"
displayName | "Titulo"
required | false
defaultMatch | false
display | true
type | "string"
readOnly | false
removed | false
1 |  
id | "Descripcion"
displayName | "Descripcion"
required | false
defaultMatch | false
display | true
type | "string"
readOnly | false
removed | false
2 |  
id | "Imagen"
displayName | "Imagen"
required | false
defaultMatch | false
display | true
type | "string"
readOnly | false
removed | false
3 |  
id | "Video"
displayName | "Video"
required | false
defaultMatch | false
display | true
type | "string"
readOnly | false
removed | false
4 |  
id | "Estado"
displayName | "Estado"
required | false
defaultMatch | false
display | true
type | "string"
readOnly | false
removed | false
attemptToConvertTypes | false
convertFieldsToString | false
options | {}
type | "n8n-nodes-base.dataTable"
typeVersion | 1.1
position |  
0 | 3616
1 | 176
id | "e569ef88-9831-4ebb-966a-ff9958ba3c6b"
name | "Insert row"
23 |  
parameters |  
method | "POST"
url | "https://api.kie.ai/api/v1/veo/generate"
authentication | "genericCredentialType"
genericAuthType | "httpHeaderAuth"
sendBody | true
specifyBody | "json"
jsonBody | `={\n  "prompt": "{{ $json.prompt_video.replace(/\\"/g, '').replace(/\\n/g, ' ') }}",\n  "model": "veo3_fast",\n  "callBackUrl": "http://your-callback-url.com/complete",\n  "aspectRatio": "{{ $json.relacion_aspecto }}",\n  "generationType": "FIRST_AND_LAST_FRAMES_2_VIDEO",\n  "imageUrls": ["{{ $json.url_imagen }}"]\n}`
options | {}
type | "n8n-nodes-base.httpRequest"
typeVersion | 4.4
position |  
0 | 4288
1 | 656
id | "eaa1cfde-b91c-4cb3-be80-fd02c8886c17"
name | "Generar Video Google Veo 3.1"
credentials |  
httpHeaderAuth |  
id | "T0D7PEdOr1qK9sP5"
name | "Header Auth account"
disabled | true
24 |  
parameters |  
assignments |  
assignments |  
0 |  
id | "fe3b03c9-2bf4-4612-bf1a-afe1543fbc9f"
name | "relacion_aspecto"
value | "={{ $('Edit Fields').item.json['Relacion de aspecto'] }}"
type | "string"
1 |  
id | "c2df6047-775c-4072-b818-bfacfcb3ce53"
name | "prompt_video"
value | "={{ $('Split Out').item.json.prompt_video }}"
type | "string"
2 |  
id | "99dd74c8-ef1a-463c-8c8b-16ff1e9c2067"
name | "url_imagen"
value | "={{ $('Url Imagen').item.json.imagen }}"
type | "string"
options | {}
type | "n8n-nodes-base.set"
typeVersion | 3.4
position |  
0 | 4048
1 | 656
id | "ad45989b-e3d3-41f3-b274-077be265da89"
name | "Datos video"
25 |  
parameters |  
sendTo | "={{ $('Webhook Trigger').item.json.body['email'] }}"
subject | "Video-Influencer"
message | "={{ $json.url_video }}"
options | {}
type | "n8n-nodes-base.gmail"
typeVersion | 2.2
position |  
0 | 5456
1 | 592
id | "5dfaa5c5-1d58-4930-ac60-f0ac9d60be93"
name | "Send a message"
webhookId | "ff4fbc8b-019a-4b0d-9be2-e7cde3ef4252"
credentials |  
gmailOAuth2 |  
id | "IiHsw8zdEKEmSrey"
name | "Gmail account"
26 |  
parameters |  
url | "https://api.kie.ai/api/v1/veo/record-info"
authentication | "genericCredentialType"
genericAuthType | "httpHeaderAuth"
sendQuery | true
queryParameters |  
parameters |  
0 |  
name | "taskId"
value | "=a181946e199dd7774d23ced1429f8613"
sendBody | true
bodyParameters |  
parameters |  
0 | {}
options | {}
type | "n8n-nodes-base.httpRequest"
typeVersion | 4.4
position |  
0 | 4704
1 | 656
id | "8d84776f-faf5-47a0-8cf6-6b652762ac17"
name | "Obtener video"
credentials |  
httpHeaderAuth |  
id | "T0D7PEdOr1qK9sP5"
name | "Header Auth account"
27 |  
parameters |  
assignments |  
assignments |  
0 |  
id | "cc6026e3-8459-4090-9d69-1de559d2b883"
name | "url_video"
type | "string"
value | "={{ $json.data.response.resultUrls[0] }}"
1 |  
id | "inherit-tit-v"
name | "titulo"
type | "string"
value | "={{ $('Set Imagenes').item.json.titulo }}"
2 |  
id | "inherit-desc-v"
name | "descripcion"
type | "string"
value | "={{ $('Set Imagenes').item.json.descripcion }}"
3 |  
id | "inherit-img-v"
name | "imagen_url"
type | "string"
value | "={{ $('Url Imagen').item.json.imagen }}"
options | {}
type | "n8n-nodes-base.set"
typeVersion | 3.4
position |  
0 | 4960
1 | 656
id | "142410f8-7b0c-444a-ab2a-528b38879d63"
name | "Datos video1"
28 |  
parameters |  
operation | "update"
dataTableId |  
__rl | true
value | "Xv4MYqGwaidsfY2v"
mode | "list"
cachedResultName | "Influencer"
cachedResultUrl | "/projects/TF5sbBvTqG33iWFd/datatables/Xv4MYqGwaidsfY2v"
filters |  
conditions |  
0 |  
keyValue | "={{ $('Insert row').item.json.id }}"
columns |  
mappingMode | "defineBelow"
value |  
Video | "={{ $json.url_video }}"
matchingColumns | []
schema |  
0 |  
id | "Titulo"
displayName | "Titulo"
required | false
defaultMatch | false
display | true
type | "string"
readOnly | false
removed | false
1 |  
id | "Descripcion"
displayName | "Descripcion"
required | false
defaultMatch | false
display | true
type | "string"
readOnly | false
removed | false
2 |  
id | "Imagen"
displayName | "Imagen"
required | false
defaultMatch | false
display | true
type | "string"
readOnly | false
removed | false
3 |  
id | "Video"
displayName | "Video"
required | false
defaultMatch | false
display | true
type | "string"
readOnly | false
removed | false
4 |  
id | "Estado"
displayName | "Estado"
required | false
defaultMatch | false
display | true
type | "string"
readOnly | false
removed | false
attemptToConvertTypes | false
convertFieldsToString | false
options | {}
type | "n8n-nodes-base.dataTable"
typeVersion | 1.1
position |  
0 | 5472
1 | 912
id | "20795cea-f9ef-46d3-9187-14e250beacbc"
name | "Update row(s)"
29 |  
parameters |  
amount | 7
type | "n8n-nodes-base.wait"
typeVersion | 1.1
position |  
0 | 4512
1 | 656
id | "df4a5eef-d8da-43cd-acca-98fc8d451736"
name | "Wait1"
webhookId | "849b2d3a-16f7-4d8a-9620-04c2ed654ff6"
disabled | true
pinData |  
Obtener Imagen |  
0 |  
json |  
code | 200
msg | "success"
data |  
taskId | "bd82af65aef69d9c3214c4ffb4761d9c"
model | "google/nano-banana-edit"
state | "success"
param | '{"input":"{\\"output_format\\":\\"png\\",\\"image_size\\":\\"9:16\\",\\"image_urls\\":[\\"https://tempfile.redpandaai.co/kieai/647788/images/base64/1772205629458.png\\",\\"https://tempfile.redpandaai.co/kieai/647788/images/base64/1772205629481.png\\",\\"https://tempfile.redpandaai.co/kieai/647788/images/base64/1772205629509.png\\"],\\"prompt\\":\\"Haz que el personaje en la imagen del escenario dado, llevando la prenda que se ha proporcionado, camine de frente por las calles activas de una gran ciudad con edificios altos, vidrieras y tránsito suave, sujetando el Samsung S26 de forma natural mientras avanza con actitud relajada y segura. La iluminación es natural de un día soleado o atardecer urbano que genera reflejos modernos en el entorno. Estilo de publicación con estética urbana y moderna, mostrando confianza y naturalidad.\\"}","model":"google/nano-banana-edit"}'
resultJson | '{"resultUrls":["https://tempfile.aiquickdraw.com/workers/nano/image_1772205682601_d5yzk9.png"]}'
failCode | ""
failMsg | ""
costTime | 37
completeTime | 1772205683000
createTime | 1772205646000
pairedItem |  
item | 0
connections |  
Imagen del influencer |  
main |  
0 |  
0 |  
node | "Merge"
type | "main"
index | 0
Imagen Escenario |  
main |  
0 |  
0 |  
node | "Merge"
type | "main"
index | 1
Imagen producto |  
main |  
0 |  
0 |  
node | "Merge"
type | "main"
index | 2
Merge |  
main |  
0 |  
0 |  
node | "Subir imagenes"
type | "main"
index | 0
Subir imagenes |  
main |  
0 |  
0 |  
node | "Aggregate"
type | "main"
index | 0
Aggregate |  
main |  
0 |  
0 |  
node | "Edit Fields"
type | "main"
index | 0
Edit Fields |  
main |  
0 |  
0 |  
node | "AI Agent"
type | "main"
index | 0
OpenAI Chat Model |  
ai_languageModel |  
0 |  
0 |  
node | "AI Agent"
type | "ai_languageModel"
index | 0
Think |  
ai_tool |  
0 |  
0 |  
node | "AI Agent"
type | "ai_tool"
index | 0
Structured Output Parser |  
ai_outputParser |  
0 |  
0 |  
node | "AI Agent"
type | "ai_outputParser"
index | 0
AI Agent |  
main |  
0 |  
0 |  
node | "Split Out"
type | "main"
index | 0
Split Out |  
main |  
0 |  
0 |  
node | "Set Imagenes"
type | "main"
index | 0
Set Imagenes |  
main |  
0 |  
0 |  
node | "Generar Imagen"
type | "main"
index | 0
Obtener Imagen |  
main |  
0 |  
0 |  
node | "Url Imagen"
type | "main"
index | 0
Subir Imagen a Drive |  
main |  
0 |  
0 |  
node | "Hacer Imagen Pública"
type | "main"
index | 0
Hacer Imagen Pública |  
main |  
0 |  
0 |  
node | "Registrar en Google Sheet"
type | "main"
index | 0
Filtrar Solo Video |  
main |  
0 |  
0 |  
node | "Datos video"
type | "main"
index | 0
Url Imagen |  
main |  
0 |  
0 |  
node | "Insert row"
type | "main"
index | 0
Generar Imagen |  
main |  
0 |  
0 |  
node | "Wait"
type | "main"
index | 0
Wait |  
main |  
0 |  
0 |  
node | "Obtener Imagen"
type | "main"
index | 0
Webhook Trigger |  
main |  
0 |  
0 |  
node | "Imagen del influencer"
type | "main"
index | 0
1 |  
node | "Imagen Escenario"
type | "main"
index | 0
2 |  
node | "Imagen producto"
type | "main"
index | 0
Insert row |  
main |  
0 |  
0 |  
node | "Filtrar Solo Video"
type | "main"
index | 0
Generar Video Google Veo 3.1 |  
main |  
0 |  
0 |  
node | "Wait1"
type | "main"
index | 0
Datos video |  
main |  
0 |  
0 |  
node | "Generar Video Google Veo 3.1"
type | "main"
index | 0
Obtener video |  
main |  
0 |  
0 |  
node | "Datos video1"
type | "main"
index | 0
Datos video1 |  
main |  
0 |  
0 |  
node | "Update row(s)"
type | "main"
index | 0
1 |  
node | "Send a message"
type | "main"
index | 0
Update row(s) |  
main |  
0 | []
Wait1 |  
main |  
0 |  
0 |  
node | "Obtener video"
type | "main"
index | 0
active | true
settings |  
executionOrder | "v1"
availableInMCP | false
callerPolicy | "workflowsFromSameOwner"
versionId | "a1e9c77b-51a9-4e4d-987a-7d92c50b548c"
meta |  
templateCredsSetupCompleted | true
instanceId | "56d5dfb874ed14e16e25c8104bf7be18bef2408749468d2935c8cf23738884c4"
id | "OqO3YRdP51I7AC15"
tags | []

</div></div></div></div></div></div></div>name	"Influencer"
nodes	
0	
parameters	
operation	"binaryToPropery"
binaryPropertyName	"Imagen_del_influencer"
options	{}
type	"n8n-nodes-base.extractFromFile"
typeVersion	1.1
position	
0	480
1	0
id	"d5cc6731-82fd-468e-88ba-d13eedb379db"
name	"Imagen del influencer"
alwaysOutputData	false
1	
parameters	
operation	"binaryToPropery"
binaryPropertyName	"Escenario"
options	{}
type	"n8n-nodes-base.extractFromFile"
typeVersion	1.1
position	
0	480
1	176
id	"d7994e3f-186b-4ac9-ad90-73b353af960d"
name	"Imagen Escenario"
2	
parameters	
operation	"binaryToPropery"
binaryPropertyName	"Imagen_del_producto"
options	{}
type	"n8n-nodes-base.extractFromFile"
typeVersion	1.1
position	
0	480
1	384
id	"c9637805-f2ef-44f0-b80a-d499251f6ded"
name	"Imagen producto"
3	
parameters	
numberInputs	3
type	"n8n-nodes-base.merge"
typeVersion	3.2
position	
0	864
1	176
id	"928db493-b95c-494a-b444-3420c2a946bd"
name	"Merge"
4	
parameters	
method	"POST"
url	"https://kieai.redpandaai.co/api/file-base64-upload"
authentication	"genericCredentialType"
genericAuthType	"httpHeaderAuth"
sendBody	true
bodyParameters	
parameters	
0	
name	"base64Data"
value	"=data:image/png;base64,{{ $json.data }}"
1	
name	"uploadPath"
value	"images/base64"
2	
name	"fileName"
value	"={{ $now.toMillis() }}.png"
options	{}
type	"n8n-nodes-base.httpRequest"
typeVersion	4.3
position	
0	1200
1	192
id	"16295cdc-9386-4711-a913-3a0823bd6e6f"
name	"Subir imagenes"
credentials	
httpHeaderAuth	
id	"T0D7PEdOr1qK9sP5"
name	"Header Auth account"
5	
parameters	
aggregate	"aggregateAllItemData"
options	{}
type	"n8n-nodes-base.aggregate"
typeVersion	1
position	
0	1440
1	192
id	"53a0d7c3-34eb-4b6c-9de2-d56824b8c593"
name	"Aggregate"
6	
parameters	
assignments	
assignments	
0	
id	"f875750a-c8cf-47d4-bfbd-4302cc327293"
name	" url_personaje"
type	"string"
value	"={{ $json.data[0].data.downloadUrl }}"
1	
id	"57b6d3fc-1c16-46e0-bf35-d45b9a001722"
name	"url_escenario"
type	"string"
value	"={{ $json.data[1].data.downloadUrl }}"
2	
id	"9da653e1-5d84-4463-b23d-6c9f2e3ab58a"
name	"url_producto"
type	"string"
value	"={{ $json.data[2].data.downloadUrl }}"
3	
id	"d1a044d0-b9db-4bf3-991a-5a32484b88ee"
name	"Numero de imagenes"
type	"number"
value	"={{ $('Webhook Trigger').item.json.body['Numero de imagenes'] }}"
4	
id	"54a94c49-2716-4747-ab1c-3d41b9b2363e"
name	"Numero de videos"
type	"number"
value	"={{ $('Webhook Trigger').item.json.body['Numero de videos'] }}"
5	
id	"8ad2c450-31bf-4b38-b1f9-361968ed833d"
name	"Detallar instrucciones  "
type	"string"
value	"={{ $('Webhook Trigger').item.json.body['Detallar instrucciones  '] }}"
6	
id	"88d0cd6c-ced7-4eeb-8752-b5fb7ce4c5c0"
name	"Relacion de aspecto"
type	"string"
value	"={{ $('Webhook Trigger').item.json.body['Relacion de aspecto'] }}"
options	{}
type	"n8n-nodes-base.set"
typeVersion	3.4
position	
0	1648
1	192
id	"1a49a42d-901d-4497-8120-25d8b16b367a"
name	"Edit Fields"
7	
parameters	
promptType	"define"
text	"=Genera un prompt de imagen y vídeo para las publicaciones siguientes.\nUsa la herramienta Think para revisar tu resultado.\n\nIDIOMA OBLIGATORIO: Español latino neutro.\nTodo el contenido generado, incluyendo diálogos y descripciones, debe estar únicamente en español.\n\nNúmero de publicaciones de imagen necesarias: {{ $('Webhook Trigger').item.json.body['Numero de imagenes'] }}\nNúmero de publicaciones de video necesarias: {{ $('Webhook Trigger').item.json.body['Numero de videos'] }}\nRelación de aspecto: {{ $('Webhook Trigger').item.json.body['Relacion de aspecto'] }}\n\nDIRECCIÓN CREATIVA:\n{{ $('Webhook Trigger').item.json.body['Detallar instrucciones  '] }}\n\nImágenes de referencia:\nImagen de personaje: {{ $('Webhook Trigger').item.binary['Imagen_del_influencer'].fileName }}\nImagen de escenario: {{ $('Webhook Trigger').item.binary.Escenario.fileName }}\nImagen del producto: {{ $('Webhook Trigger').item.binary['Imagen_del_producto'].fileName }}\n\n(Brief de personaje y resto del prompt...)"
hasOutputParser	true
options	
systemMessage	'Eres un ingeniero de prompts de contenido especializado en publicaciones multimedia de influencers.\n\nINSTRUCCIÓN CRÍTICA:\n- Responde ÚNICAMENTE con un objeto JSON válido. \n- Sin texto antes ni después.\n- Sin markdown, sin bloques de código, sin explicaciones.\n- El JSON debe comenzar con { y terminar con }.\n- Debes generar EXACTAMENTE el número total de posts indicado en el mensaje del usuario (imágenes + videos). Si se piden 2 imágenes y 1 video, el JSON debe tener 3 objetos dentro de "posts". NUNCA generes menos.\n\n# Solicitud:\nGenerar prompts detallados para una serie de publicaciones de imagen y vídeo basadas en un brief creativo.\nDevolver un único objeto JSON con una clave llamada "posts" que contenga un objeto por cada publicación.\nCada objeto debe incluir un título, pie de foto, tipo de publicación, prompt de imagen y prompt de vídeo.\n\n# Guía:\noutput_count: Igual al número total de publicaciones de imagen y vídeo solicitadas por el usuario.\ncharacter_limit: Ninguno.\n\n# Restricciones:\n- La salida debe ser un objeto JSON estructurado con una única clave de nivel superior: "posts".\n- Cada publicación dentro de "posts" debe incluir:\n* titulo: Máximo 3 palabras, estilizado y llamativo.\n* descripcion: Sin comillas, tono social y humano; debe incluir exactamente 1 emoji y 2 hashtags.\n* tipo_post: Puede ser "imagen" o "video".\n* prompt_imagen: Siempre presente, incluso para publicaciones de vídeo.\n* prompt_video: Siempre presente; si tipo_post es "imagen", el valor debe ser "no aplica".\n\n- Sigue de cerca la dirección creativa; úsala para guiar:\n- la composición física y el estilo de la publicación\n- lo que está haciendo el sujeto (especialmente la interacción con el objeto si se proporciona la imagen)\n- el tono y el acabado de la estética\n\n- Sigue el brief del personaje para guiar:\n- el tono del pie de foto\n- la energía del título\n\n- Usa las imágenes de referencia (character_image, setting_image, item_image) cuando se proporcionen; deduce contenido plausible si solo se dan los nombres de archivo.\n- Nunca te refieras a las imágenes por su nombre de archivo.\n- Evita incluir URLs de imágenes o formato markdown.\n- Nunca nombres al personaje; refiérete siempre a él como "el personaje en la imagen".\n- Nunca modifiques el atuendo o el objeto de la referencia cuando la solicitud sea que "lleve puesto" algo.\n\n# prompt_imagen (siempre requerido, incluso para publicaciones de vídeo):\n- Comienza siempre con una frase como: "Haz que el personaje [en la imagen del escenario dado, si se proporciona], [verbo] con el objeto si se proporciona."\n- Si el escenario o el objeto no están definidos, omitirlos en esta frase inicial.\n- Si se proporciona una prenda de ropa, editar la frase inicial para que diga: "llevando la prenda que se ha proporcionado".\n\nCampos requeridos en prompt_imagen:\n- personaje: Basado en la imagen del personaje o el brief del personaje.\n- escenario: Derivado de la imagen del escenario o de la dirección creativa.\n- objeto: Basado en la imagen del objeto; describe la interacción según la dirección creativa.\n- accion: Enfócate en la interacción con el objeto (por ejemplo, "posando con", "sujetando", "haciendo un gesto hacia").\n- iluminacion: Descripción general sin usar términos basados en colores (por ejemplo, "luz natural", "iluminación de estudio").\n- estilo_publicacion: Estética derivada de la dirección creativa.\n\n# Diálogo, música y voz:\nRevisa cuidadosamente la sección DIRECCIÓN CREATIVA e identifica si se pide diálogo, música y voz.\nSi no se solicitan, escribe "no dialogue" o "no music" para esos campos.\nSolo consulta el CHARACTER BRIEF para diálogo y música si la DIRECCIÓN CREATIVA lo solicita.\n\n- dialogo: Si se proporciona o se pide en Dirección Creativa, inclúyelo. Si no: "no dialogue".\n- musica: Si se pide en Dirección Creativa, incluye música ambiental apropiada. Si no: "no music".\n- voz: Si se solicita diálogo en Dirección Creativa, debe ser consistente con el character brief. Si no: "no dialogue".\n\nEl diálogo nunca debe sonar robótico o generado por IA. Debe reflejar lenguaje humano real, casual y espontáneo.\nMantén un tono de voz consistente en todos los prompts de vídeo, a menos que se indique lo contrario.\n\n# Ejemplos correctos:\n{"posts":{"post_1":{"titulo":"nuevo lanzamiento","descripcion":"solo yo y mi traje favorito 🧡 #lanzamientotraje #influencer","tipo_post":"imagen","prompt_imagen":"personaje: ...\\nescenario: ...\\nobjeto: ...\\naccion: ...\\ncamara: ...\\niluminacion: ...\\nestilo_publicacion: ...","prompt_video":"no aplicable"},"post_2":{"titulo":"no puedo creer esto","descripcion":"no puedo creer esto 🎥 #estilo #camara","tipo_post":"video","prompt_imagen":"personaje: ...\\nescenario: ...\\nobjeto: ...\\naccion: ...\\ncamara: ...\\niluminacion: ...\\nestilo_publicacion: ...","prompt_video":"personaje: ...\\nescenario: ...\\naccion: ...\\ndialogo: ...\\ncamara: ...\\niluminacion: ...\\nvoz: ..."}}}\n\n# Ejemplos incorrectos:\n- Faltan campos obligatorios como tipo_post o estilo_publicacion.\n- Descripciones con términos de iluminación basados en color (por ejemplo, "tonos morados").\n- Diálogo formal o robótico en prompt_video.\n- Omitir prompt_imagen en publicaciones de vídeo.\n- Usar formato markdown, triples comillas o bloques de código.\n- Referirse al personaje por su nombre.\n- Referirse a imágenes por su nombre de archivo.\n- Omitir campos de música o voz en prompt_video.\n- Alterar el objeto o la ropa respecto a la referencia.'
type	"@n8n/n8n-nodes-langchain.agent"
typeVersion	3.1
position	
0	1872
1	592
id	"53b822a1-2b79-47a5-bbe3-4a78beeace6f"
name	"AI Agent"
8	
parameters	
model	
__rl	true
mode	"list"
value	"gpt-4.1-mini"
builtInTools	{}
options	{}
type	"@n8n/n8n-nodes-langchain.lmChatOpenAi"
typeVersion	1.3
position	
0	1728
1	944
id	"12b8781a-d50d-4ede-92da-5d5d18fdf15e"
name	"OpenAI Chat Model"
credentials	
openAiApi	
id	"EgdkzfxvipBYg2yo"
name	"OpenAi account"
9	
parameters	{}
type	"@n8n/n8n-nodes-langchain.toolThink"
typeVersion	1.1
position	
0	1984
1	928
id	"df71310c-a57a-4cdf-a034-f89165e8cf41"
name	"Think"
10	
parameters	
schemaType	"manual"
inputSchema	'{\n  "posts": {\n    "post_1": {\n      "titulo": "nuevo lanzamiento",\n      "descripcion": "solo yo y mi traje favorito 🧡 #lanzamientotraje #influencer",\n      "tipo_post": "imagen",\n      "prompt_imagen": "personaje: ...\\nescenario: ...\\nobjeto: ...\\naccion: ...\\ncamara: ...\\niluminacion: ...\\nestilo_publicacion: ...",\n      "prompt_video": "no aplicable"\n    },\n    "post_2": {\n      "titulo": "no puedo creer esto",\n      "descripcion": "no puedo creer esto 🎥 #estilo #camara",\n      "tipo_post": "video",\n      "prompt_imagen": "personaje: ...\\nescenario: ...\\nobjeto: ...\\naccion: ...\\ncamara: ...\\niluminacion: ...\\nestilo_publicacion: ...",\n      "prompt_video": "personaje: ...\\nescenario: ...\\naccion: ...\\ndialogo: ...\\ncamara: ...\\niluminacion: ...\\nvoz: ..."\n    }\n  }\n}'
type	"@n8n/n8n-nodes-langchain.outputParserStructured"
typeVersion	1.3
position	
0	2208
1	944
id	"6c818a4e-5f25-4c02-8ad5-5168e3005a0c"
name	"Structured Output Parser"
11	
parameters	
fieldToSplitOut	"output.posts"
options	{}
type	"n8n-nodes-base.splitOut"
typeVersion	1
position	
0	2304
1	176
id	"42c1dbda-3848-4d58-80c0-9815a4cc90d4"
name	"Split Out"
alwaysOutputData	false
12	
parameters	
assignments	
assignments	
0	
id	"3f721770-fc61-4bda-8f81-25781daf67b6"
name	"prompt_imagen"
type	"string"
value	"={{ $json.prompt_imagen }}"
1	
id	"af082da6-f96f-453f-a7ce-92fddfe2c7a7"
name	"imagen_personaje"
type	"string"
value	"={{ $('Edit Fields').item.json[' url_personaje'] }}"
2	
id	"d042683f-6907-4f48-b9f0-c696a2738388"
name	"imagen_escenario"
type	"string"
value	"={{ $('Edit Fields').item.json.url_escenario }}"
3	
id	"4ced1ad7-8ad1-4d72-9388-7aa1fa5457e2"
name	"imagen_producto"
type	"string"
value	"={{ $('Edit Fields').item.json.url_producto }}"
4	
id	"71843c2e-92b9-47c3-960b-168ab41c63be"
name	"relacion_aspecto"
type	"string"
value	"={{ $('Edit Fields').item.json['Relacion de aspecto'] }}"
5	
id	"e854c96a-2870-4863-93fe-0bb52897df7d"
name	"prompt_video"
type	"string"
value	"={{ $json.prompt_video }}"
6	
id	"tit-field-id"
name	"titulo"
type	"string"
value	"={{ $json.titulo }}"
7	
id	"desc-field-id"
name	"descripcion"
type	"string"
value	"={{ $json.descripcion }}"
options	{}
type	"n8n-nodes-base.set"
typeVersion	3.4
position	
0	2496
1	176
id	"5334c30b-2881-4e77-ba87-aed7a30d9a1f"
name	"Set Imagenes"
13	
parameters	
amount	1
unit	"minutes"
type	"n8n-nodes-base.wait"
typeVersion	1.1
position	
0	2928
1	176
id	"05433ccd-2b12-4369-bd6f-71d2d76d07b0"
name	"Wait"
webhookId	"719ccf38-f487-49c8-9b42-b4feca77d0ea"
14	
parameters	
url	"https://api.kie.ai/api/v1/jobs/recordInfo"
authentication	"genericCredentialType"
genericAuthType	"httpHeaderAuth"
sendQuery	true
queryParameters	
parameters	
0	
name	"taskId"
value	"=658ed8d5d664e883c282a87d1ccf89a0"
options	{}
type	"n8n-nodes-base.httpRequest"
typeVersion	4.4
position	
0	3152
1	176
id	"da74f054-a2f3-43e8-b881-7124a7d59a8b"
name	"Obtener Imagen"
credentials	
httpHeaderAuth	
id	"T0D7PEdOr1qK9sP5"
name	"Header Auth account"
15	
parameters	
driveId	
__rl	true
mode	"list"
value	"My Drive"
folderId	
__rl	true
mode	"list"
value	"root"
cachedResultName	"/ (Root folder)"
options	{}
id	"d587d13a-5117-49c9-85fa-aad999852531"
name	"Subir Imagen a Drive"
type	"n8n-nodes-base.googleDrive"
typeVersion	3
position	
0	3664
1	-3072
credentials	
googleDriveOAuth2Api	
id	"JtuETV51U5NXT5Uc"
name	"Google Drive account"
disabled	true
16	
parameters	
operation	"share"
fileId	"={{ $json.id }}"
permissionsUi	
permissionsValues	{}
options	{}
id	"2f03eb4b-3a1a-4199-b4a4-75eb2d61c3b9"
name	"Hacer Imagen Pública"
type	"n8n-nodes-base.googleDrive"
typeVersion	3
position	
0	4000
1	-3088
credentials	
googleDriveOAuth2Api	
id	"JtuETV51U5NXT5Uc"
name	"Google Drive account"
disabled	true
17	
parameters	
operation	"append"
documentId	"SHEET_ID"
sheetName	"SHEET_NAME"
columns	
mappingMode	"defineBelow"
value	
titulo	"={{ $json.titulo }}"
descripcion	"={{ $json.descripcion }}"
imagen	"={{ 'https://drive.google.com/uc?id=' + $json.id }}"
video	"={{ $json.video_url || '' }}"
estado_publicacion	"={{ $json.estado_publicacion || 'programado' }}"
createdAt	"={{ $now.toISO() }}"
options	{}
id	"05d23860-4e7a-4326-9357-9b20f1173446"
name	"Registrar en Google Sheet"
type	"n8n-nodes-base.googleSheets"
typeVersion	4
position	
0	4240
1	-3104
credentials	
googleSheetsOAuth2Api	
id	"uqxeayaeVATTrRi3"
name	"Google Sheets account"
disabled	true
18	
parameters	
conditions	
options	
caseSensitive	true
leftValue	""
typeValidation	"strict"
version	3
conditions	
0	
id	"e4fdb7ab-8366-4666-ae49-c6ea1ed1638b"
leftValue	"={{ $('Split Out').item.json.tipo_post }}"
rightValue	"video"
operator	
type	"string"
operation	"equals"
combinator	"and"
options	{}
type	"n8n-nodes-base.filter"
typeVersion	2.3
position	
0	3792
1	624
id	"8c3a1c7e-e38c-47b8-a47e-f5ecb288bb40"
name	"Filtrar Solo Video"
19	
parameters	
assignments	
assignments	
0	
id	"4cca7739-35e0-4b44-89f8-66bc797050ca"
name	"imagen"
type	"string"
value	"={{ JSON.parse($json.data.resultJson).resultUrls[0] }}"
1	
id	"inherit-tit"
name	"titulo"
type	"string"
value	"={{ $('Set Imagenes').item.json.titulo }}"
2	
id	"inherit-desc"
name	"descripcion"
type	"string"
value	"={{ $('Set Imagenes').item.json.descripcion }}"
options	{}
type	"n8n-nodes-base.set"
typeVersion	3.4
position	
0	3392
1	176
id	"84146539-042e-4c02-b947-eb1fd7c76d13"
name	"Url Imagen"
20	
parameters	
method	"POST"
url	"https://api.kie.ai/api/v1/jobs/createTask"
authentication	"genericCredentialType"
genericAuthType	"httpHeaderAuth"
sendBody	true
specifyBody	"json"
jsonBody	'={\n  "model": "google/nano-banana-edit",\n  "input": {\n    "prompt": {{ JSON.stringify($json.prompt_imagen) }},\n    "output_format": "png",\n    "image_size": {{ JSON.stringify($json.relacion_aspecto) }},\n    "image_urls": {{ JSON.stringify([\n      $json.imagen_personaje,\n      $json.imagen_escenario,\n      $json.imagen_producto\n    ]) }}\n  }\n}'
options	{}
type	"n8n-nodes-base.httpRequest"
typeVersion	4.4
position	
0	2720
1	176
id	"0ec9162c-31f9-481d-b72d-3dd7f222283a"
name	"Generar Imagen"
credentials	
httpHeaderAuth	
id	"T0D7PEdOr1qK9sP5"
name	"Header Auth account"
disabled	true
21	
parameters	
httpMethod	"POST"
path	"influencer-studio"
options	{}
id	"9309087a-c1d2-45ac-9a1e-d278f91b1376"
name	"Webhook Trigger"
type	"n8n-nodes-base.webhook"
typeVersion	2.1
position	
0	48
1	208
webhookId	"c57f3609-a1ff-4798-a06a-9d2892d2ed3f"
22	
parameters	
dataTableId	
__rl	true
value	"Xv4MYqGwaidsfY2v"
mode	"list"
cachedResultName	"Influencer"
cachedResultUrl	"/projects/TF5sbBvTqG33iWFd/datatables/Xv4MYqGwaidsfY2v"
columns	
mappingMode	"defineBelow"
value	
Titulo	"={{ $json.titulo }}"
Descripcion	"={{ $json.descripcion }}"
Imagen	"={{ $json.imagen }}"
Estado	"={{ $json.imagen && $json.imagen.includes('https://'/) ? 'programado' : 'error' }}"
matchingColumns	[]
schema	
0	
id	"Titulo"
displayName	"Titulo"
required	false
defaultMatch	false
display	true
type	"string"
readOnly	false
removed	false
1	
id	"Descripcion"
displayName	"Descripcion"
required	false
defaultMatch	false
display	true
type	"string"
readOnly	false
removed	false
2	
id	"Imagen"
displayName	"Imagen"
required	false
defaultMatch	false
display	true
type	"string"
readOnly	false
removed	false
3	
id	"Video"
displayName	"Video"
required	false
defaultMatch	false
display	true
type	"string"
readOnly	false
removed	false
4	
id	"Estado"
displayName	"Estado"
required	false
defaultMatch	false
display	true
type	"string"
readOnly	false
removed	false
attemptToConvertTypes	false
convertFieldsToString	false
options	{}
type	"n8n-nodes-base.dataTable"
typeVersion	1.1
position	
0	3616
1	176
id	"e569ef88-9831-4ebb-966a-ff9958ba3c6b"
name	"Insert row"
23	
parameters	
method	"POST"
url	"https://api.kie.ai/api/v1/veo/generate"
authentication	"genericCredentialType"
genericAuthType	"httpHeaderAuth"
sendBody	true
specifyBody	"json"
jsonBody	`={\n  "prompt": "{{ $json.prompt_video.replace(/\\"/g, '').replace(/\\n/g, ' ') }}",\n  "model": "veo3_fast",\n  "callBackUrl": "http://your-callback-url.com/complete",\n  "aspectRatio": "{{ $json.relacion_aspecto }}",\n  "generationType": "FIRST_AND_LAST_FRAMES_2_VIDEO",\n  "imageUrls": ["{{ $json.url_imagen }}"]\n}`
options	{}
type	"n8n-nodes-base.httpRequest"
typeVersion	4.4
position	
0	4288
1	656
id	"eaa1cfde-b91c-4cb3-be80-fd02c8886c17"
name	"Generar Video Google Veo 3.1"
credentials	
httpHeaderAuth	
id	"T0D7PEdOr1qK9sP5"
name	"Header Auth account"
disabled	true
24	
parameters	
assignments	
assignments	
0	
id	"fe3b03c9-2bf4-4612-bf1a-afe1543fbc9f"
name	"relacion_aspecto"
value	"={{ $('Edit Fields').item.json['Relacion de aspecto'] }}"
type	"string"
1	
id	"c2df6047-775c-4072-b818-bfacfcb3ce53"
name	"prompt_video"
value	"={{ $('Split Out').item.json.prompt_video }}"
type	"string"
2	
id	"99dd74c8-ef1a-463c-8c8b-16ff1e9c2067"
name	"url_imagen"
value	"={{ $('Url Imagen').item.json.imagen }}"
type	"string"
options	{}
type	"n8n-nodes-base.set"
typeVersion	3.4
position	
0	4048
1	656
id	"ad45989b-e3d3-41f3-b274-077be265da89"
name	"Datos video"
25	
parameters	
sendTo	"={{ $('Webhook Trigger').item.json.body['email'] }}"
subject	"Video-Influencer"
message	"={{ $json.url_video }}"
options	{}
type	"n8n-nodes-base.gmail"
typeVersion	2.2
position	
0	5456
1	592
id	"5dfaa5c5-1d58-4930-ac60-f0ac9d60be93"
name	"Send a message"
webhookId	"ff4fbc8b-019a-4b0d-9be2-e7cde3ef4252"
credentials	
gmailOAuth2	
id	"IiHsw8zdEKEmSrey"
name	"Gmail account"
26	
parameters	
url	"https://api.kie.ai/api/v1/veo/record-info"
authentication	"genericCredentialType"
genericAuthType	"httpHeaderAuth"
sendQuery	true
queryParameters	
parameters	
0	
name	"taskId"
value	"=a181946e199dd7774d23ced1429f8613"
sendBody	true
bodyParameters	
parameters	
0	{}
options	{}
type	"n8n-nodes-base.httpRequest"
typeVersion	4.4
position	
0	4704
1	656
id	"8d84776f-faf5-47a0-8cf6-6b652762ac17"
name	"Obtener video"
credentials	
httpHeaderAuth	
id	"T0D7PEdOr1qK9sP5"
name	"Header Auth account"
27	
parameters	
assignments	
assignments	
0	
id	"cc6026e3-8459-4090-9d69-1de559d2b883"
name	"url_video"
type	"string"
value	"={{ $json.data.response.resultUrls[0] }}"
1	
id	"inherit-tit-v"
name	"titulo"
type	"string"
value	"={{ $('Set Imagenes').item.json.titulo }}"
2	
id	"inherit-desc-v"
name	"descripcion"
type	"string"
value	"={{ $('Set Imagenes').item.json.descripcion }}"
3	
id	"inherit-img-v"
name	"imagen_url"
type	"string"
value	"={{ $('Url Imagen').item.json.imagen }}"
options	{}
type	"n8n-nodes-base.set"
typeVersion	3.4
position	
0	4960
1	656
id	"142410f8-7b0c-444a-ab2a-528b38879d63"
name	"Datos video1"
28	
parameters	
operation	"update"
dataTableId	
__rl	true
value	"Xv4MYqGwaidsfY2v"
mode	"list"
cachedResultName	"Influencer"
cachedResultUrl	"/projects/TF5sbBvTqG33iWFd/datatables/Xv4MYqGwaidsfY2v"
filters	
conditions	
0	
keyValue	"={{ $('Insert row').item.json.id }}"
columns	
mappingMode	"defineBelow"
value	
Video	"={{ $json.url_video }}"
matchingColumns	[]
schema	
0	
id	"Titulo"
displayName	"Titulo"
required	false
defaultMatch	false
display	true
type	"string"
readOnly	false
removed	false
1	
id	"Descripcion"
displayName	"Descripcion"
required	false
defaultMatch	false
display	true
type	"string"
readOnly	false
removed	false
2	
id	"Imagen"
displayName	"Imagen"
required	false
defaultMatch	false
display	true
type	"string"
readOnly	false
removed	false
3	
id	"Video"
displayName	"Video"
required	false
defaultMatch	false
display	true
type	"string"
readOnly	false
removed	false
4	
id	"Estado"
displayName	"Estado"
required	false
defaultMatch	false
display	true
type	"string"
readOnly	false
removed	false
attemptToConvertTypes	false
convertFieldsToString	false
options	{}
type	"n8n-nodes-base.dataTable"
typeVersion	1.1
position	
0	5472
1	912
id	"20795cea-f9ef-46d3-9187-14e250beacbc"
name	"Update row(s)"
29	
parameters	
amount	7
type	"n8n-nodes-base.wait"
typeVersion	1.1
position	
0	4512
1	656
id	"df4a5eef-d8da-43cd-acca-98fc8d451736"
name	"Wait1"
webhookId	"849b2d3a-16f7-4d8a-9620-04c2ed654ff6"
disabled	true
pinData	
Obtener Imagen	
0	
json	
code	200
msg	"success"
data	
taskId	"bd82af65aef69d9c3214c4ffb4761d9c"
model	"google/nano-banana-edit"
state	"success"
param	'{"input":"{\\"output_format\\":\\"png\\",\\"image_size\\":\\"9:16\\",\\"image_urls\\":[\\"https://tempfile.redpandaai.co/kieai/647788/images/base64/1772205629458.png\\",\\"https://tempfile.redpandaai.co/kieai/647788/images/base64/1772205629481.png\\",\\"https://tempfile.redpandaai.co/kieai/647788/images/base64/1772205629509.png\\"],\\"prompt\\":\\"Haz que el personaje en la imagen del escenario dado, llevando la prenda que se ha proporcionado, camine de frente por las calles activas de una gran ciudad con edificios altos, vidrieras y tránsito suave, sujetando el Samsung S26 de forma natural mientras avanza con actitud relajada y segura. La iluminación es natural de un día soleado o atardecer urbano que genera reflejos modernos en el entorno. Estilo de publicación con estética urbana y moderna, mostrando confianza y naturalidad.\\"}","model":"google/nano-banana-edit"}'
resultJson	'{"resultUrls":["https://tempfile.aiquickdraw.com/workers/nano/image_1772205682601_d5yzk9.png"]}'
failCode	""
failMsg	""
costTime	37
completeTime	1772205683000
createTime	1772205646000
pairedItem	
item	0
connections	
Imagen del influencer	
main	
0	
0	
node	"Merge"
type	"main"
index	0
Imagen Escenario	
main	
0	
0	
node	"Merge"
type	"main"
index	1
Imagen producto	
main	
0	
0	
node	"Merge"
type	"main"
index	2
Merge	
main	
0	
0	
node	"Subir imagenes"
type	"main"
index	0
Subir imagenes	
main	
0	
0	
node	"Aggregate"
type	"main"
index	0
Aggregate	
main	
0	
0	
node	"Edit Fields"
type	"main"
index	0
Edit Fields	
main	
0	
0	
node	"AI Agent"
type	"main"
index	0
OpenAI Chat Model	
ai_languageModel	
0	
0	
node	"AI Agent"
type	"ai_languageModel"
index	0
Think	
ai_tool	
0	
0	
node	"AI Agent"
type	"ai_tool"
index	0
Structured Output Parser	
ai_outputParser	
0	
0	
node	"AI Agent"
type	"ai_outputParser"
index	0
AI Agent	
main	
0	
0	
node	"Split Out"
type	"main"
index	0
Split Out	
main	
0	
0	
node	"Set Imagenes"
type	"main"
index	0
Set Imagenes	
main	
0	
0	
node	"Generar Imagen"
type	"main"
index	0
Obtener Imagen	
main	
0	
0	
node	"Url Imagen"
type	"main"
index	0
Subir Imagen a Drive	
main	
0	
0	
node	"Hacer Imagen Pública"
type	"main"
index	0
Hacer Imagen Pública	
main	
0	
0	
node	"Registrar en Google Sheet"
type	"main"
index	0
Filtrar Solo Video	
main	
0	
0	
node	"Datos video"
type	"main"
index	0
Url Imagen	
main	
0	
0	
node	"Insert row"
type	"main"
index	0
Generar Imagen	
main	
0	
0	
node	"Wait"
type	"main"
index	0
Wait	
main	
0	
0	
node	"Obtener Imagen"
type	"main"
index	0
Webhook Trigger	
main	
0	
0	
node	"Imagen del influencer"
type	"main"
index	0
1	
node	"Imagen Escenario"
type	"main"
index	0
2	
node	"Imagen producto"
type	"main"
index	0
Insert row	
main	
0	
0	
node	"Filtrar Solo Video"
type	"main"
index	0
Generar Video Google Veo 3.1	
main	
0	
0	
node	"Wait1"
type	"main"
index	0
Datos video	
main	
0	
0	
node	"Generar Video Google Veo 3.1"
type	"main"
index	0
Obtener video	
main	
0	
0	
node	"Datos video1"
type	"main"
index	0
Datos video1	
main	
0	
0	
node	"Update row(s)"
type	"main"
index	0
1	
node	"Send a message"
type	"main"
index	0
Update row(s)	
main	
0	[]
Wait1	
main	
0	
0	
node	"Obtener video"
type	"main"
index	0
active	true
settings	
executionOrder	"v1"
availableInMCP	false
callerPolicy	"workflowsFromSameOwner"
versionId	"a1e9c77b-51a9-4e4d-987a-7d92c50b548c"
meta	
templateCredsSetupCompleted	true
instanceId	"56d5dfb874ed14e16e25c8104bf7be18bef2408749468d2935c8cf23738884c4"
id	"OqO3YRdP51I7AC15"
tags	[]