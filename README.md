# Simulador Web Interactivo de Microprocesador MIPS32 (Modalidad B)

Proyecto final de la asignatura **Arquitectura de Computadoras** desarrollado por el **Equipo 67**. Implementa un entorno web educativo y un simulador funcional en el navegador de la ruta de datos (*datapath*) de un procesador MIPS32, acompañado de un ensamblador modular de dos pasadas y una suite de pruebas automatizadas.

## Enlaces del Proyecto

* **Reporte Técnico y Simulador Web Publicado (GitHub Pages):** [https://equipo-67.github.io/Pagina-web/](https://equipo-67.github.io/Pagina-web/)
* **Repositorio de Código Fuente:** [https://github.com/Equipo-67/Pagina-web](https://github.com/Equipo-67/Pagina-web)

## Integrantes del Equipo

* **Vega Martínez Alexander** — Integración web, interfaz visual, ruta de datos SVG y despliegue.
* **Oscar** — Ensamblador modular (`SRC/assembler.js`), codificación de instrucciones y memoria big-endian.
* **Sandro** — Programa en ensamblador (`SRC/programa.asm`), pruebas automatizadas (`VERIF/test_simulador.js`) y validación de trazas.

## Estructura del Repositorio

```text
Pagina-web/
├── index.html              # Inicio, objetivos y resumen general de la arquitectura MIPS
├── arquitectura.html       # Diagrama y descripción de etapas y componentes del datapath
├── instrucciones.html      # Catálogo interactivo del conjunto de instrucciones (ISA)
├── TipoR.html              # Formato, tabla y flujo animado de instrucciones Tipo R
├── TipoI.html              # Formato, tabla y flujo animado de instrucciones Tipo I
├── TipoJ.html              # Formato, tabla y flujo animado de instrucciones Tipo J
├── simulador_mips.html     # Simulador web completo (Modalidad B)
├── pruebas.html            # Trazas R/I/J, resultados de las 3 entradas, cronograma y uso de IA
├── equipo.html             # Integrantes, roles, referencias bibliográficas y conclusiones
├── estilos.css             # Hoja de estilos unificada del sitio
├── README.md               # Documentación técnica y guía de reproducción
├── SRC/
│   ├── assembler.js        # Ensamblador MIPS32 de dos pasadas con soporte .data/.word
│   └── programa.asm        # Algoritmo de ordenamiento por selección de 8 palabras
└── VERIF/
    └── test_simulador.js   # Suite de 27 pruebas unitarias y de integración en Node.js