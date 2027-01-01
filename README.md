<p align="center">
  <a href="https://github.com/JugoLoco/Perfect-Stems-App/releases/latest"><img src="imagenes/encabezado.png" alt="Perfect Stems: una grabación entra y sale separada en pistas" width="100%"></a>
</p>

<h3 align="center">Separá una canción o una batería en pistas, sin salir de tu DAW</h3>

<p align="center">
  Plugin VST3 para Windows, Linux y Mac, gratis. Trabaja en tu PC: tu audio no se sube a ningún lado.
</p>

<p align="center">
  <a href="https://github.com/JugoLoco/Perfect-Stems-App/releases/latest"><img src="imagenes/descargar.png" alt="Descargar" height="54"></a>
  &nbsp;
  <a href="https://cafecito.app/jugoloco"><img src="imagenes/cafecito.png" alt="Invitar un cafecito" height="54"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/para-Windows%2C%20Linux%20y%20Mac-5ce1ff?style=flat-square&labelColor=0d1233" alt="Para Windows, Linux y Mac">
  <img src="https://img.shields.io/badge/formato-VST3-c58bff?style=flat-square&labelColor=0d1233" alt="Formato VST3">
  <img src="https://img.shields.io/badge/versi%C3%B3n-1.0-6bffb8?style=flat-square&labelColor=0d1233" alt="Versión 1.0">
  <img src="https://img.shields.io/badge/precio-gratis-ffc857?style=flat-square&labelColor=0d1233" alt="Gratis">
</p>

<p align="center">
  <a href="#qué-separa">Qué separa</a> ·
  <a href="#cómo-se-usa">Cómo se usa</a> ·
  <a href="#instalar">Instalar</a> ·
  <a href="#preguntas-comunes">Preguntas</a> ·
  <a href="#privacidad">Privacidad</a> ·
  <a href="#versiones">Versiones</a> ·
  <a href="#derechos-y-créditos">Créditos</a> ·
  <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="imagenes/pistas.png" alt="La ventana de Perfect Stems con una batería separada en siete pistas, cada una con su audio y su MIDI" width="860"><br>
  <sub>Una batería grabada con un micrófono aéreo, separada por piezas. Las rayitas verdes son los golpes que pasó a MIDI.</sub>
</p>

## Qué separa

| Tema completo | Batería sola |
|---|---|
| Voz | Bombo |
| Guitarras y bajo | Redoblante |
| Piano y órgano | Cada tom por separado |
| Vientos, como saxo y trompeta | Hi-hat |
| Batería, también por piezas | Platillos |

**Batería sola** es para una toma con micrófonos aéreos. Si se cuela la banda, la aparta en otra pista usando también el motor principal.

## Qué tiene

- **MIDI de la batería:** una nota por golpe, con su fuerza y su nota General MIDI, para samplear o reemplazar.
- **El mismo formato que tu original:** pistas en .wav, con los mismos bits, la misma frecuencia y el mismo largo.
- **Busca el audio solo:** encuentra en tu proyecto el archivo de la pista, sin reproducirlo.
- **Todo o un pedazo:** marcás en la onda qué usar y qué dejar en silencio.
- **Sin límite de duración:** trabaja por partes. Si la frenás o se corta la luz, sigue desde ahí.
- **Menos reverb:** la dejás, la sacás suave o la sacás fuerte.
- **GPU, CPU o las dos:** elige lo más rápido para tu PC, y descansa cuando la GPU se calienta.
- **Se actualiza sola:** baja la versión nueva, comprueba que sea la verdadera y la instala cuando cerrás el DAW. Se puede apagar.

## Cómo se usa

1. **Poné Perfect Stems en la pista** que querés separar. Busca solo el audio.
2. **Elegí Tema completo o Batería sola** y tocá **Separar**. Lo demás ya viene en lo recomendado.
3. **Llevá las pistas a tu proyecto:** arrastralas, o en Cubase tocá **Enviar a Cubase**.

<p align="center">
  <img src="imagenes/elegir.png" alt="La pantalla para elegir qué parte del audio separar, con dos pedazos marcados sobre la onda" width="760"><br>
  <sub>Si no querés separar todo, arrastrá sobre la onda. Lo que no marcás queda en silencio y en su lugar.</sub>
</p>

El plugin trae una guía con dibujos: tocá el logo de JugoLoco, abajo a la derecha.

## Instalar

