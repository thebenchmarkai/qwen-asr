# Calibración de subtítulos y tiempos

**Versión de calibración:** 1.0 · **Última revisión:** 2026-11-30 · **Validación con voz humana:** pendiente

## Summary (English)

- The subtitle rules come from published style guides where we could read them. The vertical rules rely on Apple's guidance, which we could not re-read in this review (section 7).
- Word timings come from Qwen3-ForcedAligner, whose output is on an 80 ms grid. They are not yet validated against human-marked speech.
- A subtitle block starts with its first word and ends with its last word, with no retention after it. Words within a block still appear together, so some are shown before they are spoken.
- What has been measured: synthetic speech with exact timings, and four real Spanish clips plus one Spanish news clip, at block level, without human marks (section 8).
- Next step: validate on 3 or 4 real clips (Spanish, English, Japanese) with human word marks, keeping the tuning and validation sets separate (section 9).

**Regla de este documento.** Un valor entra como norma solo si tiene una fuente oficial (Netflix, Apple, ITU). Lo que no la tiene se marca como decisión de diseño y, cuando aplica, queda desactivado por defecto.

**Convención de signo.** Positivo = el subtítulo aparece o termina después de la palabra. Negativo = aparece o termina antes. Los umbrales de ITU-R BT.1359-1 de la sección 4 se traducen con esta convención.

**Nota sobre las fuentes.** Las referencias a secciones de las guías de Netflix provienen de la lectura de 2026-11-27 y no se volvieron a comprobar en esta revisión. El estado de cada fuente está en la sección 7.

---

## 1. Horizontal (YouTube, streaming, TV en línea) — referencia: Netflix

| ID | Parámetro | Valor | Fuente | Estado |
|---|---|---|---|---|
| H-01 | Caracteres por línea | 42 | Netflix, guía en español (sección 3) y ayuda de Netflix sobre el máximo | Fuente oficial |
| H-02 | Líneas por subtítulo | 1 | Netflix permite 2; el autor usa 1 | Decisión del autor |
| H-03 | Duración mínima | 20 fotogramas (5/6 s a 24 fps) | Netflix, reglas generales (sección 1). La guía de timing dice «4/5 s» | Fuente oficial, con nota |
| H-04 | Duración máxima | 7 s | Netflix, reglas generales (sección 1) | Fuente oficial |
| H-05 | Velocidad, español adulto | 17 caracteres por segundo | Netflix, guía en español (sección 16) | Fuente oficial |
| H-06 | Velocidad, inglés | 17 caracteres por segundo | No se encontró la guía en inglés | Provisional |
| H-07 | Hueco mínimo entre subtítulos | 2 fotogramas | Netflix, guía de timing (sección 5) | Fuente oficial |
| H-08 | Pausa que separa bloques | 2 s | Netflix, guía en español (sección 5, continuidad) | Aplicado: ningún bloque cruza una pausa de 2 s o más |

## 2. Vertical (redes sociales, teléfono) — referencia: Apple

| ID | Parámetro | Valor | Fuente | Estado |
|---|---|---|---|---|
| V-01 | Caracteres por línea | 26 (9:16, una línea) | Apple recomienda hasta 32 para móviles, según la lectura de 2026-11-27; con 26 el texto cabe en una línea en la vista previa | Decisión del autor para pruebas; pendiente de afinar |
| V-02 | Líneas por subtítulo | 1 | Apple permite 2; el autor usa 1 | Decisión del autor |
| V-03 | Duración mínima | 1,5 s | Apple, según un resumen de búsqueda de 2026-11-30; la página no se pudo leer | No verificado en la página |
| V-04 | Duración máxima | 7 s | Apple, según la lectura de 2026-11-27 | No verificado en esta revisión |
| V-05 | Velocidad de lectura | 160 a 180 palabras por minuto, unos 17 caracteres por segundo en español | Cálculo propio sobre la referencia de Apple | Cálculo propio |
| V-06 | Hueco y pausa | 2 fotogramas; pausa de 2 s | Se usa el hueco de Netflix por coherencia con horizontal | Coherente con horizontal |
| V-07 | TikTok, Instagram Reels, YouTube Shorts | Sin cifra publicada encontrada | YouTube no publica cifras en su página de formatos; las páginas de TikTok e Instagram no se pudieron leer | Pendiente |

