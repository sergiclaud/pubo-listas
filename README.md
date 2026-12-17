# pUbo · listas

Listas de bloqueo de **pUbo**, el bloqueador de Personal Browser, en el formato de reglas de
contenido de WebKit (`WKContentRuleList`). El navegador las descarga de aquí para actualizarse sin
reinstalar.

| Fichero | Contenido |
|---|---|
| `ads-rules.json` | anuncios (genéricas + YouTube) |
| `privacy-rules.json` | rastreadores y grabación de sesiones |
| `es-rules.json` | «pUbo España»: huecos de anuncio por familia de medios |
| `auto-rules.json` | «Automáticas»: se rehace lunes y jueves desde EasyList Spanish (GitHub Actions) |
| `auto-origen.json` | de qué versión de EasyList Spanish sale la lista automática |
| `listas-version.json` | versión de las listas (fecha y hora, AAAAMMDDHHMM) |
| `youtube-rules.json` | reglas del quitador de anuncios de YouTube (solo datos) |

## Cómo se rehace «Automáticas»
`.github/workflows/automaticas.yml` lo hace lunes y jueves (y a mano desde *Actions → Run workflow*):
1. `scripts/convertir_easylist.py` baja EasyList Spanish y la pasa al formato de WebKit.
2. `scripts/validar.swift` comprueba en un Mac que WebKit acepta las reglas; si no, no se publica nada.
3. Si la lista cambió, se publica con una versión nueva en `listas-version.json`.
