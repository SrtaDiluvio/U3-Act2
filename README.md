# Analizadores Léxicos en Python (PLY) y Java (JFlex)

**Asignatura:** Programación de Sistemas de Base I  
**Autora:** Lluvia Rubí Hernández Flores  

---

## Descripción

Práctica y evaluación sobre la generación automática de analizadores léxicos mediante expresiones regulares en dos enfoques tecnológicos:

- **PLY (`ply.lex`) en Python:** enfoque reflexivo y dinámico.
- **JFlex en Java:** enfoque compilado y estático.

El proyecto incluye los escáneres base y sus extensiones para reconocer **cadenas literales (`"..."`)** e ignorar **comentarios de una línea (`//...`)**, además del análisis de ambigüedades (*Longest Match*, palabras reservadas vs. identificadores) y rastreo de posiciones.

---

## Estructura del Proyecto

```text
├── Hernández_Lluvia_PSSB_I_analizador_lexico_colab.ipynb   # Notebook principal con práctica y bitácora
├── lexer_ply.py                                            # Analizador léxico base en Python (PLY)
├── lexer_ply_extended.py                                   # Analizador léxico ampliado (cadenas y comentarios)
├── TokenType.java                                          # Enumeración de tipos de tokens
├── Token.java                                              # Clase modelo de Token (línea, columna, tipo, valor)
├── scanner.jflex                                           # Especificación léxica en JFlex
├── Main.java                                               # Clase ejecutable de prueba en Java
├── prueba.txt                                              # Código fuente de prueba base
└── prueba_extendida.txt                                    # Código fuente de prueba con comentarios y cadenas
```

---

## Requisitos e Instalación

### 1. Python (PLY)
```bash
pip install ply
```

### 2. Java y JFlex
- JDK 11 o superior
- JFlex 1.9.1 (`jflex-full-1.9.1.jar`)

---

## Ejecución

### Parte 1: Analizador Léxico en Python (PLY)

```python
from lexer_ply_extended import PythonLexerPLYExtended, sample_code_ext

ext_lexer = PythonLexerPLYExtended()
ext_lexer.build()
ext_lexer.test(sample_code_ext)
```

### Parte 2: Analizador Léxico en Java (JFlex)

```bash
# Generar Lexer.java a partir de scanner.jflex
java -jar jflex-1.9.1/lib/jflex-full-1.9.1.jar scanner.jflex

# Compilar las clases Java
javac TokenType.java Token.java Lexer.java Main.java

# Ejecutar el escáner sobre el archivo de prueba
java Main prueba_extendida.txt
```

---

## Extensiones Implementadas

### PLY (`lexer_ply_extended.py`)
```python
tokens = PythonLexerPLY.tokens + ('STRING_LITERAL',)

def t_STRING_LITERAL(self, t):
    r'"[^"]*"'
    return t

def t_ignore_COMMENT(self, t):
    r'//[^\n]*'
    pass
```

### JFlex (`scanner.jflex`)
```jflex
"//".*          { /* Ignorar comentarios de una línea */ }
\"[^\"]*\"      { return symbol(TokenType.STRING_LITERAL, yytext()); }
```

---

## Comparativa Arquitectónica

| Criterio | PLY (Python) | JFlex (Java) |
| :--- | :--- | :--- |
| **Naturaleza del Generador** | Reflexivo / Dinámico | Compilado / Estático |
| **Definición de Patrones** | Docstrings en funciones y reglas `t_...` | Archivo de especificación `.jflex` |
| **Palabras Reservadas** | Diccionario `reserved` consultado en `t_IDENTIFIER` | Reglas literales declaradas antes de `{ID}` |
| **Rastreo de Posición** | `t.lexer.lineno` y desplazamiento absoluto `tok.lexpos` | Directivas `%line` y `%column` (`yyline`, `yycolumn`) |
| **Recuperación de Errores** | Función `t_error(t)` con `t.lexer.skip(1)` | Regla comodín `.` que retorna `TokenType.ERROR` |