## 3. Japonés — referencia: Netflix (guía japonesa)

| ID | Parámetro | Valor | Fuente | Estado |
|---|---|---|---|---|
| J-01 | Unidades por línea | 13 (ancho completo = 1; medio ancho = 0,5) | Netflix, guía japonesa (sección I.5) | Fuente oficial |
| J-02 | Líneas por subtítulo | 1 | Netflix permite 2; el autor usa 1 | Decisión del autor |
| J-03 | Duración mínima | 0,5 s | Netflix, guía japonesa (I.9) | Fuente oficial |
| J-04 | Velocidad de lectura | 4 caracteres por segundo | Netflix, guía japonesa (I.19) | Fuente oficial; sustituye a 17 |
| J-05 | Escritura vertical (tategaki), 11 unidades | No se usa | Netflix, guía japonesa (I.5). No es video vertical de redes | No aplica |

## 4. Sincronía: objetivos

| ID | Criterio | Valor objetivo | Fuente | Estado |
|---|---|---|---|---|
| T-01 | Inicio de palabra | Error absoluto medio ≤ 25 ms; p90 ≤ 45 ms; nunca antes de la voz por más de 125 ms (−125 ms) ni después por más de 45 ms (+45 ms) | ITU-R BT.1359-1 (sección 4). Netflix pide que la entrada quede dentro de 1 o 2 fotogramas del audio (no revalidado en esta revisión) | Objetivo, no medido con voz humana |
| T-02 | Fin de palabra | Error ≤ +45 ms en el 90 % de las palabras | Mismo criterio de detectabilidad | Objetivo, no medido con voz humana |
| T-03 | Duración mínima de palabra | 80 ms, con orden monótono y sin solapes | Decisión técnica | Pendiente de validar |
| T-04 | Desfase de salida | 0 por defecto; configurable | Práctica de editores: algunas secuencias empiezan en 01:00:00:00 | Decisión de diseño |

**Resolución del alineador.** El informe técnico de Qwen3-ASR indica que el alineador predice cada marca de tiempo como un índice sobre una rejilla de 80 ms (secciones 3.2 y 3.4). Sin refinar los bordes con la señal de audio, el objetivo T-01 no se puede cumplir solo con el alineador. C-05 y C-06 son los primeros pasos de ese refinamiento.

**Umbrales de ITU-R BT.1359-1 usados aquí.** Detectabilidad: unos +45 ms (sonido adelantado) y −125 ms (sonido atrasado). Aceptabilidad media: +90 ms y −185 ms. Con la convención de este documento, +45 ms es un subtítulo que llega tarde y −125 ms uno que llega antes. No se verificó si la recomendación sigue vigente.

## 5. Correcciones de tiempo (solo se validan con voz humana)

