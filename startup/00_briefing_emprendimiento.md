# InfoCar: de proyecto de curso a emprendimiento

*Briefing del 29 de noviembre de 2026. Reúne todo lo que el repo dice sobre el proyecto, el equipo y los avances, y lo lee como si InfoCar fuera una empresa que parte mañana.*

> **Cómo leerlo.** Las cifras con fuente vienen de los entregables (deck `global-sm_v15`, *Internal Analysis* de la etapa 1, `context/` y `research/`) y conservan la cita de su documento de origen. Las marcadas **[cálculo propio]** son aritmética sobre esas cifras. Las marcadas **[recomendación]** son mi opinión, no decisiones del equipo.

---

## 1. En una página

| | |
| --- | --- |
| **Qué es** | Una app que, frente al auto y con fotos guiadas del celular, le dice a quien compra un usado **cuánto pagar como máximo** y **cuánto costará dejarlo listo para vender**. |
| **Fórmula del producto** | `Precio máximo = valor de mercado − reparaciones estimadas − margen de riesgo` → veredicto **Comprar / Negociar / Pasar**. |
| **Problema** | Asimetría de información (Akerlof, 1970): el vendedor conoce el estado real del auto y el comprador no. El mismo modelo (F-150) se publicó entre CLP 2,0M y 68,9M en 2025 (Guzmán, 2026). |
| **Cliente inicial** | Compraventas pequeñas y medianas de Santiago: **487 empresas** (SII 451002). Cada una compra en promedio **≈3 autos al mes**, y la mitad compra ≈1. |
| **Segundo y tercer mercado** | Personas que compran a un particular (B2C, reporte suelto) y aseguradoras (pre-inspección; 2,23M de autos asegurados). |
| **Modelo de ingresos (hipótesis)** | B2B: plan mensual de CLP 59.900–149.900. B2C: reporte de CLP 7.990–24.990. Aseguradoras: ≈CLP 5.000 por escaneo (idea de clase). |
| **Diferenciador** | Une tres capas que hoy se venden por separado: **daño visible en fotos + costo de reparación local + precio de mercado**. Sin hardware y en cualquier auto, aunque solo se haya visto en un aviso. |
| **Límite declarado** | Es un pre-filtro, no un certificado: una foto no ve el motor ni la caja. |
| **Estado real** | Idea validada **solo con información secundaria**. No hay producto, ni clientes, ni entrevistas de campo, ni empresa constituida. |
| **Lo que sí hay** | Una investigación de mercado muy sólida, un diseño de estudio listo para aplicar, una estrategia (PESTEL → Porter → FODA → 4 líneas → 4 metas) y un plan de startup con fases y criterios para avanzar. |

---

## 2. El problema, con números

- **El mercado es grande:** 1.060.919 transferencias de usados en 2025 (+5,8 %), con 3,4 usados por cada nuevo; 908.310 entre enero y octubre de 2026 (+3,0 %). El 58 % ocurre en la Región Metropolitana (CAVEM, 2026a, 2026b; The Clinic, 2026b).
- **Quién compra:** el 85,7 % de los usados los compran personas y el 14,3 % empresas (octubre de 2026; The Clinic, 2026b).
- **El estado del auto no se puede comprobar antes de pagar.** Revisarlo hoy es lento, caro o no mira el estado físico:

| Forma de revisar | Costo por auto | Tiempo | Qué no resuelve |
| --- | --- | --- | --- |
| Inspección precompra (Serviteca CyT, Ojo Mecánico) | CLP 82.000–102.000 | 1–3 horas | Hay que agendar; no entrega un precio de mercado |
| Inspección a domicilio de Chileautos (CertifyCar) | CLP 59.990 + traslado | ≈1 hora el reporte | Igual que la anterior |
| Informe Autofact | CLP 5.990–8.990 | Minutos | Solo historial legal y precio, nada físico |
| Portales + planilla | Horas de personal | Largo | Cada vendedor tasa distinto |
| ChatGPT con fotos | Gratis | Minutos | Inventa contenido y no conoce los precios chilenos |

- **La ley protege poco:** si una automotora declara que el auto es usado, no aplica la garantía legal (art. 14, Ley 19.496), y quien compra a un particular no tiene ninguna protección del SERNAC. Las causas por fraude están en su máximo en 12 años: 41.700 entre enero y septiembre de 2025 (+64 %).

---

## 3. El producto

### Cómo funciona (lámina 6 del deck)

