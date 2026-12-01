# Reporte técnico — Semana 11
## Diagnóstico, distribución y mejora del método de trabajo

**Proyecto:** Observación del trabajo y propuesta ergonómica  
**Equipo:** Ulises Ramírez, Rene Corrales y tercer integrante (nombre por confirmar)  
**Repositorio:** Rene-Co/caso7  
**Tipo de estudio:** Caso didáctico con datos iniciales sintéticos y supuestos de distribución/costos  
**Fecha:** Noviembre de 2026

> **Nota de alcance:** El proyecto base analiza una estación con máquina de ciclo automático y manipulación de bandejas. No se ha confirmado el nombre, material ni especificación de la pieza procesada, ni se cuenta con mediciones reales de planta, plano a escala, tiempos de ciclo o cotizaciones. Por ello, los costos, dimensiones y distancias de este reporte son **supuestos ilustrativos para completar el método académico**, no mediciones ni cotizaciones reales. Deben sustituirse por datos de la empresa o del ejercicio cuando estén disponibles.

---

## 1. Introducción

El estudio de métodos permite observar cómo se realiza un trabajo, identificar actividades que agregan valor y reconocer movimientos, esperas y recorridos que pueden reducirse. En este proyecto se analiza una estación de trabajo atendida por un operador, en la que una máquina ejecuta un ciclo automático mientras el trabajador prepara, acomoda y manipula bandejas.

La herramienta web del repositorio facilita el registro de observaciones, el cálculo de proporciones e intervalos y la comparación de alternativas ergonómicas. El reporte complementa esa herramienta con el análisis del flujo, la distribución de áreas y una estimación económica preliminar.

## 2. Objetivos

### Objetivo general
Diagnosticar el método de trabajo de una estación con ciclo automático y proponer una distribución que reduzca desplazamientos, búsquedas y esfuerzos innecesarios, mejorando el flujo y el aprovechamiento del espacio.

### Objetivos específicos
1. Describir el producto o pieza procesada y el método general de la estación.
2. Clasificar las actividades en operación, inspección, transporte, demora y almacenamiento.
3. Representar el proceso mediante diagramas de flujo, hilos y precedencia.
4. Estimar áreas, movimientos y costos con supuestos claramente identificados.
5. Diseñar una propuesta de distribución y establecer indicadores para evaluar su resultado.

## 3. Descripción del producto y del proceso seleccionado

### Producto
**Pieza procesada en equipo automático, con manejo mediante bandejas.** La información disponible del proyecto no identifica el nombre comercial, material, dimensiones ni tolerancias de la pieza. Estos datos deberán incorporarse tras confirmar el producto real.

Características consideradas para el análisis:
- La pieza se procesa en una máquina que realiza un ciclo automático.
- El operador realiza actividades manuales de preparación, carga/descarga y manejo de bandejas.
- Las bandejas sirven para organizar el material en proceso y evitar su colocación directa en el piso.
- Se propone evaluar una bandeja de cartón o material ligero con peso menor de 200 g como prototipo didáctico; debe comprobarse su resistencia y compatibilidad antes de usarla en producción.

### Recursos utilizados
- Operador de estación.
- Máquina de ciclo automático.
- Bandejas para material entrante, en proceso y terminado.
- Mesa o superficie de apoyo.
- Material de la pieza y consumibles (por confirmar).
- Instrumentos de inspección (por confirmar según especificación).
- Señalización, contenedores y pasillos.
- Herramienta de registro de observaciones y datos.

## 4. Fase 1. Diagnóstico del proceso actual

### 4.1 Datos de observación inicial

| Estado observado | Conteo | Porcentaje |
|---|---:|---:|
| Trabajo manual productivo | 110 | 55 % |
| Espera del ciclo automático | 60 | 30 % |
| Búsqueda de bandejas | 20 | 10 % |
| Otras demoras | 10 | 5 % |
| **Total** | **200** | **100 %** |

La proporción de espera automática es p = 60/200 = 0.30. El intervalo aproximado de confianza de Wald al 95 % calculado en el proyecto es 23.65 %–36.35 %. Para una precisión objetivo de ±5 puntos porcentuales, con p=0.30 y confianza aproximada del 95 %, se estima una muestra de 323 observaciones; faltan 123 observaciones para alcanzar ese tamaño.

