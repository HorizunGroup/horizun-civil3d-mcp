# Horizun Civil 3D MCP: un servidor MCP que pone a un agente de IA a trabajar dentro de Autodesk Civil 3D

**Horizun Civil 3D MCP** es un servidor Model Context Protocol (MCP) de código abierto para **Autodesk Civil 3D**. Con él, un agente de IA en Claude, ChatGPT o Codex lee y edita el dibujo abierto: superficies, alineamientos, perfiles, corredores, redes de tubería, puntos y planos. Cada escritura se ensaya primero y se relee después de aplicarla. Lo hace Horizun Group (Miami, USA) para ingenieros civiles y diseñadores. Apache-2.0. Esta edición gratuita es la 0.9.7; la vigente es Horizun Civil 3D MCP Pro.

![Horizun Civil 3D MCP conecta Claude, ChatGPT o Codex con el dibujo abierto en Autodesk Civil 3D](docs/img/how-it-works.es.svg)

**v0.9.7** · 28 herramientas · Windows · Civil 3D 2024, 2025 y 2026 · Claude Desktop, Claude Code, Codex y ChatGPT · diciembre de 2026 · [English](README.md)

**[Descargar la 0.9.7](https://github.com/HorizunGroup/horizun-civil3d-mcp/releases/tag/v0.9.7)** · [Referencia](docs/REFERENCE.md) (en inglés) · [Civil 3D MCP Pro](https://horizunhub.com/apps/horizun-civil3d-mcp-pro/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp)

## Qué edición usar: Community 0.9.7 (gratis) o Pro (vigente)

| | Community 0.9.7 (este repositorio) | Horizun Civil 3D MCP Pro |
|---|---|---|
| Estado, diciembre de 2026 | Disponible y gratis. Congelada: no recibe funciones ni correcciones | Edición vigente, en desarrollo |
| Licencia | Apache-2.0, con el código aquí | Incluida en el plan Pro de Horizun |
| Civil 3D | 2024; 2025 sobre .NET 8 (no la 2025.2.7 ni posteriores, que usan .NET 10); 2026 (la compilación .NET 10 va en un ZIP aparte) | 2024, 2025, 2026 y 2027 en un solo paquete |
| Herramientas | 28 herramientas, 163 acciones declaradas | 29 herramientas, 532 acciones: agrega corredores con ensamblajes, peraltes, redes a presión, secciones con cantidades, y estilos, tablas y configuraciones de página |
| Dónde está | [Versión 0.9.7](https://github.com/HorizunGroup/horizun-civil3d-mcp/releases/tag/v0.9.7) | [horizunhub.com/apps/horizun-civil3d-mcp-pro](https://horizunhub.com/apps/horizun-civil3d-mcp-pro/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp), se instala con [Horizun Suite](https://horizunhub.com/apps/horizun-suite/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp) |

La 0.9.7 se instala y funciona como está documentada. Los reportes que lleguen aquí se leen, pero ya no se corrigen; el soporte va por [horizunhub.com](https://horizunhub.com/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp).

## Qué le puedes pedir a un agente de IA en Civil 3D

- «Audita este dibujo: unidades, sistema de coordenadas, referencias rotas y superficies desactualizadas.»
- «Compara la superficie de diseño con el terreno natural y dame los volúmenes de corte y relleno.»
- «Crea un alineamiento a partir de esta polilínea y un perfil del terreno existente.»
- «Saca la cota de la superficie en estos puntos y exporta la tabla a CSV.»
- «Arma una red de alcantarillado por gravedad con estas estructuras y valídala.»
- «Etiqueta las abscisas del alineamiento y prepara el plano con su ventana gráfica.»
- «Exporta el terreno para que Revit lo convierta en un Toposolid.»

## Instalar Horizun Civil 3D MCP en tres pasos

Descarga `horizun-civil3d-mcp-0.9.7.zip` de las [versiones](https://github.com/HorizunGroup/horizun-civil3d-mcp/releases/tag/v0.9.7). No se compila nada en tu equipo y no necesitas el código ni el SDK de .NET.

1. Guarda tus dibujos y cierra todas las ventanas de Civil 3D.
2. Descomprime el zip y, dentro de la carpeta, ejecuta:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\install.ps1 -RegisterClaudeDesktop -RegisterTrustedPath
   ```

3. Reinicia Claude Desktop y abre Civil 3D. La pestaña **Horizun Hub** de la cinta muestra el estado del puente. Pídele al agente que llame `horizun_c3d_health`: nombra el dibujo activo, sus unidades y su sistema de coordenadas.

Cada archivo instalado se compara con el paquete (SHA-256) y una instalación fallida se revierte. Claude Code y Codex lo instalan como plugin: [instalación de plugins](docs/PLUGIN_INSTALL.md). ChatGPT se conecta por el Secure MCP Tunnel de OpenAI: [guía de ChatGPT](docs/CHATGPT.md).

## Cómo funcionan las escrituras

- **Primero el ensayo.** El ensayo devuelve el plan y un `confirmation_token` de un solo uso, atado al dibujo, al pedido exacto y al plan. La escritura se aplica con ese token.
- **Relectura después de guardar.** Cada escritura tipada se vuelve a leer del dibujo en una transacción nueva. Si el dibujo no tiene lo que se pidió, la llamada es un error.
- **No adivina.** Un nombre que falta o es ambiguo se rechaza, y el rechazo lista los candidatos.
- **No te interrumpe.** Si Civil 3D está ocupado con un comando o un diálogo, la llamada se rechaza y no corre nada.
- **Unidades explícitas.** Cada respuesta dice las unidades de longitud, área y volumen del dibujo.

## Civil 3D junto a Revit, Navisworks, Project y Power BI

Horizun hace un servidor MCP para cada programa, y el agente lleva los archivos de uno al siguiente. Desde Civil 3D, el terreno pasa a [Horizun Revit MCP](https://github.com/HorizunGroup/horizun-revit-mcp) como un paquete LandXML que Revit convierte en un Toposolid editable. Qué conexiones están probadas en vivo: [ecosistema Horizun](https://horizunhub.com/ecosistema/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp).

## Seguridad y privacidad

- **Sin puertos de red.** El puente usa un canal local de Windows, restringido al usuario actual, más un token de 256 bits.
- **Tú decides qué puede hacer.** El perfil por defecto permite ediciones tipadas del dibujo; guardar, exportar y ejecutar C# exigen un perfil que el dueño del equipo enciende.
- **Lo que ve tu cliente de IA.** Los resultados de las herramientas llegan al cliente de IA que conectaste, bajo sus condiciones.

## Preguntas frecuentes

### ¿Hay un MCP para Civil 3D?

Sí. Horizun Civil 3D MCP es un servidor MCP para Autodesk Civil 3D. La edición Community, la 0.9.7, tiene 28 herramientas y 163 acciones declaradas para Civil 3D 2024 a 2026. Horizun Civil 3D MCP Pro, la edición vigente, tiene 29 herramientas y 532 acciones y agrega Civil 3D 2027 (diciembre de 2026).

### ¿Cómo conectar Claude con Civil 3D?

Descarga el zip de la versión 0.9.7, cierra Civil 3D y corre `install.ps1` con `-RegisterClaudeDesktop`. Al reiniciar Claude Desktop y abrir Civil 3D, la pestaña Horizun Hub muestra el estado del puente. En Claude Code y Codex se instala como plugin. Pídele al asistente que llame `horizun_c3d_health` para comprobar la conexión.

### ¿La edición gratuita sigue disponible?

Sí. La Community 0.9.7 sigue en este repositorio con licencia Apache-2.0, con su instalador y su código. Está congelada: no recibe funciones ni correcciones. El desarrollo sigue en Horizun Civil 3D MCP Pro, que viene en el plan Pro de Horizun y se instala con Horizun Suite.

### ¿Qué puede hacer la IA en Civil 3D?

Auditar el dibujo, leer y editar superficies, calcular volúmenes de corte y relleno, crear alineamientos, perfiles y vistas de perfil, líneas de muestreo y secciones, corredores, redes de tubería y puntos COGO, etiquetar y preparar planos, y exportar a LandXML y DWG. Todo sobre el dibujo que tienes abierto.

### ¿La IA cambia mi dibujo sin preguntar?

No. Las escrituras tipadas se ensayan por defecto: el agente recibe primero el plan y un token de confirmación de un solo uso, atado a ese dibujo y a ese pedido. La escritura solo se aplica con el token y después se relee del dibujo. Guardar y exportar exigen un perfil que el dueño enciende.

### ¿Con qué versiones de Civil 3D funciona?

La edición Community 0.9.7 funciona con Autodesk Civil 3D 2024, 2025 sobre .NET 8 (antes de la actualización 2025.2.7) y 2026, con un ZIP aparte para la compilación .NET 10 de la 2026. La edición Pro funciona con Civil 3D 2024, 2025, 2026 y 2027 en un solo paquete.

### ¿Puede pasar el terreno de Civil 3D a Revit?

Sí. La herramienta de intercambio exporta una superficie TIN verificada como paquete LandXML con su manifiesto, y un script lo valida y prepara el pedido para Revit. Horizun Revit MCP crea después el Toposolid.

### ¿Quién hace Horizun Civil 3D MCP?

Horizun Group, firma de ingeniería digital para construcción con sede en Miami, USA, desde 2018. También hace los servidores MCP de Autodesk Revit, Navisworks, Microsoft Project y Power BI, todo en [horizunhub.com](https://horizunhub.com/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp).

## Documentación (en inglés)

| Documento | Qué cubre |
|---|---|
| [Referencia](docs/REFERENCE.md) | Las 28 herramientas, el contrato de escritura, los perfiles de permisos y el desarrollo |
| [Compatibilidad](docs/COMPATIBILITY.md) | Años, actualizaciones y entornos de Civil 3D |
| [Instalación de plugins](docs/PLUGIN_INSTALL.md) · [ChatGPT](docs/CHATGPT.md) | Cada cliente |
| [Matriz de capacidades](docs/CIVIL3D.md) · [Interoperabilidad](docs/INTEROPERABILITY.md) | Qué se verificó en vivo; terreno hacia Revit |

Cursos en español para dirigir agentes de IA: [Academia de Horizun](https://horizunhub.com/academia/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp).

## Licencia y marcas

Apache License 2.0. Ver [LICENSE](LICENSE) y [NOTICE](NOTICE). Autodesk, AutoCAD y Civil 3D son marcas registradas de Autodesk, Inc. Horizun Civil 3D MCP no está afiliado a Autodesk ni cuenta con su respaldo.
