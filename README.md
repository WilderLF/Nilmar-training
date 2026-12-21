# Nilmar Montilla · Entrenamiento

App (PWA) de entrenamiento y nutrición con el branding de Nilmar Montilla. Funciona sin conexión, se instala en el celular y guarda todo localmente.

## Branding aplicado

Tomado de la propuesta de Figúrattez:

| Elemento | Valor |
|---|---|
| Lima | `#B2E705` |
| Rojo | `#F21A3F` |
| Petróleo | `#2D93AD` |
| Off-white (fondo) | `#EAF2FA` |
| Tinta (texto) | `#210124` |
| Tipografía | Inter (equivalente web de Helvetica Neue) |
| Isologo | Monograma NM (extraído del manual, `assets/isologo.png`) e íconos de la PWA |

Cada módulo tiene su color dentro de la paleta, y la app entera se tiñe con el color del módulo activo.

## Módulos

En vez de un plan fijo, la app trabaja con **módulos**. Cada uno define una semana tipo:

| Módulo | Semana |
|---|---|
| 🏋️‍♀️ **Gimnasio juntos** | El mismo plan que la app de Wilder: 3 full body (A: fuerza pesada, B: potencia con pesas + una pierna, C: densidad) con las mismas series y repeticiones, cada uno con su peso. Lun/mié/vie por defecto, pero desde Inicio se puede elegir cualquier rutina cualquier día. Caminatas mar/jue/sáb |
| 🏋️‍♀️ **Gimnasio · Fuerza** | 3 días de pesas (lun/mié/vie) con máquinas y mancuernas + caminatas mar/jue/sáb + domingo de descanso |
| 🏠 **En casa** | Misma estructura **sin equipamiento**: silla, toalla, escalón, pared y mochila con botellas |
| 🚶‍♀️ **Caminatas** | Foco en caminar + 2 sesiones cortas de fuerza (sin equipamiento) |
| 🐚 **Camino de Santiago** | Activación antes de salir, etapa del día y recuperación al llegar |
| ✈️ **Viaje** | Turismo a pie + 3 rutinas de hotel de 15-20 min |
| 🩺 **Post-operatorio** | Recuperación después de la reducción mamaria, siempre sujeta al alta de la cirujana |

### Sin equipamiento en casa

Las rutinas de casa no requieren comprar nada:

- **Sentadilla** sosteniéndose del respaldo de una silla (permite bajar más y cuidar la rodilla).
- **Flexiones inclinadas** en la mesada o el respaldo del sillón (a mayor altura, más fácil).
- **Remo con toalla** pasada por el picaporte de una puerta cerrada: ella regula la resistencia según dónde pone los pies.
- **Peso muerto rumano** con mochila cargada: cada litro de agua es 1 kg.
- **Sentadilla isométrica** contra la pared, puente de glúteos, subida a escalón y plancha.

## Bloques de fechas

En **Plan → Mis bloques** se asigna un módulo a un rango de fechas. Ya vienen cargados:

- 26/09 – 01/10/2026 · Camino de Santiago
- 02/10 – 14/10/2026 · Europa (módulo Viaje)
- 15/10 – 31/10/2026 · Vuelta a la rutina (En casa)
- 01/11/2026 – 31/03/2027 · Gimnasio juntos (el bloque que antes era "Gimnasio: fuerza" se pasa solo al plan compartido)

Fuera de cualquier bloque se usa el módulo por defecto. Los bloques se agregan y borran desde la app: si un mes quiere hacer solo caminatas, crea el bloque y listo.

## Comida (calorías y registro)

La pantalla **Comida** arranca con el objetivo de calorías del día:

- **Anillo grande** con las calorías que le quedan, el objetivo y lo que lleva comido.
- **Barras de proteína, carbohidratos y grasas** con lo que falta de cada una.
- **Registro por gramos**: cada alimento guarda sus macros por 100 g y se puede cargar cualquier cantidad (125 g de pollo, 170 g de yogur). También admite medidas caseras (unidad, feta, cda, taza, lata, scoop) y muestra el equivalente en gramos.
- **Alimentos propios**: se cargan como vienen en la etiqueta ("estos valores corresponden a 100 g") y después se registran en cualquier cantidad.
- **Lo que comiste hoy**, agrupado por comida y con el subtotal de cada una.

### Calorías según si entrena o no

El nivel de actividad del perfil es **solo la vida diaria sin ejercicio**; el entrenamiento se suma por día. Así un día sin entrenar come menos y nada se cuenta dos veces.

| Día | Extra | Objetivo |
|---|---|---|
| 🛋️ No entrené | — | 1.690 kcal |
| 🚶‍♀️ Movimiento suave | +120 | 1.810 kcal |
| 🏃‍♀️ Caminata o cardio | +220 | 1.910 kcal |
| 🏋️‍♀️ Gimnasio o fuerza | +280 | 1.970 kcal |
| ⛰️ Día muy activo | +450 | 2.140 kcal |

Se elige con los botones de "¿Entrenaste hoy?". La app propone lo que indica el plan de ese día, pero manda lo que ella marque. Guarda el dato por fecha, así el histórico de 7 días muestra con qué objetivo se comparaba cada día.

