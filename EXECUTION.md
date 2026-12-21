# Primer encargo · Ver funcionar Quill y Memory

**Estado inicial** · Adolfo ha aprobado el relevo a Claude Code y confirma que contrató Pro. Referencia depositada en GitHub. Instalación local, sesión y prueba pendientes de verificación. Presupuesto adicional de 0 MXN.

## 1. Comprobar el equipo

Desde la raíz del proyecto identifica el entorno real, la versión de Claude Code, Node, npx y Git. Comprueba el acceso al repositorio y la modalidad de autenticación sin mostrar valores sensibles. Confirma con Adolfo que usa Pro sin extras si no es verificable. Si se detecta facturación por API o dudas de coste, detén la prueba. Para Memory 2.2.4 se requiere Node 24 o posterior. Revisa la versión que resolverá npx, porque el original no la fija. No lances setup.sh ni instales vídeo.

## 2. Separar la oficina

Prepara una copia de original/ en una carpeta nueva fuera de este repositorio y de REBORN. Incluye archivos ocultos y conserva la semilla pública de brain/memory.jsonl. Comprueba que no hereda instrucciones del fabricante. Revisa .claude/settings.json y .mcp.json, la ruta efectiva de memoria y los permisos antes de abrirla. npx puede descargar y ejecutar el servidor automáticamente. Explica esto y el uso de la cuota de Pro antes de pedir autorización para el ensayo. Usa solo insumos ficticios.

## 3. Mostrar el resultado

Guía a Adolfo para abrir Claude Code en esa copia en una sesión nueva. Dale este texto para la oficina.

> Usa Quill para crear un guion en español de 30 segundos sobre un taller ficticio que pierde solicitudes de presupuesto. Guarda el archivo en out/scripts y muéstrame la ruta. No publiques nada.

Comprueba la invocación de Quill y abre el archivo con Adolfo. Debe incluir tres títulos, gancho, guion con tiempos, textos en pantalla e ideas visuales.

Después, Adolfo elige una preferencia ficticia distintiva y pide guardarla en Brand rules mediante Memory. Verifica el cambio solo en la copia. En otra sesión nueva, sin revelar el valor, pide consultar Brand rules mediante la herramienta MCP open_nodes. Comprueba la llamada y el valor recuperado.

## 4. Dejar continuidad

Vuelve al contexto del fabricante. Añade aquí fecha, versiones, modalidad de cobro, ruta relativa del resultado, evidencia de Quill y Memory por separado, consumo conocido, límites y próximo paso. Distingue pendiente, fallido, comprobado y aceptado por Adolfo. Verifica la publicación en GitHub. No atribuyas a la prueba textual la validación de las seis Skills. Después de la aceptación, comenzar la entrevista de Autarka.
