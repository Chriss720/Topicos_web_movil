# Respuestas Cortas y Sencillas para Pasar a Mano (Sin Computadora)

---

## 📄 HOJA 1 — Portada

- **Reglas de auditoría:** Marcar las 5 casillas `[X]`.
- **Equipo auditado:** `Equipo CristianM - Kevin - Joel - CristianD - Dylan`
- **Equipo auditor:** `Equipo CristianM - Kevin - Joel - CristianD - Dylan`
- **Dominio real del sistema:** `Entregas y envíos de paquetes (código actual) / Reciclaje de residuos (diseño del proyecto)`

---

## 📄 HOJA 2 — Preparación y recepción de evidencias

- **Acta de recepción:**
  - `[X]` **E1** | `[X]` **E2** | `[X]` **E3** | `[ ]` **E4** | `[X]` **E5** | `[X]` **E6**

- **Faltantes / restricciones de evidencia:**
  ```text
  Falta el código de Flutter (E4) y entrenar el modelo del asistente (parte de E3 y E5). Actualmente se cuenta con el frontend web HTML, el recomendador con reglas y los servicios en Docker.
  ```

- **Mapa de lo que YA existe (AS-IS)** *(dibujo sencillo a lápiz)*:
  ```text
  [Navegador Web] ---> (HTTP :8080) ---> [Gateway Nginx]
                                               |
                         +---------------------+
                         v
                [Servicio Pedidos] ---> (Guarda folio / BD)
                         |
                         | HTTP /sugerir (si falla -> Plan B camioneta)
                         v
               [Servicio Recomendar] ---> [Modelo .joblib] + [reglas.py]
  ```

- **Una afirmación que el equipo todavía no puede demostrar:**
  ```text
  Que la app en Android y el chat del asistente ya estén conectados en vivo al servidor.
  ```

---

## 📄 HOJA 3 — Auditoría 1 · API y datos *(Cristian David)*
*(Nota: Lo que Cristian David ya escribió a mano en su hoja está muy bien y puede quedarse tal cual. Si necesitan llenar algo faltante, usen esto)*:

- **Casillas:** `[X]` 1 | `[X]` 2 | `[X]` 3 | `[X]` 4 | `[ ]` 5
- **Ruta y método:** `POST /pedidos (o POST /entregas/recomendar/)`
- **Entrada relevante:** `JSON con datos del paquete: distancia_km, peso_kg, hora_salida, clima y zona.`
- **Salida esperada y documentada:** `201 Created con folio, medio asignado, confianza y corregido_por_reglas: true (o 400 si faltan datos).`
- **Responsable en código:** `Cristian David` | **Referencia E# / archivo:** `E2 / views.py (o app.py)`
- **Prueba de papel: confirmación duplicada:**
  ```text
  La primera petición devuelve 201 Created y crea el folio. La segunda devuelve 200 OK con el mismo folio (o 409 Conflict) usando un ID único de petición (idempotencia) para no duplicar el pedido.
  ```

---

## 📄 HOJA 4 — Auditoría 2 · Flutter web y móvil *(Joel Josafat)*

- **Casillas:** `[ ]` 1 | `[ ]` 2 | `[X]` 3 | `[X]` 4 | `[X]` 5

- **Tabla: Comparación de comportamiento:**

| Situación | Qué se ve en web | Qué se ve en Android |
| :--- | :--- | :--- |
| **API sin conexión** | `Muestra aviso en rojo de "Servicio inalcanzable / Error de red".` | `Pendiente. Debe mostrar mensaje de sin conexión y botón de reintentar.` |
| **Respuesta 400 por datos inválidos** | `Muestra error 400 indicando qué campos faltan o están mal.` | `Pendiente. Debe mostrar alerta pidiendo corregir los datos del formulario.` |
| **Modelo tarda 15 segundos** | `Corta a los pocos segundos por timeout y aplica el Plan B (camioneta).` | `Pendiente. Muestra icono de carga y luego recibe la respuesta del Plan B.` |
| **Pedido creado, respuesta perdida** | `Muestra error de red aunque el pedido sí se guardó; si da clic otra vez se duplica.` | `Pendiente. Muestra error de tiempo de espera y permite consultar el folio.` |

