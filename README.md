# Quiniela con datos

Aplicación web y datos semanales de la quiniela de Raúl: partidos reales,
probabilidades 1-X-2, boleto marcado estilo justificante, generador de
combinaciones por presupuesto, pleno al 15 e historial guardado.

- **Web:** https://raulmartinezdiaz81-oss.github.io/quiniela-con-datos/
- **Datos de la jornada (los descarga la APK):**
  https://raulmartinezdiaz81-oss.github.io/quiniela-con-datos/jornada.json
- **APK Android:** `es.raul.quinielacondatos`. Al abrirse intenta descargar
  `jornada.json` de la dirección anterior; si lo consigue y es válido muestra
  la jornada nueva sin reinstalar, y si no hay red usa la jornada incluida
  en la propia APK.

## Estructura

- `index.html` — la aplicación web completa (boleto/justificante, partidos,
  generador y comprobador). Lleva la jornada incrustada como respaldo y
  también descarga `jornada.json` al abrirse.
- `premios.json` — escrutinios reales de las últimas jornadas completadas
  (premio por acertante y acertantes por categoría), para la sección
  «Premios de las 3 últimas jornadas», destacando en grande el dinero por acertante de las 3 últimas jornadas completadas y dejando las anteriores como histórico; se actualiza cada semana. Incluye también el bloque «Premios Elige 8» (campo `elige8` por jornada: aciertos que cobraron, acertantes, premio por acertante y recaudación propia del Elige 8 si consta; si no consta, `null` y la app muestra «no publicada»).
- `jornada.json` — datos de la jornada actual en el formato exacto que
  espera la APK (mismo formato que el objeto `JORNADA` de `index.html`).
- `docs/modelo.md` — descripción del modelo por capas.

## Actualización semanal

Cada semana, antes del cierre de la jornada (el día antes del primer
partido: viernes/sábado en jornadas de fin de semana, lunes/martes en
jornadas entre semana), Kira:

1. Busca la jornada nueva en Loterías y comprueba los 14 partidos y el
   pleno al 15, con fechas, horarios y cierre.
2. Recoge datos reales: forma y clasificación, porcentajes de mercado de
   las casas y modelo de fuerza, citando fuentes y fecha de comprobación.
   Lo que no se pueda verificar (porcentaje del público LAE, lesiones,
   xG) se marca como no disponible, no se inventa.
3. Recalcula las probabilidades 1-X-2 y los marcadores del pleno.
4. Actualiza `jornada.json` y el bloque `JORNADA` incrustado en
   `index.html`, y sube los cambios a este repositorio.
5. Comprueba que la web y `jornada.json` responden en GitHub Pages, para
   que la APK instalada descargue la jornada nueva al abrirse.
6. Resultados para app y widget: cada partido de `jornada.json` lleva
   `resultado` (`estado`: pendiente/en_juego/final, `marcador`, `signo`,
   `minuto`) y el pleno igual; actualiza `resultadosActualizado` con la
   fecha/hora al publicar resultados. El widget Android descarga
   `jornada.json` cada 30 min y muestra hora, signo marcado, E8 y
   resultado/estado. No inventar resultados.
7. Bote de la jornada nueva: rellena `bote` en `jornada.json` y en el bloque
   `JORNADA` de `index.html` desde el escrutinio oficial de la jornada
   anterior (importe en euros que arrastra la jornada; `0` = sin bote;
   `null` = por confirmar, con la explicación en `boteNota`). El bote se
   muestra en General y en el Panel de apuesta y se suma solo a la
   estimación del Pleno al 15, nunca a las categorías de 10 a 14.
8. Añade el escrutinio real de la jornada anterior a `premios.json`, incluido el Elige 8 (`elige8`), de forma que la sección Premios muestre siempre las 3 últimas jornadas completadas y los premios Elige 8 de esas mismas jornadas.
7. Compara la jornada anterior con lo que predijo el modelo, para ir
   ajustando los pesos.

