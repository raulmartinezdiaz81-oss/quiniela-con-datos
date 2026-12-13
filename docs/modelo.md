# El modelo de Quiniela con datos

Sistema por capas para estimar la probabilidad de cada signo (1, X, 2) y
los marcadores del pleno al 15. Todo con datos reales y fuentes citadas en
la aplicación; lo no verificado se etiqueta como no disponible.

## Capas

1. **Fuerza del equipo.** Un Elo que se actualiza cada jornada, separado
   en casa y fuera, porque hay equipos que en su campo son leones y fuera
   se desinflan. En la jornada 30 se usa el modelo de fuerza Q15 de
   Quiniela15 como esta capa.
2. **Goles esperados.** Goles y ocasiones creadas y concedidas de los
   últimos 10 partidos, con más peso a los recientes y corrigiendo por la
   fuerza del rival. Cuando no hay fuente verificada de xG, se dice así y
   no se inventa.
3. **Contexto de la semana.** Bajas clave por puesto, sancionados,
   descanso entre partidos, viaje, partido europeo o de Copa entre semana,
   motivación real según la clasificación (descenso, Europa, ya no se
   juega nada), derbis y formato de partido único en casa del modesto.
   El historial entre equipos casi no pesa: engaña mucho.

## De goles a signos

Con los goles esperados de cada equipo se simula el partido miles de
veces, con ajuste para marcadores bajos (0-0 y 1-1 salen más de lo que
dice la estadística simple). De ahí salen el porcentaje 1-X-2, los
marcadores más probables del pleno (0, 1, 2, M por equipo) y la
probabilidad de sorpresa.

## Calibración con el mercado

La probabilidad propia se mezcla con la del mercado (casas de apuestas),
que suele ser lo más fino que hay. En la jornada 30: **70 % mercado +
30 % modelo de fuerza**. Si el modelo discrepa mucho del mercado, se
acerca a él en vez de creerse su propio número entero.

## El truco de la quiniela: valor contra el público

En la quiniela no cobras solo por acertar, cobras según cuánta gente ha
acertado contigo. Por eso se compara la probabilidad estimada con el
porcentaje de apostantes (LAE) que pone cada signo, cuando está
publicado: un signo con probabilidad real alta y poco público vale más
si sale. Ahí van los dobles y triples, no en los partidos obvios.

## Combinación según presupuesto

No se eligen signos sueltos: se ordenan los partidos por duda (semáforo
fijo / doble / triple-sorpresa) y se generan combinaciones según
presupuesto (4, 8 o 16 columnas a 0,75 €) y perfil:

- **Seguro:** buscar 11-12 aciertos y recuperar.
- **Equilibrado:** dobles donde hay duda real.
- **Cazasorpresas:** ir contra el público cuando el bote compensa.

El pleno al 15 solo cuenta para la categoría especial con 14 aciertos.

## Aprender cada semana

Se guardan predicción y resultado y se comprueba si los porcentajes eran
honestos: si decimos 60 % muchas veces, tiene que salir unas 6 de cada
10. Si el modelo se pasa de listo con los favoritos, se corrige bajando
su peso. Sin ese registro sería opinión; con él, el sistema mejora.
