# Documento de Especificaciones Técnicas: OmniTech
**Versión:** 2.0  
**Última actualización:** Mayo 2026  
**Estado:** En revisión

---

## 1. Visión General del Proyecto

**OmniTech** es una plataforma de comparación inteligente de dispositivos (smartphones y tablets) diseñada para simplificar la toma de decisiones del usuario mediante el análisis de datos técnicos, rendimiento de IA (NPU), métricas de uso real y alertas de precio.

### 1.1. Objetivos Principales
- Reducir la fricción en la decisión de compra mediante lenguaje natural en lugar de filtros técnicos complejos.
- Mantener una base de datos actualizada automáticamente sin intervención manual.
- Ofrecer recomendaciones personalizadas y justificadas generadas por LLM.
- Monetizar mediante afiliados (Amazon, PcComponentes) sin comprometer la imparcialidad del comparador.

---

## 2. Arquitectura del Sistema

El sistema se basa en una **arquitectura de microservicios** para garantizar escalabilidad y mantenimiento independiente de cada módulo.

```
┌─────────────────────────────────────────────────────────┐
│                        Frontend                         │
│              Next.js + Tailwind CSS + PWA               │
└────────────────────────┬────────────────────────────────┘
                         │ REST / WebSocket
┌────────────────────────▼────────────────────────────────┐
│                     API Gateway                         │
│          Rate Limiting · Auth (JWT/OAuth2) · CDN        │
└──────┬─────────────┬──────────────┬─────────────────────┘
       │             │              │
┌──────▼───┐  ┌──────▼───┐  ┌──────▼───────────┐
│ Servicio │  │ Servicio │  │ Servicio          │
│ Búsqueda │  │ Comparar │  │ Recomendación IA  │
└──────┬───┘  └──────┬───┘  └──────┬────────────┘
       │             │              │
┌──────▼─────────────▼──────────────▼────────────────────┐
│                     Capa de Datos                       │
│   PostgreSQL · Pinecone/Milvus · Redis · S3 (imágenes)  │
└─────────────────────────────────────────────────────────┘
       ▲
┌──────┴─────────────────────────────────────────────────┐
│               Pipeline de Ingesta                       │
│         Scraper Python · Normalizador LLM               │
└────────────────────────────────────────────────────────┘
```

### 2.1. Stack Tecnológico

| Capa | Tecnología | Justificación |
| :--- | :--- | :--- |
| **Frontend** | Next.js 14 (App Router) + Tailwind CSS | SSR/SSG para SEO, rendimiento y tipado fuerte. |
| **Backend** | FastAPI (Python 3.12) | Alto rendimiento async, validación con Pydantic. |
| **BD Principal** | PostgreSQL 16 | Specs estructuradas, historial de precios, relaciones. |
| **BD Vectorial** | Pinecone o Milvus | Búsqueda semántica y motor de recomendación. |
| **Caché** | Redis 7 | Resultados de comparativas frecuentes y precios en tiempo real. |
| **Almacenamiento** | AWS S3 + Cloudflare CDN | Imágenes de dispositivos y recursos estáticos. |
| **Autenticación** | OAuth2 + JWT (Auth0 o Supabase Auth) | Gestión de perfiles y listas de favoritos. |
| **Infraestructura** | Docker + Kubernetes (o Railway para MVP) | Escalabilidad horizontal por servicio. |

---

## 3. Modelo de Datos y Entidades

### 3.1. Entidad: `Device` (Smartphone / Tablet)

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | UUID | Identificador único. |
| `brand` | String | Marca del fabricante (ej: Apple, Samsung). |
| `model` | String | Nombre comercial (ej: iPhone 16 Pro). |
| `release_date` | Date | Fecha de lanzamiento oficial. |
| `npu_performance` | Float | Potencia declarada en TOPS. |
| `ai_score` | Integer (0–100) | Score normalizado de rendimiento IA percibido (≠ TOPS brutos). |
| `display_tech` | Enum | `OLED`, `LCD`, `Tandem OLED`, `Mini-LED`. |
| `camera_score` | Integer (0–100) | Score de cámara normalizado (fuentes: DxOMark + tests propios). |
| `battery_real_use` | JSON | Duración en horas por actividad: `{video, gaming, web, standby}`. |
| `charging_speed` | Integer | Velocidad de carga en vatios (W). |
| `os_support_years` | Integer | Años de actualizaciones garantizadas desde lanzamiento. |
| `price_current` | Float | Precio actual en euros (actualizado por el scraper). |
| `price_history` | Array\<PricePoint\> | Histórico de precios para detección de ofertas. |
| `stock_status` | Enum | `available`, `low_stock`, `discontinued`. |
| `affiliate_links` | JSON | URLs de afiliado por retailer: `{amazon, pccomponentes, ...}`. |
| `user_rating_avg` | Float | Valoración media de usuarios (1–5). |
| `specs_raw` | JSON | Specs en bruto tal como las extrae el scraper (trazabilidad). |

