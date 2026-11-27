# MercaBarrio — Análisis de Ventas y Rentabilidad 2025–2026

**Evaluación Parcial N°3 · ADY1104 Visualización de Datos · DuocUC**
Docente: Felipe Órdenes · Entrega: 27 de noviembre de 2026

Dashboard interactivo en **Power BI** que evalúa el desempeño comercial y la rentabilidad bruta de MercaBarrio (cadena ficticia de minimarkets, 8 sucursales en la Región Metropolitana y la Región de Valparaíso) entre enero y octubre de 2026, comparado con el mismo período de 2025.

## Equipo

- Kimberly Bobadilla
- Luna Cortés
- Javiera Marchesse
- Millaray Paillafil

## Pregunta de negocio

Las cajas venden prácticamente lo mismo que en 2025 y las metas internas se superan, pero no estaba claro cuánta de esa venta se convierte en utilidad real. El dashboard busca responder:

- ¿Cuánto crecieron la venta neta y el margen en 2026 frente a 2025?
- ¿Qué sucursales cumplen su meta (por sucursal y por mes)?
- ¿Qué categorías sostienen o destruyen margen, sobre todo desde la campaña "Precios Bajos" (abril)?
- ¿Qué valor aporta el Club MercaBarrio (ticket, frecuencia, peso en la venta)?
- ¿Cuándo y cómo compran los clientes (medios de pago, formato de local)?
- ¿Cómo le va a la sucursal nueva de Maipú (abierta en marzo de 2026) frente a su meta?

## Hallazgos principales (ene–oct 2026 vs. ene–oct 2025)

| Indicador | 2025 | 2026 | Variación |
|---|---|---|---|
| Venta neta | 125,00 mill. | 125,22 mill. | +0,18 % |
| Costo de venta | 69,00 mill. | 74,00 mill. | +7,25 % |
| Margen bruto | 56,00 mill. | 51,00 mill. | −8,93 % |
| Margen % | 44,67 % | 40,95 % | −3,72 p.p. |
| Participación App MercaBarrio | 5,00 % | 16,51 % | +11,51 p.p. |

- **Ventas estancadas y margen a la baja:** se vende lo mismo, pero se ganan ~5 millones menos de utilidad bruta por alza de costos y promociones.
- **Cumplimiento desigual:** la cadena llega a 115,25 % de la meta acumulada, con Viña del Mar Libertad cerca del 140 % y Maipú Pajaritos (87,57 %) y Valparaíso Cerro Alegre (90 %) rezagadas. Las metas 2026 parecen haber quedado bajo la capacidad real de los locales.
- **Volumen ≠ rentabilidad:** Carnes y Fiambres y Bebidas lideran en ventas, pero los mejores márgenes están en Frutas y Verduras y Panadería (~56 %). Lácteos es el punto de fuga (~16 % de margen, con caída a 10 % en abril).
- **Clientes y pagos:** el Club Oro tiene el mayor ticket (~20 mil vs. ~14 mil en Básico y Sin Club); el efectivo cayó de 32 % a 17,99 % y la App subió a 16,51 %.

El detalle completo y las cinco recomendaciones están en el informe de la carpeta `documentación/`.

## Estructura del repositorio

```
mercabarrio-ep3/
├── dashboard/
│   └── MercaBarrio_Dashboard.pbix      # Reporte de Power BI
├── data/
│   └── raw/                            # Datos tal como los exportó cada sistema (sin limpiar)
│       ├── mercabarrio_datos.xlsx      # Las 5 tablas + hoja "Leeme"
│       ├── ventas.csv
│       ├── productos.csv
│       ├── clientes.csv
│       ├── sucursales.csv
│       └── metas_2026.csv
├── documentación/
│   └── Informe Ejecutivo MercaBarrio 2025-2026.pdf
└── README.md
```

## Datos

Los datos vienen **sin limpiar** (formatos de fecha mezclados, SKU con distinta escritura, montos con `$` y puntos, nombres de sucursal y regiones inconsistentes, clientes duplicados, etc.). La limpieza se hace en Power Query dentro del `.pbix`. Las bases originales se conservan intactas en `data/raw/`.

