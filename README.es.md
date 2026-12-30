# Los datos abiertos de Chutazo

Esto es LaLiga y la Segunda tal como nos salen las cuentas: la fuerza de cada equipo, cómo puede acabar cada liga, los goles que de verdad dieron puntos, lo que pasa cuando alguien se adelanta, las rachas que aguantan desde los noventa. Hay 48 tablas y 11.981 filas, y se rehacen cada semana.

Los CSV llevan nombres y columnas en inglés porque también van a catálogos de fuera. Más abajo tienes cada columna explicada en español.

## Antes de empezar

- **Hasta dónde llega el archivo.** LaLiga arranca en la 1993/94 y Segunda en la 1996/97. Un récord aquí es un récord desde entonces, nada más.
- **Los puntos son los del campo**, a tres por victoria también en los años en que se daban dos. Las sanciones no se descuentan, así que algún puesto puede no coincidir con el oficial.
- **Una probabilidad es una estimación.** Al lado van las tablas que la examinan; míralas primero. Si el modelo aún no ha aprobado en algo, esa tabla no sale.
- **Una casilla vacía** es un dato que falta o que no procede. Nunca es un cero.
- **Las horas van en UTC** y la fecha del partido es la del calendario español.
- Las claves (`team_id`, `player_id`, `match_id`, `league_id`, `referee_id`) son fijas: sirven para cruzar unas tablas con otras.

## Lo que no vas a encontrar

Tiros, pases y mediciones de terceros, notas, lesiones, alineaciones, canales de televisión, cuotas, fotos ni escudos. No son nuestros. Los marcadores y las fechas salen de fuentes oficiales y públicas.

## Si los usas

Adelante, también para trabajar. Cita a Chutazo, enlaza https://chutazo.com y di si has cambiado algo. La licencia es Creative Commons Atribución 4.0 y cubre nuestras cuentas, no los nombres ni las marcas de clubes y ligas.

Datos hasta el 2026-12-21.

## Las tablas

### La fuerza de los equipos

`data/team-strength.csv` · Periodo: 2026/27 · Modelo: `match-1`

Lo que vale hoy cada equipo para nuestro modelo: una puntuación que se mueve con cada partido, junto a una nota de ataque y otra de defensa.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga en la que juega
- `league_id`: clave fija de la liga
- `day`: último día incluido en la cuenta
- `rank`: lugar que ocupa en nuestra lista de la liga
- `rating`: puntuación de fuerza: 1500 es el equipo medio de esa liga, así que no sirve para comparar ligas distintas
- `attack`: la media de la liga es 1; con 1,20 un equipo marca un 20% más ante los mismos rivales
- `defence`: la media de la liga es 1; cuanto más alta, menos goles encaja ante los mismos rivales
- `change_30_days`: lo que ha subido o bajado en el último mes
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### La fuerza, temporada a temporada

`data/season-ratings.csv` · Periodo: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27 · Modelo: `match-1`

Cómo terminó cada equipo la liga y cuál fue su mejor momento del curso. LaLiga desde 1993, Segunda desde 1996.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga en la que jugó
- `league_id`: clave fija de la liga
- `season`: 2016 es la 2016/17
- `rating_at_end`: puntuación tras el último partido (si la temporada sigue en marcha, tras el más reciente)
- `peak_rating`: la puntuación más alta del curso
- `peak_day`: fecha en la que la alcanzó
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### Los puntos esperados

`data/expected-points.csv` · Periodo: 2026/27 · Modelo: `shots-1`

Los puntos que suele dar un juego como el que ha hecho cada equipo, según el valor que nuestro modelo da a las ocasiones a favor y en contra. Solo entran los partidos con datos de tiro. Segunda no entra aquí.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga en la que juega
- `league_id`: clave fija de la liga
- `matches`: partidos con datos de tiro
- `points`: los que sumó de verdad en esos partidos
- `expected_points`: los que suelen valer esas ocasiones
- `difference`: puntos reales menos esperados
- `xg_for`: valor total de sus tiros
- `xg_against`: valor total de los tiros que recibió
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### Las rachas

