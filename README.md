Field: Embedded Systems, Signal Processing, Edge Computing
Keywords: TinyML, STM32, mmWave Radar, FMCW, Human-Machine Interface (HMI)
1. Abstract
This study presents a contactless gesture recognition system developed using a low-cost 24GHz FMCW radar module and an ARM Cortex-M4 microcontroller. Unlike traditional vision-based systems, this solution is privacy-preserving and immune to varying lighting conditions. By leveraging Edge AI (TinyML) techniques, radar signals are classified directly on the edge device, providing a low-latency and robust HMI solution.
2. Introduction
The demand for touchless control mechanisms in modern automotive and smart home environments is rapidly increasing. Especially in healthcare—where hygiene is critical—and the automotive sector—where driving safety is paramount—radar-based systems offer significant advantages. They consume less processing power compared to cameras and perform reliably in challenging weather or lighting conditions (e.g., total darkness or direct sunlight).
3. System Architecture and Methodology
The system is divided into three functional layers:
3.1. Hardware Layer
Sensor: HLK-LD2410C 24GHz Radar (FMCW). It detects micro-motions by analyzing Doppler shifts and energy variations.
Processing Unit: STM32 Nucleo-F411RE. Optimized for running real-time neural networks in a resource-constrained environment.
3.2. Data Acquisition & Signal Processing
Radar data is captured via UART (115200 baud rate) using an interrupt-based architecture. Raw data frames are parsed using C-structs to extract features such as motion energy and range gate values. This creates a time-series dataset suitable for machine learning.
3.3. TinyML Pipeline
The artificial intelligence model is built upon the TensorFlow Lite for Microcontrollers framework:
Feature Extraction: Spectral analysis and digital filtering are applied to the raw signal.
Neural Network: A lightweight Neural Network (NN) or CNN architecture is trained to classify gestures such as "Swipe Left" and "Swipe Right."
4. Implementation (Firmware Development)
The embedded software is developed in C/C++ within the STM32CubeIDE environment. To meet real-time requirements, the Hardware Abstraction Layer (HAL) and Direct Memory Access (DMA) techniques are utilized to minimize CPU overhead during data reception.
5. Expected Results and Discussion
The prototype is expected to achieve an accuracy of over 90% in gesture classification. The high resolution of the 24GHz radar allows the TinyML model to distinguish between subtle hand movements, providing a seamless user experience.
6. Conclusion
This project demonstrates that Edge-AI technology can effectively process complex sensor data on limited hardware resources. Future work will focus on integrating radar data with Bluetooth Low Energy (BLE) for mobile connectivity and expanding the gesture library to include more complex patterns.

