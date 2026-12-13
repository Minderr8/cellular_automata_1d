#  2026,INFO188 Tarea 1: Autómata celular 1D

**Intregrantes:** Aaron Mancilla, David Minder, Javier Ramirez, Fabián Reyes y Jorge Serón

## Descripción

Este proyecto implementa en Haskell un autómata celular elemental unidimensional. Un autómata celular está compuesto por una fila de células, donde cada una puede encontrarse en dos estados: viva (`#`) o muertas (espacio). En cada generación, el estado de una célula se determina a partir de su estado actual y el de sus dos vecinas (izquierda y derecha), aplicando una regla de Wolfram.

El programa permite simular las 256 reglas de Wolfram (0 a 255)

## Compilación y ejecución

Para compilar:
```bash
make
```
Al ejecutar el programa recibe tres argumentos:
```bash
./prog <regla> <ancho> <generaciones>
```
Donde: 
| Argumento | Descripción | Valores válidos |
|---|---|---|
| `regla` | Número de regla de Wolfram | 0 a 255 |
| `ancho` | Cantidad de células | mayor que 0 |
| `generaciones` | Filas a imprimir, incluida la inicial | mayor que 0 |

## Cómo funcionan las reglas

Cada célula forma una vecindad de 3 bits (izquierda, centro, derecha), por lo que hay 8 casos posibles. El número de regla escrito en binario con 8 bits indica el resultado de cada caso. Para la regla 30 (`00011110`):

| Vecindad | 111 | 110 | 101 | 100 | 011 | 010 | 001 | 000 |
|---|---|---|---|---|---|---|---|---|
| Nuevo valor | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 0 |

## Implementación

### Representación del autómata

El autómata se representa mediante el siguiente registro:

```haskell
data Automata = Automata
    { celdas :: [Bool]
    , regla :: Int
    , generacion :: Int
    } deriving Show
```

Sus atributos son:

- `celdas`: lista de valores booleanos que representan el estado de cada célula.
- `regla`: número de la regla de Wolfram utilizada.
- `generacion`: número de la generación actual.

### Funciones principales

| Función | Descripción |
|---|---|
| `cajones` | Convierte el número de regla en una lista de 8 booleanos, desde el bit menos significativo. |
| `nuevoValor` | Calcula el índice "4*izq + 2*centro + der" y consulta esa posición en la lista. |
| `paso :: Automata -> Automata` | Genera la siguiente generación. |
| `inicial` | Construye el autómata con una sola célula viva al centro. Si el ancho es par, queda en la posición "ancho / 2" (contando desde 0). |
| `dibujar` | Convierte una generación en texto. |

### Bordes periódicos

Para calcular una nueva generación se utilizan los estados de las células vecinas.

En este proyecto se implementan bordes periódicos, lo que significa que la primera y la última célula también se consideran vecinas.

Esto se realiza mediante las siguientes operaciones:

| Expresión | Función |
|---|---|
| `last cs : init cs` | Construye la lista de vecinos izquierdos. |
| `tail cs ++ [head cs]` | Construye la lista de vecinos derechos. |

Luego se utiliza `zip3` para agrupar los vecinos izquierdos, las células actuales y los vecinos derechos, permitiendo calcular simultáneamente el nuevo estado de cada posición.