Debajo aparece el contador **"Últimos 7 días: X de 5 entrenamientos"**, con la meta de 5 días por semana.

La proteína se mantiene fija en 160 g todos los días (2 g por kg de los 80 kg de meta): es lo que protege el músculo mientras baja de peso. Lo que cambia entre un día y otro son los carbohidratos.

**Piso de seguridad:** el cálculo nunca baja de 1.400 kcal.

## El plan de la nutricionista

Debajo del contador sigue el plan de la **Lic. Solana María Nacul (M.P. 336)**: el menú del día con checklist, el armado de platos, el semáforo y las recomendaciones. El plan es la referencia de qué comer; el contador de calorías es la referencia de cuánto.

## Progreso

- Barra de meta 102 → 80 kg.
- Gráfico de peso con promedio de 7 días y línea de meta.
- Proyección: calcula el ritmo real de las últimas 4 semanas y estima cuándo llegaría a los 80 kg y con cuánto peso llegaría a la cirugía.
- Avisos: si baja más de 1 kg por semana, sugiere sumar calorías (ahí es donde se pierde músculo).
- **Medidas**: cuello, pecho/senos, cintura, abdomen (ombligo), cadera, brazo y muslo, con nota opcional por medición. Tabla comparativa entre la primera y la última toma, con el total de centímetros perdidos.
- Vienen cargadas tres mediciones:
  - **18/07** · cuello 38, pecho 127, cintura 108, cadera 129, abdomen 133
  - **29/08** · 37, 121, 107, 126, 126
  - **17/10** · cuello 38, pecho 118, cintura 106, cadera 127, abdomen 122, brazo 34, muslo 78
  - **07/12** · 103 kg · cuello 36, pecho 120, cintura 100, cadera 123, abdomen 123, brazo 37, muslo 74
  - **11/12** · 104 kg · cuello 35, pecho 113, cintura 101, cadera 122, abdomen 127, brazo 37, muslo 71
  - **18/12** · 101 kg · cuello 35, pecho 113, cintura 95, cadera 117, abdomen 111, brazo 35, muslo 70
- **Pesos por ejercicio**: en el entrenamiento se anota el peso de cada ejercicio y queda guardado por día. La semana siguiente sugiere sumar 2,5 kg (1 kg en los ejercicios chicos de hombro), salvo que no se hayan completado todas las repeticiones.
- **Medicación**: registro de los cambios de dosis (`MEDICATION_LOG` en `nutrition.js`). Desde el 07/12: Dutide 1,7 mg una vez por semana.
- Historial de actividades con kilómetros acumulados.

## Técnico

- HTML/CSS/JS sin dependencias. El plan de alimentación vive en `data/plan-alimentacion.js` y los módulos de entrenamiento en `data/modules.js`: se editan sin tocar el resto.
- HTML/CSS/JS sin dependencias. `localStorage` para los datos, service worker para uso sin conexión.
- Las animaciones de ejercicios vienen del dataset público de Gym Visual; los 31 ejercicios del plan fueron verificados uno por uno para que muestren el movimiento correcto.
- Rutas relativas: se puede publicar en cualquier subcarpeta (GitHub Pages, Netlify, Vercel).

## Aviso

El plan de alimentación es de la Lic. Solana María Nacul; la app solo lo muestra y ayuda a cumplirlo. El entrenamiento lo organiza la app, pero no reemplaza a un médico. Antes de una cirugía programada y con un plan de pérdida de peso conviene que un profesional revise los números, y el módulo post-operatorio depende siempre de lo que indique la cirujana.

---

## Sincronización entre teléfonos y navegadores

La app guarda todo primero en el dispositivo (sigue funcionando sin internet)
y además sube una copia a Supabase. Al abrirla en otro lado con el mismo email,
baja lo que falte y lo **une** con lo que ya hay.

### Cómo la conecta Nilmar

1. Abrir la app → tocar el chip de arriba a la derecha ("Solo en este equipo").
2. Pegar la **dirección del proyecto** y la **clave publishable** de Supabase
   (botón verde *Connect* en el panel de Supabase → sección *App Frameworks*).
3. Poner un email y una contraseña de al menos 6 caracteres. La primera vez
   crea la cuenta; hay que confirmar el mail que llega y volver a tocar Conectar.
4. Repetir los mismos 4 datos en el otro teléfono o navegador. Listo.

Puede usar el mismo proyecto de Supabase que Wildev OS: la tabla `app_data` ya
existe y la seguridad por filas (RLS) hace que cada cuenta vea solo lo suyo.
Nilmar usa su propio email, así que sus datos quedan separados.

### Por qué no se pisan los datos

El estado de la app es un solo objeto grande. Si se subiera entero, el último
dispositivo en guardar borraría lo del otro. Por eso `sync.js` une **registro
por registro**: comidas por id, pesos y medidas por fecha, bloques del plan por
id. Si cargó comidas en el celular y el peso en la computadora, quedan las dos
cosas.

Lo que se borra queda anotado en `state.deleted` ("marcas de borrado") durante
90 días, para que no reaparezca desde el otro dispositivo en la próxima unión.