Estos resultados son un diagnóstico inicial, no una medición definitiva de productividad. Las observaciones deben distribuirse en distintos periodos y días, seleccionarse de manera aleatoria y realizarse sin interferir en el trabajo.

### 4.2 Diagrama de flujo general del proceso

```mermaid
flowchart TD
  A([Inicio / llegada de material]) --> B[Recibir y colocar material en bandeja]
  B --> C[Trasladar bandeja a estación]
  C --> D[Preparar y cargar pieza]
  D --> E[Iniciar ciclo automático]
  E --> F{¿Ciclo terminado?}
  F -- No --> G[Operador realiza tarea auxiliar segura o espera]
  G --> F
  F -- Sí --> H[Descargar pieza]
  H --> I[Inspección visual o dimensional]
  I --> J{¿Cumple especificación?}
  J -- Sí --> K[Colocar en bandeja de producto conforme]
  J -- No --> L[Identificar y separar no conforme]
  K --> M[Trasladar a almacenamiento de terminado]
  L --> N[Registrar y enviar a área de revisión]
  M --> O([Fin del ciclo])
  N --> O
```

**Precaución:** las tareas auxiliares durante el ciclo automático solo se realizarán si están autorizadas por el procedimiento de seguridad y no requieren ingresar a zonas peligrosas ni distraen al operador de la máquina.

### 4.3 Clasificación de actividades

| Actividad | Tipo | ¿Agrega valor? | Observación |
|---|---|---|---|
| Procesamiento automático de la pieza | Operación | Sí, transforma la pieza | Verificar parámetros de máquina |
| Carga y descarga | Operación | Necesaria para el proceso | Estandarizar agarre y posición |
| Inspección de calidad | Inspección | No transforma; necesaria | Definir criterio y frecuencia |
| Llevar bandejas a la estación | Transporte | No directamente | Acercar material al punto de uso |
| Buscar bandejas | Demora/búsqueda | No | Eliminar con ubicación fija y señalizada |
| Espera del ciclo automático | Demora | No directamente | Evaluar tareas auxiliares seguras |
| Separar producto no conforme | Operación/inspección | Necesaria | Identificación y contenedor dedicado |
| Mantener bandejas en área definida | Almacenamiento | No directamente | Limitar inventario en proceso |

### 4.4 Secuencia, recursos y análisis

La secuencia inicia con la recepción del material, continúa con su preparación y carga, el ciclo automático, descarga e inspección y termina con el almacenamiento o segregación de la pieza. Los recursos principales son el operador, máquina, bandejas, mesa, material, instrumentos de inspección y espacio de circulación.

El dato más relevante es la búsqueda de bandejas (10 % de las observaciones). Una ubicación fija, visible y cercana puede eliminar parte de esa búsqueda. La espera automática (30 %) debe analizarse por separado: no necesariamente es desperdicio total si el operador puede realizar una actividad complementaria segura.

## 5. Fase 2. Distribución y movimientos

### 5.1 Diagrama de hilos — distribución actual (esquemática)

El siguiente recorrido es una **representación cualitativa** de la situación a evaluar; las distancias se deben medir en planta.

```mermaid
flowchart LR
  A[Almacén de material] -->|1. Buscar / tomar bandeja| B[Área de bandejas]
  B -->|2. Llevar material| C[Máquina automática]
  C -->|3. Llevar pieza| D[Mesa de inspección]
  D -->|4. Trasladar conforme| E[Almacén de terminado]
  D -->|5. Separar no conforme| F[Área de revisión]
  C -.->|Búsqueda ocasional| B
```

Registrar en una hoja de recorrido: origen, destino, frecuencia por ciclo, distancia de ida, distancia de regreso y distancia total. La distancia recorrida por periodo se calcula como:

**Distancia total = Σ (distancia del recorrido × frecuencia del recorrido).**

### 5.2 Diagrama de precedencia

```mermaid
flowchart TD
  A[1. Recibir material] --> B[2. Preparar bandeja]
  B --> C[3. Llevar a máquina]
  C --> D[4. Cargar pieza]
  D --> E[5. Ejecutar ciclo automático]
  E --> F[6. Descargar pieza]
  F --> G[7. Inspeccionar]
  G --> H{8. ¿Conforme?}
  H -->|Sí| I[9. Colocar en bandeja conforme]
  H -->|No| J[10. Segregar y registrar]
  I --> K[11. Almacenar producto terminado]
  J --> L[12. Enviar a revisión]
```

