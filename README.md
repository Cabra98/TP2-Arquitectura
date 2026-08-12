# 🛰️ UART con Máquinas de Estado Finitas — Trabajo Práctico 2

**Arquitectura de Computadoras — 2025**

## 👥 Autores

- Borgatello, Ignacio
- Dallari Larrosa, Gian Franco

## 📘 Descripción General

Este proyecto implementa un **UART** (Universal Asynchronous Receiver and Transmitter) en FPGA, desarrollado en Verilog utilizando **Máquinas de Estado Finitas (FSM)**, siguiendo un enfoque incremental: se comenzó con la generación del Baud Rate, se continuó con el receptor y el transmisor UART (ambos basados en FSM), y luego se desarrolló una FIFO como interfaz de almacenamiento, hasta integrar todo en un módulo top que interpreta y define los operandos de una ALU.

El sistema debía incluir:

1. **Generador de Baud Rate**, que controla la velocidad de transmisión de datos.
2. **Receptor UART (Rx)**, que sigue una secuencia de estados para recibir datos en serie, sincronizándose con los bits de inicio, datos y parada.
3. **Transmisor UART (Tx)**, que envía datos en serie con el formato adecuado.
4. **Interfaz con una ALU**, para procesar los datos recibidos.

### Módulos principales

| # | Módulo | Archivo | Función |
|---|--------|---------|---------|
| 1 | Generador de Baud Rate | `mod_m_counter` | Controla la frecuencia de transmisión/recepción de datos |
| 2 | Receptor UART | `uart_rx` | Detecta el bit de inicio, recibe los bits de datos y el bit de parada, ensamblando el byte recibido |
| 3 | Transmisor UART | `uart_tx` | Envía los bits en serie respetando la secuencia y tiempos del protocolo UART |
| 4 | FIFO | `fifo` | Buffer de datos para el almacenamiento temporal de los bytes recibidos o a transmitir |
| 5 | Antirrebotes | `debounce` | Estabiliza las señales provenientes de pulsadores físicos |
| 6 | ALU | `alu` | Procesa los datos recibidos mediante operaciones aritméticas y lógicas |
| 7 | Top Module | `top` | Integra todos los componentes anteriores en un sistema funcional |

---

## ⚙️ Módulo Baud Rate

El módulo `mod_m_counter` genera una señal de tick (`max_tick`) a partir de la frecuencia del reloj del sistema, dividiendo la frecuencia para ajustar el baud rate deseado. Es esencial para sincronizar la comunicación UART.

Ejemplo: con un reloj de 100 MHz y una velocidad de 19200 baudios, el divisor resulta:

```
100 MHz / (19200 * 16) = 325 ticks
```

<details>
<summary>Testbench <code>baud_rate_tb.v</code></summary>

```verilog
module baud_rate_tb;

parameter N = 8;
parameter M = 163;

reg clk;
reg reset;
wire max_tick;
wire [N-1:0] q;

mod_m_counter #(.N(N), .M(M)) dut (
    .clk(clk),
    .reset(reset),
    .max_tick(max_tick),
    .q(q)
);

always #10 clk = ~clk;

initial begin
    clk = 0;
    reset = 1;
    #20 reset = 0;
    #200;
    $stop;
end

initial begin
    $monitor("Time=%0t | q=%d | max_tick=%b", $time, q, max_tick);
end

endmodule
```

</details>

---

## 📥 Módulo UART Rx

Recibe bytes en formato UART, sincronizando los bits de inicio, datos y parada mediante una FSM. Detecta el bit de inicio, realiza el muestreo de los bits de datos y ensambla los datos recibidos en un registro. Se genera un pulso `rx_done_tick` al completar la recepción de un byte.

Se validó tanto por simulación (testbench que imita una transmisión UART real con los tiempos adecuados) como en la placa física: al enviar el carácter `'a'` (ASCII `0x61` / `8'b01100001`) desde una terminal serie, el módulo detecta correctamente el bit de inicio, lee los bits de datos y reconoce el bit de parada.

<details>
<summary>Testbench <code>uart_rx_tb.v</code></summary>

```verilog
`timescale 1ns / 1ps

module uart_rx_tb;

parameter DBIT = 8;
parameter SB_TICK = 16;
parameter M = 163;