`data/streaks.csv` · Periodo: 2026/27

Diez clases de racha por equipo: la que sigue viva y la mejor o peor del curso. Solo cuentan los partidos de liga de esta temporada.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga en la que juega
- `league_id`: clave fija de la liga
- `streak`: lo que se va repitiendo
- `open`: partidos que lleva la racha; 0 si ya se cortó
- `longest`: la más larga de la temporada
- `from`: día en que empezó la más larga
- `to`: día en que terminó la más larga
- `data_to`: último día de partidos que entra en los datos

### Actuaciones fuera de lo común

`data/rare-performances.csv` · Periodo: LaLiga 1993/94-2026/27; Segunda 2026/27

Las combinaciones más raras del curso, con las veces que se habían dado antes y entre cuántas actuaciones. Verás qué estadísticas la forman, no sus cifras. Cada fila indica desde qué temporada contamos y no va más atrás.

- `name`: futbolista, o equipo cuando la rareza es colectiva
- `team`: club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `date`: día del partido
- `items`: lo que, junto, la hace rara
- `seen_before`: ocasiones anteriores
- `performances_checked`: entre cuántas se ha buscado
- `since_season`: primera temporada que contamos (2024 es la 2024/25)
- `rarity`: índice de rareza; cuanto más alto, menos frecuente
- `data_to`: último día de partidos que entra en los datos

### Lo que se le viene encima a cada equipo

`data/schedule-difficulty.csv` · Periodo: 2026/27

La exigencia de los cinco próximos partidos de liga, del 1 (cómodo) al 5 (muy duro), según la fuerza del rival y el campo.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga en la que juega
- `league_id`: clave fija de la liga
- `matches`: próximos partidos incluidos
- `difficulty_avg`: media del 1 al 5
- `difficulty_for_attack`: lo que costará marcar, del 1 al 5
- `difficulty_for_defence`: lo que costará no encajar, del 1 al 5
- `hard_matches`: los que llegan a 4 o 5
- `home_matches`: los que se juegan en casa
- `data_to`: último día de partidos que entra en los datos

### Cómo puede acabar

`data/season-simulation.csv` · Periodo: 2026/27 · Modelo: `match-1`

Nuestro modelo juega la liga miles de veces: puntos finales y opciones de alcanzar cada objetivo. Si una casilla está vacía, es que ahí el modelo aún no se ha ganado la confianza. Un 0 o un 100 significa nunca o siempre en nuestras pruebas, no que esté decidido. Son estimaciones, no consejos.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga en la que juega
- `league_id`: clave fija de la liga
- `day`: día del cálculo
- `final_points_avg`: media de puntos al acabar
- `points_low`: una de cada diez veces acaba por debajo
- `points_high`: una de cada diez veces acaba por encima
- `first_place_pct`: opciones de terminar primero, en tanto por ciento
- `champions_league_pct`: opciones de entrar en puestos de Champions, en tanto por ciento
- `promotion_pct`: opciones de subir, en tanto por ciento
- `relegation_pct`: opciones de bajar, en tanto por ciento
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### Las cuentas del modelo

`data/model-record.csv` · Periodo: 2016/17-2026/27 · Modelo: `match-1`

Cuántas veces ganó el favorito y cuánto se equivocó el modelo. En las filas «prueba» repasamos temporadas anteriores solo con lo que se sabía antes de cada partido; en las filas «en vivo» entran las previsiones hechas antes del pitido inicial, tal como salieron.

- `league`: liga
- `league_id`: clave fija de la liga
- `season`: 2016 es la 2016/17
- `kind`: prueba o en vivo
- `matches`: partidos que cuentan
- `favourite_won_pct`: veces que se dio el resultado más probable, en tanto por ciento
- `model_error`: log loss; cuanto más bajo, mejor
- `baseline_error`: el error de quien solo conoce las medias
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### Los próximos partidos, según el modelo

`data/upcoming-forecasts.csv` · Periodo: 2026/27 · Modelo: `match-1`

