# Reglas de Transformación — Libro Auxiliar 1001
## Fundación Houding · Año gravable 2025

---

## Fuentes de datos

| Archivo | Hoja | Descripción |
|---------|------|-------------|
| `2025_Libro_Auxiliar.xlsx` | `Movimiento_1001` | Movimientos contables del año (363 filas de datos, fila 4 = encabezado, datos desde fila 5) |
| `2025_Libro_Auxiliar.xlsx` | `PUC_1001` | Tabla de códigos contables con su concepto DIAN (32 registros) |
| `2025_Libro_Auxiliar.xlsx` | `Terceros` | Listado de terceros con tipo, identificación, dirección y ciudad (40 registros, encabezado en fila 3, datos desde fila 4) |
| `Codigos_municipios_2007.pdf` | — | Catálogo oficial DANE de municipios con su código de 5 dígitos |

---

## Correcciones aplicadas al mapa PUC

Antes de aplicar cualquier transformación, los siguientes códigos contables fueron **corregidos** en el mapa PUC. Su concepto original fue reemplazado por `3000`:

| Código | Nombre cuenta | Concepto original | Concepto corregido |
|--------|--------------|-------------------|--------------------|
| 23651502 | HONORARIOS DECLARANTES 11% | 5002 | **3000** |
| 23652506 | SERVICIO HOTELES Y RESTAURANTES 3.5% | 5004 | **3000** |
| 23654001 | RETENCION POR COMPRAS (DECLARANTES) 2.5% | 5016 | **3000** |

Esta corrección se aplica **antes** de todas las transformaciones. Cualquier nueva adición al PUC debe verificar primero si el código corresponde a uno de estos tres.

---

## Paso 1 — CONCEPTO

**Columna de salida:** `CONCEPTO`

**Fuentes:** `Movimiento_1001` → `PUC_1001`

**Regla:**
1. Tomar el valor de la columna `Codigo` de cada fila de `Movimiento_1001`.
2. Buscar ese código en la columna `Codigo` de la hoja `PUC_1001`.
3. Cuando se encuentra, tomar el valor de la columna `Concepto` de `PUC_1001` y colocarlo en la columna de salida `CONCEPTO`.
4. Aplicar las correcciones del mapa PUC descritas arriba (los códigos 23651502, 23652506 y 23654001 deben producir concepto `3000` independientemente de lo que diga el archivo fuente).
5. Si el código no existe en `PUC_1001`, marcar como `SIN MATCH`.

**Ejemplo:**
```
Movimiento_1001.Codigo = 51101001
PUC_1001 → Codigo 51101001 → Concepto = 5002
Salida: CONCEPTO = 5002
```

---

## Paso 2 — TIPO DE DOCUMENTO

**Columna de salida:** `TIPO DE DOCUMENTO`

**Fuentes:** `Movimiento_1001` → `Terceros`

**Regla:**
1. Tomar el valor de la columna `Tercero` de cada fila de `Movimiento_1001`.
2. Buscar ese nombre en la columna `Nombre` de la hoja `Terceros` (comparación exacta, incluyendo espacios).
3. Cuando se encuentra, leer la columna `Tipo` del tercero y la columna `Identificacion`.
4. Aplicar la siguiente tabla de mapeo para obtener el código numérico de tipo de documento:

| Valor en `Tipo` | `Identificacion` | Código de salida |
|-----------------|------------------|-----------------|
| `NIT` | cualquier valor | **31** |
| `CC` | cualquier valor | **13** |
| cualquiera | `222222222` | **43** (prevalece sobre Tipo) |

5. La regla del valor `222222222` tiene **prioridad** sobre el tipo. Si la identificación es 222222222, el código siempre es 43 sin importar el Tipo.
6. Si el tercero no existe en la hoja `Terceros`, marcar como `SIN MATCH`.

**Ejemplo:**
```
Tercero = "SMAF2000 SAS"
Terceros → Tipo = NIT, Identificacion = 900782219
Salida: TIPO DE DOCUMENTO = 31

Tercero = "CONSUMIDOR FINAL"
Terceros → Tipo = NIT, Identificacion = 222222222
Salida: TIPO DE DOCUMENTO = 43  ← regla especial prevalece
```

---

## Paso 3 — NÚMERO IDENTIFICACIÓN