- **Archivo / widget / clase:**
  ```text
  index.html (función fetch de envío) / En Flutter: pantalla del formulario (StatefulWidget)
  ```
- **Qué acoplamiento evita y qué cambio facilita:**
  ```text
  Evita meter las reglas del negocio o el modelo de IA dentro de la pantalla. Facilita cambiar el modelo o las reglas en el servidor sin tener que actualizar la app.
  ```

---

## 📄 HOJA 5 — Auditoría 3 · IA integrada *(Dylan Barranco)*
*(Solo para completar los renglones que le faltaron a Dylan)*:

- **A. Caso real: entrada — predicción — regla — salida final:**
  ```text
  Entrada: paquete ligero (0.3 kg) a las 3:00 AM -> Predicción: "dron" (84%) -> Regla: prohíbe volar drones de noche -> Salida final: "moto", corregido: true.
  ```
- **B. Prueba: «¿Cómo va el folio X?» / «¿Por qué me sugirió Y?» / «¿Qué horarios tienen?»**
  ```text
  Pendiente en código. El folio X se debe consultar directo en la base de datos; "por qué sugirió Y" explica la regla aplicada; y los horarios salen de los documentos del corpus.
  ```
- **C. IA como apoyo al desarrollo (si se utilizó):**
  ```text
  Se usó para apoyar en la estructura del código y el dataset. Rechazamos la sugerencia de cargar el modelo en cada petición y mejor lo cargamos una sola vez en memoria (@lru_cache) con las reglas separadas en reglas.py.
  ```

---

## 📄 HOJA 6 — Auditoría 4 · Arquitectura y fallos *(Cristian Mercado)*

- **Clasificación basada en evidencias:** Marca `[X] Servicios independientes` *(o `[X] Monolito Django + API` si revisan `plataforma-entregas`)*.
- **Prueba de la clasificación:**
  ```text
  En docker-compose se levantan 3 contenedores separados (gateway, pedidos y recomendar) que se hablan por red HTTP. Pedidos guarda la orden y Recomendar tiene el modelo y las reglas; si se reinicia Recomendar, Pedidos sigue funcionando.
  ```
- **Casillas de Microservicios:** Marca las 4 con `[X]`.

- **Tabla: Simulación: cae el recomendador:**

| Función | ¿Debe seguir disponible? | Qué componente decide / cómo responde |
| :--- | :---: | :--- |
| **Ver catálogo** | `Sí` | `Responde el backend principal leyendo la base de datos (200 OK).` |
| **Consultar folio guardado** | `Sí` | `Responde el servicio de pedidos buscando el folio en la BD (200 OK).` |
| **Pedir recomendación nueva** | `Sí (Plan B)` | `El servicio de pedidos detecta el fallo y asigna "camioneta" por defecto (Plan B).` |
| **Consultar horarios del negocio** | `Sí` | `Responde el backend o el cliente porque es información fija que no usa el recomendador.` |

- **Conclusión: ¿qué costo adicional de complejidad aceptaron o evitaron y por qué?**
  ```text
  Aceptamos la complejidad de usar varios contenedores y llamadas de red con timeout porque los modelos de IA son pesados; así, si el recomendador falla o se actualiza, los pedidos no se detienen.
  ```

---

## 📄 HOJA 7 — Auditoría 5 · Patrones aplicados *(Kevin Alejandro)*

| Patrón / decisión | Archivo o componente | Problema que evita / por qué no aplica |
| :--- | :--- | :--- |
| **Strategy / variación** | `medios.py y reglas.py` | `Evita tener muchos if/else en la vista para calcular el envío de cada transporte o cambiar de modelo.` |
| **Adapter / traducción** | `recomendador.py / recomendar/app.py` | `Traduce las probabilidades del modelo (.joblib) a una respuesta simple (medio y motivo) para el sistema.` |
| **Repository / datos** | `models.py (ORM de Django)` | `Evita escribir SQL directo en las vistas y permite cambiar entre SQLite y PostgreSQL fácilmente.` |
| **Facade / caso de uso** | `pedidos/app.py (crear_pedido)` | `Agrupa en una sola función pedir la recomendación, aplicar el Plan B y generar el folio.` |
| **Gateway / BFF** | `gateway/nginx.conf` | `El Gateway da una sola entrada (:8080) y oculta los servicios internos. BFF no aplica porque usan el mismo JSON.` |
| **Flutter: estado o UI** | `index.html (Pendiente en Flutter)` | `Mantiene la pantalla delgada: solo muestra datos y formularios sin meter lógica de negocio.` |
| **Otro que sí exista** | `Front Controller (urls.py) / Cache (@lru_cache)` | `urls.py dirige todas las rutas y @lru_cache evita recargar el archivo del modelo en cada clic.` |