Las opciones que damos a cada equipo en los partidos de liga que quedan. Se mueven tras cada jornada y se congelan cuando rueda el balón.

- `match_id`: clave fija del partido
- `kickoff_utc`: hora de inicio en UTC; vacía mientras no sea segura
- `league`: liga
- `league_id`: clave fija de la liga
- `home_team`: equipo que juega en casa
- `home_team_id`: clave fija del equipo
- `away_team`: equipo que juega fuera
- `away_team_id`: clave fija del equipo
- `p_home`: probabilidad de que gane el de casa, de 0 a 1
- `p_draw`: probabilidad de empate, de 0 a 1
- `p_away`: probabilidad de que gane el de fuera, de 0 a 1
- `goals_expected_home`: goles que el modelo espera del equipo de casa
- `goals_expected_away`: goles que el modelo espera del equipo de fuera
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### Lo que decía el modelo y lo que pasó

`data/season-forecasts-checked.csv` · Periodo: 2026/27 · Modelo: `match-1`

Partido a partido, lo que habría dicho el modelo con lo que se sabía esa mañana y cómo acabó. La columna «estimacion» dice si se guardó antes del pitido o si se rehízo después.

- `match_id`: clave fija del partido
- `date`: día del partido
- `league`: liga
- `league_id`: clave fija de la liga
- `home_team`: equipo que juega en casa
- `home_team_id`: clave fija del equipo
- `away_team`: equipo que juega fuera
- `away_team_id`: clave fija del equipo
- `p_home`: probabilidad de que gane el de casa, de 0 a 1
- `p_draw`: probabilidad de empate, de 0 a 1
- `p_away`: probabilidad de que gane el de fuera, de 0 a 1
- `outcome`: L gana el de casa, E empate, V gana el de fuera
- `p_of_outcome`: probabilidad que dábamos a lo que acabó pasando
- `forecast`: antes: guardada antes del pitido inicial y sin retocar; rehecha: calculada después, con lo que se sabía esa mañana
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### Si dice treinta, ¿pasa treinta?

`data/forecast-calibration.csv` · Periodo: 2026/27 · Modelo: `match-1`

Todas las probabilidades de este curso por tramos: lo que estimaba el modelo y las veces que acabó pasando. Entran también las estimaciones rehechas después de jugarse.

- `league`: liga
- `league_id`: clave fija de la liga
- `band`: tramo de la probabilidad estimada
- `cases`: casos contados
- `forecast_avg`: media de lo que habíamos estimado, en porcentaje
- `observed`: veces que ocurrió de verdad, en porcentaje
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### Lo duro que es cada partido

`data/fixture-difficulty.csv` · Periodo: 2026/27 · Modelo: `match-1`

Los diez próximos partidos de liga de cada equipo, con una nota de dificultad del 1 al 5.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `order`: 1 es el próximo de liga
- `match_id`: clave fija del partido
- `kickoff_utc`: hora de inicio en UTC; vacía mientras no sea segura
- `opponent`: equipo de enfrente
- `opponent_id`: clave fija del equipo
- `venue`: C en casa, F fuera
- `difficulty`: de 1, cómodo, a 5, muy duro
- `basis`: modelo: según nuestra fuerza; tabla: según el puesto del rival
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### Quién tiene la cuesta más dura

`data/fixture-runs.csv` · Periodo: 2026/27 · Modelo: `match-1`

Los tres, cinco y diez próximos partidos de cada equipo, comparados: quién tiene la peor cuesta y con cuánto descanso la sube.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `next_matches`: cuántos partidos por delante se miran
- `home_matches`: cuántos son en casa
- `rank`: 1 es el valor más alto de la liga
- `avg_rest_days`: días de descanso de media antes de cada partido, cuando la fecha es segura
- `basis`: modelo: según nuestra fuerza; tabla: según el puesto del rival
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### La fuerza, semana a semana

`data/weekly-ratings.csv` · Periodo: 2026/27 · Modelo: `match-1`

