# The Auto Decorer IA

Mod de Geode (código propio, no es una copia ni un crack de ningún mod de pago)
que agrega un botón "IA" en el editor de niveles. Al pulsarlo, escribes una
instrucción ("decora con tema espacial", "agrega detalles neón aquí"...) y el
mod se la manda a la API de Anthropic (Claude) para que proponga una lista de
objetos, y luego los coloca en el nivel.

## Requisitos

- [Geode CLI](https://docs.geode-sdk.org/getting-started/) instalado (`geode sdk install`)
- Un compilador de C++ (Visual Studio en Windows, clang en macOS)
- Una API key de Anthropic: créala en https://console.anthropic.com (sección "API Keys")

## Conseguir el .geode sin instalar un compilador (recomendado)

Este proyecto incluye `.github/workflows/build.yml`, que usa la acción
oficial de Geode para compilar el mod en la nube para Windows, macOS y
Android. No necesitas Visual Studio, clang ni nada instalado en tu PC:

1. Crea un repositorio en GitHub (puede ser privado) y sube esta carpeta
   completa (con `.github/` incluido).
2. Ve a la pestaña **Actions** del repositorio. El workflow "Build Geode Mod"
   arrancará solo al hacer push.
3. Cuando termine (unos minutos), entra a esa ejecución y descarga el
   artifact **"Build Output"**: es un zip que contiene el `.geode` ya listo.
4. Instala ese `.geode` arrastrándolo a la ventana de Geode, o copiándolo a
   la carpeta de mods de Geode y reiniciando el juego.

## Alternativa: compilar en tu propio PC

Si ya tienes Visual Studio (Windows) o Xcode/clang (macOS) instalados:

```bash
geode build
```

Esto genera el `.geode` dentro de `build/`. Instálalo arrastrándolo a la
ventana de Geode, o con:

```bash
geode install build/AutoDecorerIA.geode
```

## Configurar tu API key

1. Abre Geometry Dash, ve a la lista de mods de Geode.
2. Busca "The Auto Decorer IA" y entra a sus ajustes.
3. Pega tu API key en el campo correspondiente y elige el modelo
   (por defecto `claude-opus-5-5`; también puedes poner `claude-sonnet-5-5`
   o `claude-haiku-5-5` si quieres algo más barato/rápido).

## Usar

1. Abre un nivel en el editor.
2. Pulsa el botón "IA" en la barra de herramientas.
3. Escribe tu instrucción y pulsa "Decorar".

## Avisos importantes

- **Costo**: cada vez que pides una decoración se hace una llamada real a la
  API de Anthropic, que cobra por uso. Revisa los precios en
  https://docs.claude.com antes de usarlo mucho.
- **Tu API key es privada**: no la compartas ni la subas a ningún repositorio
  público. El mod solo la guarda localmente en la configuración de Geode.
- **La función `EditorUI::createObject`** usada para colocar objetos es una
  función interna de Geometry Dash expuesta por Geode; su firma exacta puede
  variar entre versiones del juego/SDK. Si al compilar da error en esa línea,
  escribe `editorUI->createObject(` en tu IDE con el SDK instalado para ver
  el autocompletado de la versión que tienes, y ajusta los argumentos.
- Este proyecto es un punto de partida funcional, no una app pulida: conviene
  probarlo primero en un nivel de prueba (por si la IA coloca algo raro, hay
  Ctrl+Z en el editor).