**Columna de salida:** `NÚMERO IDENTIFICACIÓN`

**Fuente:** `Movimiento_1001` columna `Nit`

**Regla:**
1. Tomar el valor de la columna `Nit` directamente de `Movimiento_1001`.
2. El valor ya está almacenado como número entero en el archivo fuente (sin puntos, comas ni espacios).
3. Copiarlo tal cual como número entero puro.
4. Formato de celda: `0` (sin separadores de miles, sin decimales, sin formato contable).
5. Si la celda está vacía, marcar como `FALTA`.

**Ejemplo:**
```
Movimiento_1001.Nit = 900782219
Salida: NÚMERO IDENTIFICACIÓN = 900782219  (no 900.782.219)
```

---

## Paso 4 — NOMBRES E IDENTIFICACIÓN DEL INFORMADO

**Columnas de salida (en orden):**
- Col 4: `PRIMER APELLIDO INFORMADO`
- Col 5: `SEGUNDO APELLIDO INFORMADO`
- Col 6: `PRIMER NOMBRE INFORMADO`
- Col 7: `OTROS NOMBRES INFORMADO`
- Col 8: `RAZÓN SOCIAL INFORMADO`

**Fuente:** columna `Tercero` de `Movimiento_1001`

**Regla general:** el comportamiento depende del `TIPO DE DOCUMENTO` calculado en el Paso 2.

### Caso A — Tipo de documento = 31 (NIT)

- Columnas 4, 5, 6, 7 (`apellidos y nombres`): **vacías**
- Columna 8 (`RAZÓN SOCIAL`): tomar el nombre tal como aparece en la columna `Tercero` de `Movimiento_1001`

```
Tipo = 31, Tercero = "SMAF2000 SAS"
→ RAZÓN SOCIAL = "SMAF2000 SAS"
→ Apellidos y nombres = vacío
```

### Caso B — Tipo de documento = 13 (CC)

- Columna 8 (`RAZÓN SOCIAL`): **vacía**
- Columnas 4-7: split del nombre en partes separadas por espacios, siguiendo el formato colombiano:
  `[Primer apellido] [Segundo apellido] [Primer nombre] [Otros nombres]`

| Posición | Columna | Valor |
|----------|---------|-------|
| `partes[0]` | PRIMER APELLIDO | primera palabra |
| `partes[1]` | SEGUNDO APELLIDO | segunda palabra (vacío si no existe) |
| `partes[2]` | PRIMER NOMBRE | tercera palabra (vacío si no existe) |
| `partes[3:]` | OTROS NOMBRES | resto unido con espacios (vacío si no existe) |

```
Tercero = "ANGEL PATIÑO CARLOS ANDRES"
partes = ["ANGEL", "PATIÑO", "CARLOS", "ANDRES"]
→ PRIMER APELLIDO  = "ANGEL"
→ SEGUNDO APELLIDO = "PATIÑO"
→ PRIMER NOMBRE    = "CARLOS"
→ OTROS NOMBRES    = "ANDRES"

Tercero = "ARIAS SOLER FREDY"   ← solo 3 palabras
→ PRIMER APELLIDO  = "ARIAS"
→ SEGUNDO APELLIDO = "SOLER"
→ PRIMER NOMBRE    = "FREDY"
→ OTROS NOMBRES    = ""  (vacío)
```

### Caso C — Tipo de documento = 43

- Columnas 4, 5, 6, 7 (`apellidos y nombres`): **vacías**
- Columna 8 (`RAZÓN SOCIAL`): siempre el texto literal `Cuantias menores`

```
Tipo = 43
→ RAZÓN SOCIAL = "Cuantias menores"
→ Apellidos y nombres = vacío
```

---

## Paso 5 — DIRECCIÓN

**Columna de salida:** `DIRECCIÓN`

**Fuentes:** `Movimiento_1001` columna `Tercero` → `Terceros` columna `Dirección`

**Regla:**
1. Tomar el valor de la columna `Tercero` de `Movimiento_1001`.
2. Buscar ese nombre en la columna `Nombre` de la hoja `Terceros`.
3. Cuando se encuentra, tomar el valor de la columna `Dirección` y colocarlo en la salida.
4. Si el tercero existe pero la dirección está vacía en `Terceros`, marcar como `SIN DIRECCIÓN`.
5. Si el tercero no existe en `Terceros`, marcar como `SIN MATCH`.

