# Fall Guys 3D: Circuito de obstáculos con OpenGL

Proyecto final del curso **Computación Gráfica y Visual** (UPN, Sede Los Olivos, 2026-2) — **Grupo 7**.

Escenas 3D interactivas y animadas inspiradas en *Fall Guys*, programadas en C++ con OpenGL (función fija) y GLUT. Aplican modelado con primitivas, transformaciones geométricas, iluminación, texturas y animación en tiempo real.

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

## Requisitos

- Windows con **Visual Studio** (Desarrollo para el escritorio con C++)
- Paquetes NuGet **nupengl.core** y **nupengl.core.redist** (freeglut). Visual Studio los descarga al compilar.

## Cómo compilar y ejecutar

1. Clona el repositorio:
   ```
   git clone <URL-DEL-REPOSITORIO>
   ```
2. Abre el `.sln` / `.slnx` de la escena que quieras en Visual Studio.
3. Si faltan paquetes: *Herramientas → Administrador de paquetes NuGet → Restaurar paquetes*.
4. Selecciona **x64** y compila con `Ctrl + Shift + B`.
5. Ejecuta con `F5`.

La escena de plataformas giratorias carga texturas desde la carpeta `texturas/`. Ejecútala desde su carpeta de proyecto para que encuentre los `.bmp`.

## Controles

| Tecla | Acción |
|-------|--------|
| Flechas | Rotar la escena / acercar y alejar (según la escena) |
| `W` `A` `S` `D` | Mover la cámara (escenas con cámara libre) |
| `C` | Alternar cámara de seguimiento y libre (Puertas del éxito) |
| `R` | Reiniciar la escena |
| `Esc` | Salir |

Las teclas pueden variar levemente entre escenas.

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

## Referencia

Fall Guys: Ultimate Knockout (Mediatonic, 2020). Proyecto académico sin fines de lucro; no está afiliado al juego original.