La inspección depende de la descarga. El almacenamiento de producto conforme depende de la aprobación; la segregación depende de un resultado no conforme. La preparación de la siguiente bandeja puede realizarse en paralelo con el ciclo automático solo si las condiciones de seguridad y el estándar de operación lo permiten.

### 5.3 Áreas requeridas y técnica de distribución

Se aplica una **estimación por áreas de actividad**. Las superficies son supuestos iniciales y deben validarse con dimensiones reales, equipo, ergonomía, accesos y requisitos de seguridad.

| Área | Distribución actual estimada (m²) | Propuesta (m²) |
|---|---:|---:|
| Máquina y zona de operación | 6.0 | 6.0 |
| Material/bandejas de entrada | 3.0 | 1.5 |
| Inspección | 3.0 | 2.0 |
| Producto terminado | 3.0 | 1.5 |
| Rechazo/revisión | 1.5 | 1.0 |
| Pasillos y maniobra | 5.5 | 4.0 |
| **Total estimado** | **22.0** | **16.0** |

La propuesta representa una reducción teórica de 6 m² (27.3 %) en el espacio asignado. No es una medición real ni debe implementarse sin comprobar anchos de pasillo, evacuación, acceso a mantenimiento y seguridad.

### 5.4 Distribución propuesta (esquemática)

```mermaid
flowchart LR
  A[Entrada de material<br/>Bandeja identificada] --> B[Máquina automática]
  B --> C[Inspección junto a salida]
  C --> D[Conforme<br/>Bandeja de terminado]
  C --> E[No conforme<br/>Contenedor segregado]
  D --> F[Salida / almacén]
  E --> G[Revisión]
```

La propuesta coloca bandejas de entrada y salida dentro del alcance frecuente, identifica cada ubicación y acerca la inspección a la descarga. Se evita cruzar el flujo de producto conforme con el no conforme.

## 6. Fase 3. Evaluación económica

### 6.1 Categorías de costo

- **Mano de obra:** salario y prestaciones del operador por hora.
- **Materiales:** pieza, consumibles y bandejas; el costo real de la pieza está pendiente.
- **Transporte interno:** tiempo de traslado y equipo auxiliar, si aplica.
- **Equipo y maquinaria:** depreciación, mantenimiento y uso por hora.
- **Indirectos:** energía, iluminación, supervisión, limpieza y ocupación del espacio.

### 6.2 Tarifas ilustrativas de operación

Para mostrar el método de cálculo se emplean los siguientes valores hipotéticos en pesos mexicanos. No son cotizaciones ni costos observados.

| Concepto | Supuesto (MXN/h) |
|---|---:|
| Mano de obra directa | $68.00 |
| Uso, depreciación y mantenimiento de máquina | $42.00 |
| Transporte interno | $10.00 |
| Energía y servicios | $8.00 |
| Indirectos (15 % de mano de obra + máquina) | $16.50 |
| **Tarifa estimada por hora** | **$144.50** |

**Costo por unidad = tarifa por hora ÷ unidades producidas por hora + material consumido por unidad.**

Como ejemplo únicamente, si el ciclo efectivo fuera de 2 minutos por pieza (30 piezas/hora), la tarifa de conversión sería $144.50/30 = **$4.82 MXN por pieza**, sin incluir el costo de la pieza ni otros consumibles. El tiempo de ciclo real debe medirse antes de reportar una tarifa definitiva.

La bandeja de prototipo puede costearse con: costo de compra ÷ número de usos estimados. Debe agregarse como costo por ciclo o por pieza según su vida útil.

## 7. Fase 4. Diseño de mejora