La puntuación de cada equipo al cerrar cada semana de esta temporada.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `week_start`: lunes de la semana
- `rating`: nuestra puntuación de fuerza: 1500 es el equipo medio de esa liga ese día, así que no sirve para comparar ligas distintas
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### Todos los finales posibles

`data/finishing-positions.csv` · Periodo: 2026/27 · Modelo: `match-1`

La probabilidad de que cada equipo acabe en cada puesto, tras jugar la temporada miles de veces. Por debajo del 0,1 % no hay fila. LaLiga no entra aquí.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `position`: puesto en la tabla
- `probability`: probabilidad, de 0 a 1
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### La simulación, examinada

`data/simulation-calibration.csv` · Periodo: 1999/00-2025/26 · Modelo: `match-1`

La misma simulación lanzada en temporadas pasadas desde estas alturas del curso: lo que decía y lo que pasó, por tramos.

- `league`: liga
- `league_id`: clave fija de la liga
- `target`: todos, título, zona alta o descenso
- `band`: tramo de la probabilidad estimada
- `cases`: casos contados
- `forecast_avg`: media de lo que habíamos estimado, en porcentaje
- `observed`: veces que ocurrió de verdad, en porcentaje
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### El camino ya andado

`data/schedule-so-far.csv` · Periodo: 2026/27 · Modelo: `match-1`

Lo fuertes que eran los rivales jugados hasta ahora y los puntos sumados frente a los que esperaba nuestro modelo.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `matches`: partidos que cuentan
- `opponents_rating`: fuerza media de los rivales ya jugados, el día de cada partido
- `rank`: 1 es el valor más alto de la liga
- `points_per_match`: puntos por partido
- `expected_points_per_match`: puntos por partido que nuestro modelo esperaba en esos mismos partidos
- `difference`: el primer valor menos el segundo
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### Cuando los puntos y los goles no cuadran

`data/points-versus-goals.csv` · Periodo: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27

Temporada a temporada: los puntos sumados y los que suelen dar esos goles. Quien queda muy por encima ha ganado mucho por la mínima.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `season`: 2016 es la 2016/17
- `matches`: partidos que cuentan
- `points`: puntos sumados en el campo, tres por victoria
- `points_from_goals`: puntos que suelen dar esos goles a favor y en contra
- `difference`: el primer valor menos el segundo
- `data_to`: último día de partidos que entra en los datos

### Lo igualada que estuvo la liga

`data/league-balance.csv` · Periodo: LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26

Una fila por temporada: lo separados que acabaron los equipos, contando siempre tres puntos por victoria.

- `league`: liga
- `league_id`: clave fija de la liga
- `season`: 2016 es la 2016/17
- `clubs`: equipos de la liga
- `matches`: partidos que cuentan
- `points_spread`: cuánto se separan los equipos en puntos por partido: cuanto más baja, más igualada la liga
- `gap_first_second`: puntos entre el primero y el segundo
- `gap_first_last`: puntos entre el primero y el último
- `data_to`: último día de partidos que entra en los datos

### Jugar en casa, año a año

`data/home-advantage.csv` · Periodo: LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26

Cuánto gana el de casa, cuánto se empata y cuánto gana el de fuera en cada temporada.

- `league`: liga
- `league_id`: clave fija de la liga
- `season`: 2016 es la 2016/17
- `matches`: partidos que cuentan
- `home_wins_pct`: victorias del equipo de casa, en porcentaje
- `draws_pct`: empates, en porcentaje
- `away_wins_pct`: victorias del equipo de fuera, en porcentaje
- `home_points_share`: parte de los puntos que se lleva el de casa, en porcentaje
- `data_to`: último día de partidos que entra en los datos

### Del descanso al final

`data/half-time-to-full-time.csv` · Periodo: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27

Qué fue de los que iban ganando, empatando o perdiendo al descanso. El porcentaje sale de los partidos que estaban igual en ese momento.

- `league`: liga
- `league_id`: clave fija de la liga
- `since_season`: primera temporada contada
- `half_time`: quién iba por delante al descanso: L el de casa, E empate, V el de fuera
- `outcome`: L gana el de casa, E empate, V gana el de fuera
- `matches`: partidos que cuentan
- `share_pct`: parte del total, en porcentaje
- `data_to`: último día de partidos que entra en los datos

