# 📄 Especificaciones Técnicas: OmniTech v3.0
**Proyecto:** Comparador Inteligente de Dispositivos (Smartphones & Tablets)
**Última actualización:** Mayo 2026
**Estado:** Documento Final para Implementación (Vibe Coding)

---

## 1. Visión del Sistema
**OmniTech** es una plataforma de comparación de nueva generación que sustituye las tablas de especificaciones aburridas por un **Asesor Dinámico**. Utiliza procesamiento de lenguaje natural para mapear la intención del usuario hacia un algoritmo de ponderación de 6 dimensiones.

---

## 2. Arquitectura de la Landing Page (Vibe Stack)
Diseñada para una implementación rápida y visual con asistencia de IA:

* **Framework:** Next.js 14+ (App Router).
* **Estilos:** Tailwind CSS con estética *Glassmorphism* (Slate 950, backdrop-blur, gradientes sutiles).
* **Componentes UI:** Shadcn/ui (Radix UI) para interactividad premium.
* **Visualización:** Recharts para la generación de **Gráficos de Radar** interactivos.
* **Animaciones:** Framer Motion para el reordenamiento dinámico de productos.

---

## 3. Motor de Recomendación (El Algoritmo)
El núcleo del sistema calcula un **Score de Afinidad ($S$)** para cada dispositivo basándose en el perfil del usuario:

$$S = (w_1 \cdot C) + (w_2 \cdot P) + (w_3 \cdot A) + (w_4 \cdot I) + (w_5 \cdot Q) + (w_6 \cdot So)$$

### 3.1. Dimensiones de Evaluación
1.  **Cámara ($C$):** Calidad óptica y capacidad de post-procesado.
2.  **Potencia ($P$):** Rendimiento bruto (CPU/GPU) y gestión térmica.
3.  **Autonomía ($A$):** Duración de batería en escenarios de uso real.
4.  **Inteligencia ($I$):** Potencia de la NPU (TOPS) para tareas de IA local.
5.  **Calidad-Precio ($Q$):** Valor relativo del dispositivo frente a su competencia directa.
6.  **Soporte ($So$):** Ciclo de vida (años de actualizaciones de OS garantizadas).

### 3.2. Pesos Dinámicos por Perfil ($w_n$)
| Perfil | Cámara ($w_1$) | Potencia ($w_2$) | IA ($w_4$) | Precio ($w_5$) |
| :--- | :---: | :---: | :---: | :---: |
| **Gaming** | 0.10 | 0.35 | 0.15 | 0.10 |
| **Fotografía** | 0.45 | 0.10 | 0.10 | 0.10 |
| **Productividad/IA** | 0.10 | 0.20 | 0.35 | 0.10 |

---

## 4. Estructura de Datos e Ingesta
El backend alimenta la landing page mediante datos normalizados por IA:

* **Entidad Device:** Almacena specs técnicas críticas (NPU TOPS, tecnología de panel, velocidad de carga W).
* **Normalizador LLM:** Un pipeline que procesa texto crudo de fabricantes y lo convierte en valores numéricos comparables.
* **Scraper de Precios:** Microservicio que actualiza el `price_current` cada 6 horas desde retailers principales (Amazon, PcComponentes).

---

## 5. Especificaciones de Interfaz (UI/UX)
La landing debe estructurarse en los siguientes módulos para asegurar el "Vibe" tecnológico:

### 5.1. Hero Smart Search
Un buscador único que procesa frases como: *"Quiero un móvil para jugar por menos de 500€"*. La IA infiere los pesos $w_n$ automáticamente.

### 5.2. Comparison Overlay
Panel emergente que se activa al seleccionar 2 o 3 modelos.
* **Visual:** Gráfico de Radar superpuesto.
* **Recomendación:** Un cuadro de texto "AI-Generated" que explica el veredicto: *"El Modelo A gana en fotografía, pero el Modelo B es un 30% más eficiente para tu flujo de trabajo."*

---

## 6. Seguridad y Ética
* **Independencia:** El algoritmo de recomendación es agnóstico a los acuerdos de afiliación.
* **Privacidad:** Cumplimiento estricto de la GDPR (recogida mínima de datos y opción de navegación anónima).