### 7.1 Mejoras propuestas
1. Asignar una ubicación fija y señalizada para bandejas de entrada y salida.
2. Colocar materiales de uso frecuente dentro del alcance cómodo frontal de referencia de 320 mm indicado en el proyecto.
3. Acercar la inspección a la salida de la máquina, manteniendo espacio seguro.
4. Separar físicamente producto conforme y no conforme.
5. Estandarizar la secuencia de carga, ciclo, descarga e inspección.
6. Preparar la siguiente bandeja durante el ciclo automático únicamente cuando sea seguro y esté autorizado.
7. Reducir inventario en proceso y evitar bandejas en el piso.
8. Registrar distancias y tiempos antes/después para verificar la mejora.

### 7.2 Parámetros ergonómicos preliminares
El proyecto propone una altura de superficie basada en altura de codo menos 50 mm:
- P5: 870 mm.
- P50: 1000 mm.
- P95: 1120 mm.

El rango 870–1120 mm es una referencia de diseño derivada de datos antropométricos sintéticos del ejercicio, no una recomendación universal. Ajustar la superficie y la postura a las tareas, población usuaria, equipo y evaluación ergonómica. Mantener la bandeja ligera (menos de 200 g) como criterio del prototipo y comprobarlo con báscula.

### 7.3 Diagrama de hilos mejorado (esquemático)

```mermaid
flowchart LR
  A[Entrada / bandeja preparada] --> B[Máquina]
  B --> C[Inspección contigua]
  C --> D[Salida conforme]
  C --> E[Revisión no conforme]
  D --> F[Almacén de terminado]
  B -.->|Menos recorridos de búsqueda| A
```

El objetivo es que el flujo principal sea corto y continuo, con menos retrocesos y sin cruces entre material entrante, producto terminado y rechazo.

### 7.4 Indicadores de verificación

| Indicador | Línea base disponible | Meta de prueba |
|---|---:|---:|
| Observaciones de búsqueda de bandejas | 10 % | Reducir respecto a línea base |
| Observaciones de espera automática | 30 % | Evaluar tareas auxiliares seguras; no asumir eliminación |
| Distancia recorrida por ciclo | Pendiente medir | Reducir al menos 20 % en prueba |
| Tiempo de búsqueda por ciclo | Pendiente medir | Reducir al menos 50 % en prueba |
| Área asignada | 22 m² estimados | Validar alternativa de 16 m² |
| Incidentes / condiciones inseguras | Pendiente registrar | Cero durante la prueba |

Las metas son criterios propuestos para una prueba piloto, no resultados alcanzados. Repetir el muestreo con el mismo método y comparar proporciones, tiempos y distancias.

## 8. Conclusiones

El diagnóstico inicial identifica la espera automática (30 %) y la búsqueda de bandejas (10 %) como aspectos que conviene estudiar. La búsqueda puede abordarse con una ubicación fija, señalización y preparación del material en el punto de uso. La espera requiere análisis adicional para determinar si puede aprovecharse en actividades auxiliares sin comprometer la seguridad ni la atención al equipo.

La distribución propuesta organiza el flujo desde material entrante hacia máquina, inspección y salida, separando el producto no conforme. La reducción de área y las tarifas económicas presentadas son escenarios de cálculo; deben reemplazarse con mediciones, costos y tiempos reales antes de afirmar ahorros.

La mejora se validará mediante una prueba piloto, observaciones antes/después, medición de recorridos, tiempo de búsqueda, calidad y condiciones ergonómicas. No se debe implementar ninguna modificación que afecte guardas, controles, zonas de riesgo o procedimientos de seguridad.

## 9. Referencias

1. Repositorio del equipo: [Rene-Co/caso7](https://github.com/Rene-Co/caso7).
2. Archivo de datos del proyecto: `datos/observaciones.csv`.
3. Cálculos del proyecto: `documentacion/calculos-manuales.md`.
4. Diagrama de proceso inicial: `documentacion/diagrama-proceso.md`.
5. Material didáctico de la asignatura sobre diagrama de hilos y diagrama de precedencia (recursos proporcionados en la consigna del curso).

## 10. Datos pendientes para la versión final con evidencia real

- Nombre, material, dimensiones y especificación de la pieza.
- Plano o croquis real de la estación con medidas.
- Distancias y frecuencias de los recorridos actuales.
- Tiempo de ciclo real y producción por hora.
- Costos reales de mano de obra, materiales, equipo, transporte e indirectos.
- Nombre del tercer integrante del equipo.
- Resultado de la prueba piloto y observaciones posteriores a la mejora.
