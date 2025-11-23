# EXP-6-a-.Simulation-of-Optical-Communication-System-i-Introduction-to-optiperformer

## AIM:

Download and install OptiPerformer software on your computer and run a sample file.

## EQUIPMENTS REQUIRED:

  Optisystem Software – OptiPerformer 22.0

## THEORY:

Optiwave introduces OptiPerformer, a free photonic design automation tool which harnesses the full power of OptiSystem and creates specific dynamic design scenarios which can be used by students.
In this exercise, you will download and install OptiPerformer on your PC/laptop. Your license of OptiPerformer will be capable of loading and running OptiSystem simulations prepared for this course.
Once you have installed OptiPerformer, you can copy the first file (named: ‘Introduction_OptiPerformer.osp’) to your PC and run the simulation. The first file is a basic fiber optic system consisting of a transmitter, a fiber and a receiver. The system is “instrumented” with an optical power meter at the input to receiver (or the output of the fiber) and a bit error rate (BER) analyzer.

## PROCEDURE:

~~~
1.	Download and install OptiPerformer from the optiwave.com web site.
2.	Copy the ‘Introduction_OptiPerformer.osp’ file to your PC
3.	Start OptiPerformer
4.	Use either the File menu or the Open File button to open the Fiber Optic System File.
5.	Study the layout, which includes some text and boxes to identify the three components of the fiber optic system. The “transmitter” section includes a binary source (PRBS or pseudo-random bit sequence generator), an electrical pulse generator, a laser diode and an external modulator. The receiver section includes a photodiode, a low-pass filter and a decision circuit, which includes a BER analyzer. We will cover these components in more detail later in the course.
6.	Run the simulation by pushing the start button. The progress of the simulation will be displayed
and the message “Calculation Finished!” will appear when the simulation runs to completion.
7.	Double click on the optical power meter and the BER analyzer and move the windows as necessary for clarity. Check the box next to “Show Eye Diagram” in the BER window. The optical power meter shows the power at the input to the photodiode in both watts and dBm. The BER window displays the “eye diagram” and several quantities including the “Max Q
Factor” and the “Min BER”.
8.	The simulation is set to run 5 “iterations”, with the fiber length varying from 50 to 150 km in 5 steps. The index is displayed in the upper right corner of the layout. To step through the iterations, use the forward and reverse buttons in the lower left of the window. Note the change in received power and BER display (eye diagram, Q factor and BER) with fiber length.
~~~
<img width="945" height="484" alt="image" src="https://github.com/user-attachments/assets/c9c49660-7444-461c-a44b-7a651854d049" />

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

<img width="719" height="248" alt="image" src="https://github.com/user-attachments/assets/5932a730-d38a-46b2-b5ed-b76a7635984c" />

![WhatsApp Image 2025-11-16 at 16 10 15_3925ca10](https://github.com/user-attachments/assets/0010540b-953b-4f71-a9eb-b58497691e2b)

---

## RESULT

Thus theSimulation of Optical Communication System of Introduction to optiperformer has been verified sucessfully
