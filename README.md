# Práctica: Temporizador 555 en Modo Monoestable y Astable

**Estudiante:** Guadalupe Jetzemani Granillo Hernandez  
**Materia:** Sistemas Digitales  

## Descripción
Diseño y simulación en Tinkercad de un circuito temporizador utilizando el circuito integrado C.I. NE555, analizando el comportamiento de los estados monoestable y astable para la generación de pulsos y oscilaciones.

## Simulaciones Interactivas en Tinkercad
Puedes probar los circuitos y activar la simulación en vivo desde los siguientes enlaces oficiales:

* 🔗 **[Clic aquí para ver el Circuito Monoestable en Tinkercad](https://www.tinkercad.com/things/kksBMTqQzFX-circuito-555-en-modo-monoestable-?sharecode=PEWKhvdPZbSxzkPH_5Ooj07WA4Cij4ICe_VFrkDi9g8)**
* 🔗 **[Clic aquí para ver el Circuito Astable en Tinkercad](https://www.tinkercad.com/things/5hwmYTQrJkZ-circuito-555-en-modo-astable?sharecode=xrcu6dvTh0-Rwod1_TvdPzL8FtjCtC8b57xaB_1u2Oo)**

---

## Diagrama de Conexión
![Circuito Temporizador 555](<image_f731a5.png>)

## Comportamiento del Circuito

### 1. Modo Monoestable (Estado de reposo / Luz apagada)
En esta configuración, el circuito funciona como un disparador de un solo pulso (temporizador puro). El sistema se mantiene apagado en estado de reposo. Al presionar el botón pulsador, la salida (Pin 3) cambia a un estado alto encendiendo el LED, y se mantiene así durante un tiempo determinado antes de regresar a cero automáticamente. 

La fórmula matemática esencial para calcular la duración de este pulso de luz es:
* **Fórmula:** T = 1.1 * R * C

### 2. Modo Astable (Oscilador)
En el modo astable, el circuito no tiene ningún estado estable por sí mismo. Esto provoca que la salida conmute continuamente entre encendido (1) y apagado (0) de forma automática, generando una onda cuadrada constante. 

Este comportamiento es el principio fundamental utilizado en los sistemas digitales para generar la señal de **Reloj (Clock)**, la cual se encarga de sincronizar componentes más avanzados como los Flip-Flops.

La frecuencia con la que parpadea el circuito se calcula mediante:
* **Fórmula:** f = 1.44 / ((Ra + 2Rb) * C)