reg clk, reset;
reg rx;
reg rd_uart;
wire s_tick;
wire rx_done_tick;
wire [7:0] dout;

integer i;
reg [7:0] data;

mod_m_counter #(.N(8), .M(M)) baud_gen (
    .clk(clk),
    .reset(reset),
    .max_tick(s_tick),
    .q()
);

uart_rx #(.DBIT(DBIT), .SB_TICK(SB_TICK)) dut (
    .clk(clk),
    .reset(reset),
    .rx(rx),
    .s_tick(s_tick),
    .rx_done_tick(rx_done_tick),
    .dout(dout)
);

always #10 clk = ~clk;

initial begin
    clk = 0; reset = 1; rd_uart = 0; rx = 1;
    #20 reset = 0;

    #500; data = 8'b10010101; rx = 0;
    #51041; for (i = 0; i < 8; i = i + 1) begin rx = data[i]; #51041; end
    rx = 1; #51041;

    #50000; data = 8'b10111101; rx = 0;
    #51041; for (i = 0; i < 8; i = i + 1) begin rx = data[i]; #51041; end
    rx = 1; #51041;

    #500; rd_uart = 1; #500; rd_uart = 0;
    #500; $finish;
end

initial begin
    $monitor("t=%0t | rx=%b | dout=%b | rx_done_tick=%b",
              $time, rx, dout, rx_done_tick);
end

endmodule
```

</details>

---

## 🧮 FIFO

Para gestionar la comunicación y evitar pérdida de datos, se implementó una FIFO (*First In, First Out*). Esta memoria intermedia permite almacenar temporalmente los datos recibidos por el UART Rx (o a transmitir por el UART Tx) antes de ser procesados por otros módulos del sistema. Se utilizó una estructura de memoria con punteros de lectura y escritura, asegurando un acceso ordenado a los datos, y las señales `full`/`empty` para evitar overflow/underflow.

---

## 🔘 Módulo Antirrebotes (Debounce)

Técnica utilizada para estabilizar la señal de un interruptor mecánico eliminando los rebotes eléctricos que ocurren al presionarlo o soltarlo. Cuando un interruptor cambia de estado, sus contactos metálicos no realizan la transición de manera instantánea, sino que vibran durante unos milisegundos, generando señales erráticas que un sistema digital podría interpretar como múltiples pulsos en lugar de uno solo.

Para evitarlo, el módulo espera un número determinado de ciclos de reloj antes de validar el cambio de estado del pulsador. Una vez confirmado, mantiene el valor estable durante un ciclo de reloj y luego lo restablece a 0, asegurando una detección precisa y evitando falsas activaciones.

**Prueba práctica:** al intentar transmitir el símbolo `X = 01011000` mediante un pulsador, sin el mecanismo de antirrebote los rebotes generaban fluctuaciones en la señal `tx`, resultando en una transmisión errónea y datos corruptos en la PC. Con el debounce implementado, la señal se estabiliza y el símbolo se recibe correctamente.

---

## 🧠 ALU

La ALU utilizada es la misma implementada en el [Trabajo Práctico 1](#), reutilizando su diseño parametrizable. Se ajustaron los códigos de operación para simplificar la decodificación en esta etapa:

| Operación | Código (8 bits) |
|-----------|------------------|
| ADD       | `00100000`       |
| SUB       | `00100010`       |
| AND       | `00100100`       |
| OR        | `00100101`       |
| XOR       | `00100110`       |
| SRA       | `00000011`       |
| SRL       | `00000010`       |
| NOR       | `00100111`       |

**Prueba práctica:** transmitiendo los caracteres `'e'` (`01100100`), `'d'` (`01100101`) y `' '` (espacio, `00100000`) y aplicando la operación `ADD` entre los operandos, el resultado esperado es `11001001`. Los LEDs más significativos muestran el dato recibido por UART, mientras que los menos significativos muestran el resultado de la operación, permitiendo verificar visualmente el funcionamiento del sistema.

### Corrección sobre el TP1

En la versión anterior, los operandos `operandoA` y `operandoB` se trataban como valores *unsigned*, lo que generaba resultados incorrectos en operaciones aritméticas con resultados negativos. Se corrigió aplicando `$signed()` a los operandos para que se interpreten en complemento a dos:

```verilog
input wire signed [tamanioEntrada-1:0] operandoA,
input wire signed [tamanioEntrada-1:0] operandoB,
```

---

## 📤 Módulo UART Tx

El transmisor UART envía los datos de manera secuencial siguiendo el protocolo (bit de inicio, datos y parada), también implementado mediante una FSM que asegura una correcta temporización. Genera un pulso `tx_done_tick` al finalizar la transmisión de un byte.

<details>
<summary>Testbench <code>uart_tx_tb.v</code></summary>

```verilog
`timescale 1ns / 1ps

module uart_tx_tb;

parameter DBIT = 8;
parameter SB_TICK = 16;
parameter M = 163;

reg clk, reset;
reg wr_uart;
reg [7:0] w_data;
wire s_tick;
wire tx_done_tick;
wire tx;

mod_m_counter #(.N(8), .M(M)) baud_gen (
    .clk(clk),
    .reset(reset),
    .max_tick(s_tick),
    .q()
);

uart_tx #(.DBIT(DBIT), .SB_TICK(SB_TICK)) dut (
    .clk(clk),
    .reset(reset),
    .tx_start(wr_uart),
    .s_tick(s_tick),
    .din(w_data),
    .tx_done_tick(tx_done_tick),
    .tx(tx)
);

always #10 clk = ~clk;

initial begin
    clk = 0; reset = 1; wr_uart = 0; w_data = 8'h00;
    #20 reset = 0;

    #20 w_data = 8'b01001011; wr_uart = 1; #20; wr_uart = 0; #555400;
    #20 w_data = 8'b10110110; wr_uart = 1; #20; wr_uart = 0; #555400;

    $stop;
end

initial begin
    $monitor("t=%0t | w_data=%b | tx=%b | tx_done_tick=%b",
              $time, w_data, tx, tx_done_tick);
end

endmodule
```