| Tabla | Rol | Descripción |
|---|---|---|
| `ventas` | Hechos | Una fila por línea de boleta (período ene 2025 – oct 2026). Es una muestra de las boletas. |
| `productos` | Dimensión | Maestro por SKU: categoría, subcategoría, precio de lista, costo, marca propia. |
| `clientes` | Dimensión | Socios del Club (Oro, Plata, Básico). Si un cliente se repite, vale el registro con `fecha_actualizacion` más reciente. |
| `sucursales` | Dimensión | Comuna, región, formato (Express/Grande), fecha de apertura y superficie. |
| `metas_2026` | Hechos secundaria | Meta de venta neta mensual por sucursal, una columna por mes (ya en la escala de la muestra). |
| `Calendario` | Dimensión | Tabla de fechas continua creada en Power BI. |

**Definiciones de negocio**

- Venta neta = cantidad × precio_unitario × (1 − descuento)
- Costo = cantidad × costo_unitario
- Margen bruto = venta neta − costo
- Ticket promedio = venta neta / N° de boletas distintas

## Modelo y procesamiento

- Esquema estrella en Power BI: `ventas` al centro, con relaciones hacia `productos`, `clientes`, `sucursales` y `Calendario`; `metas_2026` se relaciona 1:* desde `sucursales`.
- Limpieza en Power Query: estandarización de fechas y horas, corrección de categorías, tipos numéricos decimales para costos y precios, homologación de nombres de sucursal y columna `Segmento Club Final` (Oro, Plata, Básico, Sin Club).
- Medidas DAX con inteligencia de tiempo (por ejemplo `Venta neta LY`) para las comparaciones interanuales.

## Dashboard

El reporte tiene cinco vistas principales, una página de tooltip y una de drill-through, con barra de navegación superior y filtros globales (Año, Mes, Nombre Sucursal y Formato):

1. **Resumen ejecutivo:** KPIs de venta neta, margen bruto, margen %, ticket y brecha.
2. **Sucursales y metas:** venta vs. meta por mes, ranking de cumplimiento con semáforo y matriz sucursal × mes.
3. **Productos y margen:** margen por categoría, impacto de la campaña "Precios Bajos", detalle por SKU.
4. **Clientes y compra:** ticket por segmento del Club, frecuencia y medios de pago.
5. **Conclusiones:** síntesis de hallazgos y plan de acción.
6. **Tooltip Sucursales:** ficha rápida al pasar el cursor sobre un local.
7. **Detalle de sucursal:** página de drill-through (sucursal → ficha).

## Cómo abrir el proyecto

1. Instalar [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (solo Windows).
2. Clonar o descargar este repositorio:
   ```bash
   git clone https://github.com/mipaillafil/mercabarrio-ep3.git
   ```
3. Abrir `dashboard/MercaBarrio_Dashboard.pbix`.
4. Si Power BI pide actualizar las fuentes, apuntar las consultas a los archivos de `data/raw/` en tu equipo (Inicio → Transformar datos → Configuración de origen de datos).

## Limitaciones

- **Asimetría temporal:** las ventas llegan hasta octubre de 2026, pero las metas incluyen hasta diciembre. Hay que filtrar los meses cerrados o el cumplimiento se distorsiona a la baja.
- **Clientes Sin Club:** no están asociados a una cuenta, así que no se puede medir recompra ni fuga.
- **Alcance del margen:** es margen bruto (venta neta − costo unitario); no descuenta arriendos, dotación, servicios ni mermas.
- **Mejora visual pendiente:** en *Sucursales y metas*, el gráfico mensual de columnas apiladas de porcentajes conviene reemplazarlo por líneas múltiples.

## Recomendaciones

1. Revisar precios y costos en Lácteos para llevar su margen sobre 15 %.
2. Concentrar los descuentos de "Precios Bajos" en categorías con margen sobre 55 %.
3. Plan de apoyo para sucursales rezagadas (Valparaíso Cerro Alegre, Santiago Centro, Maipú Pajaritos).
4. Recalibrar las metas 2027 exigiendo crecimiento real en los locales que hoy las superan con holgura.
5. Incentivar el paso a Club Plata/Oro y el pago con la App MercaBarrio.