**Terceros sin dirección identificados en el archivo fuente** (celdas vacías en `Terceros.Dirección`):
- PAEZ OSPINA KAREN JOHANA
- FERNANDEZ GONZALEZ BAIRON ALEXIS
- PORVENIR S.A. AFPC
- COMPENSAR EPS
- CAPITAL SALUD EPS-S
- BANCOLOMBIA
- POSITIVA COMPAÑÍA DE SEGUROS
- DIRECCIÓN DE IMPUESTOS Y ADUANAS NACIONALES

Estas deben completarse en el archivo fuente `Terceros` antes de generar la salida final.

---

## Paso 6 — CÓDIGO DEPARTAMENTO Y CÓDIGO MUNICIPIO

**Columnas de salida:** `CÓDIGO DPTO` (2 dígitos) y `CÓDIGO MCP` (3 dígitos)

**Fuentes:** `Terceros` columna `Ciudad` → `Codigos_municipios_2007.pdf`

**Regla:**
1. Tomar el nombre de la columna `Ciudad` del tercero correspondiente en la hoja `Terceros`.
2. Buscar esa ciudad en el catálogo `Codigos_municipios_2007.pdf`.
3. El código del municipio tiene 5 dígitos: los **2 primeros** son el código de departamento y los **3 últimos** son el código de municipio.
4. Separar y colocar en las dos columnas de salida.
5. La comparación de ciudad es **insensible a tildes y mayúsculas/minúsculas**.

**Tabla de municipios encontrados:**

| Ciudad en archivo | Ciudad en PDF | Código PDF | CÓDIGO DPTO | CÓDIGO MCP |
|-------------------|---------------|------------|-------------|------------|
| Bogota D.C. | BOGOTÁ, D.C. | 11001 | `11` | `001` |
| Facatativá | FACATATIVÁ | 25269 | `25` | `269` |
| Tumaco | SAN ANDRES DE TUMACO | 52835 | `52` | `835` |

**Ejemplo:**
```
Terceros.Ciudad = "Bogota D.C."
PDF: 11001 → primeros 2 dígitos = 11, últimos 3 = 001
→ CÓDIGO DPTO = "11"
→ CÓDIGO MCP  = "001"
```

---

## Paso 7 — ORDENAMIENTO Y COLUMNAS AUXILIARES

**Propósito:** organizar las filas antes de la consolidación final.

**Regla de ordenamiento:**
1. Ordenar todas las filas por `Tercero` (orden alfabético ascendente).
2. Dentro de cada tercero, ordenar por `Doc Num` (orden alfanumérico ascendente).
3. Este orden agrupa visualmente: primero todos los movimientos de un tercero, y dentro de ese tercero, todos los del mismo documento juntos.

**Columnas auxiliares** (se agregan al inicio de cada hoja y se eliminan en la salida final):

| Columna | Origen | Descripción |
|---------|--------|-------------|
| `TERCERO (aux)` | `Movimiento_1001.Tercero` | Nombre del tercero — facilita ver el agrupamiento |
| `DOC NUM (aux)` | `Movimiento_1001.Doc Num` | Número del documento — permite ver qué movimientos pertenecen a la misma factura |
| `DEBITOS (aux)` | `Movimiento_1001.Debitos` | Valor débito del movimiento original |
| `CREDITOS (aux)` | `Movimiento_1001.Creditos` | Valor crédito del movimiento original |

Estas 4 columnas son **temporales** y deben eliminarse antes de generar el archivo de salida definitivo para la DIAN.

---

## Paso 8 — CONSOLIDACIÓN Y CÁLCULO DE VALORES

**Propósito:** reducir las 363 filas de movimientos a una fila por combinación única `(Tercero, Concepto)`, calculando los 8 valores que exige el formulario 1001.

**Conceptos especiales** (nunca generan fila propia en la salida):

| Concepto | Nombre | Rol |
|----------|--------|-----|
| `1000` | IVA DESCONTABLE / IVA MAYOR VALOR DEL GASTO | Se distribuye al concepto principal del mismo Doc Num |
| `2000` | RETEFUENTE ASUMIDA | Modifica la retención del concepto principal del mismo Doc Num |
| `3000` | RETENCIÓN EN LA FUENTE (practicada) | Se distribuye al concepto principal del mismo Doc Num |

