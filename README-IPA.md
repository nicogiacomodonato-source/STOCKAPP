# STOCKAPP · Generador de .IPA para iPhone

Este paquete contiene todo el proyecto **Capacitor iOS** listo para compilar un archivo `.ipa` instalable en iPhone.

## Opción A: Generar el `.ipa` gratis sin tener Mac (GitHub Actions)

1. Crea un repositorio en GitHub (puede ser privado) y sube todos los archivos de esta carpeta.
2. En GitHub, entra a la pestaña **Actions** y selecciona **Build iOS IPA** → **Run workflow** (o haz push a `main`).
3. Espera ~3–5 minutos a que macOS en la nube compile el proyecto con Xcode.
4. Descarga el artefacto **MiPapeleria-ipa** (contiene `MiPapeleria.ipa`).
5. Instala `MiPapeleria.ipa` en tu iPhone usando **AltStore**, **Sideloadly** o **Apple Configurator**.

## Opción B: Compilar directamente en Mac con Xcode

```bash
npm install
npx cap add ios
npx cap sync ios
npx cap open ios
```

En Xcode:
1. Selecciona tu equipo en **Signing & Capabilities** (puedes usar tu Apple ID personal gratuito).
2. Conecta tu iPhone por cable y presiona **Run** (▶) o ve a **Product → Archive → Distribute App** para exportar el `.ipa`.