| ID | Corrección | Motivo | Estado |
|---|---|---|---|
| C-01 | Desplazar el inicio +14 ms | Medido en una prueba sintética (sesgo de −14 ms: el resaltado sale antes) | Desactivado. Hay que volver a medirlo con voz real |
| C-02 | Ajustar el fin y el inicio de palabra a la energía cuando hay pausa | Medido: fin de palabra unos +90 ms tarde en pausas | Desactivado por defecto. Se aplica solo si la medición de sincronía mejora |
| C-03 | Mínimo de 80 ms por palabra y orden monótono | Palabras de duración cero en una prueba | Activo; pendiente de validar |
| C-04 | Bloque: entrada = inicio de la primera palabra; salida = fin de la última palabra + retención, sin solapar al siguiente. Retención = 0 s. La duración mínima no alarga la salida | Sincronía exacta, decisión del autor (2026-11-30). Netflix permite alargar la salida hasta medio segundo para cerrar huecos menores de medio segundo (sección 7) | Decisión del autor; pendiente de validar con voz humana |
| C-05 | Recorte de silencios en los bordes de palabra: si el alineador pega a una palabra un silencio de al menos 250 ms al inicio o al final, el borde se mueve a la voz con 20 ms de margen al inicio y 40 ms al final. Se tolera un solape de hasta 50 ms con la palabra siguiente. Ninguna palabra queda por debajo de 80 ms | El alineador alarga palabras sobre la pausa. Umbrales: decisión del autor | Activo; pendiente de validar con voz humana |
| C-06 | Inicio tras la pausa: si una palabra empieza tras un silencio de al menos 200 ms, y el alineador la sitúa 50 ms o más después de la voz, su inicio se adelanta a la voz con 20 ms de margen | El alineador sitúa tarde la primera palabra de una frase tras la pausa. Medido en una prueba sintética: 0,36 s y 0,60 s de retraso antes de la corrección. Umbrales: decisión del autor | Activo; pendiente de validar con voz humana |

## 6. Voz y trozos

Los identificadores V-01 a V-05 de esta sección son de voz y trozos. No son los del formato vertical (sección 2).

| ID | Criterio | Valor | Fuente | Estado |
|---|---|---|---|---|
| V-01 (voz) | Detección de voz | Silero VAD, con 250 ms de silencio mínimo, 30 ms de margen y umbral 0,5 | Valores de referencia de la detección de voz (Silero) | Pendiente de validar con voz humana |
| V-02 (voz) | Trozos | Cortes en pausas reales de voz, de hasta 30 s. Si no hay pausa, el corte va al punto de menor energía antes de 30 s | Decisión de diseño, inspirada en WhisperX | Pendiente de validar |
| V-03 (voz) | Solape de trozos | 0,2 s a cada lado de la voz, para transcribir y alinear | Decisión de diseño | Pendiente de validar |
| V-04 (voz) | Palabras y voz | Cada palabra se ajusta a la voz con 30 ms de margen. Si menos de la mitad cae en voz, se marca como sin voz. Ninguna palabra se elimina | Decisión de diseño | Pendiente de validar |
| V-05 (voz) | Respaldo | Si Silero no carga, detección por energía (pico − 30 dB) con aviso en Resultados | Decisión de diseño | Activo |

## 7. Fuentes y estado de verificación