1. **Fotografiar el auto:** fotos guiadas, más marca, modelo, año, kilometraje y precio pedido.
2. **InfoCar calcula:** comparables de mercado, más las fallas típicas del modelo validadas por mecánicos, más el daño detectado en las fotos.
3. **Resultado claro:** precio máximo de compra, rango de costo de reparación y veredicto.

El precio lo calcula una **regresión, no el modelo de lenguaje**. El LLM solo ordena el texto del aviso y redacta la explicación.

### Arquitectura técnica propuesta (`context/benchmarks_referentes_internacionales_vg.md`, §7.3)

| Etapa | Qué hace | Dificultad real |
| --- | --- | --- |
| 1. Captura guiada | Máscara en pantalla para 8 vistas; revisión de luz y desenfoque en el teléfono | Media |
| 2. Segmentación de piezas | YOLOv8 / MobileNetV2-UNet: parachoque, capó, puertas | Media; hay datasets públicos (CarDD) |
| 3. Detección de daños | Abolladura, raya, trizadura, desalineación | **Alta:** el daño menor y las fotos sin control siguen siendo difíciles (55 estudios; Hasan et al., 2025) |
| 4. Puntaje de certeza y derivación | Bajo un umbral de confianza, pide otra foto o un peritaje presencial | Media |
| 5. Del daño a la operación de taller | Desabolladura sin pintura, pintura de paño, reemplazo | Media; son reglas |
| 6. Costo en CLP y precio de mercado | Baremo local de repuestos y mano de obra, más el precio por scraping | **Muy alta:** **no existe** un baremo chileno y Chileautos prohíbe el scraping |

**La tecnología base es barata y existe:** Google Cloud Vision cobra USD 1,50 por 1.000 imágenes, y el costo de IA por auto evaluado sería menor a USD 0,02. **Lo difícil y valioso son los datos locales:** costos de reparación por modelo, precios reales de transacción y fallas típicas validadas.

### Confiabilidad: el centro del producto

- Un modelo de visión general inventa contenido en el **78 %** de los reportes de daño. Anclado a un modelo de segmentación dedicado, baja al **31 %** (100 reportes revisados por personas; Hogale et al., 2026).
- La exactitud es la principal barrera para el 74 % de los dealers de EE. UU. (Cox Automotive, 2025), y la empresa responde por lo que dice su IA (caso Air Canada, 2024).
- La **meta 1** del examen exige bajar del 31 % al **≤ 10 %**. Eso requiere **revisión humana**, y esa revisión es un costo operativo que el modelo de negocio todavía no tiene resuelto (ver §8).

---

## 4. Mercado y clientes

### Embudo B2B (SII 451002, cifras vigentes del deck v15)

| Capa | Empresas | Qué es |
| --- | --- | --- |
| TAM | 4.116 | Todos los vendedores minoristas de vehículos de Chile (techo) |
| SAM | 1.066 | Pequeñas y medianas de todo Chile |
| SOM | **487** | Pequeñas y medianas de Santiago, con nombre y RUT |

Segmentos dentro de los 487: B1 Pequeña 1–2 (255 empresas, ≈1 auto al mes), B2 Pequeña 3 (136, ≈3 al mes) y B3 Mediana (96, ≈9 al mes).

> ⚠️ `context/market_context.md`, `context/buyer_persona_tam_sam_som.md` y el *Internal Analysis* todavía usan cifras antiguas de la actividad 451 (4.325 / 1.109 / 557). **Las vigentes son las de arriba.**

### Buyer persona: Camilo

Es un personaje compuesto, no una persona real: dueño de una compraventa mediana de Santiago, que compra unos 7 autos al mes, no tiene mecánico propio y decide solo. Lo adopta si en menos de 2 minutos le da un precio y un rango de reparación que coinciden con la factura del taller. Lo abandona si se equivoca una o dos veces. Su JTBD: *“cuando me ofrecen un auto, quiero saber rápido cuánto me cuesta dejarlo vendible y en cuánto lo vendo, para comprar solo los que dejan margen”*.

### El tamaño honesto del negocio [cálculo propio]

