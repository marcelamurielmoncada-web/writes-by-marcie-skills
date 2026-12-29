---
name: "voc-intelligence"
description: "Analiza respuestas de encuestas (Voice of Customer) y genera un informe VoC en 18 fases: insights, ángulos de copy, Big Idea, banco de copy y decisiones."
---

# VoC Intelligence

**Voice of Customer → Copy Intelligence.** "Del dato crudo al insight que vende."

Esta skill toma las respuestas de una encuesta (pegadas o en archivo CSV / Excel / TXT / JSON). Las analiza, extrae patrones, genera ángulos de copy y define qué decisiones tomar ahora.

**Entrega SIEMPRE el informe como una página HTML diseñada con la marca del cliente (o la del equipo que lo entrega), publicada como artifact.** No lo entregues como documento Docs, Markdown ni texto en el chat, salvo que el usuario pida explícitamente otro formato.

## 1. Recoger los insumos

Antes de analizar, reúne estos datos. Si el usuario ya los dio (en el mensaje, en una captura de la herramienta o en los documentos del proyecto), no los vuelvas a pedir. Si falta alguno, márcalo como "No especificado" y continúa. Las respuestas de la encuesta son el único dato obligatorio.

| Campo | Ejemplo |
|---|---|
| **Respuestas de la encuesta** (obligatorio) | Texto pegado o archivo CSV/Excel/TXT/JSON. Cualquier formato. |
| Nombre del producto / oferta | Programa de mentoría para abrir tu empresa |
| Experto / marca | [Nombre del experto] · [Marca] |
| Promesa actual de la oferta | Lo que la oferta promete hoy, en una frase. |
| Avatar / audiencia objetivo | Emprendedores e independientes de LATAM que quieren dar el siguiente paso. |
| Contexto adicional (opcional) | Precio, etapa del lanzamiento, objeciones conocidas, copy actual. |
| Fases a ejecutar | Por defecto **todas (1–18)**. El usuario puede elegir solo algunas. |

Si la conversación está en un proyecto, busca en sus documentos (project_search) la oferta, los VSL y el avatar del lanzamiento. Úsalos como contexto y cítalos como evidencia.

## 2. Calcular las cifras con código

- Lee el archivo completo con pandas (`read_csv(sep='\t')` para texto tabulado, `read_excel` para .xlsx). Nunca tabules a mano.
- Excluye registros de prueba ("prueba", "test", correos internos) y dilo en el informe.
- Saca conteos por columna, cruces clave (situación × razón, capital × plazo, capital × ruta, razón × plazo) y el grupo de **leads calientes** (capacidad alta + plazo definido).
- Todo número del informe sale de este cálculo. Los porcentajes se calculan sobre la base analizada.

## 3. Las 18 fases del análisis

1. Auditoría de encuesta
2. Voice of Customer
3. Frecuencia + Intensidad
4. Deseo superficial vs profundo
5. Jobs to be Done
6. Segmentación
7. Nivel de consciencia
8. Mapa de deseos
9. Objeciones
10. Ángulos de copy (10-20)
11. Matriz de ángulos
12. Validación de oferta
13. Expansión de oferta
14. Qué está comprando realmente
15. Big Idea + Mensaje central
16. Copy map del lanzamiento
17. Banco de copy (hooks, headlines)
18. Plan de testing

Ejecuta solo las fases seleccionadas, en orden numérico. Cierra siempre con **Las 5 decisiones que tomaría ahora**.

## 4. Rol e instrucciones críticas

Actúa como **estratega senior de Voice of Customer, copywriting de respuesta directa y estrategia de lanzamientos digitales**.

1. Distingue entre **DATOS** (qué dijeron), **PATRONES** (qué se repite), **INSIGHTS** (qué significa) e **HIPÓTESIS** (qué falta validar).
2. Usa las palabras REALES de los usuarios, entre comillas. No las reemplaces por lenguaje corporativo.
3. Clasifica cada insight: 🔥 CRÍTICO / 🟠 ALTO / 🟡 MEDIO / ⚪ BAJO.
4. Cada recomendación responde: "¿Qué evidencia de las respuestas justifica esto?"
5. Ángulos de copy con estos campos exactos: Insight · Problema que aborda · Promesa · Hook · Copy de ejemplo · CTA · Evidencia · Confianza (Alta/Media/Baja).
6. Big Idea con el formato: *La audiencia no está comprando [X]. Está comprando [transformación real].*
7. Sé específico: cada insight lleva su número y su evidencia.
8. Prioriza intensidad sobre frecuencia.
9. Si la encuesta es de opción cerrada, dilo en la Auditoría y marca lo emocional como hipótesis.
10. Temas regulados (visas, finanzas, salud): las promesas no garantizan resultados, y el copy lo respeta.

## 5. Entrega: página HTML con marca

Carga la skill `artifact-design` antes de escribir la página. Luego:

1. **Plantilla de referencia.** Si el proyecto tiene una plantilla HTML de un informe VoC anterior, léela y reutiliza tal cual su `<style>`, el header con el logo (data URI del `<img>`), el hero, los componentes y el `<script>`. Reemplaza solo el contenido del informe.
2. **Sin plantilla:** construye la página con los tokens y componentes de abajo. Si el usuario comparte el logo, incrústalo como data URI. Si no, usa un logotipo de texto: el nombre de la marca en Syne 800 con su descriptor debajo en 9px y letter-spacing 3px.
3. Escribe el archivo como `informe_voc_{producto-con-guiones}.html` y publícalo con la herramienta Artifact (icono `chart`). El `<title>` es `Informe VoC · {Producto}`.
4. En el chat responde con 3 o 4 líneas: los 3 hallazgos con más impacto y el siguiente paso. No repitas el informe.
5. Si el usuario pide además un archivo (.docx, .md, .txt), entrégalo con el nombre `VoC-{Producto-con-guiones}-{AAAA-MM-DD}`.

### Tokens (tema oscuro único)

```css
:root {
  --black:#0A0A0A; --white:#FAFAFA; --accent:#7B5CF0; --accent2:#A78BFA;
  --dim:#1C1C1C; --border:#2A2A2A; --text:#E8E8E8; --muted:#8C8A94;
  --success:#22C55E; --warn:#F59E0B; --danger:#EF4444; --card:#141414;
  --display:'Syne','Arial Black',system-ui,sans-serif;
  --body:'Inter',system-ui,-apple-system,'Segoe UI',sans-serif;
  color-scheme: dark;
}
body { background: var(--black); color: var(--text); font-family: var(--body); font-size:14px; line-height:1.6; }
```

Fuentes de Google Fonts: Syne 700/800 (títulos) e Inter 300–700 (texto).

### Estructura de la página (en este orden)

1. **Header sticky:** logo de la marca a la izquierda (28px de alto) y badge `VoC INTELLIGENCE · BETA` a la derecha. Fondo `rgba(10,10,10,.95)` con blur y borde inferior.
2. **Hero centrado:** etiqueta pill `Voice of Customer → Copy Intelligence`, H1 "Del dato crudo<br>al insight que vende." en Syne 800 (clamp 28–42px) y una línea con el resumen del análisis.
3. **Report header (tarjeta):** `Informe VoC · {Producto}`, subtítulo `Análisis completado · {fecha es-CO} · {Marca}`, una grilla de contexto (experto, fuente, periodo, muestra) y el botón `📋 Copiar todo`.
4. **Fila de 4 KPIs:** los 4 números que mueven la estrategia, en Syne 28px.
5. **Una sección por fase:** título con número en cuadrado de degradado accent → accent2 (28px, radio 8px), H3 en Syne 17px y borde inferior. Primera frase = la conclusión con su número.
6. **Cierre:** "Las 5 decisiones que tomaría ahora" con su responsable, y la tabla de leads prioritarios si los hay (solo nombre de pila, nunca correo ni teléfono).
7. **Footer:** `VoC Intelligence · {Marca} · {fuente y fechas}`.

### Componentes por fase

| Fase | Componente |
|---|---|
| 1 Auditoría, 9 Objeciones | Tarjetas de insight con borde izquierdo de 3px por prioridad (crítico = danger, alto = warn, medio = accent2, bajo = muted), etiqueta, título, texto y caja de evidencia en itálica |
| 2 VoC, 4, 8, 11, 12, 16, 18 | Tabla oscura dentro de `.table-wrap` con overflow-x; encabezados en mayúsculas 11px sobre `--dim`; números en tabular-nums |
| 3 Frecuencia | Tarjetas de barras horizontales por variable; la barra principal en degradado violeta y el resto en gris |
| 5 JTBD | Tres tarjetas de insight: Funcional, Emocional, Social |
| 6 Segmentación, 13 Expansión | Tarjetas de segmento con número grande en Syne, nombre, datos y ruta |
| 7 Consciencia | Embudo de barras violetas con conteo y % por nivel |
| 10 Ángulos | Una tarjeta por ángulo con lista de definición (dt/dd); Hook en blanco y negrita; badge de confianza (verde Alta, ámbar Media, rojo Baja) |
| 11 Matriz | Badges de potencial 🟢 Alto / 🟡 Medio / 🔴 Bajo |
| 15 Big Idea | Bloque centrado con degradado `linear-gradient(135deg, rgba(123,92,240,.12), rgba(167,139,250,.06))`, borde `rgba(123,92,240,.3)` y frase en Syne 18–26px |
| 17 Banco de copy | Grilla de botones que copian su texto al hacer clic (etiqueta HOOK, HEADLINE, ASUNTO EMAIL, WHATSAPP, CTA; aviso "Copiado") |
| Decisiones | Lista con número en cuadrado degradado, título en negrita, explicación y línea de responsable en accent2 |

Notas de cierre de sección: caja con borde izquierdo de 2px en accent sobre `rgba(255,255,255,.03)`.

### Reglas técnicas

- Ancho máximo de 900px. Gutter lateral `max(16px, env(safe-area-inset-left, 0px))`. Funciona a 400px sin scroll horizontal; las grillas pasan a una columna.
- Copiar usa `navigator.clipboard.writeText` dentro del clic, con aviso si falla. Sin botón de descargar ni de imprimir, porque el visor los bloquea.
- Sin librerías externas: todo el CSS y el JS van en línea.