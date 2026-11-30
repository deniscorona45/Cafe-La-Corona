# 🔒 Ética y privacidad · Café La Corona

> **Aviso importante:** los datos de este proyecto son **simulados** (generados con `generar_datos.py`). No hay personas reales.
> Este documento explica (1) qué pasa realmente con los datos en el proyecto y (2) el protocolo que se aplicaría con datos de clientes **reales**.

## 1. ¿A dónde van los datos en ESTE proyecto?

```mermaid
flowchart LR
    A["generar_datos.py<br/>320 clientes SIMULADOS<br/>(ID anónimo)"] --> B["clientes_cafeteria_raw.csv<br/>en GitHub (repositorio público)"]
    B --> C["app.py en Streamlit Cloud<br/>lee el CSV y calcula en memoria"]
    C --> D["Pantalla del usuario<br/>solo gráficas y resultados por segmento"]
```

**Lo que sí pasa**
- Los datos viven en un archivo CSV dentro del repositorio.
- La app los lee y calcula todo en memoria.
- Lo que se muestra son gráficas y resultados agregados.

**Lo que no pasa**
- La app **no tiene formularios**: no pide ni recibe datos de nadie.
- Los filtros que mueve el usuario **no se guardan** en ningún archivo ni base de datos.
- El código de la app **no envía datos** a ningún otro servicio.

## 2. ¿A dónde irían los datos con clientes REALES? (propuesta)

```mermaid
flowchart LR
    A["Cliente<br/>acepta el aviso de privacidad"] --> B["App de lealtad<br/>solo pide lo necesario"]
    B --> C["Base de datos protegida<br/>ID anónimo y consumo;<br/>contacto aparte y cifrado"]
    C --> D["Análisis<br/>resultados agregados por segmento"]
    D --> E["Dashboard con acceso<br/>restringido al administrador"]
    E --> F["Decisión<br/>beneficios, nunca exclusiones"]
```

| Dato | ¿Se usa en este proyecto? | Dónde se guardaría con datos reales | Para qué se usa |
|---|---|---|---|
| ID del cliente | Sí, anónimo (`C0001`…) | Base de datos protegida | Identificar sin revelar quién es |
| Visitas, gasto y antigüedad | Sí | Base de datos protegida | Segmentar clientes (K-means) |
| Tipo de cliente y turno | Sí | Base de datos protegida | Comparar grupos |
| Espera en fila y satisfacción | Sí | Base de datos protegida | Medir el efecto de la espera |
| Nombre, correo, teléfono, matrícula | **No existen en el dataset** | Solo si es indispensable: tabla separada y cifrada | No se usa en el análisis |

## 3. Medidas de protección: qué está hecho y qué es propuesta

| Medida | Estado | Dónde se ve |
|---|---|---|
| ID anónimo | ✅ Implementada | Columna `id_cliente` del CSV |
| Sin nombre, correo ni matrícula | ✅ Implementada | Dataset |
| Resultados por segmento, no por persona | ✅ Implementada | Pestañas 5 y 6 del dashboard |
| Mínimo de 30 clientes al filtrar | ✅ Implementada | `app.py` (aviso en pantalla y `st.stop()`) |
| Declarar que los datos son simulados | ✅ Implementada | Barra lateral, pestaña 1, README y notebook |
| Consentimiento informado | 📝 Propuesta con datos reales | Este documento |
| Acceso solo del administrador | 📝 Propuesta (el dashboard actual es público) | Este documento |
| Conservar datos solo el semestre necesario | 📝 Propuesta con datos reales | Este documento |
| Derechos ARCO (acceso, rectificación, cancelación y oposición) | 📝 Propuesta con datos reales | Este documento |
| Cifrado y copias de seguridad | 📝 Propuesta con datos reales | Este documento |

## 4. Principios éticos

- **Minimización:** se usa solo lo necesario para responder la pregunta.
- **Finalidad:** los segmentos sirven para ofrecer beneficios, **nunca** para excluir ni cobrar distinto.
- **Transparencia:** se informa al cliente qué se recolecta y para qué.
- **Riesgo de re-identificación:** cruzar tipo de cliente, turno y hábitos podría señalar a una persona; por eso se reporta siempre por grupo.

## 5. Caso real: ¿dónde estarían guardados los datos?

Con clientes reales, los datos estarían en un **servidor de base de datos** (por ejemplo PostgreSQL en la nube), separados en **dos zonas con permisos distintos**. Los ejemplos de abajo usan datos **ficticios**.

```mermaid
flowchart LR
    APP["App de lealtad<br/>(registro del cliente)"] --> T1
    APP --> T2
    subgraph SRV["Servidor de base de datos (cifrado en reposo y en tránsito)"]
        subgraph PRIV["ZONA PRIVADA · acceso restringido"]
            T1["contacto_cliente<br/>id_cliente, nombre, correo, teléfono"]
        end
        subgraph ANAL["ZONA ANALÍTICA · sin identidad"]
            T2["consumo_cliente<br/>id_cliente, visitas, gasto, antigüedad"]
        end
    end
    T2 --> DASH["Dashboard / analista<br/>(solo lee la zona analítica)"]
    T1 --> ADM["Administrador de datos<br/>(único con acceso a contacto)"]
```

- **El contacto va aparte y cifrado:** nombre, correo y teléfono solo existen en la tabla `contacto_cliente`, en la zona privada.
- **El análisis usa solo el ID y el consumo:** el dashboard lee únicamente `consumo_cliente`, que no dice quién es cada persona.
- **Se relacionan solo por `id_cliente`.** Unir las dos tablas revelaría quién es cada cliente, así que solo lo puede hacer el administrador de datos.

**Zona privada** · `contacto_cliente` (ejemplo ficticio)

| id_cliente | nombre | correo | telefono |
|---|---|---|---|
| C0001 | Persona ficticia 1 | persona1@ejemplo.com | 55-0000-0001 |
| C0002 | Persona ficticia 2 | persona2@ejemplo.com | 55-0000-0002 |

**Zona analítica** · `consumo_cliente` (lo único que lee el dashboard)

| id_cliente | visitas_mes | gasto_promedio | antiguedad_meses |
|---|---|---|---|
| C0001 | 12 | 38.7 | 13 |
| C0002 | 15 | 41.41 | 9 |

```sql
-- Zona privada y zona analítica separadas (ejemplo en PostgreSQL)
CREATE SCHEMA privado;
CREATE SCHEMA analitica;

-- Las columnas de contacto se guardan cifradas
CREATE TABLE privado.contacto_cliente (
    id_cliente TEXT PRIMARY KEY, nombre TEXT, correo TEXT, telefono TEXT);
CREATE TABLE analitica.consumo_cliente (
    id_cliente TEXT PRIMARY KEY, visitas_mes INT, gasto_promedio NUMERIC, antiguedad_meses INT);

-- El analista y el dashboard solo ven la zona analítica
REVOKE ALL ON SCHEMA privado FROM analista;
GRANT USAGE ON SCHEMA analitica TO analista;
GRANT SELECT ON analitica.consumo_cliente TO analista;
```

> En este proyecto **no existe** esa base de datos: los datos simulados están en un CSV (`data/clientes_cafeteria_raw.csv`) y no hay datos de contacto.

## 6. Limitaciones

El dashboard actual es **público** y el repositorio también; es adecuado porque los datos son simulados. Con datos reales no debería publicarse así: requeriría acceso restringido, cifrado y un aviso de privacidad vigente.

---
*Autor: Denis Corona · INC-2505 Análisis y exploración de datos.*