---

### 8.1 — Pago o abono en cuenta deducible

**Regla:**
1. Tomar únicamente las filas donde `CONCEPTO` **no es** 1000, 2000 ni 3000.
2. Agrupar por `(Tercero, Concepto)` — ignorando `Doc Num` para esta columna.
3. Para cada grupo: `Pago = SUMA(Debitos) - SUMA(Creditos)` de todas las filas del grupo.
4. El resultado (puede ser negativo según el tipo de cuenta) se coloca en la columna `Pago o abono en cuenta deducible`.
5. Si el mismo concepto aparece en múltiples documentos del mismo tercero, todos se suman en **una sola fila**.

```
Tercero = "SMAF2000 SAS", Concepto = 5002
  Doc (FH) FC 82:  Debito=700.000, Credito=0
  Doc (FH) FC 89:  Debito=700.000, Credito=0
  Doc (FH) FC 94:  Debito=700.000, Credito=0
  → Pago = (700.000+700.000+700.000) - 0 = 2.100.000
```

---

### 8.2 — Pago o abono en cuenta NO deducible

**Regla:** siempre `0`. No se calcula. Dejar en cero.

---

### 8.3 — IVA mayor valor del costo o gasto, deducible

**Regla — procesamiento por Doc Num:**
1. Para cada combinación `(Tercero, Doc Num)`:
   a. Identificar si existe alguna fila con `CONCEPTO = 1000` en ese Doc Num.
   b. Si existe: calcular su valor neto = `SUMA(Debitos_1000) - SUMA(Creditos_1000)`.
   c. Entre todos los conceptos regulares (no 1000/2000/3000) del mismo Doc Num, identificar el **concepto de mayor valor neto** (`debito - credito` más alto). Este es el "concepto principal" del documento.
   d. Asignar el valor del IVA (paso b) al concepto principal (paso c).
2. Si el mismo concepto es el principal en varios documentos, los IVA de cada documento se **suman** en la misma fila de salida.
3. Si no hay concepto 1000 en un Doc Num, la columna IVA de ese Doc Num no aporta valor.

```
Doc Num = "(FH) FC 111", Tercero = "SMAF2000 SAS"
  Concepto 5002: Debito=700.000 → valor neto = 700.000  ← concepto principal (único regular)
  Concepto 1000: Credito=133.000 → IVA neto = 0 - 133.000 = -133.000
  → Asignar IVA = -133.000 a la fila (SMAF2000 SAS, 5002)
```

---

### 8.4 — IVA mayor valor del costo o gasto no deducible

**Regla:** siempre `0`. No se calcula. Dejar en cero.

---

### 8.5 — Retención en la fuente practicada Renta

**Regla — procesamiento por Doc Num:**
1. Para cada combinación `(Tercero, Doc Num)`:
   a. Identificar si existe alguna fila con `CONCEPTO = 3000` en ese Doc Num.
   b. Si existe: calcular `Ret3000 = SUMA(Debitos_3000) - SUMA(Creditos_3000)`.
   c. Identificar si también existe `CONCEPTO = 2000` en ese mismo Doc Num.
   d. Si **no** existe concepto 2000: `Retención practicada = Ret3000`.
   e. Si **sí** existe concepto 2000: calcular `Ret2000 = SUMA(Debitos_2000) - SUMA(Creditos_2000)`, entonces `Retención practicada = Ret3000 - Ret2000`.
2. Asignar ese valor al **concepto principal** del Doc Num (el de mayor valor neto entre los regulares, igual que en 8.3).
3. Si el mismo concepto es principal en varios documentos, sumar los valores.

```
Doc Num = "(FH) FC 82", Tercero = "SMAF2000 SAS"
  Concepto 5002: valor neto = 700.000  ← concepto principal
  Concepto 3000: Credito=77.000  → Ret3000 = 0 - 77.000 = -77.000
  Sin concepto 2000 en este Doc Num
  → Retención practicada asignada a (SMAF2000 SAS, 5002) += -77.000
```

**Nota sobre el signo:** la retención practicada habitualmente se registra como **crédito** (pasivo) en contabilidad, por lo que `debito - credito` produce un valor **negativo**. Este es el valor que se coloca en la columna tal como sale de la fórmula.

