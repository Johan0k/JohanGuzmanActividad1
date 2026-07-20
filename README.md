# 🏥 Dashboard de Emergencias — Clínica San José

**Integrante:** Johan Guzmán  

**Actividad:** Rediseño de salidas efectivas · Dashboard clínico para toma de decisiones  

**Entregable:** Diseño digital interactivo + fundamentación teórica + evidencias

---

## 📌 Descripción del caso y contexto

La **Clínica San José** enfrenta saturación en su sala de emergencias. El Director Médico, el **Dr. Alejandro Silva**, debe supervisar en tiempo real el estado de la sala para:

1. **Asignar recursos** (traslados a UCI / área de choque)
2. **Identificar altas** que liberen camas de observación
3. **Detectar alertas** de signos vitales fuera de rango

El sistema legado muestra un **reporte en texto plano** (consola), saturado con delimitadores `|`, sin jerarquía visual y con la información de recursos al final. Este repositorio rediseña esa salida como un **dashboard interactivo** orientado a decisiones rápidas.

| Elemento | Valor |
| :--- | :--- |
| Snapshot del caso | `15/07/2026 03:45 AM` |
| Pacientes en sala | 12 |
| Camas observación | **0 / 10** |
| Camas críticos | **0 / 3** |
| Camas UCI | **1 / 8** |
| Médicos disponibles | **1 / 3** (Dr. Macías) |

---

## 📂 Estructura del repositorio

```text
dashboard-emergencias-san-jose/
├── README.md                 ← Presentación oficial (este archivo)
├── dashboard/
│   └── index.html            ← Dashboard interactivo (HTML + Tailwind)
├── design/
│   ├── mockup-desktop.png    ← Mockup visual desktop
│   ├── mockup-mobile.png     ← Mockup visual mobile
│   └── mockup-figma-desktop.png ← Export desde Figma
└── docs/
    └── caso-referencia.md    ← Resumen del caso
```

---

## 🚀 Cómo visualizar el diseño digital

### Opción A — Código frontend (recomendado)

1. Abre el archivo [`dashboard/index.html`](dashboard/index.html) en tu navegador (doble clic o *Open with Live Server*).
2. Explora:
   - KPIs superiores
   - Semaforización 🔴 / 🟠 / 🟡 / 🟢
   - Filtro por estado, búsqueda y “solo alertas vitales”
   - Panel de recursos y médicos de guardia

### Opción B — Prototipo Figma

