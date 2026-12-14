# Trazabilidad entre evidencias y requisitos — TA-PFC-02

Este archivo cierra el enlace que pide la entrega: cada evidencia de campo
queda asociada a por lo menos un requisito funcional, y cada requisito con
fuente de campo queda asociado a su evidencia. Los originales son privados y
viven en la carpeta institucional `@uteq.edu.ec`; aquí solo constan los códigos
del manifiesto y las huellas SHA-256 que permiten cotejarlos.

Las piezas de una misma entrevista comparten código `ENTR-xx`: transcripción,
video, audio, consentimiento y, cuando existe, adendum. Por eso una fila del
manifiesto no se traza sola: se traza junto con las demás piezas de su sesión.

## 1. Evidencia → requisitos

| ID | Pieza | Sesión | Requisitos que sostiene | Observación |
|---|---|---|---|---|
| EV-01 | Carta de aceptación firmada | 2026-11-18 (fecha impresa) | RF-19 | Habilita el estudio y el tratamiento de datos; no sostiene sola un requisito funcional. |
| EV-02 | Registro del primer contacto | 2026-11-18, 1:20 pm | RF-19 | Identifica a `AD-01` como responsable de autorizar. |
| EV-03 | Transcripción `ENTR-01.pdf` | 2026-11-18 | RF-01, RF-02, RF-03, RF-05, RF-06, RF-12, RF-13, RF-14, RF-15, RF-23, RF-24, RF-25 | Fuente principal de sala, domicilio e inventario. |
| EV-04 | Transcripción `ENTR-02.pdf` | 2026-11-18, 23:18 | RF-01, RF-03, RF-07, RF-12, RF-13, RF-14, RF-15, RF-16, RF-23 | Fuente principal de cocina, reservas y recetas. |
| EV-05 | Transcripción `ENTR-03.pdf` | 2026-11-20 (emisión) | — | Descartada: el PDF es anterior a la grabación. No se usa. |
| EV-06 | Transcripción `ENTR-04.pdf` | 2026-11-20 | RF-01, RF-04, RF-08, RF-09, RF-10, RF-11, RF-20, RF-23, RF-24, RF-25 | Fuente principal de caja, pagos y cierre. |
| EV-07 | Adendum de consentimiento de `ENTR-03` | 2026-11-21 | — | Descartado junto con `ENTR-03`. |
| EV-08 | Adendum de consentimiento de `ENTR-01` | 2026-11-21 | RF-01, RF-02, RF-03, RF-05, RF-06, RF-12, RF-13, RF-14, RF-15, RF-23, RF-24, RF-25 | Complementa el consentimiento de la sesión. |
| EV-09 | Adendum de consentimiento de `ENTR-04` | 2026-11-21 | RF-01, RF-04, RF-08, RF-09, RF-10, RF-11, RF-20, RF-23, RF-24, RF-25 | Complementa el consentimiento de la sesión. |
| EV-10 | Video `ENTR-01_20261118_entrevista.mp4` | 2026-11-18 | RF-01, RF-02, RF-03, RF-05, RF-06, RF-12, RF-13, RF-14, RF-15, RF-23, RF-24, RF-25 | Misma sesión que EV-03. |
| EV-11 | Video `ENTR-02_20261119_entrevista.mp4` | 2026-11-18, 23:18 | RF-01, RF-03, RF-07, RF-12, RF-13, RF-14, RF-15, RF-16, RF-23 | Misma sesión que EV-04. |
| EV-12 | Video `ENTR-03_20261121_entrevista.mp4` | 2026-11-21 | — | Video real, pero sin transcripción propia. No se usa. |
| EV-13 | Video `ENTR-04_20261120_entrevista.mp4` | 2026-11-20 | RF-01, RF-04, RF-08, RF-09, RF-10, RF-11, RF-20, RF-23, RF-24, RF-25 | Misma sesión que EV-06. |
| EV-14 | Consentimiento `ENTR-01` | 2026-11-18 | RF-01, RF-02, RF-03, RF-05, RF-06, RF-12, RF-13, RF-14, RF-15, RF-23, RF-24, RF-25 | Ampara la sesión cuyas piezas sostienen esos requisitos. |
| EV-15 | Consentimiento `ENTR-02` | 2026-11-18 | RF-01, RF-03, RF-07, RF-12, RF-13, RF-14, RF-15, RF-16, RF-23 | Ampara la sesión cuyas piezas sostienen esos requisitos. |
| EV-16 | Consentimiento `ENTR-03` | 2026-11-21 (foto) | — | No valida los datos de `ENTR-03`. |
| EV-17 | Consentimiento `ENTR-04` | 2026-11-20 | RF-01, RF-04, RF-08, RF-09, RF-10, RF-11, RF-20, RF-23, RF-24, RF-25 | Ampara la sesión cuyas piezas sostienen esos requisitos. |
| EV-18 | Audio `ENTR-01_audio_20261118.mp3` | 2026-11-18 | RF-01, RF-02, RF-03, RF-05, RF-06, RF-12, RF-13, RF-14, RF-15, RF-23, RF-24, RF-25 | Misma sesión que EV-03. |
| EV-19 | Audio `ENTR-02_audio_20261119.mp3` | 2026-11-18, 23:18 | RF-01, RF-03, RF-07, RF-12, RF-13, RF-14, RF-15, RF-16, RF-23 | Misma sesión que EV-04. |
| EV-20 | Audio `ENTR-03_audio_20261121.mp3` | 2026-11-21 | — | No se usa. |
| EV-21 | Audio `ENTR-04_audio_20261120.mp3` | 2026-11-20 | RF-01, RF-04, RF-08, RF-09, RF-10, RF-11, RF-20, RF-23, RF-24, RF-25 | Misma sesión que EV-06. |
| INS-ENT-01 | Guion de 45 preguntas corregido | Noviembre de 2026 | RF-01 a RF-16, RF-20 y RF-23 a RF-25 | Instrumento aplicado; no es fuente de hallazgos por sí mismo. |