### Los puntos que cuesta cada puesto

`data/points-by-position.csv` · Periodo: LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26

Media, mínimo y máximo de puntos de quienes acabaron en cada puesto, a tres por victoria y según los equipos que tenía la liga.

- `league`: liga
- `league_id`: clave fija de la liga
- `clubs`: equipos de la liga
- `position`: puesto en la tabla
- `seasons`: temporadas contadas
- `average`: media
- `lowest`: valor más bajo visto
- `highest`: valor más alto visto
- `data_to`: último día de partidos que entra en los datos

### ¿Aguanta el líder?

`data/leaders-at-each-stage.csv` · Periodo: LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26

Tras cada jornada, cuántas veces el primero de ese momento también acabó primero. Solo temporadas terminadas.

- `league`: liga
- `league_id`: clave fija de la liga
- `matches_played`: partidos jugados hasta ese momento
- `seasons`: temporadas contadas
- `finished_first_pct`: líderes de ese momento que acabaron primeros, en porcentaje
- `average_lead`: ventaja media sobre el segundo en ese momento, en puntos
- `data_to`: último día de partidos que entra en los datos

### Lo que dicen diez partidos

`data/after-ten-matches.csv` · Periodo: LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26

Los equipos según sus puntos tras diez partidos y dónde acabaron. Solo temporadas terminadas.

- `league`: liga
- `league_id`: clave fija de la liga
- `points_after_10`: puntos tras diez partidos
- `cases`: casos contados
- `average_finish`: puesto medio al final
- `top_three_pct`: acabaron entre los tres primeros, en porcentaje
- `bottom_three_pct`: acabaron entre los tres últimos, en porcentaje
- `data_to`: último día de partidos que entra en los datos

### Las dos mitades del curso

`data/season-halves.csv` · Periodo: LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26

Los puntos de cada equipo en la primera y en la segunda mitad de cada temporada terminada, con su puesto a mitad y al final.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `season`: 2016 es la 2016/17
- `first_half_points`: puntos en la primera mitad de la temporada
- `second_half_points`: puntos en la segunda mitad de la temporada
- `difference`: el primer valor menos el segundo
- `position_at_halfway`: puesto a mitad de temporada, con los puntos del campo
- `position_at_end`: puesto al final, con los puntos del campo
- `data_to`: último día de partidos que entra en los datos

### El tiempo en lo más alto

`data/rounds-on-top.csv` · Periodo: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27

Tras cuántos partidos de cada temporada iba primero cada equipo. Con los mismos puntos manda la diferencia de goles y luego los goles a favor.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `season`: 2016 es la 2016/17
- `rounds_on_top`: tras cuántos partidos de la temporada iba primero
- `position_at_end`: puesto al final, con los puntos del campo
- `data_to`: último día de partidos que entra en los datos

### La tabla larga

`data/league-archive-table.csv` · Periodo: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27

Todos los equipos del archivo por puntos por partido, a tres por victoria. Hacen falta al menos 30 partidos.

- `rank`: 1 es el valor más alto de la liga
- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `since_season`: primera temporada contada
- `seasons`: temporadas contadas
- `matches`: partidos que cuentan
- `points_per_match`: puntos por partido
- `win_pct`: partidos ganados, en porcentaje
- `goal_difference_per_match`: diferencia de goles por partido
- `data_to`: último día de partidos que entra en los datos

### Cara a cara

`data/head-to-head.csv` · Periodo: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27

El balance entre dos equipos que se han visto al menos seis veces en el archivo, en cualquiera de nuestras ligas.

- `team_a`: el primero de los dos, por orden alfabético
- `team_a_id`: clave fija del equipo
- `team_b`: el otro
- `team_b_id`: clave fija del equipo
- `since_season`: primera temporada contada
- `matches`: partidos que cuentan
- `wins_a`: ganados por el primero
- `draws`: partidos empatados
- `wins_b`: ganados por el segundo
- `points_edge_a`: puntos por partido del primero menos los del segundo en sus duelos
- `data_to`: último día de partidos que entra en los datos

