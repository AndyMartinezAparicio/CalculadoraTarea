# 🧮 Calculadora en Java Swing

![Java](https://img.shields.io/badge/Java-8%2B-007396?style=flat-square&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/GUI-Java%20Swing-orange?style=flat-square)
![Estado](https://img.shields.io/badge/Estado-Completado-success?style=flat-square)

<p align="center">
  <img src="docs/capturas/calculadora.png" alt="Calculadora mostrando el resultado de 128 × 4" width="360">
</p>

## 📚 Descripción

Calculadora de escritorio con interfaz gráfica hecha en **Java Swing**. Fue una tarea de clase para practicar la creación de ventanas, el manejo de eventos y la separación entre la interfaz y la lógica de cálculo.

## ✨ Características

- Suma, resta, multiplicación y división con números decimales.
- Encadenamiento de operaciones: el resultado se reutiliza como primer operando.
- Botón **C** para reiniciar la pantalla.
- Control de la división entre cero: muestra `Indefinido` en lugar de fallar.
- Diseño oscuro con botones planos y operadores resaltados.

## 🏗️ Estructura

```text
src/calculadoraClases/
├── Iniciadora.java     # Punto de entrada: abre la ventana
├── Calculadora.java    # Interfaz (JFrame) y manejo de eventos de cada botón
└── Operaciones.java    # Lógica de cálculo (+, -, *, /)
```

## 🚀 Ejecución

Con un JDK 8 o superior:

```bash
javac -d out src/calculadoraClases/*.java
java -cp out calculadoraClases.Iniciadora
```

También puede abrirse como proyecto de **Eclipse** (incluye `.project` y `.classpath`).

## 🎓 Contexto

Tarea de la carrera de Ingeniería Informática en la CUJAE (Universidad Tecnológica de La Habana).