`ENTR-03` se conserva en el manifiesto como antecedente, pero no se traza a
ningún requisito porque sus datos no se usan. Lo mismo pasa con `EV-05`,
`EV-07`, `EV-12`, `EV-16` y `EV-20`.

## 2. Requisito → evidencia

| Requisito | Fuente | Evidencia | Caso de uso | MoSCoW |
|---|---|---|---|---|
| RF-01 | `ENTR-01`, `ENTR-02`, `ENTR-04` | EV-03/10/14/18, EV-04/11/15/19, EV-06/13/17/21 | CU-01 | Must |
| RF-02 | `ENTR-01` | EV-03/10/14/18 | CU-01, CU-05 | Must |
| RF-03 | `ENTR-01`, `ENTR-02` | EV-03/10/14/18, EV-04/11/15/19 | CU-01 | Must |
| RF-04 | `ENTR-04` | EV-06/13/17/21 | CU-01, CU-04 | Must |
| RF-05 | `ENTR-01` | EV-03/10/14/18 | CU-05 | Should |
| RF-06 | `ENTR-01` | EV-03/10/14/18 | CU-05, CU-15 | Should |
| RF-07 | `ENTR-02` | EV-04/11/15/19 | CU-09 | Could |
| RF-08 | `ENTR-04` | EV-06/13/17/21 | CU-09 | Should |
| RF-09 | `ENTR-04` | EV-06/13/17/21 | CU-05, CU-07, CU-08 | Must |
| RF-10 | `ENTR-04` | EV-06/13/17/21 | CU-08 | Must |
| RF-11 | `ENTR-04` | EV-06/13/17/21 | CU-08, CU-10 | Should |
| RF-12 | `ENTR-01`, `ENTR-02` | EV-03/10/14/18, EV-04/11/15/19 | CU-11, CU-14 | Must |
| RF-13 | `ENTR-01`, `ENTR-02` | EV-03/10/14/18, EV-04/11/15/19 | CU-12, CU-14 | Should |
| RF-14 | `ENTR-01`, `ENTR-02` | EV-03/10/14/18, EV-04/11/15/19 | CU-14 | Should |
| RF-15 | `ENTR-01`, `ENTR-02` | EV-03/10/14/18, EV-04/11/15/19 | CU-13, CU-14 | Should |
| RF-16 | `ENTR-02` | EV-04/11/15/19 | CU-14 | Should |
| RF-17 | Alcance de la entrega 1 | — (decisión de alcance) | CU-14 | Could |
| RF-18 | Alcance de la entrega 1 | — (decisión de alcance) | CU-06 | Won't |
| RF-19 | Alcance de la entrega 1 | EV-01, EV-02 | Todos | Must |
| RF-20 | `ENTR-04` y alcance de la entrega 1 | EV-06/13/17/21 | CU-04, CU-05, CU-07, CU-08 | Must |
| RF-21 | Alcance de la entrega 1 | — (decisión de alcance) | — | Could |
| RF-22 | Riesgo R5 y restricción tecnológica de la entrega 1 | — (riesgo, no entrevista) | CU-01, CU-04, CU-05 | Should |
| RF-23 | `ENTR-01`, `ENTR-02`, `ENTR-04` | EV-03/10/14/18, EV-04/11/15/19, EV-06/13/17/21 | CU-01, CU-05 | Must |
| RF-24 | `ENTR-01`, `ENTR-04` | EV-03/10/14/18, EV-06/13/17/21 | CU-04 | Must |
| RF-25 | `ENTR-01`, `ENTR-04` | EV-03/10/14/18, EV-06/13/17/21 | CU-14 | Should |
| RF-26 | Alcance de la entrega 1 | — (decisión de alcance) | CU-14 | Could |

Las barras `EV-03/10/14/18` significan transcripción, video, consentimiento y
audio de la misma sesión. No son cuatro hallazgos distintos: son cuatro
archivos que respaldan la misma entrevista.

## 3. Qué no se traza y por qué

- **`ENTR-03` y sus piezas.** La transcripción es del 20/11 y la grabación del
  21/11; no existe una transcripción hecha de esa grabación. Sus datos no se
  usan como hallazgos, así que no se trazan a requisitos.
- **`003.pdf`, `004.pdf`, `005.pdf` y `001.pdf`.** Son guías con respuestas de
  ejemplo y un documento de otro establecimiento. No son entrevistas de El
  Balcón y no se cuentan como evidencia.
- **Fotografías del local.** No contamos con ellas. La entrega 1 registra una
  negativa a fotografías solo para `ENTR-03`.
- **Actas firmadas por sesión.** No se levantaron; el registro de contacto y las
  transcripciones cumplen esa función y así se declara en el informe.

## 4. Cómo verificar

1. Abrir `evidencias/MANIFIESTO.md` y ubicar el ID de la evidencia.
2. Calcular la huella del archivo privado con `Get-FileHash -Algorithm SHA256`
   y compararla con la registrada.
3. Buscar el requisito en `TA-PFC-02/main.pdf` (sección de requisitos y sección
   de trazabilidad) y en la tabla de este archivo.
4. Comprobar que el caso de uso y la prioridad MoSCoW coinciden en los tres
   lugares: documento, este archivo y el diagrama de casos de uso.

No hay filas huérfanas: toda evidencia usada tiene al menos un requisito y todo
requisito con fuente de campo tiene al menos una evidencia.