| Escenario | Clientes | Ingreso anual |
| --- | --- | --- |
| Meta 4 del examen (10 dealers × CLP 59.900) | 10 | ≈CLP 7,2M |
| Equilibrio con un equipo mínimo (*Internal Analysis*, §7.4) | 31 | Costo fijo CLP 2,75M al mes |
| Equilibrio con 2 ingenieros pagados | 70 (14 % de Santiago) | Costo fijo CLP 6,25M al mes |
| 10 % de los 487 de Santiago, con ARPA base de CLP 99.300 | ≈49 | ≈CLP 58M |
| **100 % de los 487** de Santiago, con ARPA base | 487 | **≈CLP 580M** |
| 100 % de los 1.066 de Chile, con ARPA base | 1.066 | ≈CLP 1.270M |

**Conclusión:** el B2B de Santiago por sí solo da para una empresa pequeña y rentable, pero no para una startup de alto crecimiento. El *Internal Analysis* ya lo decía: “at these prices, the dealer niche in Chile is small”. Las palancas para crecer son:

- **Aseguradoras:** a CLP 5.000 por escaneo, cada 10.000 escaneos suman ≈CLP 50M, cerca de todo el ARR B2B del escenario base a 2029 (CLP 67M) **[cálculo propio]**. Pero es una idea de clase sin validar, y Mapfre ya tiene su propia app de fotos.
- **B2C:** las personas hacen ≈485.000 compras al año en Santiago. Cada 1 % que compre un reporte suma ≈CLP 39–121M al año **[cálculo propio]**. Adquirir cada cliente es caro, porque compra una vez cada varios años.
- **Regiones y otros países**, ya en la fase 3–4 del roadmap.

---

## 5. Competencia

| Actor | Qué hace | Amenaza |
| --- | --- | --- |
| **Rodar** | Precio máximo, margen y días de venta, más un rango de reparación, todo **con un dispositivo OBD2**. En acceso anticipado con lista de espera. | **Alta:** el más parecido |
| **Autofact / Autopress** | Historial y precio por patente; dice trabajar con el “70 % de las automotoras” en transferencias | **Alta:** tiene la distribución |
| **AutoGest** | Tasador con IA por CLP 59.990 al mes; dice tener 200+ dealers | Alta; fija el ancla de precio |
| **GoAuto** | “Sistema operativo” del dealer con pricing (GAIA) | Media–alta |
| **Inchcape** | Piloto de cotización de reparaciones por fotos para dueños de BMW en Chile y Perú (2025) | Entrante de la misma cadena |
| **Mapfre AutoInspección / Tractable** | Inspección por fotos para seguros | Pueden entrar por las aseguradoras |
| **Kavak** | Inspecciona 240 puntos, pero solo lo que compra; no vende el servicio | Baja |
| **Celular + chatbot gratis** | El 78 % de los chilenos ya usó IA generativa, pero solo el 21 % confía en ella | **El sustituto más fuerte** |

**Porter (lámina 42):** rivalidad media, nuevos entrantes media–alta, sustitutos alta, compradores alta y proveedores media. *“High is not bad”*: muestra qué hay que resolver antes del lanzamiento.

**Posición libre:** entre las herramientas para dealers chilenos, ninguna lee el estado del auto desde fotos. Rodar usa OBD2, que ve el motor pero no la carrocería. Conviene presentarlo como *“sin hardware, sirve para cualquier auto, incluso uno visto en un aviso”*, no como *“más preciso que Rodar”*.

**Lección internacional** (benchmarks): Shift quebró en 2023 y Cazoo en 2024 por comprar autos a balance propio. Por eso InfoCar es **asset-light**: no compra ni vende autos y no certifica.

---

## 6. Estrategia definida en el curso

### FODA resumido (láminas 45–46)

- **Fortalezas:** S1 tres capas en una (daño, reparación y precio); S2 IA anclada con revisión humana; S3 cuesta ≈CLP 20.000 por auto para el dealer promedio; S4 un mismo motor para B2B y B2C.
- **Debilidades:** W1 solo ve el exterior; W2 el modelo aprende de precios de aviso, no de ventas reales; W3 no hay una base chilena de costos de reparación; W4 la marca es nueva y el precio no está probado.
- **Oportunidades:** O1 el mercado crece aunque la economía no; O2 no hay garantía legal y el fraude está alto; O3 las garantías vencen o no pasan al siguiente dueño; O4 las aseguradoras; O5 las marcas chinas no tienen una curva pública de reventa.
- **Amenazas:** T1 el chatbot gratis; T2 la tecnología está al alcance de cualquiera; T3 las pymes están en un nivel digital inicial; T4 la ley de datos (desde el 15 de octubre de 2027, multas de hasta 20.000 UTM) y la responsabilidad por lo que dice la IA; T5 al dealer irse no le cuesta nada.

