# Hi, I'm Arsheen Khadeeja 👋

**M.Tech in Data Science** (GITAM University, Hyderabad) | **B.Tech in Electrical & Electronics Engineering**  
Building **Edge AI**, **Deep Learning**, **Embedded / IoT Systems**, and **Data Analytics** solutions.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-arsheen--khadeeja-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arsheen-khadeeja)
[![ResearchGate](https://img.shields.io/badge/ResearchGate-Arsheen--Khadeeja-00CCBB?style=flat&logo=researchgate&logoColor=white)](https://www.researchgate.net/profile/Arsheen-Khadeeja)
[![Email](https://img.shields.io/badge/Email-arsheenkhadeeja.work%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:arsheenkhadeeja.work@gmail.com)

---

## Featured Projects

### 1. [Adaptive Early-Exit INT8 CNN for Real-Time Industrial Fault Detection](https://github.com/arsheencodes/adaptive-int8-dnn-edge-fault-detection)
*M.Tech Project, GITAM University*
- Designed a 3-stage CNN with two confidence-based early exits for 10-class bearing fault classification (CWRU dataset): **99.13% test accuracy**, with **69.42%** of inputs exiting early to save compute.
- Applied **INT8 quantization** via TensorFlow Lite, shrinking model size by **68.17%** (`402.06 KB` → `127.98 KB`).
- Deployed and benchmarked on **Raspberry Pi 4**: **1.208 ms** mean latency (~39% lower than Float32 at `1.993 ms` and ~24% lower than full INT8 at `1.586 ms`).
- **Stack:** Python, TensorFlow/Keras, TensorFlow Lite, Raspberry Pi 4

### 2. [Power Quality Disturbance Detection and Classification Using Deep Learning](https://github.com/arsheencodes/PQD-Detection-DeepLearning)
*Research Paper*
- Built an end-to-end Python signal-processing pipeline generating **1,500 synthetic signals** across 5 disturbance classes with Gaussian noise (`~10 dB SNR`), transformed into **STFT spectrograms** for CNN classification.
- Achieved **95%–98% accuracy**, outperforming published Decision Tree, SVM, and ELM benchmarks (~88%–93%).
- Demonstrated live microphone-based inference at **< 50 ms latency** on a CPU-only laptop.
- **Stack:** Python, TensorFlow, scikit-learn, STFT, Signal Processing

### 3. [IoT-Based Reptile Risk Management System for Farmers](https://github.com/arsheencodes/iot-reptile-risk-management)
*Published Research — [IJSRED, Vol. 8, Issue 2 (Mar–Apr 2025)](https://www.researchgate.net/profile/Arsheen-Khadeeja)*
- Engineered an off-grid multi-sensor detection system (**PIR, camera, thermal, acoustic**) on **Raspberry Pi 4** running a **TensorFlow Lite** snake-detection model with buzzer/LED alerts and mobile notifications via **ESP8266 Wi-Fi**.
- Developed **C++ firmware** for an **Arduino Nano** body-temperature module (`MLX90614` infrared sensor) flagging unsafe readings to the Pi over **GPIO**.
- Integrated solar panel charging with battery backup for field operation.
- **Stack:** Python, C++, OpenCV, TensorFlow Lite, Raspberry Pi 4, Arduino Nano, ESP8266

### 4. [Sales and Profit Analysis of Superstore Data Using Power BI](https://github.com/arsheencodes/superstore-sales-profit-powerbi)
*Case Study, GITAM University*
- Analyzed a 21-column retail orders dataset (`2.30M` Total Sales, `286.40K` Total Profit, `12.47%` Profit Margin) using **Power Query** and **Excel**.
- Built an interactive **Power BI** dashboard with KPI cards, slicers, regional maps, yearly line trends, column charts, treemaps, and donut charts.
- Surfaced key findings: Technology leads sales (`0.84M`) & profit (`0.15M`); East & West regions outperform South; Chairs and Tables show high sales but low profit due to heavy discounting; Consumer leads segment revenue.
- **Stack:** Power BI, Power Query, DAX, Microsoft Excel

---

## Technical Skills

- **Languages:** Python, Embedded C, C, C++ (Arduino)
- **ML, Deep Learning & Edge AI:** TensorFlow, Keras, TensorFlow Lite, INT8 Quantization, Early-Exit Networks, CNN, scikit-learn, OpenCV, STFT Feature Extraction
- **Embedded & IoT:** Raspberry Pi 4, Arduino Nano, ESP8266, GPIO, Multi-Sensor Interfacing (PIR, MLX90614 Thermal, Acoustic, Camera), Wi-Fi Telemetry, Solar/Battery Systems
- **Data & BI:** Power BI (DAX, Power Query, Dashboards, KPIs), Microsoft Excel, Data Preprocessing & Augmentation, Performance Benchmarking

---

## Publication
- **"Reptile Risk Management for Farmers,"** *International Journal of Scientific Research and Engineering Development (IJSRED)*, Vol. 8, Issue 2, Mar–Apr 2025.