</details>

---

## 💡 Simulación

Los testbenches permiten verificar el comportamiento de cada módulo por separado. En Vivado/ModelSim se pueden observar:

- La secuencia de bits transmitidos y recibidos.
- Los pulsos `rx_done_tick` y `tx_done_tick` que indican la finalización de la recepción o transmisión.
- La señal `max_tick` del generador de baud rate.

---

## 🧩 Integración en el Módulo Top

El módulo `top.v` combina todos los componentes anteriores (generador de baud rate, UART Rx/Tx, FIFOs, debounce y ALU) en un diseño completo y estructurado. Los datos enviados desde la PC se registran en los operandos de la ALU (identificados mediante opcodes reservados), cuya operación genera un resultado que se visualiza en los LEDs de la placa y que, opcionalmente, puede retransmitirse a la PC.

```verilog
module top
#( // Configuración por defecto:
   // 19200 baud, 8 data bits, 1 stop bit, FIFO de 2^2 palabras
    parameter DBIT     = 8,
              SB_TICK   = 16,
              DVSR      = 325,  // divisor de baud rate = 100MHz/(16*baudios)
              DVSR_BIT  = 10,   // # bits de DVSR
              FIFO_W    = 4     // # bits de dirección de la FIFO
)
(
    input  wire clk, reset,
    input  wire rd_uart, rx,
    input  wire wr_uart,
    output wire [7:0] r_data,
    output wire [7:0] alu_output,
    output wire tx_full, tx,
    output wire rx_empty
);
    // Opcodes reservados para cargar los operandos y la operación de la ALU
    localparam ALU_DATA_A_OP    = 8'd253; // 11111101
    localparam ALU_DATA_B_OP    = 8'd254; // 11111110
    localparam ALU_OPERATOR_OP  = 8'd255; // 11111111
    // ... instancias de debounce, baud_gen, uart_rx, fifo_rx,
    //     lógica de asignación de operandos, alu, fifo_tx y uart_tx
endmodule
```

**Flujo de datos:** PC → UART Rx → FIFO Rx → decodificación de opcode → operandos/operación de la ALU → resultado en LEDs → (opcional) FIFO Tx → UART Tx → PC.

---

## 📚 Referencias

- Chu, P. P. (2008). *FPGA Prototyping by VHDL Examples: Xilinx Spartan-3 Version*. Wiley, New York.
- Documentación oficial de Xilinx Vivado Design Suite.