### Cuatro líneas y cuatro metas (láminas 47–50)

| Línea | Meta | Plazo | La valida | Responsable |
| --- | --- | --- | --- | --- |
| 1 · Reportes de daño verificados | 100 reportes revisados por mecánico, ≤ 10 % con contenido inventado | Mes 3 | SO1 · SO3 | Ramírez V. |
| 2 · Base de precios y reparaciones | Precios reales de 60 dealers; ≥ 3 de 6–8 talleres comparten los suyos | Semana 4 · mes 3 | SO2 + siguiente estudio | Parraud J. |
| 3 · Pre-inspección para aseguradoras | 3–4 entrevistas y 1 acuerdo de piloto | Mes 6 | Siguiente estudio | Marín G. |
| 4 · Plan mensual para dealers | 10 de los 60 dealers del estudio firman el plan | Mes 3 | SO5 | León M. |

La meta 4 tiene una carta Gantt de 12 semanas, 4 tareas, 11 subtareas y 145 horas internas (lámina 50).

### El estudio diseñado (listo para aplicar)

- **Objetivo general:** comprender cómo se valora la certeza técnica y económica al fijar el valor de transacción de un auto usado.
- **SO1–SO5:** daños físicos y estéticos · anticipación del costo · barreras de adopción · experiencia con talleres · atractivo y disposición a pagar (Top-2 Box + Van Westendorp).
- **Diseño mixto secuencial.** Ideal: 10 + 2 entrevistas, 6 focus groups, 100 encuestas B2B y 300 B2C. Realista en 2 semanas: 8 + 2 entrevistas, 3 grupos, **60 dealers + 180 compradores**.

---

## 7. El equipo

Siete estudiantes de último año de Ingeniería Civil Industrial de la UDD. Cinco cursan doble título, todos fueron ayudantes y tienen prácticas en banca, minería, tecnología y servicios (*Internal Analysis*, §6.1). Hoy trabajan **part-time y sin sueldo**.

| Persona | Rol en la startup (*Internal Analysis*) | Responsable de (RACI del curso y dueños en el dashboard) |
| --- | --- | --- |
| **Bruno Caro** | CEO, también Ventas y Growth | Competidores y sustitutos; plan y PESTEL del certamen 2; issues del examen final; conversión de dealers (meta 4, T3) |
| **Sebastián Ramírez** | COO | Roadmap y proyecciones; modelo de negocio; diseño muestral (workshop 3); deck y guion del certamen 2; construir la oferta (meta 4, T2) |
| **Joaquín Parraud** | CFO | TAM-SAM-SOM y buyer persona; mercado legal; proyecciones; deck v15 con el dashboard; dueño de la meta 2 |
| **Vicente Ramírez** | CTO | Alucinaciones y adopción de IA; ordenó el repo y el README; deck v14; dueño de la meta 1 |
| **Daniel Cuero** | Head of Data and Pricing | Referentes internacionales; modalidades de venta; consolidado y guion del certamen 1; análisis de clases; términos y consentimiento de datos (meta 4) |
| **Gabriel Marín** | Head of Product and CX | Organigrama, misión y visión; dueño de la meta 3 (aseguradoras); uso semanal (meta 4, T4) |
| **Moisés León** | Head of Tech Ops and Mechanics Network | Disposición a pagar; marco legal y contactos con talleres; dueño de la meta 4 |

**Organigrama planeado:** estructura simple en la etapa 0 (octubre de 2026 a marzo de 2027), funcional en la etapa 1 (2027–2028) y por segmento (B2B y B2C) sobre una plataforma común desde 2029. Regla de contratación: un rol se contrata cuando el ingreso recurrente mensual supera 1,2 veces su costo.

**Misión:** dar a cada dealer un precio máximo confiable por auto, combinando el mercado, el estado que muestran las fotos y las fallas típicas del modelo. **BHAG 2035:** que 1 de cada 5 usados que compran empresas en Chile pase antes por InfoCar (≈35.000 al año).

---

## 8. Dónde está la complejidad real

Ordenado de más a menos crítico **[recomendación]**.

