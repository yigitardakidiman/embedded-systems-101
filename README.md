# Embedded Software and Hardware Fundamentals (Embedded 101)

**English** · [Türkçe](README.tr.md)

This repository is a modular embedded systems reference that covers topics step by step, starting from digital logic, basic electronics and electrical signals, and moving on to embedded C, microcontroller architecture, interrupts, timers, ADC, communication protocols, debugging, RTOS and motor/power design.

> ℹ️ The notes linked below are written in Turkish.

---

## 📌 Topics and Reference Notes

Each document covers the theory behind the topic, how it maps to the actual microcontroller and hardware registers, and practical engineering scenarios. Topics are numbered in the **recommended learning order**:

| # | Topic | Scope | Document |
|:---:|---|---|---|
| **1** | **Bits, Bytes and Number Systems** | Binary, decimal, hexadecimal, bit masking and shift operations | [01_bit_byte_sayi_sistemleri.md](notes/01_bit_byte_sayi_sistemleri.md) |
| **2** | **Logic Gates** | AND, OR, NOT, XOR gates, truth tables and hardware logic | [02_lojik_kapilar.md](notes/02_lojik_kapilar.md) |
| **3** | **Basic Electronics** | Ohm's law, voltage divider, LED resistor, pin current limits, common GND, pull-up selection, multimeter | [03_temel_elektronik.md](notes/03_temel_elektronik.md) |
| **4** | **Electrical Signals** | HIGH/LOW, rising/falling edge, square wave, PWM and STEP signals | [04_elektriksel_sinyaller.md](notes/04_elektriksel_sinyaller.md) |
| **5** | **Programming Basics (Embedded C)** | Data types, conditionals, loops, functions and arrays | [05_programlama_temelleri.md](notes/05_programlama_temelleri.md) |
| **6** | **Building Algorithms** | Problem analysis, state transitions, flowcharts and pseudocode | [06_algoritma_kurma.md](notes/06_algoritma_kurma.md) |
| **7** | **Development Environments and Operating Systems** | IDE, VS Code, cross-compiler, Linux and Ubuntu | [07_gelistirme_ortamlari.md](notes/07_gelistirme_ortamlari.md) |
| **8** | **Microcontroller Architecture** | MCU, CPU, RAM, Flash, GPIO, register layout and firmware concepts | [08_mikrodenetleyici_mimarisi.md](notes/08_mikrodenetleyici_mimarisi.md) |
| **9** | **Pointers and Structs** | Memory addresses, pointer arithmetic, pass by reference and structs | [09_pointer_ve_struct.md](notes/09_pointer_ve_struct.md) |
| **10** | **Interrupts** | Polling vs. interrupts, ISR design, `volatile`, critical sections and debounce | [10_interrupt_kesme.md](notes/10_interrupt_kesme.md) |
| **11** | **Timers and Timing** | Hardware timers (PSC/ARR), `millis` and its overflow, PWM and non-blocking code | [11_timer_ve_zamanlama.md](notes/11_timer_ve_zamanlama.md) |
| **12** | **ADC and Analog Reading** | Resolution, reference voltage, Nyquist, source impedance, filtering, ESP32 ADC pitfalls | [12_adc_analog_okuma.md](notes/12_adc_analog_okuma.md) |
| **13** | **Communication Protocols (UART, I2C, SPI)** | Serial communication architectures, packet anatomy, I2C address conflicts and bus design | [13_haberlesme_protokolleri.md](notes/13_haberlesme_protokolleri.md) |
| **14** | **Debugging and Reading Datasheets** | SWD/JTAG, breakpoints, pin multiplexing, datasheet and reference manual analysis | [14_debug_ve_datasheet.md](notes/14_debug_ve_datasheet.md) |
| **15** | **RTOS Basics (FreeRTOS)** | Tasks, scheduler, priorities, queues, mutexes/semaphores, priority inversion, ESP32 specifics | [15_rtos_temelleri.md](notes/15_rtos_temelleri.md) |
| **16** | **DC Motors, H-Bridges and Power Design** | Motor behavior, H-bridge, PWM speed control, motor drivers, power budget, regulators, brown-out | [16_motor_hkopru_guc.md](notes/16_motor_hkopru_guc.md) |