### Respaldo manual

En la misma pantalla hay **Descargar** y **Restaurar**: un archivo con todo,
por si quiere pasar los datos sin conectar nada o guardar una copia aparte.

---

## Módulo de ciclo menstrual

Pestaña **Ciclo**. El historial ya viene cargado desde el informe de Salud
del 17/10/2026: 4 ciclos completos entre el 27 de junio y el 17 de octubre,
con flujo, manchado y síntomas día por día.

### Qué hace

- **Dónde está hoy**: día del ciclo, fase y cuánto falta para el próximo período.
- **Calendario**: se toca cualquier día para cargar flujo, manchado, síntomas y una nota.
- **Historial**: ciclo típico, período típico y la lista de todos los períodos.

Los períodos no se cargan como "del día X al día Y": se deducen de los días con
sangrado. Un período nuevo arranca cuando hay sangrado sin otro sangrado en los
3 días previos — esa tolerancia existe porque en agosto hubo un día sin registro
en el medio del período, y sin ella el ciclo se partía en dos.

Para el ciclo típico se usa la **mediana**, no el promedio: con sus datos
(20, 27, 28 y 29 días) la mediana da 28 y el promedio 26. El ciclo de 20 días
es un caso aislado y no debería arrastrar la estimación. 28 es también lo que
calcula la app de Salud.

La ovulación se estima 14 días **antes** del próximo período, no 14 después del
anterior: esa es la parte del ciclo que casi no varía. Los días fértiles que
muestra son una estimación y están marcados como tal — no sirven como método
anticonceptivo.

### Por qué se cruza con el resto de la app

- **Balanza**: en fase lútea retiene entre 1 y 2 kg de líquido. Sin ese aviso,
  una subida de la semana previa al período parece un fracaso de la dieta.
- **Medidas**: los senos cambian de tamaño durante el ciclo. El contorno de
  pecho es el dato que va a mirar el cirujano el 10 de febrero de 2027, así que la app
  recomienda medir siempre entre el día 5 y el 10 del ciclo.
- **Entrenamiento**: sugerencias por fase, dichas como pista y no como regla.
- **Hierro**: aparece solo si los últimos períodos vinieron largos o abundantes.

---

## Cargar comida con una foto

En la pestaña **Comida**, arriba de todo. Se le saca una foto al plato y Claude
estima qué hay y cuántos gramos. Lo que vuelve es un **borrador editable**: ella
corrige los gramos y recién ahí se guarda.

### Por qué es un borrador y no un número final

Desde una foto no se puede ver el aceite con el que se cocinó (una cucharada son
126 kcal), ni la profundidad del plato, ni si el corte es magro. La estimación de
la porción es siempre la parte más floja. Por eso cada alimento viene con un
nivel de confianza, y cuando es "baja" la app lo dice.

Cuando pueda usar la balanza, que la use: va a ser más exacto. La foto es para
cuando come afuera o para algo que no está en la lista de alimentos.

### Qué hay que configurar (una sola vez)

**1 · Crear una clave de API.** Entrar a `console.anthropic.com`, sección
*API Keys* → *Create Key*. Esto es **aparte de la suscripción de Claude**: se
paga por uso y hay que cargarle crédito.

**2 · Cargar tres variables en Vercel.** En el proyecto de la app de Nilmar:
*Settings → Environment Variables*. Agregar:

| Nombre | Valor |
|---|---|
| `ANTHROPIC_API_KEY` | la clave del paso 1 |
| `SUPABASE_URL` | la dirección del proyecto de Supabase |
| `SUPABASE_ANON_KEY` | la clave publishable (la misma que usa la app) |

**3 · Volver a publicar.** Vercel toma las variables nuevas recién en el próximo
deploy. Con subir los archivos a GitHub alcanza.

La carpeta `api/` se convierte sola en una función de servidor: no hay que
configurar nada más.

### Por qué la clave va en el servidor y no en la app

La app es una página pública: cualquiera que la abra puede leer su código. Si la
clave estuviera ahí, cualquiera podría usarla y la factura llegaría igual. Por eso
la foto se manda a `api/analizar-comida`, que corre en Vercel, y la clave nunca
sale de ahí.

Esa función además **verifica la sesión de Supabase** antes de llamar a Claude.
Sin esa verificación, cualquiera que descubriera la dirección podría gastar
crédito ajeno. Como efecto secundario, la cámara solo anda con la cuenta
conectada — si no lo está, la app lo avisa y ofrece el link para conectarse.

### Qué cuesta

Cada foto se achica a 1000 px antes de subirla (de unos 4 MB a menos de 200 KB),
lo que baja el costo y la hace más rápida con datos móviles.

Con `claude-sonnet-5-5`, cada foto son unos **0,7 centavos de dólar**. Cinco
fotos por día, todos los días, dan alrededor de **1 dólar por mes**.

Si se quiere más barato, cambiar `MODELO` arriba de `api/analizar-comida.js` por
`claude-haiku-5-5`: sale unas veinte veces menos, a cambio de estimaciones menos
finas. Es una línea.