1. **Nadie en el equipo construye software o modelos de visión.** Los siete son ingenieros industriales. El CTO está asignado, pero el plan recién contrata un full-stack al llegar a 30 clientes pagos (fase 2), mientras que el MVP se construye en la fase 1, de abril a septiembre de 2027. **No está resuelto quién programa el MVP.**
2. **La base chilena de costos de reparación no existe** (W3), y los talleres tienen poco incentivo para compartir sus precios: un auto asegurado espera 29 días para entrar al taller (CMF, 2026b). Sin esa base, el producto es un detector de daños sin precio, y eso ya lo ofrecen Tractable o Inchcape.
3. **Acceso a datos de precio:** Chileautos (≈70.000 avisos) prohíbe el scraping y Mercado Libre bloquea los crawlers. Yapo y los remates son la vía permitida. Además, los precios de aviso no son precios de venta (W2). La fuente más valiosa serían las ofertas reales que registren los propios dealers.
4. **La revisión humana choca con el margen.** Para bajar del 31 % al 10 % se necesita un mecánico que revise. Si una validación cuesta CLP 25.000 (hipótesis del *Internal Analysis*) y el dealer paga ≈CLP 20.000 por auto, **cada reporte revisado pierde plata**. Hay que definir cuándo se revisa: siempre, por muestreo o solo cuando la confianza es baja. El margen bruto de 90 % del plan depende de eso.
5. **Mercado B2B chico y con costo de salida cero** (T5): ver §4. La mitad de los dealers compra ≈1 auto al mes, y para ellos el plan mensual cuesta lo mismo que una inspección.
6. **Competidores con ventaja de distribución:** Autofact ya llega a la mayoría de las automotoras, y Rodar ataca el mismo trabajo. La ventana existe, pero no es larga.
7. **Riesgo legal:** la Ley 21.719 rige desde el 15 de octubre de 2027 y su agencia todavía no está lista; además, la empresa responde por lo que dice su IA. La mitigación ya está escrita: guardar solo datos del vehículo, difuminar patentes y declarar lo que el reporte no ve.
8. **Siete fundadores part-time:** el propio *Internal Analysis* lo marca como riesgo y propone un pacto de socios con vesting.

---

## 9. Avances: dónde estamos

### Lo que se entregó (todo con nota máxima)

| Fecha | Entregable | Qué fijó |
| --- | --- | --- |
| 22-sep-2026 | Stage 1 · Market Research Report v2 | Espacio B2B de inteligencia de precios |
| 12-oct-2026 | Stage 1 · Internal Analysis v1.1 | Propuesta de valor, modelo de negocio, roles, proyecciones, roadmap y riesgos |
| Oct | Workshop 2 | Objetivos de investigación |
| 27-oct-2026 | Certamen 1 | Objetivos SMART y metodología |
| 2–3-nov-2026 | Workshop 3 (decks v5–v6) | Población y muestra: 487 dealers, segmentos por permiso de circulación |
| 10-nov-2026 | Certamen 2 (v9–v10) | PESTEL descriptivo y verificado |
| 22–26-nov-2026 | Examen final (v13–v15) | Porter, selección, FODA, 4 líneas, 4 metas y dashboard |

### Criterios de la fase 0 del propio plan (octubre de 2026 a marzo de 2027)

| Criterio para pasar a la fase 1 | Estado |
| --- | --- |
| 10–15 entrevistas a dealers | ❌ Diseñadas, no aplicadas |
| Prototipo “Wizard of Oz” (una persona y un mecánico arman el reporte) | ❌ |
| ≥ 30 tasaciones revisadas con mecánico, error de valor ≤ 15 % | ❌ |
| ≥ 5 de 10 dealers dicen que pagarían ≥ CLP 60.000 | ❌ |
| ≥ 3 cartas de intención | ❌ |
| Base de fallas de los 20 modelos más transados | ❌ |
| Constitución de la empresa, términos de uso y pacto de socios | ❌ |
| Marca InfoCar en INAPI y dominio | ❌ (pendiente desde octubre) |
| Desglose SII 451001 / 451002 | ✅ Resuelto (487 / 1.066 / 4.116) |

**Lectura:** el trabajo de escritorio está muy por encima de lo normal para una idea en esta etapa, pero **el contacto con clientes está en cero**. Quedan cuatro meses para cumplir los criterios de la fase 0.

---

## 10. Inconsistencias que conviene limpiar antes de mostrarlo afuera

