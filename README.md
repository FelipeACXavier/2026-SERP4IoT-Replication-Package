# 2026-SERP4IoT-Replication-Package

Instructions and the necessary code to replicate the case study of the paper ["From Robotic to IoT Systems: Exploring the Reuse of a Robotic Orchestration DSL in the IoT Domain"](https://doi.org/10.1145/3786159.3788475)

The experiments were executed in laptop with:

- OS: Ubuntu 24.04
- Kernel: 6.8.0-100-generic
- Arch: x86_64

# Installation steps

1. Clone this repository.
2. Install the paho mqtt package.
3. Make sure you have the necessary java version installed.

# Running steps

1. Run the KODA generator with one of the available test files:
2. Copy the helper files to the generated folder:
3. Build the generated files
4. In a new terminal run the MQTT broker
5. In a new terminal run the python simulator
6. Finally, run the generated orchestrator.