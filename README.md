# División entera en complemento a 9

> ⚠️ Estado: ***FINALIZADO*** Versión académica

División entera de números escritos como texto en C, con restas sucesivas en complemento a 9.

## El problema

El primer proyecto del curso pide un programa en C que lea dos cadenas con números enteros positivos en base 10 y calcule el cociente y el residuo de la división entera usando complemento a 9. Los números pueden tener hasta 350.000 cifras, así que no caben en ningún tipo entero de C.

## La propuesta

Los números se guardan como cadenas de caracteres y la división se hace cifra por cifra, como a mano.

- **Restar en complemento a 9:** para calcular `a - b`, se rellena `b` con ceros hasta la longitud de `a`, se reemplaza cada cifra por `9 - cifra`, se suma a `a` con un acarreo inicial de 1 y se descarta la primera cifra del resultado.
- **Dividir:** se baja una cifra del dividendo a la vez y se resta el divisor mientras quepa; la cantidad de restas es la siguiente cifra del cociente y lo que sobra al final es el residuo.
- **Comparar:** dos números en texto se comparan primero por longitud y, si son iguales, cifra por cifra. Por eso, después de cada resta se quitan los ceros a la izquierda.
- **Memoria:** los arreglos de hasta 350.005 caracteres son estáticos, para no llenar la pila.

## Tecnologías

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white)

## Estructura del proyecto

```
📦 Division-entera-Complemento-9-ODSC
 ┣ 📜 division.c   # Programa completo
 ┣ 📄 LICENSE      # Licencia MIT
 ┗ 📄 README.md    # Este archivo
```

## Requisitos

- Un compilador de C, como GCC.

## Ejecución

```bash
git clone https://github.com/JuanGuayazanC/Division-entera-Complemento-9-ODSC.git
cd Division-entera-Complemento-9-ODSC
gcc division.c -o division
./division
```

## Cómo se usa

La primera línea dice cuántas divisiones hay; luego vienen el dividendo y el divisor de cada una, en líneas separadas. Por cada división, el programa escribe el cociente y el residuo. Con el ejemplo del enunciado:

```text
3
123
12
12
123
111
8
```

la salida esperada es:

```text
10
3
0
12
13
7
```

## Pruebas

Este repositorio no tiene pruebas automatizadas. El 2026-12-20 se compiló con `zig cc` (Clang) en Windows 11 y se comparó con la división de enteros de Python:

- El ejemplo del enunciado da la salida esperada.
- 300 divisiones aleatorias, con dividendos de hasta 80 cifras y divisores de hasta 40, dan el mismo cociente y residuo.
- Un dividendo de 350.000 cifras entre un divisor de 5 cifras tarda 0,4 s; entre uno de 1.000 cifras, 9,8 s.

## Estado y limitaciones conocidas

- La versión entregada tenía dos errores, corregidos en commits aparte del 2026-12-20:
  - No quitaba los ceros a la izquierda que deja cada resta (`11 - 8` daba `03`), y la comparación por longitud volvía a restar: `111 ÷ 8` daba cociente 27 y residuo 5 en vez de 13 y 7.
  - `MAX` valía 1005, así que solo admitía números de unas mil cifras.
- El tiempo crece con el producto de la longitud del cociente por la del divisor: con dos números de cientos de miles de cifras puede tardar varios minutos.
- El acarreo de la suma se calcula con `/` y `%` sobre una sola cifra.

## Autor

GERARDO OSPINA HERNÁNDEZ  
* [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)

Organización de los Sistemas de Cómputo (ODSC-1 LEC y ODSC-101 LAB)  
Decanatura de Ingeniería de Sistemas (ISIS) → Centro de Estudios de Arquitectura Tecnológica y Seguridad  
Ingeniería de Sistemas  
Escuela Colombiana de Ingeniería Julio Garavito  
2025-I

## Estadísticas del repositorio

![Tamaño del código](https://img.shields.io/github/languages/code-size/JuanGuayazanC/Division-entera-Complemento-9-ODSC?style=flat-square&label=tama%C3%B1o%20del%20c%C3%B3digo)

## Licencia

El código se distribuye bajo la licencia MIT. Ver [LICENSE](LICENSE).