| Tema | Dónde está desactualizado | Versión vigente |
| --- | --- | --- |
| Conteo de empresas | `context/market_context.md`, `buyer_persona_tam_sam_som.md`, *Internal Analysis* (557 / 1.109 / 4.325) | 487 / 1.066 / 4.116 (SII 451002) |
| Proyecciones (56 dealers, CLP 67M de ARR a 2029) | *Internal Analysis* §7 | Recalcular con 487 y los precios vigentes |
| Fecha de la ley de datos | *Internal Analysis* y `market_context.md` (1 de diciembre de 2026) | 15 de octubre de 2027 (Ley 21.855) |
| Precios | 60.000 / 150.000; B2C 7.990 | 59.900–149.900; B2C 7.990–24.990 |
| Compras por empresas | 16,2 %, 15,3 % y 14,3 % en distintos documentos | 14,3 % (octubre de 2026) |
| Diferenciadores | La investigación de competidores proponía un feed de ofertas bajo mercado y remates; el deck final se centra en fotos + base de fallas | Decidir si el feed y los remates siguen en el producto |
| Definición del negocio | `context/business_definition.md` habla de una app de compraventa “end to end” | Información previa a la compra, sin intermediar la venta |
| Preguntas abiertas | Rodar (lanzamiento, precio, si sumará fotos), GoAuto (clientes, precio), qué incluye “subastas” en Autopress | Sin resolver |

---

## 11. Decisiones que el equipo tiene que tomar ahora [recomendación]

1. **Compromiso y participación.** ¿Quiénes siguen y con cuántas horas a la semana? Siete socios con partes iguales es poco habitual. Conviene definir un núcleo y, si hace falta, asesores, con un pacto de socios con vesting, como ya proponía el plan.
2. **Quién construye.** Hay tres caminos: sumar un cofundador técnico (software o ML), externalizar un MVP, o postergar el código y validar primero con un *Wizard of Oz*. Esto último es lo que dice el plan y es lo más barato.
3. **Primer segmento.** Dealers (lo validado en el curso, pero chico), aseguradoras (tickets grandes, pocos compradores, riesgo de que lo construyan ellas) o B2C (volumen, adquisición cara). Recomiendo seguir con dealers para aprender y abrir en paralelo 3–4 conversaciones con aseguradoras, como en la meta 3.
4. **Estrategia de datos.** Licencia o alianza con Yapo o un remate, y que cada dealer piloto registre su oferta real y la factura del taller. Esa base propia es la barrera de la línea 2.
5. **Aspectos formales.** Revisar las reglas de propiedad intelectual de la UDD para proyectos de curso (no está en el repo), constituir una SpA, registrar la marca en INAPI y confirmar plazos y montos de Corfo (Semilla Inicia / Expande) y UDD Ventures antes de postular.

### Próximas 12 semanas propuestas (diciembre de 2026 a febrero de 2027)

| Semanas | Qué | Criterio de éxito |
| --- | --- | --- |
| 1–2 | Pacto de socios, dedicación, búsqueda en INAPI, decisión sobre quién construye | Acuerdo firmado |
| 1–4 | 10–15 entrevistas a dealers con la guía B2B que ya existe (versión realista: 8 + 2) | Costo de una mala compra, cómo tasan hoy, rango de precio |
| 3–8 | *Wizard of Oz*: el dealer manda fotos por WhatsApp y el equipo, con un mecánico aliado, devuelve el reporte en horas | ≥ 30 tasaciones comparadas con la factura real, error ≤ 15 % |
| 6–10 | Base de fallas y costos de los 20 modelos más transados, con 2+ mecánicos por categoría | Cobertura de los modelos que más se tasaron en el piloto |
| 8–12 | Pedir pago o carta de intención a los dealers del piloto | ≥ 5 de 10 pagarían; ≥ 3 cartas de intención |
| 10–12 | Decidir sobre la fase 1 y postular a fondos | Pasa o no pasa la fase 0 |

---

## Fuentes en el repo

- Deck final: `deliverys/Final_exam/global-sm_v15.pptx` (vista previa en PDF) y `Guion_ExamenFinal.md`
- Plan de startup: `deliverys/stage-1/infocar_internal_analysis.pdf`
- Metas y selección: `deliverys/Final_exam/04_metas_SMART.md`, `03_seleccion_PESTEL_FODA.md`, `V15_CAMBIOS.md`
- Mercado y persona: `context/market_context.md`, `context/buyer_persona_tam_sam_som.md`
- Competencia y precios: `research/competidores_sustitutos.md`, `research/disposicion_a_pagar.md`
- Benchmarks y arquitectura: `context/benchmarks_referentes_internacionales_vg.md`
- Bases técnicas: `data/technical-bases/` (Hasan et al., 2025; Amodu et al., 2024)
- Fuentes verificadas con URL: `README.md`
