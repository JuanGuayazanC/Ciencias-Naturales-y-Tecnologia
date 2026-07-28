# Ciencias Naturales y Tecnología (CNYT)

Repositorio general del curso Ciencias Naturales y Tecnología (ISIS CNYT-201), que agrupa —mediante submódulos de git— todas las actividades evaluadas del curso: laboratorios, talleres, quices, un parcial, un bono y recursos de repaso.

Cada submódulo es un repositorio independiente con su propio historial de commits y README. Para clonar este repositorio junto con todo su contenido, ver [Cómo clonar](#cómo-clonar).

## Estructura del proyecto

```
Ciencias-Naturales-y-Tecnolog-a/
├── Laboratorios/
│   ├── Codificacion-de-Numeros-Complejos-CNYT/
│   ├── Fractales-y-Numeros-Complejos-CNYT/
│   ├── Matriz-de-Dinamica-de-Sistemas-CNYT/
│   ├── Laboratorio-Deutsch-Jozsa-CNYT/
│   ├── Laboratorio-Algoritmo-de-Grover-CNYT/
│   ├── Laboratorio-Short-Algorithm-CNYT/
│   └── Analisis-de-muestras-de-sonido-CNYT/
├── Talleres/
│   └── Taller-Numeros-Complejos-CNYT/
├── Quices/
│   └── Quiz-Sistemas-Estados-y-Dinamicas-CNYT/
├── Parciales/
│   └── Parcial-Algoritmo-de-Grover-CNYT/
├── Bonos/
│   └── Bono-Algoritmo-de-Grover-CNYT/
└── Recursos/
    ├── Grover-Aplicado-a-SAT-CNYT/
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

## Cómo clonar

```bash
git clone --recurse-submodules https://github.com/JuanGuayazanC/Ciencias-Naturales-y-Tecnolog-a.git
```

Si ya clonaste el repositorio sin submódulos:

```bash
git submodule update --init --recursive
```