### 3.2. Entidad: `UserProfile`

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | UUID | Identificador único. |
| `email` | String | Correo electrónico (opcional, solo con cuenta). |
| `preferences` | JSON | Pesos de usuario: `{budget, use_case, ecosystem}`. |
| `favorites` | Array\<UUID\> | Lista de dispositivos guardados. |
| `consent_gdpr` | Boolean | Consentimiento explícito para procesamiento de datos. |
| `created_at` | Timestamp | Fecha de creación. |

### 3.3. Entidad: `PricePoint`

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `device_id` | UUID | Referencia al dispositivo. |
| `retailer` | String | Nombre del retailer (Amazon, PcComponentes...). |
| `price` | Float | Precio registrado en euros. |
| `recorded_at` | Timestamp | Fecha y hora del registro. |

---

## 4. Motor de Recomendación (Algoritmo)

El sistema usa un modelo de **Ponderación Dinámica en 6 dimensiones** basado en el perfil del usuario.

### 4.1. Fórmula de Score de Afinidad

$$S = (w_1 \cdot C) + (w_2 \cdot P) + (w_3 \cdot A) + (w_4 \cdot I) + (w_5 \cdot Q) + (w_6 \cdot So)$$

| Variable | Significado | Fuente |
| :--- | :--- | :--- |
| $C$ | Cámara (0–100) | `camera_score` normalizado |
| $P$ | Potencia / rendimiento (0–100) | Benchmarks + `npu_performance` |
| $A$ | Autonomía (0–100) | `battery_real_use` ponderado |
| $I$ | Rendimiento IA (0–100) | `ai_score` |
| $Q$ | Precio-calidad (0–100) | `price_current` vs. `power_score` |
| $So$ | Soporte software (0–100) | `os_support_years` normalizado |
| $w_n$ | Pesos dinámicos | Se ajustan según `use_case` del usuario |

### 4.2. Perfiles de Uso y Pesos Predefinidos

| Perfil | $w_1$ C | $w_2$ P | $w_3$ A | $w_4$ I | $w_5$ Q | $w_6$ So |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Gaming | 0.10 | 0.30 | 0.25 | 0.15 | 0.10 | 0.10 |
| Fotografía | 0.40 | 0.15 | 0.15 | 0.10 | 0.10 | 0.10 |
| Trabajo / IA | 0.10 | 0.20 | 0.15 | 0.30 | 0.10 | 0.15 |
| Batería larga | 0.10 | 0.15 | 0.40 | 0.10 | 0.15 | 0.10 |
| Mejor precio | 0.10 | 0.15 | 0.15 | 0.10 | 0.40 | 0.10 |

### 4.3. Flujo del Motor

```
1. Entrada del usuario
   └── Presupuesto máximo · Caso de uso · Ecosistema actual (iOS/Android)

2. Filtro de exclusión
   ├── price_current ≤ presupuesto
   ├── stock_status ≠ discontinued
   └── ecosystem (si el usuario indica preferencia)

3. Cálculo de Score S para cada dispositivo filtrado

4. Ranking: Top 5 → LLM genera justificación textual personalizada

5. Salida
   └── Top 3 recomendados + justificación + enlace de afiliado
```

---

## 5. Estrategia de Ingesta de Datos

### 5.1. Módulo de Scraping

- **Tecnología:** Scrapy + Playwright (para páginas con JS).
- **Frecuencia:**
  - Precios: cada 6 horas (via cron job).
  - Specs de nuevos modelos: diaria.
- **Fuentes:** Amazon ES, PcComponentes, MediaMarkt, El Corte Inglés.
- **Salida:** JSON crudo almacenado en `specs_raw` para trazabilidad.

### 5.2. Normalizador de Especificaciones (LLM)

Convierte descripciones de marketing en datos cuantitativos estructurados:

| Entrada (raw) | Salida (normalizada) |
| :--- | :--- |
| "Carga ultra rápida de 120W" | `charging_speed: 120` |
| "7 años de actualizaciones de Android" | `os_support_years: 7` |
| "Batería de 5000 mAh con IA de gestión" | `battery_capacity: 5000` |
| "Chip Snapdragon 8 Elite con NPU de 45 TOPS" | `npu_performance: 45` |