- **Archivo Figma:** [Dashboard Emergencias Clínica San José](https://www.figma.com/design/Vhiv6N9r2BjtoTsc16wizS)
- **Capturas:** carpeta [`design/`](design/)

### Tecnología utilizada

| Capa | Herramienta |
| :--- | :--- |
| Dashboard interactivo | HTML + Tailwind CSS (CDN) + JavaScript |
| Prototipo visual | Figma (MCP) |
| Gestión del trabajo | Linear |

---

## 🖼️ Evidencias del diseño

### Desktop (mockup)

![Mockup desktop del dashboard](design/mockup-desktop.png)

### Mobile (mockup)

![Mockup mobile del dashboard](design/mockup-mobile.png)

### Export Figma

![Export Figma del frame principal](design/mockup-figma-desktop.png)

---

## ✅ Paso 1 — Análisis de deficiencias

Basado en la teoría de **diseño de salidas**, se identifican **3 deficiencias críticas** del reporte antiguo:

### 1. Sobrecarga cognitiva y falta de jerarquía visual

- **Descripción:** El reporte presenta 12 pacientes en un único bloque monolítico con campos concatenados por `|`, sin tipografía, espaciado ni agrupación.
- **Justificación:** El Dr. Silva debe *escanear* texto homogéneo para encontrar lo crítico. No hay “arriba = importante”. Esto aumenta el tiempo de lectura y el riesgo de omitir un paciente en estado **CRÍTICO**.

### 2. Ausencia de alertas visuales / semaforización

- **Descripción:** Los estados (`CRITICO`, `GRAVE`, `LEVE`) y los signos vitales anómalos (p. ej. PA `70/40`, T° `40.2`) aparecen solo como texto.
- **Justificación:** En emergencias, el color y los indicadores semáforo (🟢🟡🔴) permiten discriminación preatencional. Sin ellos, una hipotensión o fiebre extrema compite visualmente con un esguince leve.

### 3. Recursos y acciones enterrados al final, sin KPIs

- **Descripción:** La disponibilidad de camas y médicos aparece **después** de los 12 registros. No hay resumen ejecutivo (totales críticos, camas libres, médicos libres).
- **Justificación:** Las decisiones de traslado a UCI dependen de `1/8` camas UCI y de médicos disponibles; esa información debería estar en el primer vistazo (zona de KPIs), no al final del scroll/lectura.

| Deficiencia | Impacto en la decisión |
| :--- | :--- |
| Sin jerarquía | Retraso al priorizar críticos |
| Sin semáforos | Falsos negativos visuales |
| Recursos al final | Traslados/altas mal calibrados |

---

## 🧭 Paso 2 — Criterios de selección tecnológica

### 1. ¿Quién recibirá la información?

El **Dr. Alejandro Silva**, Director Médico. Necesita una **visión ejecutiva** (KPIs + alertas) y, bajo demanda, el **detalle clínico** (PA, T°, comentario, acción sugerida). La jerarquía debe privilegiar pacientes **CRÍTICO/GRAVE** sobre leves.

### 2. ¿Cómo accederá a ella?

En un **entorno clínico** (despacho o estación cerca de emergencias), preferentemente **pantalla grande / monitor de mando**, con posibilidad de **tablet** para rondas. Se asume conectividad de red hospitalaria; la interfaz debe funcionar sin instalar software pesado → **navegador web** (`index.html`).

### 3. ¿Con qué rapidez se requiere?

**Casi en tiempo real / snapshot operativo frecuente** (minutos). El caso ocurre a las **03:45 AM**, con ingresos recientes (PAC012 a las 03:40). La salida no puede ser un reporte diferido de fin de turno: debe reflejar el estado actual de camas, médicos y vitales.

### 4. ¿Qué nivel de interacción requiere?

**Alto:** filtrar por estado, buscar paciente, resaltar vitales fuera de rango, ordenar por severidad y visualizar acciones sugeridas (UCI, alta, observación). Un PDF estático o texto plano no cubre este nivel.

| Criterio | Decisión |
| :--- | :--- |
| Canal | Dashboard web interactivo |
| Stack | HTML + Tailwind (+ evidencia Figma) |
| Por qué | Bajo fricción, semáforos, filtros, KPIs |

---

## 🧠 Paso 3 — Justificación teórica y diseño conceptual

### Modelo conceptual: Información · Presentación · Contexto

#### Información (qué mostrar)

Se priorizó:

- Conteos de **críticos/graves**, **candidatos a alta**, **camas** y **médicos**
- Lista de pacientes **ordenada por severidad**
- Signos vitales + **alerta** cuando están fuera de rango
- Acción sugerida por paciente

Se resumió / agrupó:

- Comentarios largos (se mantienen legibles, pero no como único canal)
- Datos administrativos del operador (secundarios en header)
- Detalle exhaustivo de todos los campos en una sola línea `|` (eliminado)

#### Presentación (cómo mostrar)

| Formato | Uso |
| :--- | :--- |
| KPIs | Primer vistazo ejecutivo |
| Semáforos 🔴🟠🟡🟢 | Discriminación de gravedad |
| Cards / lista priorizada | Lectura clínica rápida |
| Barras de recursos | Saturación de camas |
| Filtros + búsqueda | Interacción para escenarios “¿quién puede alta?” |

#### Contexto (a quién y cuándo)

El diseño responde a **decisiones en minutos** en un turno nocturno saturado: el color y la posición (críticos arriba, recursos visibles) reducen el coste cognitivo cuando el director debe elegir **quién va a UCI** con **una sola cama** disponible.

### Principios de diseño de interfaces aplicados

#### 1. Jerarquía visual

- KPIs y alertas críticas ocupan la zona superior.
- Pacientes ordenados por severidad (`CRÍTICO → GRAVE → MODERADO → LEVE`).
- Tipografía display para títulos; monoespaciada para IDs/vitales.

#### 2. Prevención de errores + feedback

- Semaforización consistente evita confundir un leve con un crítico.
- Badge **“Vitales fuera de rango”** refuerza la señal cuando PA/T° son anómalos.
- Acciones sugeridas explícitas (“Transferir a críticos YA”, “Alta médica”) guían la decisión sin sustituir el juicio clínico.

> *Principio adicional (consistencia):* mismos colores y etiquetas en KPIs, leyenda y tarjetas de paciente.

---

## 🎨 Paso 4 — Evidencia del diseño digital

| Campo | Detalle |
| :--- | :--- |
| **Tecnología** | HTML + Tailwind CSS + JS · Figma |
| **Prototipo Figma** | https://www.figma.com/design/Vhiv6N9r2BjtoTsc16wizS |
| **Cómo verlo** | Abrir `dashboard/index.html` o revisar capturas en `/design` |
| **Linear (organización)** | [Proyecto Dashboard Emergencias San José](https://linear.app/johan-guzman/project/dashboard-emergencias-san-jose-aa31b530114e) |

### Fragmento del reporte legado (antes)

```text
PAC007|MEJIA, SOFIA|55 AÑOS|ESTADO: CRITICO|PRES: 70/40|T: 35.8|...
CAMAS UCI GENERAL: 1 DISPONIBLE DE 8 TOTALES
```

### Enfoque del rediseño (después)

```text
KPI → Críticos/graves | UCI 1/8 | Médico disponible
Lista → 🔴 Mejía, Sofía → Transferir a críticos YA
Filtro → Solo alertas vitales / Solo críticos
```

---

## 📊 Alineación con la rúbrica

| Criterio | Peso | Cómo se cumple aquí |
| :--- | :---: | :--- |
| Análisis y selección tecnológica | 20% | 3 deficiencias + 4 criterios |
| Fundamentación teórica | 20% | Modelo IPC + ≥2 principios |
| Calidad del diseño digital | 35% | KPIs, semáforos, organización decisional |
| Repositorio + README | 25% | Estructura clara + Markdown enriquecido |

---

## ✍️ Autor

**Johan Guzmán** · Entrega académica — Diseño de salidas efectivas · Clínica San José