| Fuente | Qué se usa | Estado en la revisión de 2026-11-30 |
|---|---|---|
| [Netflix, guía en español](https://partnerhelp.netflixstudios.com/hc/en-us/articles/217349997-Castilian-Latin-American-Spanish-Timed-Text-Style-Guide) | H-01, H-02, H-05 | Leída en 2026-11-27. No se revalidó |
| [Netflix, reglas generales](https://partnerhelp.netflixstudios.com/hc/en-us/articles/215758617) | H-03, H-04 | Leída en parte. No se revalidó |
| [Netflix, guía de timing](https://backlothelp.netflix.com/hc/en-us/articles/360051554394-Timed-Text-Style-Guide-Subtitle-Timing-Guidelines) | H-07, C-04 | Leída en una copia de partnerhelp.netflixstudios.com. Según esa lectura: huecos de 2 fotogramas, o de medio segundo o más; los huecos menores de medio segundo se cierran alargando la salida. La cita de que la salida debe quedar al menos medio segundo después del audio, cuando el hueco lo permite, no se verificó literalmente |
| [Netflix, guía japonesa](https://partnerhelp.netflixstudios.com/hc/en-us/articles/215767517) | J-01 a J-05 | Leída en 2026-11-27. No se revalidó |
| [Apple, subtítulos y captions en HLS](https://developer.apple.com/documentation/http-live-streaming/delivering-subtitles-and-captions) | V-01 a V-04 | No verificado: la página no se pudo leer en esta revisión. Los valores vienen de lecturas anteriores o de un resumen de búsqueda |
| [Qwen3-ASR Technical Report, arXiv 2601.21337](https://arxiv.org/html/2601.21337) | Resolución de 80 ms; métrica AAS | Leído (versión 2). Las cifras de la sección 8 son del informe |
| Fichas de los modelos Qwen3-ASR-1.7B y Qwen3-ForcedAligner-0.6B | Licencia | Apache-2.0, verificada en la ficha de cada modelo |
| ITU-R BT.1359-1 (1998) | Umbrales de detectabilidad | Citada. No se verificó si sigue vigente |
| [WhisperX, arXiv 2303.00747](https://arxiv.org/pdf/2303.00747) | Contexto del alineador y de los trozos | Leído en sus páginas 1 y 2 |
| BBC, guía de subtitulado | — | No se usó: el enlace devolvió 404 |
| Guías de fansub (unanimated, Doki) | — | No se usaron: no se pudieron leer |
| Crunchyroll y ufotable | — | No se encontró ninguna guía pública de timing |

## 8. Mediciones

### 8.1 Voz sintética con tiempos exactos

La prueba usa 293 palabras con tiempos conocidos. El alineador «simulado» añade un error gaussiano de 30 ms y redondea a una rejilla de 80 ms. Estas pruebas no usan voz real.

| Perfil | Alineador | Medición | Error de fin, media (ms) | Fines más de 45 ms tarde | Rezago máximo (ms) | Bloques bajo el mínimo | Palabras que aparecen más de 0,2 s antes |
|---|---|---|---|---|---|---|---|
| Horizontal | perfecto | actual | −8 | 0,0 % | 20 | 0,0 % | 84,3 % |
| Horizontal | simulado | actual | −11 | 0,0 % | 44 | 0,0 % | 82,3 % |
| Vertical | perfecto | actual | −15 | 0,0 % | 20 | 10,7 % | 74,4 % |
| Vertical | simulado | actual | −26 | 4,0 % | 125 | 10,7 % | 74,1 % |

Con el alineador simulado, el error de inicio tiene media de 34 ms y p95 de 89 ms en horizontal (2 % fuera de −45/+125 ms) y media de 27 ms y p95 de 75 ms en vertical (9,3 % fuera de −45/+125 ms). Esa ventana no es la de la sección 4: el porcentaje con la ventana de la sección 4 (−125/+45 ms) está pendiente de calcular (sección 9).

**Límite de los bloques.** Con bloques de varias palabras, las últimas aparecen antes de decirse aunque la salida sea exacta. Entre el 74 % y el 84 % de las palabras aparecen más de 0,2 s antes. Un bloque más corto ayuda poco: con 2 s baja a 73 % en ambos perfiles, y con 1,5 s, a 64 %. Que ninguna palabra aparezca antes exige mostrar las palabras una a una, que es un cambio de diseño y no de calibración.

### 8.2 Audio real, sin marcas humanas

Se midieron cuatro clips en español, de 15 a 72 s, y un fragmento de noticias de 46 s con más ruido de fondo. La referencia es la energía del propio audio, calculada en tramos de 10 ms con un umbral a mitad de camino entre el ruido del archivo y el nivel de voz. La medición indica si los bloques empiezan y terminan con la voz, y cuántas palabras aparecen antes de decirse. **No mide la precisión de cada palabra.**

| Clip | Formato | Bloques | Palabras por bloque | Inicio con más de 100 ms sin voz | Fin con más de 100 ms después de la voz | Palabras más de 0,2 s antes | Adelanto máximo (s) |
|---|---|---|---|---|---|---|---|
| 01 | Horizontal | 7 | 6,0 | 0 % | 14 % | 79 % | 2,47 |
| 01 | Vertical | 11 | 3,8 | 0 % | 9 % | 62 % | 1,53 |
| 02 | Horizontal | 9 | 5,4 | 0 % | 0 % | 78 % | 2,38 |
| 02 | Vertical | 13 | 3,8 | 0 % | 8 % | 67 % | 1,70 |
| 03 | Horizontal | 31 | 6,0 | 0 % | 10 % | 78 % | 3,05 |
| 03 | Vertical | 49 | 3,8 | 0 % | 6 % | 67 % | 2,22 |
| 04 | Horizontal | 17 | 6,0 | 0 % | 12 % | 78 % | 2,66 |
| 04 | Vertical | 29 | 3,5 | 0 % | 7 % | 58 % | 1,50 |
| Noticias (46 s) | Horizontal | 20 | 5,8 | 0 % | 0 % | 66 % | 2,48 |
| Noticias (46 s) | Vertical | 30 | 3,9 | 0 % | 0 % | 66 % | 1,83 |

Lectura de la tabla:
- Ningún bloque empieza más de 100 ms antes de la voz.
- En los cuatro clips en español, entre el 6 % y el 14 % de los bloques terminan más de 100 ms después de la voz, salvo el horizontal del clip 02, que tiene el 0 %. Es un error del alineador en las últimas palabras; por ejemplo, una palabra alargada 150 a 370 ms hacia la pausa.
- En el clip de noticias no aparecen finales tardíos, pero su referencia de energía es menos fiable por el ruido.
- Entre el 58 % y el 79 % de las palabras aparecen más de 0,2 s antes de decirse. Es el efecto de los bloques de varias palabras, no un error de tiempo.
- Solo entre cero y una palabra por clip tiene menos del 30 % de voz dentro de su intervalo.

### 8.3 Límites de estas mediciones

- La referencia de energía no es una marca humana. Las consonantes finales y las fricativas pueden hacerla temprana o tardía por decenas de milisegundos.
- Son solo cinco audios (cuatro clips y un fragmento de noticias), todos en español, y ninguno tiene marcas humanas de palabras.

## 9. Validación pendiente

1. **Clips.** Tres o cuatro clips reales (español, inglés y japonés), con su texto exacto y unas 40 palabras marcadas a mano por clip.
2. **Regla de marcado.** Inicio = primer sonido audible de la palabra, incluida su consonante inicial. Fin = último sonido audible, sin silencio ni cola de reverberación. Precisión de ±10 ms. El 10 % de las palabras se marca dos veces para medir el acuerdo entre quienes marcan.
3. **Separación.** Los clips de ajuste sirven para fijar los umbrales de C-05 y C-06. Los clips de validación no se usan para ajustar nada. Si la validación falla, se cambia el método y no se mueven las constantes para ajustarlas a los clips de validación.
4. **Criterios por clip.** Error absoluto medio del inicio ≤ 25 ms, y al menos 90 % de los fines con error ≤ +45 ms. Para la vista previa palabra a palabra (todavía no implementada): ninguna palabra visible más de 45 ms antes de su inicio marcado.
5. **Publicación de resultados.** Los resultados se publicarán en este archivo, también cuando fallen.
6. **Calcular el porcentaje de inicios con la ventana de la sección 4** (−125/+45 ms) en la sección 8.1. La medición sintética no se conserva en el proyecto: hay que repetirla.

## 10. Historial de la calibración

| Versión | Cambio |
|---|---|
| 1.0 (2026-11-30) | Primera versión de este repositorio. Valores de texto de Netflix (horizontal y japonés) y de Apple (vertical); una línea por subtítulo; pausa de 2 s en la segmentación (H-08); detección de voz y trozos (sección 6); C-04 sin retención; C-05 y C-06 activos, sin validar; validación de fp16 en GPU sin bf16 (provisional) |