> ℹ️ **Renumbering (2026-12-13):** Topics were renumbered to follow the learning order. Old → new: 3 → 4, 4 → 5, 5 → 6, 6 → 7, 7 → 8, 8 → 13, 12 → 14. Topics 3, 12, 15 and 16 are new. Topic numbers in the older exam records under `.sinavlar/` follow the **old** numbering.

---

## 🔧 Hands-on Companion: [embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab)

This repository explains the **theory**, and [embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab) has you **apply** the same topics on real boards. Suggested study loop:

> 🤖 Why write the code yourself when AI exists? → [Writing Embedded Code Yourself in the Age of AI](https://github.com/yigitardakidiman/embedded-systems-lab/blob/main/00_docs/yapay_zeka_devrinde_gomulu_kod.md)

```text
  Read / review the 101 note  ──►  Build the lab project  ──►  Write what you learned back into the 101 note
          ▲                                                            │
          └────────────────────────────────────────────────────────────┘
```

The table below maps the projects for the first board, **ESP-WROOM-32** (P1–P12), to the 101 topics. The other boards follow the same P1–P8 order. Project details: **[132 Project Guide](https://github.com/yigitardakidiman/embedded-systems-lab/blob/main/00_docs/proje_semasi_ve_132_proje_rehberi.md)**.

| Lab Project (ESP32) | 101 Topics Applied | Missing Theory |
| :--- | :--- | :--- |
| **P1** `01_gpio_blink_and_button` | [04](notes/04_elektriksel_sinyaller.md) pull-up, active-low · [07](notes/07_gelistirme_ortamlari.md) toolchain · [08](notes/08_mikrodenetleyici_mimarisi.md) GPIO modes · [09](notes/09_pointer_ve_struct.md) `gpio_config_t` · [03](notes/03_temel_elektronik.md) LED resistor, pin current | — |
| **P2** `02_gpio_interrupt_debounce` | [10](notes/10_interrupt_kesme.md) ISR, `volatile`, critical section · [04](notes/04_elektriksel_sinyaller.md) edge selection · [06](notes/06_algoritma_kurma.md) mode state machine · [10.5](notes/10_interrupt_kesme.md) debounce | — |
| **P3** `03_gptimer_ledc_breathe` | [11](notes/11_timer_ve_zamanlama.md) timer, PWM, non-blocking code · [04](notes/04_elektriksel_sinyaller.md) duty · [08](notes/08_mikrodenetleyici_mimarisi.md) alternate function | — |
| **P4** `04_uart_console_adc_meter` | [13](notes/13_haberlesme_protokolleri.md) UART · [05](notes/05_programlama_temelleri.md) arrays/buffers · [12](notes/12_adc_analog_okuma.md) ADC, calibration | — |
| **P5** `05_i2c_scan_bmp280_oled` | [13](notes/13_haberlesme_protokolleri.md) I2C address, ACK, pull-up · [09](notes/09_pointer_ve_struct.md) struct · [14](notes/14_debug_ve_datasheet.md) datasheet · [13.7](notes/13_haberlesme_protokolleri.md) address conflicts | — |
| **P6** `06_spi_max7219_dot_matrix` | [13](notes/13_haberlesme_protokolleri.md) SPI · [01](notes/01_bit_byte_sayi_sistemleri.md) bit masking · [14](notes/14_debug_ve_datasheet.md) register table | — |
| **P7** `07_ledc_servo_angle_control` | [04](notes/04_elektriksel_sinyaller.md) pulse width · [11](notes/11_timer_ve_zamanlama.md) PWM calculation · [03](notes/03_temel_elektronik.md) separate supply, common GND | — |
| **P8** `08_hcsr04_distance_matrix_bar` | [04](notes/04_elektriksel_sinyaller.md) pulses · [10](notes/10_interrupt_kesme.md) edge interrupt · [11](notes/11_timer_ve_zamanlama.md) duration measurement · [03](notes/03_temel_elektronik.md) voltage divider | — |
| **P9** `09_freertos_queue_sensor_hub` | [10](notes/10_interrupt_kesme.md) critical section, race condition · [09](notes/09_pointer_ve_struct.md) message struct · [15](notes/15_rtos_temelleri.md) tasks, queues, mutexes | — |
| **P10** `10_rover_motor_drive_basics` | [02](notes/02_lojik_kapilar.md) H-bridge direction logic · [11](notes/11_timer_ve_zamanlama.md) PWM · [03](notes/03_temel_elektronik.md) battery measurement · [16](notes/16_motor_hkopru_guc.md) H-bridge, PWM, power · [12](notes/12_adc_analog_okuma.md) battery measurement | — |
| **P11** `11_wifi_rover_teleop_dashboard` | [06](notes/06_algoritma_kurma.md) failsafe flow · [05](notes/05_programlama_temelleri.md) · [12.7](notes/12_adc_analog_okuma.md) Wi-Fi + ADC1 · [16](notes/16_motor_hkopru_guc.md) failsafe braking | — |
| **P12** `12_autonomous_obstacle_avoider` | [06](notes/06_algoritma_kurma.md) state machine · [10](notes/10_interrupt_kesme.md) · [11](notes/11_timer_ve_zamanlama.md) · [15](notes/15_rtos_temelleri.md) task priorities · [16](notes/16_motor_hkopru_guc.md) tank steering | — |

> ✅ Theory notes for everything the lab projects need are in place. New needs are added to this table as the lab progresses.

## 🗺️ Topic Roadmap

```mermaid
flowchart LR
    subgraph S1["Stage 1: Digital & Electrical"]
        direction TB
        K1["1. Bits, Bytes and Number Systems"] --> K2["2. Logic Gates"]
        K2 --> K3["3. Basic Electronics"]
        K3 --> K4["4. Electrical Signals"]
    end

    subgraph S2["Stage 2: Embedded C & MCU"]
        direction TB
        K5["5. Programming Basics (C)"] --> K6["6. Building Algorithms"]
        K6 --> K7["7. Dev Environments & OS"]
        K7 --> K8["8. Microcontroller Architecture"]
        K8 --> K9["9. Pointers and Structs"]
    end

    subgraph S3["Stage 3: Peripherals"]
        direction TB
        K10["10. Interrupts & volatile"] --> K11["11. Timers and PWM"]
        K11 --> K12["12. ADC"]
        K12 --> K13["13. Communication (UART/I2C/SPI)"]
    end

    subgraph S4["Stage 4: Systems & Practice"]
        direction TB
        K14["14. Debugging & Datasheets"] --> K15["15. RTOS Basics"]
        K15 --> K16["16. Motors, H-Bridges & Power"]
    end

    S1 --> S2 --> S3 --> S4
```

> 💡 This order lines up with the [embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab) project order: P1 GPIO (3–8) → P2 Interrupts (10) → P3 Timers (11) → P4 UART + ADC (12–13) → P5–P6 I2C/SPI (13) → P9 RTOS (15) → P10 Rover (16).

---

## 🗂️ Directory Structure

```text
embedded101/
├── README.md                             # Topic index and roadmap (English)
├── README.tr.md                          # Topic index and roadmap (Turkish)
└── notes/                                # Modular reference notes, one per topic
    ├── 01_bit_byte_sayi_sistemleri.md
    ├── 02_lojik_kapilar.md
    ├── 03_temel_elektronik.md
    ├── 04_elektriksel_sinyaller.md
    ├── 05_programlama_temelleri.md
    ├── 06_algoritma_kurma.md
    ├── 07_gelistirme_ortamlari.md
    ├── 08_mikrodenetleyici_mimarisi.md
    ├── 09_pointer_ve_struct.md
    ├── 10_interrupt_kesme.md
    ├── 11_timer_ve_zamanlama.md
    ├── 12_adc_analog_okuma.md
    ├── 13_haberlesme_protokolleri.md
    ├── 14_debug_ve_datasheet.md
    ├── 15_rtos_temelleri.md
    └── 16_motor_hkopru_guc.md
```
