# EXP-6-a-.Simulation-of-Optical-Communication-System-i-Introduction-to-optiperformer
## Objective
Download and install OptiPerformer software on your computer and run a sample file.

---

## Overview

Optiwave introduces **OptiPerformer**, a free photonic design automation tool that harnesses the full power of OptiSystem and creates specific dynamic design scenarios for student use.

In this exercise, you will:
- Download and install OptiPerformer on your PC/laptop.
- Use your license to load and run OptiSystem simulations prepared for this course.

The first simulation file (`Introduction_OptiPerformer.osp`) models a basic fiber optic system consisting of:
- A transmitter
- A fiber
- A receiver

The system includes:
- An optical power meter at the receiver input (fiber output)
- A Bit Error Rate (BER) analyzer

---

## Instructions

1. Download and install OptiPerformer from [optiwave.com](https://optiwave.com).  
2. Copy the `Introduction_OptiPerformer.osp` file to your PC.  
3. Launch OptiPerformer.  
4. Use the **File** menu or **Open File** button to open the fiber optic system file.  
5. Study the layout:
   - **Transmitter** section includes:
     - Binary source (PRBS generator)
     - Electrical pulse generator
     - Laser diode
     - External modulator  
   - **Receiver** section includes:
     - Photodiode
     - Low-pass filter
     - Decision circuit with BER analyzer  
6. Run the simulation using the **Start** button.  
   - Progress will be displayed.
   - Message “Calculation Finished!” appears upon completion.  
7. Double-click the **optical power meter** and **BER analyzer** windows.  
   - Check “Show Eye Diagram” in the BER window.  
   - Optical power meter shows power in watts and dBm.  
   - BER window displays:
     - Eye diagram
     - Max Q Factor
     - Min BER  
8. The simulation runs 5 iterations with fiber length varying from 50 to 150 km.  
   - Use forward/reverse buttons to step through iterations.  
   - Observe changes in received power, BER, Q factor, and eye diagram.

---

## Report

1. Cover sheet (as per attached example).  
2. Tabulation of received power, Q factor, and BER for 5 fiber lengths.  
3. Plot of received power, Q factor, and BER vs. fiber length.  
4. Description of eye diagram changes with increasing fiber length.

---

## Tabulation

![WhatsApp Image 2025-11-16 at 16 09 26_a95c5df0](https://github.com/user-attachments/assets/6cfd053c-c533-4a32-b071-60967e0601c9)

**Transmission Analysis Across Fiber Lengths**

| S.No | Fiber Length (km) | Optical Power (Watts) | Optical Power (dBm) | Max Q Factor | Min BER | Eye Height | Decision Instant (Max Q / Min BER) |
|------|-------------------|-----------------------|---------------------|--------------|---------|------------|------------------------------------|
|   1  |    50    |      46.8*10^-6             |        13.289              |  104            | 0        |     9.7*10^-5        |          0.5468                           |
|   2  |     75  |   15.6*10^-6               |   18.08                      |    55          |   0      |    2.9*10^-6         |         0.5468                            |
|   3  |     100    |  4.9*10^-6                  |  23.08                    |   45.25           |  0       |  9.42*10^-6           |          0.5468                           |
|   4  |    125   |   1.53*10^-6               |   28.14                      |   29.3           |  2.7*10^-243       |   2.86*10^-5           |        0.4531                             |
|  5   |    150    |   484.4*10^-6               |   33.14                    |    22.66          |  4.36*10^-115       |  8.738*10^-7           |        0.4218                             |

---

## Graphs

![WhatsApp Image 2025-11-16 at 16 10 15_3925ca10](https://github.com/user-attachments/assets/0010540b-953b-4f71-a9eb-b58497691e2b)

---

## RESULT

Thus theSimulation of Optical Communication System of Introduction to optiperformer has been verified sucessfully
