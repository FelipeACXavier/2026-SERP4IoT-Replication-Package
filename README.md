# 2026-SERP4IoT-Replication-Package

Instructions and the necessary code to replicate the case study of the paper ["From Robotic to IoT Systems: Exploring the Reuse of a Robotic Orchestration DSL in the IoT Domain"](https://doi.org/10.1145/3786159.3788475)

The experiments were executed in laptop with:

- OS: Ubuntu 24.04
- Kernel: 6.8.0-100-generic
- Arch: x86_64
- Python: 3.12.3
- openjdk: 21.0.9 2025-10-21
- Dezyne: [2.19.2](https://dezyne.org/download.html)

# Installation steps

1. Clone this repository.
```bash
git clone https://github.com/FelipeACXavier/2026-SERP4IoT-Replication-Package.git
```
2. Change to the cloned directory and create a virtual environment
```bash
cd <your location>/simulator
python3 -m venv env
source env/bin/activate
```
3. Install the [paho mqtt package](https://pypi.org/project/paho-mqtt/)
```bash
pip install paho-mqtt==2.1.0
```
4. Clone the KODA repository
```bash
git clone https://github.com/FelipeACXavier/KODA.git
```

# Running steps

1. Enter the KODA directory
2. Run the KODA generator with one of the available test files:
```bash
java -jar <your location>/rascal-0.40.9.jar Main.rsc test/valid/home.kd generated/home
```
3. Copy the helper files to the generated folder:
```bash
cp -r helpers/dzn_files generated/home
cp -r helpers/generate generated/home
```
You should now see the following structure in `generated/home`:

```
generated/home
├── iot/
│   ├── include/
│   ├── src/
│   └── CMakeLists.txt
│
├── dzn_files/
│   ├── include/
│   └── src/
│
├── models/
│
└── generate
```
4. Build the generated files. This will compile the generated files into the `generated/home/final` folder.
```bash
cd generated/home && ./generate
```
5. In a new terminal run the MQTT broker. Currently, the MQTT clients expect the broker to run on port 1844:
```bash
mosquitto -p 1884 -v
```
6. Run the generated orchestrator.
```bash
./final/build/airquality
```
7. Finally, in a new terminal run the python simulator
```bash
cd <your location>/simulator
source env/bin/activate
python home_simulator.py
```
You should see the following screen, press `s` to start the orchestrator and feel free to try it out.
```
State:
  Lighting: Off
  Air quality: 70
  Ventilation: Off

General commands:
  s : Start the orchestrator
  a : Abort the orchestrator
  q : Quit
Presence commands:
  p : Indicate presence
  e : Indicate empty
Ventilation commands:
  h : Increase the air quality
  l : Lower the air quality
  f : Send ventilation failure
```