### Las rachas más largas del archivo

`data/longest-runs.csv` · Periodo: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27

Las 25 rachas más largas de cada clase en cada liga. Se cuentan dentro de una temporada, sin saltar el verano.

- `league`: liga
- `league_id`: clave fija de la liga
- `run`: lo que se va repitiendo
- `rank`: 1 es el valor más alto de la liga
- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `season`: 2016 es la 2016/17
- `length`: partidos seguidos, dentro de una sola temporada
- `from`: primer partido de la racha
- `to`: último partido de la racha
- `data_to`: último día de partidos que entra en los datos

### Los recién llegados

`data/newcomers.csv` · Periodo: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27

Los equipos que el año anterior no estaban en esa liga y cómo les fue el primer curso.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `season`: 2016 es la 2016/17
- `seasons_away`: temporadas desde la última vez en esta liga, hasta donde llega el archivo; vacío si no había estado
- `points`: puntos sumados en el campo, tres por victoria
- `position_at_end`: puesto al final, con los puntos del campo
- `clubs`: equipos de la liga
- `still_there`: 1 si al año siguiente seguía en esa liga
- `data_to`: último día de partidos que entra en los datos

### Quién lleva más tiempo

`data/seasons-in-the-league.csv` · Periodo: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27

Las temporadas que ha pasado cada equipo en cada liga, hasta donde llega el archivo.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `since_season`: primera temporada contada
- `seasons`: temporadas contadas
- `seasons_in_a_row`: temporadas seguidas en esta liga hasta hoy; 0 si ahora no está
- `last_season`: última temporada en esta liga
- `best_finish`: el puesto más alto al final
- `data_to`: último día de partidos que entra en los datos

### ¿Pesa el descanso?

`data/rest-and-points.csv` · Periodo: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27 · Modelo: `match-1`

Puntos por partido según los días desde el último de liga, junto a los que esperaba nuestro modelo. No cuentan ni copas ni selecciones.

- `league`: liga
- `league_id`: clave fija de la liga
- `since_season`: primera temporada contada
- `rest_days`: días desde el partido de liga anterior
- `matches`: partidos que cuentan
- `points_per_match`: puntos por partido
- `expected_points_per_match`: puntos por partido que nuestro modelo esperaba en esos mismos partidos
- `difference`: el primer valor menos el segundo
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### Quién sube y quién baja

`data/form.csv` · Periodo: 2026/27

Los puntos en los cinco y diez últimos de liga y lo que se separan de la media del curso.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `points_last_5`: puntos en los cinco últimos
- `points_last_10`: puntos en los diez últimos
- `points_per_match`: puntos por partido
- `trend`: puntos por partido en los diez últimos menos la media del curso
- `data_to`: último día de partidos que entra en los datos

### En qué momento se marca

`data/goal-timing.csv` · Periodo: 2026/27

Los goles a favor y en contra de cada equipo en los seis tramos del partido, esta temporada.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `minutes`: tramo del partido
- `goals_for`: goles marcados
- `for_share_pct`: parte de los goles marcados en ese tramo, en porcentaje
- `goals_against`: goles encajados
- `against_share_pct`: parte de los goles encajados en ese tramo, en porcentaje
- `data_to`: último día de partidos que entra en los datos

### Ventajas y remontadas

`data/leads-and-comebacks.csv` · Periodo: 2026/27

Lo que hace cada equipo este curso cuando se pone por delante y cuando le toca remontar.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `matches_led`: partidos en los que fue ganando
- `points_per_match_led`: puntos por partido en esos
- `points_dropped_from_ahead`: puntos perdidos después de ir ganando
- `matches_trailed`: partidos en los que fue perdiendo
- `points_per_match_trailed`: puntos por partido en esos
- `points_won_from_behind`: puntos sumados después de ir perdiendo
- `data_to`: último día de partidos que entra en los datos

### Contra los de arriba y los de abajo

