# Quiniela con datos

Aplicación web y datos semanales de la quiniela de Raúl: partidos reales,
probabilidades 1-X-2, boleto marcado estilo justificante, generador de
combinaciones por presupuesto y pleno al 15.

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
6. Compara la jornada anterior con lo que predijo el modelo, para ir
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
