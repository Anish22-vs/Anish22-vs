# Anish Kuchipudi

**VLSI design and verification · Embedded systems · Applied AI**

I'm an Electronics and Communication Engineering undergraduate at SRM University-AP. I build and verify digital circuits, prototype embedded systems, and explore how agentic AI can support engineering decisions. I'm seeking internships in VLSI verification, embedded systems, or IoT.

[Portfolio](https://anish-kuchipudi-portfolio.vercel.app/) · [Résumé](https://github.com/Anish22-vs/resume) · [LinkedIn](https://www.linkedin.com/in/anish-kuchipudi-197359349/)

## Projects

### VLSI, embedded systems, and control

- **[CardioEdge — FPGA-Targeted ECG Signal Processing](https://github.com/Anish22-vs/CARDIOEDGE)**<br>
  Designed a synthesizable Verilog RTL pipeline for ECG filtering, adaptive R-peak detection, BPM calculation and rate alerts, with a Raspberry Pi Python reference and Vivado implementation for Artix-7. Achieved **98.68% F1** in Python validation across five MIT-BIH records (3.25 million samples) and **13/13 beat matches** in a 10-second integrated RTL simulation. Post-route analysis at **20 MHz** reported **+1.618 ns WNS**, **807 LUTs**, **247 registers** and **75 mW estimated on-chip power**. FPGA-targeted simulation and implementation; no physical FPGA deployment.<br>
  [Case study](https://anish-kuchipudi-portfolio.vercel.app/projects/cardioedge.html) · [Live ECG demo](https://anish-kuchipudi-portfolio.vercel.app/projects/cardioedge-demo.html) · [Vivado reports](https://github.com/Anish22-vs/CARDIOEDGE/tree/main/vivado_reports)

- **[BathSafe — Smart IoT Bathroom Safety System](https://github.com/Anish22-vs/BATHSAFE-)**<br>
  AWS Winter Hackathon team project. My contribution focused on embedded hardware: Arduino Uno firmware, four sensors (PIR, ultrasonic, sound and DHT11), local buzzer/LED alerts and a Raspberry Pi Python gateway. Integrated USB serial at 115,200 baud with a cloud-connected dashboard for 15-minute safety check-ins and simulated CO alert events.<br>
  [Case study](https://anish-kuchipudi-portfolio.vercel.app/projects/bathsafe.html) · [Live application](https://bathsafe-msdo.vercel.app/)

- **[Hardware TEA Encryption Core](https://github.com/Anish22-vs/verilog-tea-encryption)**<br>
  Verilog design that reuses one round datapath across 32 iterations. A self-checking testbench verified encryption and decryption.<br>
  [Case study](https://anish-kuchipudi-portfolio.vercel.app/projects/hardware-tea.html)

- **[Smart Motor Monitor](https://github.com/Anish22-vs/Smart-Motor-IoT)**<br>
  ESP32 prototype for motor fault alerts and remote control. The dashboard flagged a stall at 130 mA in a recorded test.<br>
  [Case study](https://anish-kuchipudi-portfolio.vercel.app/projects/smart-motor.html)

- **[Service Counter Arrival Alert](https://github.com/Anish22-vs/arduino-projects)**<br>
  Arduino Uno and PIR prototype that lights an LED, beeps once per confirmed motion event, and logs numbered alerts.<br>
  [Case study](https://anish-kuchipudi-portfolio.vercel.app/projects/arduino-motion-alert.html)

- **[DC Motor Speed Control with PID](https://github.com/Anish22-vs/PID-CONTROLLER-)**<br>
  MATLAB and Simulink study comparing DC motor speed tracking with and without a PID controller.<br>
  [Case study](https://anish-kuchipudi-portfolio.vercel.app/projects/pid-controller.html)

### Agentic AI and software

- **[ScarTrace](https://github.com/Scartrace/scartrace)**<br>
  Semiconductor inspection workflow using supplier history, sensor drift, and active policies. Matched 25 of 25 expected verdicts on synthetic shipments.<br>
  [Case study](https://anish-kuchipudi-portfolio.vercel.app/projects/scartrace.html) · [Live demo](https://scartrace.vercel.app/)

- **[Learnwise](https://github.com/Anish22-vs/PERSONALIZED-LEARNING-)**<br>
  Study planner that combines Google Classroom assignments and Drive PDFs with adaptive quizzes.<br>
  [Case study](https://anish-kuchipudi-portfolio.vercel.app/projects/learnwise.html) · [Live demo](https://learnwise-study-planner.vercel.app/)

- **[Socket Programming in Python](https://github.com/Anish22-vs/SOCKET-PROGRAMMING-)**<br>
  Local TCP and UDP demos with a thread-per-client TCP server. Includes source and console captures.<br>
  [Case study](https://anish-kuchipudi-portfolio.vercel.app/projects/socket-programming.html)

### Image processing research

- **[Multilevel Crop Image Thresholding](https://github.com/Anish22-vs/Multilevel-Thresholding-of-Crop-Images-Using-RMCE-and-CHIO)**<br>
  Python and MATLAB segmentation using R-MCE and CHIO, evaluated on crop and leaf images with PSNR, SSIM, and runtime.<br>
  [Case study](https://anish-kuchipudi-portfolio.vercel.app/projects/crop-thresholding.html)

## Technical skills

- **VLSI design and verification** · Verilog HDL, Verilog RTL, self-checking testbenches, Xilinx Vivado, Icarus Verilog, Cadence (basic)
- **Embedded systems** · Arduino Uno, ESP32, Raspberry Pi, sensor interfacing, I2C, Arduino IDE
- **Programming and engineering tools** · C, Embedded C++, Python, MATLAB, Simulink
- **Software and applied AI** · NumPy, scikit-image, Hindsight, FastAPI, Next.js

[Portfolio source](https://github.com/Anish22-vs/PORTFOLIO) · [All repositories on GitHub](https://github.com/Anish22-vs?tab=repositories)
