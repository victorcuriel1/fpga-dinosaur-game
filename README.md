# Juego del dinosaurio con procesador MIPS en FPGA

> Versión del clásico juego del dinosaurio, programada en ensamblador MIPS y llevada a una FPGA Spartan-6 con salida VGA.

| Materia o contexto | Año | Equipo | Plataforma |
|---|---|---|---|
| Sistemas Digitales 2 | 2025 | 2 personas | FPGA Spartan-6 (Mimas V2) |

<p align="center">
  <img src="media/simulacion-mars.jpg" alt="Juego en ejecución en el simulador MARS" width="720">
</p>

## Descripción

El proyecto combina programación en ensamblador, arquitectura de procesadores y control de video. La lógica completa del juego se desarrolló y validó en el simulador MARS, y luego se trasladó a un procesador MIPS descrito en VHDL sobre la FPGA.

## Características principales

- Tres obstáculos en movimiento, salto y gravedad.
- Detección de colisiones y pantalla de fin de juego con reinicio.
- Entrada por teclado y salida gráfica mediante periféricos mapeados en memoria.
- Framebuffer y controlador VGA con sincronización horizontal y vertical.

## Arquitectura

```mermaid
flowchart LR
    KEY[Entrada del jugador] --> CPU[Procesador MIPS]
    ROM[Memoria de instrucciones] --> CPU
    CPU <--> RAM[Memoria de datos]
    CPU --> FB[Framebuffer]
    FB --> VGA[Controlador VGA]
    VGA --> MON[Monitor]
```

## Tecnologías

| Área | Herramientas |
|---|---|
| Lógica del juego | Ensamblador MIPS, MARS |
| Diseño digital | VHDL |
| Hardware | FPGA Spartan-6 (Mimas V2), monitor VGA |

## Estructura del repositorio

```text
fpga-dinosaur-game/
├── assembly/dinosaur_game.asm
├── docs/Project_Report.pdf
└── media/
```

## Puesta en marcha

1. Abrir `assembly/dinosaur_game.asm` en MARS.
2. Conectar la herramienta *Bitmap Display* con unidades de 32 × 32 píxeles, pantalla de 512 × 256 y dirección base `0x10010000 (static data)`.
3. Conectar *Keyboard and Display MMIO Simulator*.
4. Ensamblar y ejecutar. La tecla `a` inicia el juego y hace saltar al dinosaurio.

## Resultados

- Juego completo y funcional en simulación.
- En la FPGA se generó la representación del entorno del juego por salida VGA.

<p align="center">
  <img src="media/salida-vga.jpg" alt="Salida VGA generada por la FPGA" width="420">
</p>

## Documentación

- [Informe completo del proyecto (PDF)](docs/Project_Report.pdf)

## Autores

- Victor Gabriel Curiel Gonzalez
- Ximena Lujan Quenhan Riveros

Ingeniería Mecatrónica, Facultad de Ingeniería, Universidad Nacional de Asunción (FIUNA).

## Licencia

Distribuido bajo la licencia [MIT](LICENSE).
