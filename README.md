# Ciencias Naturales y Tecnología (CNYT)

Agrupa las actividades académicas del curso: laboratorios, quiz, parcial, bono y recursos de computación cuántica.

Cada submódulo es un repositorio independiente con su propio historial de commits y README. Para saber cómo aprovechar este repositorio, ver [Cómo usar este repositorio](#cómo-usar-este-repositorio).

## Sobre la materia

**Ciencias Naturales y Tecnología (CNYT)**  
Decanatura de Ingeniería de Sistemas (ISIS) → Centro de Estudios de Fundamentos de Computación  
Ingeniería de Sistemas · Escuela Colombiana de Ingeniería Julio Garavito

**Profesor:** SERGIO ALFONSO TELLO LEE  
**Mantenido por:** [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)

## Información académica

**Unidad académica:** Decanatura de Ingeniería de Sistemas (ISIS)  
**Centro de estudios:** Fundamentos de Computación  
**Programa:** Ingeniería de Sistemas  
**Universidad:** Escuela Colombiana de Ingeniería Julio Garavito  

## Estructura del proyecto

```
📦 Ciencias-Naturales-y-Tecnologia
 ┣ 📂 Laboratorios/                                   # Laboratorios del curso, en el orden en que se hicieron
 ┃ ┣ 🔗 Codificacion-de-Numeros-Complejos-CNYT          # Laboratorio 1: números complejos en Python
 ┃ ┣ 🔗 Fractales-y-Numeros-Complejos-CNYT              # Laboratorio 2: fractales y el conjunto de Mandelbrot
 ┃ ┣ 🔗 Analisis-de-muestras-de-sonido-CNYT             # Laboratorio 3: análisis de muestras de sonido con la DFT
 ┃ ┣ 🔗 Matriz-de-Dinamica-de-Sistemas-CNYT             # Laboratorio: matriz de dinámica de un sistema
 ┃ ┣ 🔗 Fractales-y-Transformada-de-Fourier-CNYT        # Laboratorio: actividades de la semana 6 (fractales y DFT)
 ┃ ┣ 🔗 Algoritmo-Deutsch-Jozsa-CNYT                    # Laboratorio: funciones binarias y Deutsch-Jozsa
 ┃ ┣ 🔗 Algoritmo-de-Grover-CNYT                        # Laboratorio: algoritmo de Grover
 ┃ ┗ 🔗 Algoritmo-de-Shor-CNYT                          # Laboratorio: algoritmo de Shor (N = 15, a = 11)
 ┣ 📂 Quices/                                         # Quices
 ┃ ┗ 🔗 Vectores-de-Estados-del-Sistema-CNYT            # Quiz: sistemas, estados y dinámicas
 ┣ 📂 Parciales/                                      # Parciales
 ┃ ┗ 🔗 Circuito-de-Logica-Proposicional-CNYT           # Parcial: examen final, Grover sobre lógica proposicional
 ┣ 📂 Bonos/                                          # Bonos
 ┃ ┗ 🔗 Grover-Problema-de-las-N-Reinas-CNYT            # Bono: el problema de las N reinas con Grover
 ┣ 📂 Recursos/                                       # Material del profesor y de repaso
 ┃ ┣ 🔗 Guia-Rapida-de-Circuitos-Cuanticos-CNYT         # Recurso: guía rápida de circuitos cuánticos en Qiskit
 ┃ ┣ 🔗 Grover-Aplicado-a-SAT-CNYT                      # Recurso: Grover aplicado a problemas SAT
 ┃ ┣ 🔗 Ejemplo-de-Referencia-para-Examen-CNYT          # Recurso: ejemplo de referencia para el examen
 ┃ ┗ 🔗 RSA-CNYT                                        # Laboratorio: conversión hexadecimal a decimal para RSA
 ┣ ⚙️ .gitmodules                                      # Rutas y URL de los submódulos
 ┗ 📄 README.md                                       # Este archivo
```

## Temas del curso

El curso recorre los fundamentos matemáticos de la computación cuántica, desde los números complejos hasta los algoritmos cuánticos:

- Números complejos: representación, operaciones y fractales.
- Espacios vectoriales complejos y la transformada discreta de Fourier.
- Sistemas, estados y dinámicas: vectores de estado, matrices de transición y producto tensorial.
- Teoría cuántica básica: superposición y medición.
- Algoritmos cuánticos: Deutsch-Jozsa, Grover (con aplicaciones a SAT y a las N reinas) y Shor.
- Criptografía: RSA y su relación con la factorización.

## Cosas a tener en cuenta

- Solo los tres primeros laboratorios tienen número en el curso; los demás van en el orden en que se hicieron.
- Los laboratorios 1 y 2 empiezan con el enunciado del profesor y siguen con la solución, con sus fechas reales.
- El parcial y el bono aplican el algoritmo de Grover de los laboratorios a problemas concretos: una fórmula de lógica proposicional y el problema de las N reinas.
- Los recursos son material del profesor o de repaso, no actividades evaluadas.

## Herramientas

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="60" alt="Logo de Python" title="Python" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jupyter/jupyter-original.svg" width="60" alt="Logo de Jupyter" title="Jupyter" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" width="60" alt="Logo de NumPy" title="NumPy" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/matplotlib/matplotlib-original.svg" width="60" alt="Logo de Matplotlib" title="Matplotlib" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/qiskit" width="60" alt="Logo de Qiskit" title="Qiskit" />&nbsp;&nbsp;
  <img src="https://upload.wikimedia.org/wikipedia/commons/5/51/IBM_logo.svg" width="60" alt="Logo de IBM" title="IBM Quantum Lab" />
</p>

- **Python y Jupyter Notebook:** todas las actividades.
- **NumPy y Matplotlib:** números complejos, fractales, matrices de dinámica y la DFT.
- **Qiskit y Qiskit Aer:** circuitos cuánticos y su simulación en los laboratorios de Deutsch-Jozsa, Grover y Shor, el parcial y el bono.
- **IBM Quantum Lab:** ejecución en la nube de los notebooks de Qiskit (IBM retiró el servicio en 2024).

## Cómo usar este repositorio

Este repositorio no contiene código directamente: es una colección de repositorios independientes, uno por actividad, organizados por carpetas. Cada carpeta es un submódulo de git que apunta al repositorio real de esa actividad.

> [!TIP]
> En GitHub, al entrar a la carpeta de una actividad se abre su repositorio, con su propio README.

## Acceso y aportes

Si quieres ver las actividades o contribuir, [abre un issue](https://github.com/JuanGuayazanC/Ciencias-Naturales-y-Tecnologia/issues/new) en este repositorio.

Explora, estudia y colabora. 🌱
