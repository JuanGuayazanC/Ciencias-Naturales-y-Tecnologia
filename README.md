# Ciencias Naturales y Tecnología (CNYT)

Agrupa todas las actividades del curso: laboratorios, talleres, quices, un parcial, un bono y recursos de repaso.

Cada submódulo es un repositorio independiente con su propio historial de commits y README. Para saber cómo aprovechar este repositorio, ver [Cómo usar este repositorio](#cómo-usar-este-repositorio).

## Autor

[JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)  
Escuela Colombiana de Ingeniería Julio Garavito

## Estructura del proyecto

```
Ciencias-Naturales-y-Tecnologia/
├── Laboratorios/
│   ├── Codificacion-de-Numeros-Complejos-CNYT/
│   ├── Fractales-y-Numeros-Complejos-CNYT/
│   ├── Fractales-y-Transformada-de-Fourier-CNYT/
│   ├── Matriz-de-Dinamica-de-Sistemas-CNYT/
│   ├── Algoritmo-Deutsch-Jozsa-CNYT/
│   ├── Algoritmo-de-Grover-CNYT/
│   ├── Algoritmo-de-Shor-CNYT/
│   └── Analisis-de-muestras-de-sonido-CNYT/
├── Quices/
│   └── Vectores-de-Estados-del-Sistema-CNYT/
├── Parciales/
│   └── Circuito-de-Logica-Proposicional-CNYT/
├── Bonos/
│   └── Grover-Problema-de-las-N-Reinas-CNYT/
└── Recursos/
    ├── Grover-Aplicado-a-SAT-CNYT/
    ├── Guia-Rapida-de-Circuitos-Cuanticos-CNYT/
    ├── Ejemplo-de-Referencia-para-Examen-CNYT/
    └── RSA-CNYT/
```

## Temas del curso

El curso recorre los fundamentos matemáticos y físicos de la computación cuántica, desde la representación de números complejos hasta la implementación de algoritmos cuánticos y sus aplicaciones en criptografía:

- **Números complejos**: representación, operaciones aritméticas, interpretación geométrica en el plano y aplicaciones (codificación de estados, generación de fractales como el conjunto de Mandelbrot).
- **Espacios vectoriales complejos**: base matemática usada para describir estados cuánticos.
- **Sistemas, estados y dinámicas**: modelado de sistemas mediante vectores de estado y matrices de transición/probabilidad.
- **Teoría cuántica básica**: postulados de la mecánica cuántica aplicados a la computación (superposición, medición, evolución de estados).
- **Arquitectura y hardware cuántico**: cómo se construyen físicamente los qubits y las compuertas cuánticas.
- **Algoritmos cuánticos fundamentales**: Deutsch-Jozsa (distinción entre funciones constantes y balanceadas), Grover (búsqueda no estructurada y su aplicación a problemas de satisfacción como SAT y N-reinas) y Shor (factorización de enteros).
- **Criptografía**: relación entre la factorización de enteros (RSA) y la ruptura de esquemas criptográficos clásicos mediante algoritmos cuánticos.
- **De lo clásico a lo cuántico**: comparación entre modelos de computación clásica y cuántica, y por qué ciertos problemas se resuelven más eficientemente en el segundo.

## Cosas a tener en cuenta

- Todos los laboratorios y ejercicios están implementados en Python usando `numpy`, `matplotlib` y `Qiskit` (para los circuitos cuánticos).
- El parcial y el bono aplican los mismos algoritmos vistos en los laboratorios (Grover) a problemas concretos: lógica proposicional y el problema de las N reinas, respectivamente.
- Los recursos en `Recursos/` no son actividades evaluadas por sí mismas, sino material de apoyo/repaso usado antes del examen final.

## Herramientas

- Python 3
- Jupyter Notebook
- numpy, matplotlib
- Qiskit (simulación de circuitos cuánticos)

## Profesor

Sergio Alfonso Tello Lee.

## Cómo usar este repositorio

Este repositorio no contiene código directamente: es una colección de repositorios independientes, uno por actividad, organizados por carpetas (`Laboratorios/`, `Talleres/`, `Quices/`, `Parciales/`, `Bonos/`, `Recursos/`). Cada carpeta es un submódulo de git que apunta al repositorio real de esa actividad.

- **Para consultar una actividad puntual**: entra directamente a su carpeta en GitHub (o navega el submódulo) y revisa su propio README.
- **Para tener todo el contenido en tu máquina**:

```bash
git clone --recurse-submodules https://github.com/JuanGuayazanC/Ciencias-Naturales-y-Tecnologia.git
```

Si ya clonaste el repositorio sin submódulos:

```bash
git submodule update --init --recursive
```
