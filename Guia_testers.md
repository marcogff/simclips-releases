# Guía para probar SimClips (beta)

**Versión 0.8.12 · noviembre 2026**

SimClips graba tus carreras de iRacing o Le Mans Ultimate y arma solo los reels con los mejores momentos (sobrepasos, peleas, trompos, la largada, la llegada...), con tu cámara, widgets, portada y el texto para el posteo.

Gracias por probarlo: tu feedback decide qué arreglamos primero. Leé esta guía una vez antes de empezar y dejala a mano mientras probás.

**Índice**

1. [Qué necesitás](#1-qué-necesitás)
2. [Instalar o actualizar](#2-instalar-o-actualizar)
3. [Primer arranque](#3-primer-arranque-la-bienvenida)
4. [Preparar OBS](#4-preparar-obs)
5. [Modo de uso, paso a paso](#5-modo-de-uso-paso-a-paso)
6. [Dónde queda todo](#6-dónde-queda-todo)
7. [Revisar y publicar](#7-revisar-y-publicar)
8. [Plantillas distintas en un mismo video](#8-plantillas-distintas-en-un-mismo-video)
9. [Coach, spotter y widgets](#9-coach-spotter-y-widgets)
10. [Ajustes útiles](#10-ajustes-útiles)
11. [Qué nos sirve que pruebes](#11-qué-nos-sirve-que-pruebes)
12. [Mandar feedback](#12-mandar-feedback)
13. [Si algo no anda](#13-si-algo-no-anda)
14. [Avisos y limitaciones](#14-avisos-y-limitaciones)
15. [Privacidad, actualizaciones y desinstalar](#15-privacidad-actualizaciones-y-desinstalar)

---

## 1. Qué necesitás

- **Windows 10 u 11 de 64 bits.** No hay versión para Mac ni Linux.
- **iRacing y/o Le Mans Ultimate.** Son los únicos sims soportados.
- **OBS Studio 28 o más nuevo** (gratis, [obsproject.com](https://obsproject.com/)). Con OBS 28 o 29 todo funciona, pero SimClips no puede cambiarte la carpeta de grabación: la cambiás vos en OBS. Con OBS 30 o más nuevo sí puede.
- **Placa de video NVIDIA (recomendado):** graba y arma los videos mucho más rápido. Con AMD o sin placa dedicada funciona, pero tarda más.
- **Lugar en el disco:** una carrera de 40 minutos en 1080p y 60 fps pesa entre 8 y 15 GB. Conviene un disco con 100 GB libres o más (mejor si no es el de Windows). Si el disco se llena en plena carrera, OBS corta y la grabación puede quedar rota.
- **Micrófono y cámara web (opcionales):** el micrófono sirve para detectar tus reacciones y la cámara web sale arriba en los reels.

## 2. Instalar o actualizar

### Primera vez

1. Bajá el instalador (`SimClips-Setup-0.8.12.exe`) desde [Releases](https://github.com/marcogff/simclips-releases/releases) y abrilo. No pide permisos de administrador.
2. Si Windows dice **"Windows protegió tu PC"**: tocá **Más información** y después **Ejecutar de todas formas**. Es normal: la beta todavía no tiene firma digital. Si tu antivirus pregunta, es el mismo caso; el instalador no lleva el código fuente.
3. Seguí el instalador (Siguiente). Te pregunta si querés un acceso directo en el escritorio y si querés que SimClips se abra con Windows (las dos son opcionales). Al terminar te deja abrir SimClips.

### Si ya tenés una versión anterior

> **Antes de actualizar, hacé una copia de tus datos.**
>
> 1. Apretá `Windows + R`, pegá `%LOCALAPPDATA%\SimClips` y dale Enter.
> 2. Copiá esa carpeta entera, por ejemplo al escritorio.
> 3. Cuando el instalador pregunte si querés **borrar tus datos**, contestá **No**.
>
> Esa carpeta guarda tu configuración, la caché, tu música y tu logo. Tus videos y reels no están ahí: quedan donde los tengas configurados y no se borran.
>
> La copia puede incluir datos privados (por ejemplo la contraseña de OBS): guardala vos y no se la mandes a nadie.

Las versiones nuevas también se instalan con un clic: SimClips revisa al abrirse y cada 12 horas, te avisa y, antes de instalar, verifica que el archivo sea idéntico al publicado.

### Verificar el instalador (opcional)

Cada versión publica en sus notas el código SHA-256 del instalador. Para comprobarlo, abrí PowerShell en la carpeta donde lo bajaste:

```powershell
Get-FileHash .\SimClips-Setup-0.8.12.exe -Algorithm SHA256
```

Si no coincide con el de las notas, no lo uses y avisanos.

## 3. Primer arranque: la bienvenida

Abrí OBS primero y después SimClips. La primera vez aparece una bienvenida que te lleva en pasos cortos (Atrás / Siguiente; podés saltear lo que no quieras y todo se cambia después en Ajustes):

- **Tu usuario (@) y el color de tu marca:** salen en los reels. Podés elegir otro color con la rueda o con su código `#RRGGBB`.
- **Conexión con OBS:** SimClips busca OBS en tu PC y, si lo encuentra, también encuentra la contraseña y la pone sola ("ENCONTRADO"). Si dice "OBS no responde": abrí OBS y activá **Herramientas > Configuración del servidor WebSocket > Habilitar**; después tocá Revisar de nuevo.
- **"Dejar OBS listo para SimClips":** un botón que revisa y ajusta OBS por vos (ver el punto 4). Conviene tocarlo.
- **Disco:** te dice en qué disco graba OBS y cuánto lugar libre queda. Si queda poco y hay otro disco con mucho más espacio, te ofrece pasar las grabaciones ahí (con OBS 30 o más nuevo).
- **Dónde van los reels:** por defecto en una carpeta `Reels`, al lado de cada grabación. Podés elegir otra carpeta.
- **iRacing:** revisa que esté instalado y si la telemetría a disco está activada. En pista, `Alt+L` la prende: así el análisis de vueltas tiene el mapa y la trazada exactos. Con Le Mans Ultimate no hace falta instalar nada.
- **Opciones:** armar también versiones horizontales para YouTube (tarda el doble), coach en práctica y spotter de estrategia en carrera.
- **Botón del volante (opcional):** un botón de tu volante para marcar un momento a mano.

Al final dice **"¡Listo para salir a pista!"**.

## 4. Preparar OBS

SimClips maneja OBS solo (empieza y corta la grabación), pero OBS tiene que estar abierto antes de largar la carrera y con el servidor WebSocket habilitado. El botón "Dejar OBS listo para SimClips" y la revisión de la bienvenida miran esto; si algo no te lo arregla solo, te dice qué cambiar.

| Qué | Cómo tiene que estar |
|---|---|
| **Video** | Resolución de salida 1920x1080 y 60 fps (Ajustes > Video). Con menos, el juego se ve borroso en el reel vertical. |
| **Formato de grabación** | `mkv` (así, si OBS o la PC se cuelga, no perdés la grabación). Con `mp4` el video se pierde si se corta. |
| **Audio del juego** | Tiene que existir y estar sin silenciar la fuente **Audio del escritorio** (Fuentes > + > Captura de salida de audio). Si no, el reel queda mudo y no se puede recuperar. |
| **Micrófono** | Con un micrófono en OBS, SimClips detecta tus reacciones. Sin micrófono no hay reacciones, pero todo lo demás anda. |
| **Pistas de audio** | La grabación guarda las pistas 1 y 2 (el juego y tu voz por separado). SimClips las activa solo; el modo Salida simple de OBS no separa la voz: pasalo a Avanzado si querés editar la voz aparte. |
| **Escena** | Lo mejor es **Captura de juego**: no se ve nada que pase encima. |
| **Replays de iRacing** | SimClips crea una escena aparte con solo el juego para grabar las repeticiones. Si falla, usa tu escena de siempre. |
| **Calidad** | Codificador de tu placa (NVENC en NVIDIA). SimClips te avisa si conviene cambiarlo y puede hacerlo. |

Si tenés OBS en otro idioma, los nombres de los menús cambian un poco, pero están en los mismos lugares.

## 5. Modo de uso, paso a paso

### Antes de correr

1. Abrí OBS y SimClips (los dos tienen que estar abiertos). Desde Inicio tenés el botón "Abrir el simulador". Podés dejar SimClips minimizado: sigue grabando solo.
2. Abrí iRacing o Le Mans Ultimate y entrá a la sesión como siempre.

### Durante la carrera

- No hagas nada especial: cuando larga, SimClips empieza a grabar solo (suenan dos notas suaves que suben) y marca los momentos leyendo la telemetría.
- Si activaste los widgets, el coach o el spotter, funcionan en vivo mientras corrés.
- Al terminar la carrera suenan las mismas dos notas pero bajando: cortó la grabación.

### Al terminar la carrera: los replays (solo iRacing)

Si querés las repeticiones con otras cámaras, tenés que esperar un rato después de la bandera:

1. **Bandera a cuadros:** terminá la vuelta y entrá a boxes como siempre.
2. **Salí del auto al garage, SIN salir de la sesión.** No toques "Salir" ni cierres iRacing: si salís de la sesión el replay se pierde y los reels salen solo con la cámara de tu auto. Suena un tono grave y largo que significa "salí al garage". Tenés 5 minutos para hacerlo; si no salís, arma los reels sin replays.
3. **Esperá los pitidos y no toques nada.** Cuando suenan dos notas iguales, SimClips maneja el replay de iRacing y graba cada momento desde otras cámaras (y desde el auto del rival). Dejá iRacing a la vista: no lo minimices, no muevas el mouse ni apretes teclas dentro del sim. Dura de 1 a 3 minutos como máximo.
4. **Después arma los reels.** Eso sí lo podés dejar corriendo: tarda según tu PC. Cuando terminan suenan tres notas que suben y te avisa en pantalla.

Otras cosas que conviene saber:

- Si no querés esperar, en Inicio tenés el botón **"Cortar los replays"**: deja de grabar las otras cámaras y arma los reels ya, con la cámara de tu auto.
- Si corrés otra carrera enseguida, el armado de reels se pausa mientras estás en pista y sigue cuando salís, así no te saca FPS.
- En **Le Mans Ultimate** no hay replays con otras cámaras: al terminar la carrera arma los reels directo con la grabación de tu cockpit.
- Si te olvidaste de algo: en Inicio, **"Procesar mi última grabación"** arma los reels de la última carrera, y **"+ Procesar un video"** te deja elegir cualquier video de OBS que tenga telemetría guardada.

### Los avisos sonoros

Se pueden bajar o apagar en Coach > En pista.

| Sonido | Qué significa |
|---|---|
| Dos notas que suben | Empezó a grabar |
| Las mismas bajando | Cortó la grabación |
| Un tono corto | Momento marcado |
| Tono grave y largo | Salí al garage |
| Dos notas iguales | Grabando replays: no toques iRacing |
| Tres notas que suben | Reels listos |
| Dos tonos graves repetidos | Hay un problema: mirá la app |

## 6. Dónde queda todo

- **La grabación de OBS:** en la carpeta de grabación de OBS (la que te mostró la bienvenida; también está en Ajustes > Grabación).
- **Los reels:** en una carpeta `Reels` al lado de la grabación, con una subcarpeta por carrera (fecha, hora y pista). Adentro están los reels verticales (1080x1920), el resumen, la portada y la miniatura, las imágenes para un carrusel de Instagram, la página con el análisis de tus vueltas y un archivo con los textos para publicar. Al terminar se abre la carpeta sola. Si usás varias plantillas, cada una queda en su propia subcarpeta.
- **Cuántos reels:** por defecto uno cada 3 minutos de carrera, entre 6 y 20, los mejores primero. Es una meta: si en la carrera hay pocos momentos buenos, salen menos reels. SimClips no repite el mismo momento para llegar al número.
- **Ojo con la grabación entera:** por defecto SimClips la guarda 3 días y después deja solo los momentos (2 a 5 % del tamaño) para no llenarte el disco. Si querés conservar la carrera completa, copiala antes o cambialo en Ajustes > Reels > "Después de armar, la grabación".
- **Tus ajustes y datos de SimClips:** en `%LOCALAPPDATA%\SimClips` (escribilo en la barra del Explorador de archivos).

## 7. Revisar y publicar

En **Carreras**, abrí la carrera y tocá un reel: se abre en el editor.

- **Cortar:** arrastrá sobre la tira de video. Se puede recortar mirando la carrera.
- **Texto, sonidos, filtros, música:** pestañas de la izquierda. Podés cambiar la frase del reel y el texto del posteo.
- **Cámaras:** en los momentos con replays podés elegir con qué cámara se ve cada tramo.
- **Más momentos:** elegir otros momentos de la carrera o **unir reels** en un solo video.
- **Rehacer:** arriba, para que salga con tus cambios. Lo que descartás o publicás le enseña a SimClips qué momentos te gustan.
- **Cancelar armado:** abajo, junto a la barra de progreso, corta lo que se está armando de esa carrera. Lo que ya se armó queda.
- **Publicar:** te abre TikTok o Instagram con el texto ya copiado (arrastrás el video y pegás), o te lo manda al celular con un QR. La subida directa todavía no está (ver avisos).

## 8. Plantillas distintas en un mismo video

Una plantilla es el diseño de un reel: formato, widgets, colores, portada. Podés tener varias (por ejemplo una vertical y una para stream) y mezclarlas.

- **Una plantilla distinta para cada clip:** en el panel derecho de cada reel, **"Plantilla de este clip"**. Elegís otra y se arma solo ese clip con ella. En la lista, cada clip muestra con qué plantilla está. Ahí mismo podés crear una plantilla nueva ("+ Nueva plantilla…") o retocar la actual ("Personalizar…").
- **Todos los clips con otra plantilla:** botón **"Otra plantilla…"** arriba a la derecha.
- **En un video unido:** abrí el video unido y tocá **"Plantilla y cámara de cada tramo…"** (o "Tramos del video unido…"). Elegís un tramo y, para cada uno, una **plantilla** y una **cámara** (la de su reel, el cockpit o una grabada), de forma independiente. Solo cuentan las plantillas del mismo tamaño que el video, porque los tramos se unen en un solo archivo.
- **Carrera editada para YouTube:** el botón **"Plantilla por tramo…"** te deja elegir una plantilla distinta para cada tramo (también del mismo tamaño).

> Estas funciones son nuevas. Si algo se ve raro o no se arma como esperabas, contanos: es justo lo que más queremos probar.

## 9. Coach, spotter y widgets

- **Coach (pestaña Coach):** analiza tus vueltas limpias contra tu mejor vuelta (o una de Garage 61), te dice dónde perdés tiempo y por qué, con el mapa y tu trazada (usa los `.ibt` de iRacing: activá la telemetría con `Alt+L` en pista). En práctica y clasificación te habla por voz después de cada curva y te dice el tiempo de cada vuelta.
- **Spotter de estrategia (iRacing, en carrera):** avisos por voz del combustible, cuándo parar y cuánto cargar. En Coach > Estrategia tenés la calculadora de combustible y el resumen de tus stints.
- **Widgets (Diseño > Widgets):** tabla, relativo, delta y combustible. Van en tus reels (Plantillas > Capas) y, si querés, encima de iRacing mientras manejás: tildá "Encima de iRacing", tocá "Ubicar", arrastralo adonde quieras y con la rueda del mouse lo achicás o agrandás. Para verlos encima, iRacing tiene que estar en ventana sin bordes (Windowed borderless).
- **En los reels verticales,** los widgets y tu cámara van en paneles arriba o abajo del juego, nunca encima: lo importante es la carrera. Con varias cámaras se agrupan de a dos arriba y las siguientes quedan abajo. Si la pista está muy llena (varias categorías), la tabla muestra solo lo que importa.
- **El overlay para el stream** (los widgets como fuente de navegador en OBS) todavía no está disponible: aparece en gris como "Próximamente".
- **Importante:** los widgets encima del juego se ven en tus capturas de pantalla, pero no quedan en lo que graba OBS durante la carrera; en los reels salen igual porque SimClips los dibuja al armarlos. Cada widget usa un poco de la PC: prendé solo los que mirás.
- **¿Ya usás CrewChief u otro spotter?** Apagá el coach y el spotter de SimClips (Ajustes > General > Qué usás) así no hablan dos a la vez.

## 10. Ajustes útiles

| Dónde | Qué hace |
|---|---|
| **General > Qué usás** | Prende o apaga cada función. **Modo liviano: sólo reels** apaga coach, spotter, análisis, replays, overlay y widgets, y usa menos memoria y procesador ("Prender todo" lo vuelve atrás). Pasá el mouse por una función para ver qué hace. |
| **General > Tu cuenta** | Idioma (español o inglés) y tu @. |
| **General > Arranque** | Abrir con Windows, qué pasa al cerrar la ventana (minimizar, esconder al lado del reloj, salir o preguntar) y letra más grande para leer desde el asiento. |
| **General > Rendimiento** | Apagar animaciones, miniaturas o limitar la lista a las últimas 30 carreras; widgets más livianos. Se aplica al instante. |
| **Grabación > Replays de iRacing** | Prender o apagar los replays, elegir las cámaras (TV, etc.), cuántos minutos esperar que salgas al garage (5 por defecto) y el tope de grabación de tomas (3 minutos). |
| **Grabación > Mientras armo los reels** | Pausar el armado mientras estás en pista o transmitiendo en vivo, y cuántos reels arma a la vez. |
| **Coach > En pista** | Sonidos de aviso (volumen de cada uno) y botón del volante. |
| **Plantillas** | Diseño de los reels: formatos, capas, fuente, portada. |

## 11. Qué nos sirve que pruebes

- **Instalar o actualizar y la bienvenida:** ¿se entendió sin ayuda? ¿Conectó OBS solo? Si actualizaste, ¿se mantuvieron tus ajustes?
- **Una carrera entera de punta a punta,** con replays si corrés en iRacing: ¿salieron los reels? ¿notás bajones de FPS?
- **Los dos casos de replays:** esperando los pitidos y con "Cortar los replays".
- **Editar un reel y rehacerlo.**
- **Probar plantillas:** poner una plantilla distinta a un clip, y en un video unido una plantilla y una cámara distintas por tramo. ¿Quedó como esperabas?
- **Cancelar un armado** a mitad de camino: ¿cortó bien y quedó todo usable?
- **Coach y spotter por voz:** ¿se escuchan bien y a tiempo? (combustible, cuándo parar)
- **Widgets en pantalla** (relativo y tabla): ¿se leen bien? ¿aparece la bandera negra o sanción de un rival?
- **Publicar un reel:** ¿lo subirías tal cual?
- **Mandarnos feedback,** aunque sea "todo bien".

## 12. Mandar feedback

No hace falta ser técnico ni ordenar nada: contanos lo que viste, como te salga. Hay dos caminos y los dos sirven.

### A) Desde la app (recomendado, así llegan los datos técnicos)

- Botón **Enviar feedback** (barra de la izquierda). Se abre un solo cuadro de texto con las áreas de SimClips ya escritas (instalar, grabación, reels, editor, coach, widgets, diseño, publicar y otra).
- Escribí debajo de las que quieras: lo que falla, lo que falta o lo que te gusta. Las que dejes vacías no se mandan. Si preferís, borrá todo y escribí o pegá tu texto de corrido: también sirve.
- Con el botón **"Ver qué se manda"** ves exactamente qué sale. Se manda directo, con unos datos técnicos (versión, Windows, placa de video) y sin contraseñas, y te avisa "Tu comentario llegó". Si no puede, abre el formulario con tu texto ya copiado.
- Además guarda en tu escritorio un paquete `.zip` con tiempos y fallas de la app, sin datos personales y sin mandarse solo: pasáselo a Marco por el chat. Podés abrirlo (son archivos de texto) y borrar lo que no quieras mandar. Ayuda mucho cuando algo anda lento o se trabó.

### B) Directo a Marco (por mensaje, cuando quieras)

- Escribile por el mismo chat por donde te pasó SimClips (Instagram: [@marcograffi_racing](https://www.instagram.com/marcograffi_racing)), o por el [formulario](https://forms.gle/5M6qxTMcAyARh3pg9).
- Sirve para todo: un bug, una idea suelta, una duda de cómo se usa, o contar cómo te fue. Podés mandar audios, capturas de pantalla o un video corto del problema.
- Si algo falla, contanos qué estabas haciendo, en qué sim y en qué pista. Con eso alcanza.

## 13. Si algo no anda

| Problema | Qué hacer |
|---|---|
| **No grabó la carrera** | Revisá que OBS estuviera abierto antes de largar y que SimClips diga que OBS está conectado (Inicio). Si no conecta: OBS > Herramientas > Configuración del servidor WebSocket > Habilitar. |
| **El reel quedó mudo** | OBS tiene que capturar el "Audio del escritorio" y no estar silenciado. Eso no se puede arreglar después: corregilo para la próxima carrera. |
| **No salieron las otras cámaras** | Casi siempre: no saliste al garage a tiempo (5 minutos), saliste de la sesión, cerraste iRacing o tocaste el sim mientras grababa. La próxima, esperá los pitidos y no toques nada. |
| **Tardó mucho en armar** | Es normal en PCs sin placa NVIDIA o si corriste otra carrera (se pausa mientras estás en pista). Probá el Modo liviano (Ajustes > General > Qué usás). |
| **Se ve la pantalla entera o notificaciones** | Tu escena de OBS captura la pantalla. Cambiala a Captura de juego. |
| **No sale mi cámara web** | En OBS, la cámara tiene que estar dentro del lienzo (no afuera del borde). |
| **Se llenó el disco / OBS cortó** | Pasá las grabaciones a un disco con más lugar (la bienvenida y Ajustes te lo proponen) y borrá grabaciones viejas. |
| **El coach habla dos veces** | Si usás otro spotter, apagá el de SimClips (Ajustes > General > Qué usás). |
| **Los widgets no se ven encima del juego** | iRacing tiene que estar en ventana sin bordes, y el widget tildado en Diseño > Widgets > "Encima de iRacing". |
| **Se está armando algo y no quiero esperar** | Tocá **Cancelar armado** (abajo, junto a la barra de progreso). |
| **Cualquier otra cosa** | Mandá feedback desde la app y pasanos el `.zip` del escritorio, o escribile directo a Marco (punto 12). |

## 14. Avisos y limitaciones

Conviene saberlo antes de empezar:

- **Es una beta:** no borres grabaciones importantes hasta ver que los reels salieron bien.
- **Las repeticiones con otras cámaras llevan espera:** solo iRacing, hay que salir al garage sin salir de la sesión y esperar a que termine de grabarlas antes de que se armen los reels (ver el punto 5).
- **Streaming / transmisión en vivo:** SimClips no está pensado para usarse mientras transmitís. El armado de reels se pausa mientras estás en pista o en vivo, y arranca cuando terminás. No lo probamos con stream en simultáneo; si transmitís, puede bajar los FPS.
- **Solo iRacing y Le Mans Ultimate.** Otros sims no están soportados.
- **Solo iRacing:** repeticiones con otras cámaras, banderas y sanciones de rivales en los widgets, y spotter de combustible. En Le Mans Ultimate los reels salen de la grabación del cockpit.
- **Diferencias y ganancia de iRating:** las diferencias de tiempo en la tabla y el relativo son estimadas, y la ganancia de iRating es un cálculo aproximado (puede diferir unos puntos del oficial).
- **Sonido:** el audio del juego sale de OBS. Revisá que OBS capture el "Audio del escritorio"; si no, el reel queda mudo y no se puede recuperar.
- **Subida directa a YouTube, TikTok e Instagram:** todavía no está. En el menú Publicar aparece en gris como "Próximamente". Por ahora, Publicar te abre la página con el texto copiado y el video lo arrastrás vos.
- **Overlay para el stream:** también "Próximamente".
- **Instalador sin firma:** Windows va a mostrar el aviso de SmartScreen la primera vez (ver punto 2).
- **La grabación entera se borra a los 3 días** (quedan los momentos), salvo que lo cambies en Ajustes.
- **PC justa:** Ajustes > General > Qué usás > "Modo liviano" deja solo los reels.

## 15. Privacidad, actualizaciones y desinstalar

- **Todo queda en tu PC.** No hay cuentas ni servidores de SimClips. Nada se publica solo y el paquete `.zip` de diagnóstico no se manda solo. Lo único que sale de tu PC es lo que mandás vos con "Enviar feedback" y, para las actualizaciones, la consulta a GitHub de si hay una versión nueva.
- **Antes de publicar, mirá el reel:** puede verse tu cara, oírse tu voz y leerse nombres de otros pilotos.
- **Actualizaciones:** automáticas con un clic (también en Ajustes > General > Acerca de > Buscar actualizaciones). Acordate de la copia de `%LOCALAPPDATA%\SimClips` del punto 2.
- **Desinstalar:** Configuración de Windows > Aplicaciones > SimClips > Desinstalar. Te pregunta si querés borrar también tus ajustes, registros y modelos descargados. Tus grabaciones y reels no se borran nunca.

---

*SimClips es un proyecto independiente de Marco Graffi y no está afiliado a iRacing, Le Mans Ultimate, OBS Studio ni Garage 61. Más información, licencia y avisos en el [README](README.md).*