- **Contraprueba obligatoria:**
  ```text
  Patrón elegido: Adapter (en recomendador.py).
  Si se elimina: La vista tendría que cargar el modelo y manejar pandas y probabilidades directamente, haciendo el código difícil de cambiar si usamos otro modelo.
  Costo de conservarlo: Tener un archivo más y mantener la clase intermedia que traduce los datos.
  ```

---

## 📄 HOJA 8 — Informe de hallazgos · Evidencia

### Hallazgo 1
- **Área:** `Flutter / Asistente IA` | **Severidad:** `Crítico` | **Estado:** `Confirmado` | **Tarjeta:** `08 / 11`
- **Hecho observado + evidencia:**
  ```text
  Falta el código de la app en Flutter (E4) y el entrenamiento del asistente (E3/E5); actualmente solo están en el documento de diseño y solo existe el cliente web HTML.
  ```
- **Consecuencia / corrección mínima:**
  ```text
  No se puede probar la app en Android ni el chat. Corrección: crear el proyecto Flutter conectado al Gateway y entrenar el clasificador de intenciones del bot.
  ```

### Hallazgo 2
- **Área:** `Backend / Datos` | **Severidad:** `Mayor` | **Estado:** `Confirmado` | **Tarjeta:** `13`
- **Hecho observado + evidencia:**
  ```text
  En el microservicio de pedidos (pedidos/app.py), las órdenes se guardan en una lista en memoria RAM (pedidos_db) en vez de base de datos, aunque en el monolito Django sí se usa PostgreSQL.
  ```
- **Consecuencia / corrección mínima:**
  ```text
  Si el contenedor de pedidos se reinicia, se borran los folios creados. Corrección: conectarlo a SQLite o PostgreSQL y agregar la ruta GET por folio.
  ```

### Hallazgo 3
- **Área:** `Backend / API` | **Severidad:** `Menor` | **Estado:** `Confirmado` | **Tarjeta:** `01`
- **Hecho observado + evidencia:**
  ```text
  El endpoint POST /pedidos en views.py y app.py no revisa si una petición está repetida antes de guardar.
  ```
- **Consecuencia / corrección mínima:**
  ```text
  Si el usuario da doble clic por internet lento, se crean dos pedidos con distinto folio. Corrección: bloquear el botón al enviar y revisar una llave de idempotencia.
  ```

---

## 📄 HOJA 9 — Defensa y dictamen

- **Respuesta del equipo auditado:** Marca `[X] aceptado`
  ```text
  Aceptamos los hallazgos. El backend con modelos de IA, reglas de negocio y microservicios en Docker ya funciona; queda pendiente integrar las pantallas de Flutter y el asistente entrenado.
  ```
- **Dictamen del equipo auditor:** Marca `[X] Se requieren correcciones importantes antes de entregar.`
- **La primera corrección que priorizaríamos:**
  ```text
  Guardar los pedidos del microservicio en base de datos y conectar la pantalla principal de Flutter al Gateway.
  ```
- **Preguntas de defensa oral:** *(Marca las 4 con `[X]`)*
  1. **¿Por qué es monolito o microservicios?** `Es microservicios porque Pedidos y Recomendar corren en contenedores separados y se hablan por red HTTP, no por código compartido.`
  2. **¿Qué deja de funcionar si se cae un modelo?** `Solo la sugerencia de la IA; el sistema sigue creando pedidos usando el Plan B (asigna camioneta por defecto).`
  3. **¿Qué separa las reglas de la UI?** `La API con JSON: la pantalla solo manda el formulario y muestra la respuesta, mientras que reglas.py decide en el servidor.`
  4. **¿Cuál patrón quitarían y por qué?** `Quitaríamos los microservicios para dejar un monolito modular en Django, porque para un equipo chico es más sencillo no administrar varios contenedores.`