`data/results-by-opponent-level.csv` · Periodo: 2026/27

Los puntos por partido de este curso ante la zona alta, la media y la baja de la tabla de hoy.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `opponents`: zona alta, media o baja de la tabla de hoy
- `matches`: partidos que cuentan
- `points`: puntos sumados en el campo, tres por victoria
- `points_per_match`: puntos por partido
- `data_to`: último día de partidos que entra en los datos

### Si todo acabara al descanso

`data/half-time-table.csv` · Periodo: 2026/27

La tabla de este curso si cada partido terminara en el primer tiempo. Las sanciones no cuentan en ninguna de las dos.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `position_at_half_time`: puesto en esa tabla imaginaria
- `points_at_half_time`: puntos si todos los partidos acabaran al descanso
- `points`: puntos sumados en el campo, tres por victoria
- `difference`: el primer valor menos el segundo
- `data_to`: último día de partidos que entra en los datos

### Los entrenadores y sus puntos

`data/coaches.csv` · Periodo: 2026/27 · Modelo: `match-1`

Puntos por partido con cada entrenador este curso, junto a los que esperaba nuestro modelo en esos mismos partidos.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `coach`: quien dirige al equipo
- `order`: 1 es el primero de la temporada
- `matches`: partidos que cuentan
- `points_per_match`: puntos por partido
- `expected_points_per_match`: puntos por partido que nuestro modelo esperaba en esos mismos partidos
- `difference`: el primer valor menos el segundo
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### Los árbitros y la media de la liga

`data/referees.csv` · Periodo: 2026/27

Lo que amonesta cada árbitro frente a la media de su liga este curso. Hacen falta al menos cinco partidos, y con tan pocos no se juzga a nadie.

- `referee`: quien pitó
- `referee_id`: clave fija del árbitro
- `league`: liga
- `league_id`: clave fija de la liga
- `matches`: partidos que cuentan
- `card_index`: amarillas por partido frente a la media de la liga, que vale 100
- `away_card_share_pct`: parte de las amarillas que se lleva el de fuera, en porcentaje
- `home_wins_pct`: victorias del equipo de casa, en porcentaje
- `data_to`: último día de partidos que entra en los datos

### Los goles que valen puntos

`data/goals-that-matter.csv` · Periodo: 2026/27

Los puntos que dieron los goles de cada uno en el momento en que entraron. El quinto de una goleada aquí vale cero. Mínimo, tres goles.

- `player`: nombre del jugador
- `player_id`: clave fija del jugador
- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `goals`: goles en liga, sin contar los de propia puerta
- `goals_that_changed`: goles que en ese momento cambiaron quién iba ganando
- `points_gained`: puntos que dieron sus goles: cada gol vale los puntos del marcador después menos los de antes
- `rank`: 1 es el valor más alto de la liga
- `data_to`: último día de partidos que entra en los datos

### De quién son los goles

`data/where-goals-come-from.csv` · Periodo: 2026/27

Cómo se reparten los goles de cada equipo este curso y cuántos llegan desde el banquillo. Los de propia puerta suman en el total, no entre los goleadores.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `goals_for`: goles marcados
- `scorers`: cuántos jugadores distintos han marcado
- `top_scorer_share_pct`: parte de los goles que firma su máximo goleador, en porcentaje
- `even_scorers`: cuántos goleadores iguales darían el mismo reparto
- `bench_goals`: goles de los que salen del banquillo
- `bench_share_pct`: parte de los goles que marcan los que salen del banquillo, en porcentaje
- `data_to`: último día de partidos que entra en los datos

### Cada cuánto marcan

`data/scoring-rate.csv` · Periodo: 2026/27

Un gol cada cuántos minutos y qué parte de los goles de su equipo. Para quien lleva al menos cuatro en liga. El puesto 1 es el que marca más a menudo.

- `player`: nombre del jugador
- `player_id`: clave fija del jugador
- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `goals`: goles en liga, sin contar los de propia puerta
- `without_penalties`: goles sin contar los penaltis
- `minutes_per_goal`: minutos jugados por cada gol
- `share_pct`: parte del total, en porcentaje
- `rank`: 1 es el valor más alto de la liga
- `data_to`: último día de partidos que entra en los datos