- **Modelo usado:** Claude claude-sonnet-4-20250514 vía API (batch processing para reducir costes).
- **Validación:** Pydantic valida el JSON de salida antes de insertarlo en PostgreSQL.
- **Fallback:** Si el LLM no puede normalizar un campo, se marca como `null` y se notifica al equipo.

---

## 6. Especificaciones de la Landing Page (UI/UX)

### 6.1. Flujo del Usuario

```
Hero / Buscador semántico
    │
    ▼
Resultados filtrados (cards de dispositivos)
    │
    ├── Selección de 1 dispositivo → Vista de detalle
    │
    └── Selección de 2–3 dispositivos → Comparativa
            │
            ├── Gráfico de araña (6 dimensiones)
            ├── Tabla de specs lado a lado
            └── Recomendación IA + CTA afiliado
```

### 6.2. Componentes Principales

| Sección | Descripción |
| :--- | :--- |
| **Hero** | Buscador semántico en lenguaje natural. Input único, sin formularios complejos. |
| **Filtros inteligentes** | Chips en lenguaje natural: "Gaming", "Menos de 600€", "Batería larga", "IA potente". |
| **Grid de dispositivos** | Cards con score visual, precio y specs clave. Selección múltiple (máx. 3). |
| **Comparativa** | Gráfico de araña interactivo (Chart.js) + tabla de specs. Se activa al seleccionar ≥2. |
| **Recomendación IA** | Justificación textual generada por LLM según el perfil inferido del usuario. |
| **Alerta de precio** | Usuario introduce email → recibe notificación cuando el precio baja un umbral definido. |

### 6.3. Requisitos de Rendimiento

- **Core Web Vitals objetivo:** LCP < 2.5s, CLS < 0.1, INP < 200ms.
- **PWA:** Soporte offline para comparativas guardadas.
- **SEO:** SSR para páginas de dispositivo individuales (rutas `/dispositivo/[slug]`).

---

## 7. Monetización

| Canal | Implementación |
| :--- | :--- |
| **Afiliados** | Links de Amazon Associates y PcComponentes en los CTAs de compra. |
| **Plan Premium (futuro)** | Alertas de precio ilimitadas, historial extendido, comparativas exportables. |
| **API Pública (futuro)** | Acceso a la base de datos normalizada para terceros (precio por consulta). |

> **Nota de imparcialidad:** El score de recomendación es algorítmico y no se ve afectado por acuerdos de afiliado. Los enlaces de afiliado se aplican después de calcular el ranking.

---

## 8. Seguridad y Cumplimiento

### 8.1. Autenticación y Autorización
- **OAuth2 + JWT** para sesiones de usuario.
- Los perfiles de usuario son opcionales; la comparación es completamente anónima.
- Tokens con expiración de 1h + refresh token rotativo.

### 8.2. API Gateway
- **Rate Limiting:** 60 req/min por IP para el comparador; 10 req/min para el endpoint de recomendación IA.
- **CORS:** Lista blanca de dominios permitidos.
- **WAF:** Cloudflare WAF para protección contra ataques comunes.

### 8.3. Cumplimiento GDPR
- **Datos mínimos:** Solo se recogen email y preferencias si el usuario crea una cuenta.
- **Consentimiento explícito:** Checkbox claro en el registro (`consent_gdpr: true`).
- **Derecho al olvido:** Endpoint `DELETE /users/{id}` que elimina todos los datos del usuario en cascada.
- **Almacenamiento:** Datos de usuarios almacenados en servidores dentro de la UE (Frankfurt).

---

## 9. Roadmap de Desarrollo

| Fase | Duración estimada | Entregables |
| :--- | :--- | :--- |
| **MVP** | 6 semanas | Scraper básico, 50 dispositivos, comparativa de 3, buscador semántico. |
| **Beta** | 4 semanas | Recomendación IA personalizada, alertas de precio, cuentas de usuario. |
| **v1.0** | 4 semanas | PWA, SEO completo, afiliados activos, 200+ dispositivos. |
| **v1.5** | A definir | API pública, plan Premium, tablets. |

---

## 10. Métricas de Éxito

| Métrica | Objetivo MVP | Objetivo v1.0 |
| :--- | :--- | :--- |
| Dispositivos indexados | 50 | 200+ |
| Tiempo de comparativa | < 1s | < 500ms |
| Precisión del normalizador LLM | > 90% | > 95% |
| CTR en links de afiliado | — | > 8% |
| NPS de usuarios | — | > 40 |
