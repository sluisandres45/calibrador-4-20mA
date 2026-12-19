# Calibrador Portátil de Bajo Costo para Lazos de Corriente Industriales 4–20 mA

## Datos Académicos
- **Universidad:** Universidad Nacional de Piura
- **Facultad:** Facultad de Ciencias
- **Escuela:** Ingeniería Electrónica y Telecomunicaciones
- **Curso:** Instrumentación Industrial
- **Docente:** Mg. Ing. Yonatan Carmen Aguirre
- **Integrantes:**
  - Chuye Salazar Luis Andres `1332022094@alumnos.unp.edu.pe`
  - Jimenez Castillo Yacson Joel
  - Rumiche Peña Christian Eduardo

## Descripción del Proyecto
Calibrador portátil de hardware libre y bajo costo para **medir y simular** lazos de corriente industriales de **4–20 mA**, bajo la norma IEC 60381-1, con rango diagnóstico extendido de **0–24 mA** según NAMUR NE43, orientado a automatización agroindustrial y verificación de entradas analógicas de PLC.

- **Validación frente a patrón UNI-T UT89XD con 15 lecturas:** error relativo medio **0.30%**, error medio respecto al span **0.27%**, recta $y = 1.0076x - 0.0503$ y $R^2 = 0.99998$.
- **Costo total de materiales:** **S/ 71.30**, aproximadamente USD 20.00, frente a equipos comerciales como el Fluke 705.

## Prototipo Final
<img src="prototipo_final.jpeg" alt="Foto del prototipo final" width="360">

## Arquitectura y Hardware
- **Alimentación dual:** 2 baterías de 9 V en serie de 18 V nominales + 2 reguladores LM2596 para un riel analógico de **12.0 V** y un riel digital de **5.0 V**.
- **Etapa AFE / Lazo:** LM358N con $U_{1:A}$ como seguidor unitario hacia `A0` y $U_{1:B}$ como fuente de corriente controlada con filtro RC de $10\text{ k}\Omega$ y $100\ \mu\text{F}$, y resistencia sensora de $200\ \Omega$.
- **Control y HMI:** Arduino Nano ATmega328P, display TM1637 con `CLK` en `D2` y `DIO` en `D4`, potenciómetro de $10\text{ k}\Omega$ en `A1` y pulsador selector en `D7` con antirrebote de 150 ms.

## Archivos del Repositorio
| Archivo | Descripción | Licencia |
| :--- | :--- | :--- |
| `calibrador_v1.ino` | Firmware C++ con promedio móvil de 20 muestras, escalado ADC y TM1637 | MIT |
| `simulacion_calibrador.pdsprj` | Esquemático y simulación en Proteus Design Suite | CC BY 4.0 |
| `README.md` / informe `TRFINAL.pdf` | Documentación, PCB y validación metrológica | CC BY 4.0 |

## Resumen de Materiales BOM
| Componente | Cant. | Costo total en S/ |
| :--- | :---: | :---: |
| Arduino Nano V3.0 ATmega328P y CH340 | 1 | 28.00 |
| Módulos DC-DC LM2596 | 2 | 10.00 |
| Baterías alcalinas 9 V + broches | 2 | 10.00 |
| Display TM1637 | 1 | 8.00 |
| Placa de baquelita perforada | 1 | 5.00 |
| LM358N DIP-8 | 1 | 2.50 |
| Potenciómetro 10 kΩ, borneras, R/C, cables y pulsador | Varios | 7.80 |
| **Total** | | **71.30** |

## Uso Rápido y Seguridad
1. Ajusta `LM1` a **12.0 V** y `LM2` a **5.0 V** antes de conectar el Arduino Nano y verifica que no supere 5.2 V.
2. Usa el pulsador `S1` para alternar entre **Modo Medición** en serie con el lazo y **Modo Simulación** hacia el canal analógico del PLC.
3. No conectes la salida activa en paralelo directo a 24 V sin carga en serie y respeta la caída máxima segura en `A0` menor a 5.0 V.

## Resultados de Calibración
| Nominal | Media Patrón | Desv. Estándar | Error Relativo | Error de Span |
| :--- | :---: | :---: | :---: | :---: |
| 4.00 mA | 3.993 mA | 0.049 mA | 0.17% | 0.04% |
| 8.00 mA | 8.027 mA | 0.101 mA | 0.33% | 0.17% |
| 12.00 mA | 12.003 mA | 0.047 mA | 0.03% | 0.02% |
| 16.00 mA | 16.043 mA | 0.021 mA | 0.27% | 0.27% |
| 20.00 mA | 20.137 mA | 0.095 mA | 0.68% | 0.85% |
| **Promedio** | **12.041 mA** | **0.063 mA** | **0.30%** | **0.27%** |

![4 mA](4%20mA.jpg)
![8 mA](8%20mA.jpg)
![12 mA](12%20mA.jpg)
![16 mA](16%20mA.jpg)
![20 mA](20%20mA.jpg)

## Video y Licencias
- **Video:** [Ver video](https://drive.google.com/drive/folders/1i16vZK-J-zXt21COWbjtwdxBKazAZUi5?usp=sharing)
- **Documentación y esquemáticos:** CC BY 4.0 | **Firmware:** MIT