### Las sociedades del gol

`data/partnerships.csv` · Periodo: 2026/27

Las parejas con al menos dos goles juntos este curso: primero el que la pone y luego el que marca.

- `assist_by`: quien dio el último pase
- `assist_by_id`: clave fija de quien dio el pase
- `goal_by`: quien marcó
- `goal_by_id`: clave fija de quien marcó
- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `goals_together`: goles de la pareja, en ese orden
- `data_to`: último día de partidos que entra en los datos

### La edad de los que juegan

`data/squad-age.csv` · Periodo: 2026/27

La edad media de quienes pisan el campo, según los minutos. El puesto 1 es el equipo más veterano.

- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `average_age`: edad media, según los minutos jugados
- `under_21_share_pct`: minutos de los menores de 21 años, en porcentaje
- `over_30_share_pct`: minutos de los que tienen 30 años o más, en porcentaje
- `minutes_covered_pct`: minutos de jugadores con fecha de nacimiento conocida, en porcentaje
- `rank`: 1 es el valor más alto de la liga
- `data_to`: último día de partidos que entra en los datos

### Goles esperados, partido a partido

`data/expected-goals-by-match.csv` · Periodo: 2024/25-2026/27 · Modelo: `shots-1`

Los goles esperados de nuestro modelo, que mira distancia, ángulo y clase de ocasión. Solo están los partidos con datos de tiro. Segunda no entra aquí.

- `match_id`: clave fija del partido
- `date`: día del partido
- `league`: liga
- `league_id`: clave fija de la liga
- `season`: 2016 es la 2016/17
- `home_team`: equipo que juega en casa
- `home_team_id`: clave fija del equipo
- `away_team`: equipo que juega fuera
- `away_team_id`: clave fija del equipo
- `xg_home`: goles esperados del equipo de casa, calculados por nosotros
- `xg_away`: goles esperados del equipo de fuera, calculados por nosotros
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### Quién marca más de la cuenta

`data/finishing.csv` · Periodo: 2024/25-2026/27 · Modelo: `shots-1`

Goles y goles esperados según nosotros, para quien tuvo en una temporada ocasiones que valían al menos cuatro goles. Segunda no entra aquí.

- `player`: nombre del jugador
- `player_id`: clave fija del jugador
- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `season`: 2016 es la 2016/17
- `goals`: goles en liga, sin contar los de propia puerta
- `expected_goals`: goles esperados, calculados por nosotros
- `difference`: el primer valor menos el segundo
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### El modelo de tiros, examinado

`data/shot-model-calibration.csv` · Periodo: 2026/27 · Modelo: `shots-1`

Los tiros de esta temporada en LaLiga y en la Serie A, que el modelo no había visto nunca, por tramos de probabilidad: lo que decíamos y los que entraron. Segunda no entra aquí.

- `band`: tramo de la probabilidad estimada
- `cases`: casos contados
- `forecast_avg`: media de lo que habíamos estimado, en porcentaje
- `observed`: veces que ocurrió de verdad, en porcentaje
- `model_version`: versión de nuestro modelo con la que se hizo la cuenta
- `data_to`: último día de partidos que entra en los datos

### Las cifras redondas

`data/milestones.csv` · Periodo: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27

Las cifras redondas alcanzadas este curso o a un paso. Se cuenta solo desde que empieza nuestro archivo: no es lo de toda una carrera.

- `name`: equipo o jugador
- `name_id`: clave fija del equipo o del jugador
- `team`: nombre del club
- `team_id`: clave fija del club, la misma en todas las tablas
- `league`: liga
- `league_id`: clave fija de la liga
- `what`: lo que se cuenta
- `count`: cuántos lleva ahora
- `milestone`: la cifra redonda
- `to_go`: cuántos faltan; 0 si ya llegó
- `reached_on`: día en que llegó
- `since_season`: primera temporada contada
- `data_to`: último día de partidos que entra en los datos
