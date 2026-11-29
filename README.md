SimClips (beta)
Español

Reels automáticos de tus carreras de iRacing y Le Mans Ultimate.

Grabás con OBS y, cuando termina la carrera, SimClips ya cortó los mejores momentos (sobrepasos, peleas, trompos, largada y llegada), con tu cámara, replays desde otras cámaras, widgets, portada y texto para publicar. Salen en vertical para Reels, TikTok y Shorts, y la carrera completa editada para YouTube.

Todo corre en tu PC: sin cuentas ni servidores. Este repositorio solo publica las versiones; no hay código fuente acá.

Instalar
Abrí la sección Releases y elegí la versión más nueva (las betas figuran como "Pre-release").
Bajá el instalador de esa versión y ejecutalo. No pide permisos de administrador.
Abrí OBS y después SimClips. La pantalla de bienvenida encuentra la conexión con OBS, te deja elegir un diseño y revisa que todo esté listo.

Requisitos: Windows 10 u 11 (64 bits), iRacing o Le Mans Ultimate y OBS Studio 30 o más nuevo. Se recomienda una placa NVIDIA.

Verificar el instalador

La beta todavía no tiene firma digital, así que Windows puede mostrar un aviso de SmartScreen la primera vez ("Más información" > "Ejecutar de todas formas"). Cada versión publica en sus notas el SHA-256 del instalador. Antes de abrirlo, comprobalo en PowerShell:

Get-FileHash .\NombreDelInstalador.exe -Algorithm SHA256

Si el resultado no coincide con el de las notas, no lo uses y avisanos.

Qué datos usa y qué se manda
Telemetría local: SimClips lee en tu PC los datos de carrera que cada simulador ofrece a herramientas externas. No modifica archivos del juego.
Nada se manda solo. Los datos de uso quedan en tu PC. Solo se envía algo cuando apretás Enviar feedback: tu texto y, si dejás la casilla tildada, la versión, tu Windows, tu placa de video y los últimos errores de la app, sin contraseñas, mails, rutas ni tokens. Antes de enviar podés ver exactamente qué se manda con "Ver qué se manda".
Conexiones a internet: la app consulta este repositorio al abrirse y cada 12 horas para ver si hay una versión nueva. Si activás la voz natural del coach, descarga el motor Piper (GitHub) y las voces (Hugging Face). Si conectás YouTube, Garage 61 u otros servicios, la app habla con ellos con tus propias credenciales, que quedan guardadas en tu PC.
Contanos qué anda y qué no

Desde la app: Inicio > Enviar feedback. O por el formulario.

Actualizaciones

Si hay una versión nueva, la app te avisa y la instala con un clic. Antes de instalar verifica el SHA-256 del archivo contra el publicado en el release.

Avisos
Marcas: iRacing.com™ es una marca de iRacing.com Motorsport Simulations. Le Mans Ultimate, OBS Studio y Garage 61 son marcas de sus respectivos dueños. SimClips es un proyecto independiente: no está afiliado, avalado ni patrocinado por ninguno de ellos.
Software de terceros incluido o usado:
FFmpeg (licencia GPL-3.0; build de gyan.dev que se distribuye junto con la app, código fuente en ffmpeg.org).
Qt para Python (PySide6) (LGPL).
Piper (MIT) y sus voces, cada una con su propia licencia.
Cliente de obs-websocket (Apache-2.0) y pyLMUSharedMemory.
Licencia de SimClips: © Marco Graffi. Todos los derechos reservados. Uso gratuito durante la beta; no se permite redistribuir el instalador, descompilarlo ni copiarlo.
English

Automatic reels from your iRacing and Le Mans Ultimate races.

You record with OBS and, when the race ends, SimClips has already cut the best moments (overtakes, battles, spins, the start and the finish), with your webcam, replays from other cameras, widgets, a cover and the post text. They come out vertical for Reels, TikTok and Shorts, plus the full edited race for YouTube.

Everything runs on your PC: no accounts or servers. This repository only publishes releases; there is no source code here.

Install
Open the Releases section and pick the newest version (betas are marked "Pre-release").
Download that version's installer and run it. It does not ask for administrator rights.
Open OBS, then SimClips. The welcome screen finds the OBS connection, lets you pick a layout and checks that everything is ready.

Requirements: Windows 10 or 11 (64-bit), iRacing or Le Mans Ultimate, and OBS Studio 30 or newer. An NVIDIA card is recommended.

Verify the installer

The beta is not digitally signed yet, so Windows may show a SmartScreen notice the first time ("More info" > "Run anyway"). Each version lists the installer's SHA-256 in its notes. Before opening it, check it in PowerShell:

Get-FileHash .\InstallerName.exe -Algorithm SHA256

If the result does not match the one in the notes, do not use it and let us know.

What data it uses and what is sent
Local telemetry: SimClips reads, on your PC, the race data that each simulator offers to external tools. It does not modify game files.
Nothing is sent on its own. Usage data stays on your PC. Something is only sent when you press Send feedback: your text and, if you leave the box ticked, the version, your Windows, your video card and the app's latest errors, with no passwords, emails, paths or tokens. Before sending you can see exactly what goes out with "See what is sent".
Internet connections: the app checks this repository when it opens and every 12 hours to see if there is a new version. If you turn on the natural coach voice, it downloads the Piper engine (GitHub) and the voices (Hugging Face). If you connect YouTube, Garage 61 or other services, the app talks to them with your own credentials, which stay on your PC.
Tell us what works and what doesn't

From the app: Home > Send feedback. Or through the form.

Updates

If there is a new version, the app tells you and installs it in one click. Before installing it verifies the file's SHA-256 against the one published in the release.

Notices
Trademarks: iRacing.com™ is a trademark of iRacing.com Motorsport Simulations. Le Mans Ultimate, OBS Studio and Garage 61 are trademarks of their respective owners. SimClips is an independent project: it is not affiliated with, endorsed by or sponsored by any of them.
Third-party software included or used:
FFmpeg (GPL-3.0 license; gyan.dev build shipped with the app, source code at ffmpeg.org).
Qt for Python (PySide6) (LGPL).
Piper (MIT) and its voices, each with its own license.
obs-websocket client (Apache-2.0) and pyLMUSharedMemory.
SimClips license: © Marco Graffi. All rights reserved. Free to use during the beta; you may not redistribute the installer, decompile it or copy it.