Todo se baja de la [última versión](https://github.com/JugoLoco/Perfect-Stems-App/releases/latest). Elegí el archivo de tu sistema:

| Sistema | Archivo |
|---|---|
| **Windows** | `Perfect-Stems-1.0.0.exe` |
| **Linux** | `Perfect-Stems-1.0.0-linux-x86_64.run` |
| **Mac** | `Perfect-Stems-1.0.0-mac.pkg` |

> [!NOTE]
> Windows, Linux y Mac están probados. Lo que falta revisar en cada uno está en [Qué se probó](#qué-se-probó).

### Windows

1. **Bajá el instalador** `.exe`.
2. **Cerrá tu DAW y abrí el instalador.** El plugin queda en la carpeta donde los programas buscan los VST3.
3. **Abrí tu DAW y poné Perfect Stems en una pista.** La primera vez elegís qué motores bajar y en qué carpeta.

> [!IMPORTANT]
> Windows va a avisar que no conoce el programa, porque no tiene firma paga. Bajalo solo de esta página, compará su huella SHA-256 con la publicada, y ahí tocá **Más información** y **Ejecutar de todas formas**.

### Linux

1. **Bajá el archivo** `.run` y cerrá tu DAW.
2. **Abrí una terminal** en la carpeta donde quedó y escribí:
   ```
   sh Perfect-Stems-1.0.0-linux-x86_64.run
   ```
3. **Abrí tu DAW y poné Perfect Stems en una pista.** La primera vez elegís qué motores bajar.

Queda en la carpeta `.vst3` de tu usuario y no pide clave de administrador. En Reaper, **Enviar a Reaper** suma las pistas en su lugar. En los demás, las arrastrás.

### Mac

1. **Bajá el archivo** `.pkg`, cerrá tu DAW y abrilo. Tu Mac va a avisar que Apple no pudo comprobarlo, porque no lleva la firma paga de Apple. Cerrá ese aviso.
2. **Abrí Configuración del Sistema, Privacidad y seguridad,** y tocá **Abrir de todos modos**. El botón está durante una hora después del aviso, y puede pedirte tu clave. Hacelo solo si lo bajaste de esta página.
3. **Seguí los pasos del instalador.** Queda en la carpeta de plugins de tu usuario.
4. **Abrí tu DAW y poné Perfect Stems en una pista.** Logic y GarageBand no usan VST3.

### Los motores

<p align="center">
  <img src="imagenes/motores.png" alt="La lista de motores para bajar, con lo que hace cada uno, cuánto pesa y de dónde viene" width="760"><br>
  <sub>Antes de bajar ves para qué sirve cada motor, cuánto pesa y de dónde viene.</sub>
</p>

### Qué necesitás

| Parte | Qué hace falta |
|---|---|
| **Windows** | 10 u 11 de 64 bits |
| **Linux** | De 64 bits (x86_64): Ubuntu 22.04, Debian 12, Fedora 36 o más nuevos |
| **Mac** | macOS 13 o más nuevo, con procesador Apple o Intel |
| **Programa** | Un DAW que use VST3 |
| **Disco** | De 1,5 a 4 GB, según los motores que elijas |
| **GPU** | Conviene. Con DirectX 12 en Windows, con Vulkan en Linux, y en Mac con procesador Apple y macOS 14. Sin ella anda con la CPU, mucho más lento |
| **Internet** | Para bajar los motores y para buscar versiones nuevas |

## Qué esperar

- **Lo que mejor sale en batería:** bombo, redoblante y toms.
- **Lo que más cuesta:** hi-hat y platillos se mezclan un poco entre sí.
- **Reverb:** sacarla fuerte acorta las notas largas y puede sumar un soplido. En suave casi no se nota.
- **MIDI:** si tu proyecto cambia de tempo, desde ahí se corre. La ventana te avisa.

## Qué se probó

| Sistema | Probado | Falta probar |
|---|---|---|
| **Windows** | Cubase 15 | Otros DAW |
| **Linux** | En Ubuntu 24.04, con la CPU: el probador oficial de VST3 de Steinberg, la ventana, separar, arrastrar, guardar, instalar, actualizar y sacar | La voz sin reverb, la placa de video y cada DAW, Reaper incluido |
| **Mac** | En macOS 15, con procesador Apple y con Intel: el probador oficial de VST3 de Steinberg, la ventana, separar una batería, instalar y actualizar | Cada DAW, Cubase y Reaper incluidos, los demás motores y otras versiones de macOS |

Si algo no te anda, [abrí un aviso](https://github.com/JugoLoco/Perfect-Stems-App/issues) y adjuntá el registro. Lo encontrás en **Ver registro**.

## Preguntas comunes

<details>
<summary><b>¿Mi audio se sube a internet?</b></summary>
<br>

No. Todo se separa en tu computadora. Internet se usa para dos cosas: bajar los motores, una vez, y buscar versiones nuevas del programa.
</details>

<details>
<summary><b>¿Cómo se actualiza?</b></summary>
<br>

Al abrir tu DAW y una vez por día, Perfect Stems se fija en esta página si hay una versión nueva. Si la hay, la baja, comprueba que sea la verdadera y la instala cuando cerrás el DAW, en lugar de la anterior. Windows puede pedirte permiso.

No toca tus proyectos, tus pistas ni los motores, y no manda tu audio ni datos tuyos.

Para apagarlo, tocá el logo de JugoLoco y destildá **Actualizarse sola**.
</details>

<details>
<summary><b>¿Cuánto tarda?</b></summary>
<br>

Depende de tu PC. La primera vez mide la tuya con un pedazo de tu audio, y desde ahí te dice cuánto falta. Solo con CPU medimos unos 5 minutos por cada minuto de audio, en una de 4 núcleos.
</details>

<details>
<summary><b>¿Anda sin GPU?</b></summary>
<br>

Sí, con la CPU. Suena igual y tarda mucho más.
</details>

<details>
<summary><b>¿Qué Cubase hace falta para Enviar a Cubase?</b></summary>
<br>

Cubase Pro o Artist, desde la versión 14.0.20. En las demás, y en otros DAW, arrastrás las pistas al proyecto. En Linux no hay Cubase: está **Enviar a Reaper**.
</details>

<details>
<summary><b>Instalé el plugin y mi DAW no lo muestra</b></summary>
<br>

Cerralo y volvé a abrirlo. En Cubase, mirá en **Estudio**, **Gestor de plug-ins VST**, y fijate también en la lista de bloqueados.
</details>

<details>
<summary><b>Se cortó la bajada de los motores</b></summary>
<br>

Reintenta sola y sigue desde donde quedó, aunque cierres el DAW o apagues la PC.
</details>

<details>
<summary><b>¿Cómo lo saco?</b></summary>
<br>

- **Windows:** desde **Configuración**, **Aplicaciones**, **Perfect Stems**.
- **Linux:** `sh Perfect-Stems-1.0.0-linux-x86_64.run --sacar`
- **Mac:** borrá `Perfect Stems.vst3` de `~/Library/Audio/Plug-Ins/VST3`.

Los motores quedan en la carpeta que elegiste. Antes de borrarla, guardá las pistas que tengas adentro.
</details>

¿Encontraste una falla o tenés una idea? [Abrí un aviso](https://github.com/JugoLoco/Perfect-Stems-App/issues).

## Privacidad

- **Tu audio no sale de tu computadora.** No hay cuentas, anuncios ni estadísticas.
- **Internet se usa para dos cosas:** bajar los motores de donde los publican sus autores y fijarse en esta página si hay una versión nueva.

## Versiones

| Versión | Fecha | Qué trae |
|---|---|---|
| **1.0** | 28 de diciembre de 2026 | Primera versión pública, para Windows, Linux y Mac |

El detalle de cada una y sus huellas SHA-256 están en [Versiones publicadas](https://github.com/JugoLoco/Perfect-Stems-App/releases).

## Derechos y créditos

© 2026-2027 JugoLoco. Todos los derechos reservados. Perfect Stems es gratis para usar. El programa y su código no se pueden modificar, vender ni volver a publicar sin permiso. Viene sin garantía.

**Los motores son de otros autores y no vienen con el programa.** El plugin los baja de donde fueron publicados. Perfect Stems existe gracias a ellos.

- **Principal, BS-RoFormer SW:** compartido por jarredou. La red es de lucidrains y ByteDance. Viene de [intersect-stem-models](https://github.com/tucktuckg00se/intersect-stem-models).
- **Batería, DrumSep:** de aufr33 y jarredou. La red es de KUIELab. Viene de [mdxnet-infer](https://github.com/openmirlab/mdxnet-infer), de openmirlab.
- **Vientos y órgano, MVSep Mega 53:** de Roman Solovyev (ZFTurbo) y MVSep. Viene de [intersect-stem-models](https://github.com/tucktuckg00se/intersect-stem-models).
- **Voz sin reverb, dereverb_room:** de anvuew, en la versión de audiojs. Viene de [dereverb-room](https://huggingface.co/audiojs/dereverb-room).

**Qué permite cada motor.** Que el programa sea gratis no da permiso para usar los motores en trabajos pagos. Esto es lo que publican sus páginas, visto el 27 de diciembre de 2026:

| Motor | Condiciones |
|---|---|
| **Principal** | No encontramos una licencia publicada |
| **Batería** | Sin licencia de sus autores. openmirlab pide usarlo solo sin fines comerciales |
| **Vientos y órgano** | Su página no aclara la licencia |
| **Voz sin reverb** | GPL-3.0 |

Si vas a usar las pistas en un trabajo pago, pedile permiso antes al autor del motor.

Si sos autor de alguno y querés que cambie algo, [abrí un aviso](https://github.com/JugoLoco/Perfect-Stems-App/issues).

Las demás partes de otros autores, con sus licencias, se ven en el plugin, en Acerca de. VST y Cubase son marcas de Steinberg Media Technologies GmbH, que no participa en este proyecto.

## Apoyar

Perfect Stems es gratis para todos y se mantiene con donaciones. La donación es por el programa, no por los motores, que son de sus autores y también son gratuitos.

<p align="center">
  <a href="https://cafecito.app/jugoloco"><img src="imagenes/cafecito.png" alt="Invitar un cafecito" height="54"></a>
</p>

<p align="center"><sub>Hecho por JugoLoco</sub></p>