---

### 8.6 — Retención en la fuente asumida Renta

**Regla:**
1. Solo aplica cuando en un `(Tercero, Doc Num)` existe `CONCEPTO = 2000`.
2. Calcular `Ret2000 = SUMA(Debitos_2000) - SUMA(Creditos_2000)`.
3. Asignar ese valor al **concepto principal** del Doc Num.
4. Si no existe concepto 2000 en el Doc Num, esta columna aporta `0`.

```
Si Doc Num tiene concepto 3000 = -100.000 y concepto 2000 = -20.000:
  → Retención practicada = -100.000 - (-20.000) = -80.000
  → Retención asumida    = -20.000
```

---

### 8.7 — Retención en la fuente practicada IVA a responsables del IVA

**Regla:** siempre `0`. No se calcula. Dejar en cero.

---

### 8.8 — Retención en la fuente practicada IVA a no residentes o no domiciliados

**Regla:** siempre `0`. No se calcula. Dejar en cero.

---

## Estructura final de columnas del formulario

| # | Nombre de columna | Origen |
|---|---|---|
| 1 | Concepto | Paso 1 |
| 2 | Tipo de documento | Paso 2 |
| 3 | Número identificación | Paso 3 |
| 4 | Primer apellido del informado | Paso 4 (solo CC) |
| 5 | Segundo apellido del informado | Paso 4 (solo CC) |
| 6 | Primer nombre del informado | Paso 4 (solo CC) |
| 7 | Otros nombres del informado | Paso 4 (solo CC) |
| 8 | Razón social informado | Paso 4 (NIT y tipo 43) |
| 9 | Dirección | Paso 5 |
| 10 | Código dpto | Paso 6 |
| 11 | Código mcp | Paso 6 |
| 12 | Pago o abono en cuenta deducible | Paso 8.1 |
| 13 | Pago o abono en cuenta NO deducible | Paso 8.2 → 0 |
| 14 | IVA mayor valor del costo o gasto, deducible | Paso 8.3 |
| 15 | IVA mayor valor del costo o gasto no deducible | Paso 8.4 → 0 |
| 16 | Retención en la fuente practicada Renta | Paso 8.5 |
| 17 | Retención en la fuente asumida Renta | Paso 8.6 |
| 18 | Retención en la fuente practicada IVA a responsables del IVA | Paso 8.7 → 0 |
| 19 | Retención en la fuente practicada IVA a no residentes o no domiciliados | Paso 8.8 → 0 |

---

## Reglas de calidad y alertas

| Situación | Acción |
|-----------|--------|
| Código de `Movimiento_1001` no existe en `PUC_1001` | Marcar `SIN MATCH` — revisar y agregar el código al PUC |
| Tercero de `Movimiento_1001` no existe en `Terceros` | Marcar `SIN MATCH` — agregar el tercero a la hoja Terceros |
| Tercero existe en `Terceros` pero tiene dirección vacía | Marcar `SIN DIRECCIÓN` — completar la dirección en el fuente |
| Ciudad de `Terceros` no está en el catálogo de municipios | Marcar `SIN CODIGO` — verificar nombre de ciudad y buscar en el PDF |
| Concepto especial (1000/2000/3000) sin concepto regular en el mismo Doc Num | El valor especial no se puede asignar — queda sin distribuir |

---

## Archivo de trabajo

El archivo auxiliar `auxiliar_transformaciones.xlsx` contiene las siguientes hojas en orden:

| Hoja | Contenido |
|------|-----------|
| `paso1_concepto` | Lookup Codigo → Concepto |
| `paso2_tipo_doc` | + Tipo de Documento |
| `paso3_num_identificacion` | + Número Identificación |
| `paso4_nombres` | + Split de nombres / Razón social |
| `paso5_direccion` | + Dirección |
| `paso6_municipio` | + Código DPTO y MCP |
| `paso7_agrupado` | Ordenado por Tercero + Doc Num (con 4 cols auxiliares) |
| `paso8_consolidado` | **Resultado final consolidado** — una fila por (Tercero, Concepto) |

Cada hoja acumula todas las columnas de la hoja anterior más las nuevas del paso correspondiente, permitiendo auditar el proceso columna por columna.
