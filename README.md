# Dengue en el Perú: Evolución y Tendencias (2000-2025)

Dashboard interactivo en Power BI que analiza más de 1 millón de casos de dengue notificados en el Perú entre 2000 y 2025. Permite explorar cómo ha evolucionado la enfermedad en el tiempo, dónde se concentra, a quién afecta y qué tan grave es.

## Contenido
 
- [Objetivo](#objetivo)
- [Fuente de datos](#fuente-de-datos)
- [Modelo de datos](#modelo-de-datos)
- [Medidas DAX](#medidas-dax)
- [Estructura del dashboard](#estructura-del-dashboard)
- [Hallazgos principales](#hallazgos-principales)
- [Herramientas utilizadas](#herramientas-utilizadas)

## Objetivo
 
Responder cuatro preguntas sobre el dengue en el Perú:
 
1. ¿Cuántos casos hubo y cómo han evolucionado desde el año 2000?
2. ¿En qué meses concentran?
3. ¿Dónde se localizan geográficamente los casos?
4. ¿A quién afectan (edad y sexo) y con qué nivel de gravedad?

## Fuente de datos
 
- **Conjunto de datos:** Casos de dengue notificados al sistema de vigilancia epidemiológica del Perú, 2000-2025.
- **Origen:** [Vigilancia Epidemiológica de dengue
](https://www.datosabiertos.gob.pe/dataset/vigilancia-epidemiol%C3%B3gica-de-dengue)

## Modelo de datos
```
Dim_Tiempo ──────┐
Dim_Geografia ───┤
Dim_Enfermedad ──┼──► Fact_Casos
Dim_TipoDx ──────┤
Dim_Sexo ────────┤
Dim_GrupoEtario ─┘
```
 
| Tabla | Clave | Contenido |
|---|---|---|
| `Fact_Casos` | | Una fila por caso: año-semana, ubigeo, enfermedad, tipo de diagnóstico, sexo y edad en años |
| `Dim_Tiempo` | Año_semana | Año, semana epidemiológica, mes |
| `Dim_Geografia` | `ubigeo` | Departamento, provincia, distrito |
| `Dim_Enfermedad` | `enfermedad` | Orden y nivel de gravedad (Leve, Moderado, Grave) |
| `Dim_TipoDx` | `tipo_dx` | Confirmado, Probable, Sospechoso |
| `Dim_Sexo` | `sexo` | Masculino, Femenino |
| `Dim_GrupoEtario` | Grupo_etario | Niño, Adolescente, Joven, Adulto, Adulto mayor |

### Transformaciones principales (Power Query)

- **Normalización de la edad a años**: `edad` viene en años, meses o días según `tipo_edad`, por lo que se convirtió todo a años.
- Eliminación de columnas innecesarias (`diresa`, `localcod`).
- Creación de grupos etarios y de la clave año-semana.
- Cálculo del mes para la tabla de dimensión de tiempo.

## Medidas DAX

```dax
Total Casos = COUNTROWS(Fact_Casos)
 
% Confirmados =
DIVIDE(
    CALCULATE([Total Casos], Dim_TipoDx[tipo_dx] = "C"),
    [Total Casos]
)
 
% Con Alarma o Grave =
DIVIDE(
    CALCULATE(
        [Total Casos],
        Dim_Enfermedad[enfermedad] IN {"DENGUE CON SIGNOS DE ALARMA", "DENGUE GRAVE"}
    ),
    [Total Casos]
)
 
Edad Promedio = AVERAGE(Fact_Casos[edad_anios])
```

## Estructura del dashboard
 
### Página 1: Resumen general
- Tarjetas: total de casos, % confirmados, % con signos de alarma o graves y edad promedio.
- Evolución anual de casos (2000-2025).
- Distribución mensual de casos (estacionalidad).
- Filtros: año, departamento y tipo de diagnóstico.

<img width="1917" height="1078" alt="Página 1 Resumen general" src="https://github.com/user-attachments/assets/74fa4816-a2f1-4b29-91fa-7b259d049e0e" />
 
### Página 2: Análisis geográfico
- Mapa de burbujas con los departamentos de mayor número de casos.
- Top 10 departamentos.
- Top 10 distritos.
- Filtros: año y tipo de diagnóstico.

<img width="1917" height="1078" alt="Página 2 Análisis geográfico" src="https://github.com/user-attachments/assets/798e220d-3297-448f-aa17-a663faa3e9f4" />
 
### Página 3: Perfil y gravedad
- Casos por grupo etario.
- Casos por sexo.
- Composición porcentual por grupo etario y sexo.
- Distribución porcentual anual según gravedad.
- Filtros: año y sexo.

<img width="1917" height="1078" alt="Página 3 Perfil y gravedad" src="https://github.com/user-attachments/assets/5d1d1cd1-901d-478a-949a-3f1f0e83d07a" />

## Hallazgos principales
 
- **Volumen:** se registran **1 065 262 casos** entre 2000 y 2025.
- **Tendencia:** hasta 2016 la carga fue relativamente baja; hubo un pico en 2017 y un aumento muy fuerte en **2023 y 2024**, con cerca de 250-270 mil casos cada año.
- **Estacionalidad:** los casos se concentran de **febrero a mayo**, con máximos en abril y mayo. El mínimo se observa entre agosto y octubre.
- **Geografía:** **Piura** encabeza el ranking (239 mil casos), seguida de Lima, Loreto y La Libertad. Los focos se reparten entre la **costa norte** y la **amazonía**.
- **Edad y sexo:** el grupo **adulto** concentra más casos y la edad promedio es de **30,5 años**. Hay mayor proporción de mujeres (53,7 %), sobre todo en jóvenes y adultos.
- **Calidad diagnóstica:** el **89,66 %** de los casos son confirmados.
- **Gravedad:** el **11,32 %** de los casos presenta signos de alarma o es grave. El dengue grave es una fracción muy pequeña del total.

## Herramientas utilizadas
 
- **Power BI Desktop:** modelado, visualización y medidas DAX.
- **Power Query:** limpieza y transformación de datos.
- **DAX:** cálculo de indicadores.
