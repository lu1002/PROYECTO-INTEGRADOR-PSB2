# Transpilador Python a Java (Analizador Léxico y Sintáctico) 

Transpilador educativo de Python a Java mediante ANTLR 4.13.2, con análisis léxico, análisis sintáctico, inferencia de tipos y generación de árboles sintácticos. 
Proyecto integrador de Programación de Sistemas de Base 2.

## Información académica

- Universidad: Universidad Autónoma de Tamaulipas
- Facultad: Facultad de Ingeniería
- Carrera: Ingeniería en Sistemas Computacionales
- Profesor: Muñoz Quintero Dante Adolfo
- Fecha: 01 Diciembre 2026

## Integrantes

- Suarez Martínez Maciel Francisco
- Estrada Olvera Frank
- Antonio Guzman Iris Lucero

## Descripción del proyecto

PythonSubset es un lenguaje de propósito educativo
basado en un subconjunto de Python.

El proyecto implementa un transpilador capaz de
procesar archivos fuente mediante análisis léxico
y sintáctico, construir un árbol sintáctico y
generar código equivalente en Java.

La implementación utiliza ANTLR 4.13.2 y el patrón
de diseño Visitor para recorrer el árbol sintáctico.

## Objetivo

Diseñar e implementar un analizador léxico y
sintáctico funcional que permita transformar
programas escritos en PythonSubset a código Java.

## Características

- Reconocimiento de tokens.
- Análisis léxico y sintáctico.
- Construcción del árbol sintáctico.
- Visualización del árbol mediante Graphviz.
- Traducción de expresiones aritméticas y lógicas.
- Inferencia básica de tipos de datos.
- Asignación de variables.
- Estructuras condicionales if, elif y else.
- Ciclos while.
- Sentencias print.
- Reporte de errores léxicos y sintácticos.
- Generación de archivos Java.

## Tecnologías utilizadas

| Tecnología | Función |
|------------|---------|
| Python | Implementación del transpilador |
| ANTLR 4.13.2 | Generación del lexer y parser |
| Graphviz | Visualización del árbol sintáctico |
| Java | Lenguaje de salida |
| GitHub | Control de versiones |

## Requisitos

- Python 3.12 (versión documentada).
- ANTLR Python Runtime 4.13.2.
- Graphviz instalado en el sistema.
- JDK, opcional para compilar el código Java.

## Instalación

Clonar el repositorio:

```bash
git clone https://github.com/TU-USUARIO/PythonSubset-Transpilador.git
cd PythonSubset-Transpilador
```

Instalar las dependencias:

```bash
python -m pip install -r requirements.txt
```

## Ejecución

Desde la carpeta principal del proyecto:

```bash
python src/main.py
```

Cuando el programa solicite la ruta del archivo,
introducir:

```text
tests/valid/programa_01.py
```

El sistema mostrará los tokens reconocidos,
el código Java generado y el árbol sintáctico.

También generará un archivo .java junto al
archivo fuente y una imagen arbol_sintactico.png
en el directorio de ejecución.

## Ejemplo de entrada

```python
nombre = "Proyecto"
version = 1
factor = 2.5

print(nombre)

total = version + 5
print(total)
```

## Ejemplo de salida Java

```java
public class programa_01 {
    public static void main(String[] args) {
        String nombre = "Proyecto";
        int version = 1;
        double factor = 2.5;

        System.out.println(nombre);

        int total = version + 5;
        System.out.println(total);
    }
}
```

## Arquitectura del sistema

![Arquitectura](docs/architecture.png)

## Árbol sintáctico

![Árbol sintáctico](docs/arbol_sintactico.png)

## Estructura del repositorio

| Carpeta | Contenido |
|---------|-----------|
| src | Código fuente del transpilador |
| grammar | Gramática formal de ANTLR |
| tests | Programas válidos e inválidos |
| docs | Documentación y diagramas |
| examples | Ejemplos de código Java generado |
| tools | Herramienta de generación ANTLR |

## Casos de prueba

| Programa | Descripción |
|----------|-------------|
| programa_01.py | Variables y operaciones básicas |
| programa_02.py | Control de inventario |
| programa_03.py | Expresiones y lógica |
| programa_04.py | Calculadora de interés compuesto |
| errores_sintacticos.py | Errores de sintaxis |
| errores_mixtos.py | Errores léxicos y sintácticos |

## Limitaciones

El lenguaje implementa un subconjunto de Python.

La inferencia de tipos es básica y no sustituye
un analizador semántico completo.

## Documentación

[Consultar documentación completa del proyecto](docs/entregable_final.pdf)

## Licencia

Consultar el archivo LICENSE.

---

Universidad Autónoma de Tamaulipas

Proyecto integrador – 2026