La aplicación es ayuda estadística: no garantiza premios. Juega con
responsabilidad.

## Imprimir el boleto (chuleta)

Botón «🖨 Imprimir boleto» debajo del boleto: imprime solo el boleto,
en tamaño boleto (80 mm, blanco y negro) con los 14 partidos marcados,
el pleno al 15, las apuestas y el importe, con las marcas que haya en
pantalla en ese momento. En un folio A4 sale al mismo tamaño, centrado
arriba. En la APK (v1.2) abre el diálogo de impresión de Android
(impresora o «Guardar como PDF»).

## Historial y aprendizaje

Cada jornada se guarda en el móvil/navegador (`localStorage`, clave
`quiniela-historial-v1`): probabilidades del modelo y del mercado, signo
recomendado, quiniela marcada por Raúl, pleno, apuestas e importe. Al
marcar los resultados reales en «Comprobar» quedan guardados, con los
aciertos de la mejor columna, si el pleno salió, y un resumen de
calibración: cuántas veces salió el favorito del modelo y qué
probabilidad media dimos al signo que salió. El historial se puede
exportar e importar en JSON desde la sección «Historial guardado».

La aplicación guarda y mide, pero no se reentrena sola: Kira usa ese
historial en la actualización semanal para ajustar los pesos del modelo
a mano.

## Navegación directa

Arriba de la aplicación hay una barra fija con botones directos a
«🎟 Boleto», «🏆 Premios» (destacado), «📚 Historial» y
«✅ Comprobar», para llegar a cada sección sin bajar buscando.

## Panel de apuesta, sellados y dinero (v2.8)

Al generar el boleto la app pregunta «¿Lo has llevado a sellar?». Solo con «Sí» se activa el Panel de apuesta (aciertos esperados, probabilidad de cobrar, premio estimado, tabla 10–14/pleno/Elige 8 y partidos de riesgo), se guarda automáticamente la imagen en Mis boletos sellados y suma en Mi dinero (invertido, ganado real cobrado editable y balance). Sin boleto o sin sellar, el panel no saca porcentajes. Borrar boleto deja la pantalla limpia; al cambiar de jornada el anterior queda en el historial. Los porcentajes de apostantes LAE van en `jornada.json` como `publico` por partido (null = aún no publicados) y `recaudacionEstimada`; sin ellos la estimación usa la mediana de las 3 últimas jornadas y se etiqueta como estimación. Datos locales en `quiniela-apuesta-v1`. El bote va en `jornada.json` como `bote` (euros, `0` sin bote, `null` por confirmar) con `boteNota`; se ve en General y en el panel y solo suma al pleno.

## Avisos / notificaciones (v3.1, ⚙ Ajustes)

Notificaciones locales, sin servidor push. En la APK (Android): botón
«Activar avisos» en ☰ ⚙ Ajustes (sin botón suelto en General) pide el permiso POST_NOTIFICATIONS
(Android 13+) e interruptores guardados para: actualización lista (datos nuevos o
jornada siguiente publicados por Kira), cierre cercano si no sellado
(~3 h antes, alarma local), partido terminado (resultado y
acierto/fallo de su signo), así va tu quiniela (resumen «X aciertos
de Y jugados») y escrutinio final. La detección de partidos/datos/jornada nueva ocurre al descargar
`jornada.json`: widget cada 30 min si está puesto, app cada hora
(alarma inexacta) y al abrirla; no es directo segundo a segundo.
En la web, mismo apartado con avisos del navegador solo con la página
abierta. Cada semana hay que rellenar `cierreISO` en `jornada.json` y en
el bloque `JORNADA` (ISO con zona, p. ej. `2026-12-15T21:00:00+01:00`)
para que la alarma de cierre se programe, y `actualizado`/
`publicoActualizado`/`bote` al publicar datos nuevos para que salte el
aviso de datos actualizados.
