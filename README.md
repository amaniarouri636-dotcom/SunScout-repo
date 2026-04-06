# SunScout – Smart Solar Tracking IoT System

## Team Members
- Farah Benarbi  
- Amani Arouri  
- Mohamed EL Mehdi Aouni  
- Baraa Benarfi  
- Rym Jlidi  

**Class:** LCE2_IoT2  
**Supervisor:** M. Faouzi MOUSSA  

---

## Project Description
SunScout is an IoT system designed to automatically track the sun using dual-axis solar panels. It maximizes energy production, reduces energy loss, and provides real-time monitoring through a web dashboard. The system is low-cost, scalable, and suitable for sunny regions like Tunisia.  

---

## Tech Stack

**Hardware:**  
- ESP32 microcontroller  
- 4 LDR sensors (light detection)  
- 2 SG90 servo motors (panel movement)  
- 4 resistors (10kΩ)  

**Software / IDE:**  
- VS Code  
- Arduino IDE / ESP32 extension  

**Frontend:**  
- HTML, CSS, JavaScript (Web Dashboard)  

**Backend:**  
- ESP32 firmware controlling sensors and motors  
- Lightweight server for dashboard communication (optional)  

**Communication:**  
- WiFi (HTTP requests between ESP32 and dashboard)  

**Database (optional):**  
- Local JSON or lightweight DB for storing panel positions and readings  

---

## How to Run the Project

### Prerequisites
1. VS Code installed with Arduino extension  
2. ESP32 board installed in Arduino IDE  
3. ESP32 connected to your PC via USB  

### Install Required Libraries
- `ESP32Servo` → for servo motor control  
- `WiFi.h` → for WiFi connectivity  
- Any other Arduino libraries used in `SunScout.ino`  

### Steps
1. Open `SunScout.ino` in VS Code / Arduino IDE  
2. Configure your WiFi SSID and password in the code  
3. Upload the code to the ESP32  
4. Connect to the ESP32 IP in a browser to access the dashboard  
5. Monitor solar panel movements and real-time sensor readings  

---

## Folder Structure

---

## Architecture Overview
**Pattern:** Layered / N-Tier  

**Layers:**
- **Presentation (View):** Web dashboard interface for users  
- **Business Logic (Controller):** ESP32 reads sensors, calculates optimal panel position, moves motors, updates dashboard  
- **Data (Model):** Stores readings and panel positions  

**Flow:**
1. LDR sensors detect sunlight intensity  
2. ESP32 calculates the optimal panel orientation  
3. Servo motors adjust panels automatically  
4. Dashboard shows real-time solar tracking performance  

**Advantages:**
- Separation of concerns → easier to maintain and test  
- High modularity and scalability  
- Easy integration with future cloud services or APIs  

---

## Project Demo
- **Live Demo / Video (if available):** [Insert link here]  

---

## Contact
For questions or collaboration: reach out via GitHub or email the team members listed above.