---

## 🎴 HOJAS 10, 11 y 12 — Las 18 Tarjetas (Respuestas de 1 renglón)

### Hoja 10 (Ronda 1)
- **01 Dos clics, dos pedidos** → `confirmado`
  ```text
  No hay idempotencia todavía; en views.py y app.py cada POST crea un folio nuevo sin revisar si fue doble clic.
  ```
- **02 Puerta única, ¿de verdad?** → `no aplica`
  ```text
  Se rompe el encapsulamiento del Gateway. En nuestro docker-compose solo el puerto 8080 es público; los demás son internos.
  ```
- **03 La regla no figura** → `no aplica`
  ```text
  Se pierde saber si decidió el modelo o la regla. En nuestro código sí se compara el preferido y devuelve corregido: true.
  ```
- **04 Respuesta demasiado amplia** → `pendiente`
  ```text
  Revisaríamos en views.py y models.py qué datos devuelve la ruta del folio y si pide sesión o permiso del usuario.
  ```
- **05 Funciona en Chrome** → `pendiente`
  ```text
  En el emulador Android, localhost apunta al mismo teléfono virtual. Para llegar a la PC se debe usar 10.0.2.2.
  ```
- **06 Una lógica, dos copias** → `no aplica`
  ```text
  Siempre debe decidir el backend (reglas.py). El cliente solo valida que no vayan campos vacíos por comodidad.
  ```

### Hoja 11 (Ronda 2)
- **07 Confianza alta, opción inviable** → `no aplica`
  ```text
  Debe descartar la opción prohibida, elegir la siguiente válida del ranking y marcar corregido_por_reglas: true.
  ```
- **08 El chat adivina un folio** → `pendiente`
  ```text
  Faltaría ver en el código que el bot consulte el folio en la base de datos en vez de responder un texto fijo.
  ```
- **09 RAG con datos vivos** → `no aplica`
  ```text
  El estado del pedido debe consultarse en vivo por la API/BD; el corpus solo es para documentos fijos como leyes y horarios.
  ```
- **10 Entrena en cada petición** → `no aplica`
  ```text
  El modelo se entrena antes (en entrenar_arbol.py). La vista solo carga el archivo .joblib ya entrenado y predice.
  ```
- **11 IA externa sin entrenamiento** → `pendiente`
  ```text
  No cumple con el proyecto 2, porque se pide entrenar un clasificador propio con nuestro CSV de intenciones.
  ```
- **12 Cliente desacoplado** → `no aplica`
  ```text
  No es incorrecto; como web y móvil usan los mismos datos ligeros, una sola API alcanza y no hace falta un BFF.
  ```

### Hoja 12 (Ronda 3)
- **13 Réplicas y base local** → `no aplica (en Django) / confirmado (en Flask)`
  ```text
  Cambiaríamos SQLite local por una sola base de datos PostgreSQL compartida entre todas las réplicas (como en nuestro docker-compose).
  ```
- **14 Servicio o módulo** → `no aplica`
  ```text
  Si se despliegan juntos en el mismo servidor son un monolito modular; falta que corran en procesos separados y se hablen por red.
  ```
- **15 Fallo que se contagia** → `no aplica`
  ```text
  Se acoplaron por no poner timeout o llamar a la IA al consultar. Nosotros usamos timeout de 3.5s y Plan B para no bloquear.
  ```
- **16 Correo antes de confirmar** → `no aplica`
  ```text
  Se envía un correo de un pedido que falló y no se guardó. Se evita mandando el correo hasta que termine la transacción (on_commit).
  ```
- **17 Patrón innecesario** → `no aplica`
  ```text
  No la aceptaríamos; si solo hay una regla fija que no cambia, basta un if o función simple sin crear clases de más.
  ```
- **18 La IA dijo que sí** → `no aplica`
  ```text
  El nombre no basta; la prueba es ver en el código que realmente convierta las probabilidades del modelo al formato de la app.
  ```
