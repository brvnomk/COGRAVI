# Fall Guys 3D: Circuito de obstáculos con OpenGL

Proyecto final del curso **Computación Gráfica y Visual** (UPN, Sede Los Olivos, 2026-2) — **Grupo 7**.

Escenas 3D interactivas y animadas inspiradas en *Fall Guys*, programadas en C++ con OpenGL y GLUT. Aplican modelado con primitivas, transformaciones geométricas, iluminación, texturas y animación en tiempo real.

## Escenas

| # | Escena | Qué muestra |
|---|--------|-------------|
| 1 | Plataformas giratorias | Palos que giran, personajes que caminan y saltan entre plataformas (máquina de estados), texturas BMP |
| 2 | Hex-a-gone | Mapa de hexágonos que caen al azar, 3 jugadores con física e IA sencilla |
| 3 | Circuito completo | Pista con rampa, muros, obstáculos y meta en ajedrez |
| 4 | Podio del campeón | Fall Guy bailando con corona, confeti y cartel de victoria |
| 5 | Puertas del éxito | 6 filas de 5 puertas (solo una es real), 5 corredores |
| 6 | Esquivar paredes | Tres paredes móviles sobre una plataforma; el último en pie gana |

Cada escena es un programa independiente.

## Estructura

```
.
├── <carpeta de cada escena>/
│   ├── *.cpp
│   └── texturas/        (solo en Plataformas giratorias)
├── README.md
└── .gitignore
```

## Integrantes

- Acosta Vilchez, Alvaro
- Alarcon Pingo, Luis Leonardo
- Baldeon Caro, Carlos Gabriel
- Bejar Centurion, Alexander Miguel
- Elescano Medina, Bruno Martin Kalen
- Sanchez Caceres, Marco Antonio

**Docente:** Reyes Rodriguez, Eduardo Martin
