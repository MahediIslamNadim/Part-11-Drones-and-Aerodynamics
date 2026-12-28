# Lesson 14: Autonomous Drone Delivery, Tethered UAVs ও Precision Charging Docks — মানুষের স্পর্শ ছাড়াই ২৪/৭ ড্রোন চার্জ ও জরুরি ডেলিভারির বিজ্ঞান

> **Part 11: Drones & Aerodynamics (Expanded Long-Form Edition)**
> **Level:** Zero Level থেকে Advanced Autonomous UAV Logistics & Power Engineering
> **Prerequisites:** [Lesson 13 — Drone Acoustics, Wind Shear, Icing ও Counter-UAS সেফটি](../13-counter-uas-drone-acoustics-weather-and-safety-engineering/lesson-13-drone-acoustics-weather-aerodynamics-and-counter-uas-safety.md)
> **Audio Script:** [lesson-14-audio-script.txt](lesson-14-audio-script.txt)

---

## ১. হুক ও প্রচলিত ভুল ধারণা (Hook & Common Myths)

ভাবো তো, বর্ষার সময় হাওর বা চরাঞ্চলে হঠাৎ বন্যার পানি উঠে গেছে—রাস্তাঘাট ডুবে গেছে, নৌকা যেতে লাগবে ৩ ঘণ্টা, আর একটি শিশুর জন্য জরুরি স্যালাইন বা অ্যান্টিভেনম দরকার মাত্র ১৫ মিনিটের মধ্যে! অথবা ধরো, একটি বড় বন্যাকবলিত এলাকায় টানা ২৪ ঘণ্টা আকাশ থেকে লাইভ নজরদারি ও জরুরি মোবাইল নেটওয়ার্ক রিলে (Relay) চালু রাখা দরকার। সাধারণ একটি মাল্টিরোটর ড্রোন তো মাত্র ২০ থেকে ৩০ মিনিট উড়েই ব্যাটারি শেষ হয়ে মাটিতে নেমে আসে! তাহলে কীভাবে কোনো মানুষ কাছে না থেকেও একটি ড্রোন নিজেই আকাশ থেকে উড়ে গিয়ে ওষুধ পৌঁছে দেবে, আবার ফিরে এসে নিজের বাক্সের ওপর নিখুঁতভাবে নেমে নিজে নিজেই চার্জ হবে? আর কীভাবে আরেকটি ড্রোন একটানা ২৪ ঘণ্টা আকাশে ভেসে থাকবে?

এখানেই আসে **Autonomous Drone Delivery**, **Precision Landing & Charging Docks (Drone-in-a-Box)** এবং **Tethered UAVs**-এর অসাধারণ ইঞ্জিনিয়ারিং!

### প্রচলিত ৩টি ভুল ধারণা (Common Myths):
1. **ভুল ধারণা ১:** *"GPS দিয়েই ড্রোন একদম সেন্টিমিটার মাপে চার্জিং প্যাডে নামতে পারে।"*
   - **সত্য:** সাধারণ GPS-এর নির্ভুলতা ২ থেকে ৫ মিটার! চার্জিং প্যাডের প্রস্থ যদি মাত্র ৬০ সেন্টিমিটার হয়, তবে শুধু GPS-এর ভরসায় নামলে ড্রোন প্যাডের বদলে পাশের কাদায় বা ড্রেনে গিয়ে পড়বে। তাই শেষ ৫ মিটারে **AprilTag (Computer Vision)** বা **IR Beacon (Infrared)** ব্যবহার করে **Precision Landing** করতে হয়।
2. **ভুল ধারণা ২:** *"ডেলিভারি ড্রোনকে পার্সেল দিতে হলে অবশ্যই মানুষের উঠোনে ল্যান্ড করতে হবে।"*
   - **সত্য:** ঘনবসতি বা উঠোনে নামা খুবই ঝুঁকিপূর্ণ (প্রপেলারের আঘাত, বাচ্চা বা পোষা প্রাণী কাছে চলে আসা)। আধুনিক ডেলিভারি ড্রোনগুলো ২০-৩০ মিটার ওপরে ভেসে থেকেই **Winch (মোটরচালিত সুতা)** দিয়ে পার্সেল নামিয়ে দেয়, অথবা ফিক্সড-উইং ড্রোন হলে **Parachute Drop** করে।
3. **ভুল ধারণা ৩:** *"Tethered Drone-এ নিচ থেকে ১২ ভোল্ট ব্যাটারির তার টেনে দিলেই ড্রোন সারাদিন উড়বে।"*
   - **সত্য:** ১২ ভোল্টে ৫০ অ্যাম্পিয়ার কারেন্ট পাঠাতে গেলে বিশাল মোটা তামার তার লাগবে, যার ওজন ড্রোন নিজেই তুলতে পারবে না! তাই বাস্তবে নিচ থেকে **High-Voltage DC (৩০০–৪০০ ভোল্ট)** পাঠানো হয় পাতলা তার দিয়ে, আর ড্রোনের ওপরে থাকা হালকা **DC-DC Buck Converter** সেটিকে ২৪ ভোল্ট বা ৪৮ ভোল্টে নামিয়ে আনে।

---

## ২. একদম সহজ গল্প ও মেন্টর রিড-অ্যালাউড (ELI5 Story & Mentor Script)

মনে করো, আমাদের গ্রামের ডাকঘরে দুটি বিশেষ পাখি আছে—একটির নাম **ঈগল-ডেলিভারি**, আরেকটির নাম **ঘুড়ি-পাহারাদার**।

**ঈগল-ডেলিভারি** থাকে একটা জাদুর বাসায় (যাকে ইঞ্জিনিয়াররা বলে **Drone-in-a-Box** বা **Autonomous Charging Dock**)। যখনই কোনো চরে ওষুধ দরকার হয়, বাসার ছাদ নিজেই খুলে যায়। ঈগল-ডেলিভারি উড়ে যায়, আকাশ থেকে একটা ছোট্ট দড়ি (**Winch**) নামিয়ে নিরাপদে ওষুধের বাক্সটা উঠোনে রেখে আসে—নিজে মাটিতে নামেও না! তারপর ফিরে এসে বাসার ওপরের কালো-সাদা লুডুর ছক্কার মতো চিহ্ন (**AprilTag**) দেখে ঠিক মাঝখানে পা রাখে। পা রাখার সাথে সাথেই বাসার মেঝে থেকে বিদ্যুৎ ওর ব্যাটারিতে ঢুকতে শুরু করে, আর ছাদটা বন্ধ হয়ে ওকে রোদ-বৃষ্টি থেকে বাঁচিয়ে রাখে।

অন্যদিকে **ঘুড়ি-পাহারাদার** হলো একটি **Tethered Drone**। আমরা যেমন নাটাইয়ের সুতা বেঁধে ঘুড়ি ওড়াই, ঠিক তেমনি ওর সাথে নিচ থেকে একটা অতি পাতলা ও শক্তিশালী কেবল যুক্ত থাকে। ওই কেবলের ভেতর দিয়েই নিচের জেনারেটর বা সোলার ব্যাটারি থেকে নিরবচ্ছিন্ন বিদ্যুৎ এবং ফাইবার অপটিক ইন্টারনেট ওপরে চলে যায়। ফলে ব্যাটারি ফুরানোর কোনো ভয় নেই—ও একটানা ২৪ ঘণ্টা আকাশে দাঁড়িয়ে বন্যার পানি মাপতে বা হারানো মানুষকে খুঁজতে পারে!

> **মেন্টর রিড-অ্যালাউড:** *"প্রিয় শিক্ষার্থী, আজ আমরা ড্রোনের সবচেয়ে বড় সীমাবদ্ধতা—অর্থাৎ ২০ মিনিটের ব্যাটারি লাইফ—কীভাবে ইঞ্জিনিয়ারিং বুদ্ধি দিয়ে জয় করা যায়, তা শিখব। যখন তুমি GPS, Computer Vision, High-Voltage Power Electronics আর ESP কন্ট্রোলারকে এক সুতোয় গাঁথবে, তখন ড্রোন আর খেলনা থাকবে না—সেটা হয়ে উঠবে মানুষের জীবন বাঁচানোর ২৪/৭ স্বয়ংক্রিয় অবকাঠামো।"*

---

## ৩. ফার্স্ট প্রিন্সিপলস ব্রেকডাউন ও আর্কিটেকচার (First Principles Breakdown)

পুরো স্বয়ংক্রিয় ড্রোন লজিস্টিকস এবং ২৪/৭ পাওয়ার সিস্টেমকে আমরা ৪টি মৌলিক স্তম্ভে ভাগ করতে পারি:

1. **Precision Landing (সেন্টিমিটার-নিখুঁত অবতরণ):** GPS দিয়ে ড্রোন ডকের ৫–১০ মিটার ওপরে আসে (Coarse Approach)। এরপর নিচের ক্যামেরা দিয়ে **AprilTag** (Fiducial Marker) অথবা **IR-Lock Beacon** দেখে প্রতি সেকেন্ডে ৩০–৬০ বার $(e_x, e_y)$ পজিশন এরর হিসাব করে **Visual Servoing PID** দিয়ে ঠিক ডকের কেন্দ্রবিন্দুতে নামে।
2. **Autonomous Charging Dock (Drone-in-a-Box):**
   - **Mechanical Weather Shield:** বৃষ্টি, ধুলো ও রোদ থেকে বাঁচাতে মোটরচালিত ছাদ।
   - **Self-Centering Mechanism:** ড্রোন নামার পর ২টি স্লাইডিং বার ওকে ঠেলে ঠিক মাঝখানে নিয়ে আসে যাতে চার্জিং কন্টাক্ট পিন ঠিকমতো লাগে।
   - **Charging Interface:** (ক) **Direct Contact Pads** (দক্ষতা ~৯৫%, সহজ ও কম খরচ, তবে মরিচা বা ধুলো জমতে পারে) বনাম (খ) **Inductive Wireless Charging** (দক্ষতা ~৭৫-৮৫%, পুরোপুরি ওয়াটারপ্রুফ, কন্টাক্ট স্পার্ক নেই)।
   - **ESP Dock Controller:** ডকের ভেতরের তাপমাত্রা, আর্দ্রতা, ব্যাটারি ভোল্টেজ, ছাদের লিমিট সুইচ এবং চার্জার রিলে কন্ট্রোল করে এবং MQTT/MAVLink-এ স্ট্যাটাস পাঠায়।
3. **Tethered UAV Power Physics:**
   - পাওয়ারের সূত্র $P = V \times I$ এবং তারে অপচয় হওয়া তাপশক্তি $P_{\text{loss}} = I^2 R$।
   - একই ৫০০ ওয়াট পাওয়ার যদি ২৫ ভোল্টে পাঠানো হয়, কারেন্ট $I = 20\text{ A}$। কিন্তু ৪০০ ভোল্টে পাঠালে কারেন্ট মাত্র $I = 1.25\text{ A}$! যেহেতু অপচয় $I^2$-এর সমানুপাতিক, ভোল্টেজ ১৬ গুণ বাড়ালে তারে পাওয়ার লস কমে যায় $16^2 = 256$ গুণ! এর ফলে খুব পাতলা **Kevlar-reinforced AWG 22–24** তার ব্যবহার করা সম্ভব হয়।
4. **Safe Cargo Delivery Mechanisms:**
   - **Landing Drop:** শুধু ফাঁকা ও নিরাপদ ডক বা প্যাডে।
   - **Tethered Winch Drop:** ড্রোন ২০ মিটার ওপরে হোভার করে, মোটরচালিত উইঞ্চ পার্সেল নিচে নামায়, মাটিতে স্পর্শ করলে **Tension Sensor** টান কমে যাওয়া টের পেয়ে হুক খুলে দেয় এবং সুতা গুটিয়ে নেয়।
   - **Parachute Drop (Fixed-Wing):** ড্রোন না থেমেই বাতাসের গতি হিসাব করে (**Wind Drift Compensation**) প্যারাসুটে ওষুধ ফেলে দিয়ে ফিরে যায়।

```mermaid
flowchart TD
    A["Mission Trigger (Emergency / Schedule)"] --> B["ESP Dock Controller: Check Weather & Open Roof"]
    B --> C["Drone Takeoff & GPS Waypoint Cruise"]
    C --> D{"Mission Type?"}
    D -->|"Cargo Delivery"| E["Hover 20m: Winch Release + Tension Check"]
    D -->|"24/7 Surveillance"| F["Tethered Flight: 400V DC Up / Fiber Data Down"]
    E --> G["Return to Home (GPS Coarse Approach)"]
    G --> H["Precision Landing (AprilTag Vision + PID Servoing)"]
    H --> I["Landing on Dock + Centering Arms Lock"]
    I --> J["BMS Handshake & Contact/Inductive Charging"]
    J --> K["Close Roof + Telemetry Sync to Cloud"]
```

---

## ৪. গভীর গণিত, বিজ্ঞান ও ইঞ্জিনিয়ারিং স্তর (Deep Math, Physics & Code)

### ৪.১ Tethered Drone কেবল পাওয়ার লস ও ওজন গণনা
ধরো, একটি ড্রোন হোভার করতে $P_{\text{drone}} = 600\text{ W}$ পাওয়ার নেয় এবং ৫০ মিটার উচ্চতায় উড়বে। যেহেতু কারেন্ট যাবে এবং ফিরবে (২টি তার), মোট তারের দৈর্ঘ্য $L = 2 \times 50 = 100\text{ m}$।

তামার তারের রোধ:
$$R = \rho \frac{L}{A}$$
যেখানে $\rho = 1.68 \times 10^{-8}\ \Omega\cdot\text{m}$। যদি আমরা পাতলা AWG 22 তার ($A \approx 0.326\text{ mm}^2$) নিই, তবে ১০০ মিটার তারের রোধ $R \approx 5.15\ \Omega$।

- **ভোল্টেজ $V = 24\text{ V}$ হলে:** $I = \frac{600}{24} = 25\text{ A} \implies V_{\text{drop}} = I R = 25 \times 5.15 = 128.75\text{ V}$! (অসম্ভব—ভোল্টেজই শূন্য হয়ে যাবে!)
- **ভোল্টেজ $V = 400\text{ V}$ হলে:** $I = \frac{600}{400} = 1.5\text{ A} \implies V_{\text{drop}} = 1.5 \times 5.15 = 7.725\text{ V}$ এবং পাওয়ার লস:
$$P_{\text{loss}} = I^2 R = (1.5)^2 \times 5.15 \approx 11.59\text{ W}$$
অর্থাৎ মাত্র **১.৯%** পাওয়ার লস, আর ৫০ মিটার ২-কোর পাতলা তারের ওজন মাত্র ~৪০০–৫০০ গ্রাম!

### ৪.২ Precision Landing Visual Servoing (Pinhole Camera Model)
ড্রোনের নিচে লাগানো ক্যামেরা যখন উচ্চতা $z$ থেকে AprilTag-এর কেন্দ্রকে পিক্সেল অফসেট $(\Delta u, \Delta v)$-এ দেখে (যেখানে ক্যামেরার ফোকাল লেন্থ $f_x, f_y$ পিক্সেলে), তখন বাস্তব মিটার দূরত্ব:
$$e_x = z \cdot \frac{\Delta u}{f_x}, \quad e_y = z \cdot \frac{\Delta v}{f_y}$$
এরপর ভেলোসিটি কন্ট্রোলার ড্রোনকে টার্গেটের ঠিক ওপরে আনে:
$$v_x = K_p e_x + K_d \frac{de_x}{dt}, \quad v_y = K_p e_y + K_d \frac{de_y}{dt}$$

### ৪.৩ Python সিমুলেশন: Tethered Voltage Optimizer এবং Precision Landing Controller

```python
import math

def tether_power_analysis(power_w, altitude_m, voltage_v, wire_resistance_ohm_per_m=0.052):
    """
    AWG 22 copper wire resistance ~0.052 ohm/m.
    Total loop length = 2 * altitude_m (positive + negative conductors).
    """
    total_r = 2.0 * altitude_m * wire_resistance_ohm_per_m
    current_a = power_w / voltage_v
    v_drop = current_a * total_r
    p_loss = (current_a ** 2) * total_r
    efficiency = ((power_w - p_loss) / power_w) * 100.0 if v_drop < voltage_v else 0.0
    return {
        "voltage_v": voltage_v,
        "current_a": round(current_a, 2),
        "v_drop_v": round(v_drop, 2),
        "p_loss_w": round(p_loss, 2),
        "efficiency_pct": round(max(0.0, efficiency), 2)
    }

for v in [24, 48, 120, 400]:
    res = tether_power_analysis(power_w=600, altitude_m=50, voltage_v=v)
    print(res)
```

### ৪.৪ ESP Dock Controller সিউডো-কোড (C++ / Arduino-style)

```cpp
// Autonomous Drone Charging Dock Controller (ESP)
const int PIN_RAIN_SENSOR = 4;
const int PIN_ROOF_RELAY  = 5;
const int PIN_CHARGE_MOSFET = 12;
const int PIN_DOCK_SWITCH = 14; // Mechanical switch detects drone landed

bool isWeatherSafe() {
    return digitalRead(PIN_RAIN_SENSOR) == HIGH; // HIGH = dry
}

void loopDockStateMachine() {
    bool droneLanded = (digitalRead(PIN_DOCK_SWITCH) == LOW);
    if (droneLanded) {
        digitalWrite(PIN_ROOF_RELAY, LOW);      // Close weather roof
        delay(500);
        // Safe pre-charge check before engaging high-current charging
        digitalWrite(PIN_CHARGE_MOSFET, HIGH);  // Enable charging pads
    } else if (isWeatherSafe()) {
        digitalWrite(PIN_CHARGE_MOSFET, LOW);   // Always cut power when empty!
        digitalWrite(PIN_ROOF_RELAY, HIGH);     // Ready for landing
    }
}
```

### ৪.৫ তুলনামূলক বিশ্লেষণ (Comparison Table)

| সিস্টেম ধরন | উড্ডয়ন সময় (Endurance) | কার্যকর রেঞ্জ | মূল শক্তি/সুবিধা | প্রধান সীমাবদ্ধতা |
| :--- | :--- | :--- | :--- | :--- |
| **Standard Battery Drone** | ২০–৪০ মিনিট | ২–১০ কিমি | সম্পূর্ণ মুক্ত গতিবিধি, হালকা | ঘনঘন মানুষ দিয়ে ব্যাটারি বদলাতে হয় |
| **Drone-in-a-Box (Charging Dock)** | ২০–৪০ মিনিট/ট্রিপ (২৪/৭ সাইকেল) | ৫–১৫ কিমি | সম্পূর্ণ স্বয়ংক্রিয়, মানুষের স্পর্শ ছাড়াই রিচার্জ | চার্জিংয়ের সময় (৩০–৪৫ মিনিট) আকাশে থাকতে পারে না |
| **Battery-Swap Dock** | ২৪/৭ (২ মিনিটে রি-টেকঅফ) | ৫–১৫ কিমি | ডাউনটাইম প্রায় শূন্য | জটিল রোবোটিক আর্ম ও উচ্চ রক্ষণাবেক্ষণ খরচ |
| **Tethered UAV** | ২৪ ঘণ্টা+ (নিরবচ্ছিন্ন) | ৫০–১৫০ মিটার (কেবল দৈর্ঘ্য) | অফুরন্ত পাওয়ার + জ্যাম-প্রুফ ফাইবার ডেটা | অনুভূমিকভাবে দূরে যেতে পারে না |

### ৪.৬ Edge Cases & Failure Modes (ব্যর্থতার ঝুঁকি ও সমাধান)
1. **বাতাসে ড্রোনের উইঞ্চ সুতা আটকে যাওয়া (Winch Entanglement):** পার্সেল গাছ বা তারে আটকে গেলে ড্রোন টেনে নিচে নামাতে পারে। **সমাধান:** সফটওয়্যারে **Auto-Cut / Weak-Link Fuse**—নির্দিষ্ট টানের (যেমন ৩ কেজি) বেশি হলেই সুতা কেটে বা রিলিজ করে ড্রোন নিজেকে বাঁচাবে।
2. **বৃষ্টিতে চার্জিং প্যাডে শর্ট-সার্কিট:** খোলা প্যাডে পানি জমে শর্ট হতে পারে। **সমাধান:** ড্রোন বসার আগে চার্জিং প্যাড সবসময় **0V (De-energized)** থাকে; শুধু ড্রোনের BMS-এর সাথে ডিজিটাল হ্যান্ডশেক (CAN/UART বা রোধ চেক) সফল হলেই MOSFET পাওয়ার অন করে।
3. **Tethered Drone-এ কেবল ছিঁড়ে যাওয়া বা জেনারেটর বন্ধ হওয়া:** হঠাৎ পাওয়ার গেলে ড্রোন পাথরের মতো পড়ে যাবে। **সমাধান:** ড্রোনের ভেতর বাধ্যতামূলক ছোট **Backup LiPo Battery** (৫–৮ মিনিট উড়ার মতো) রাখা হয়, যা ডায়োড OR-ing সার্কিটের মাধ্যমে ০ মিলিসেকেন্ডে টেকওভার করে নিরাপদে ল্যান্ড করায়।

---

## ৫. গেম থিওরি ও বাস্তব দুনিয়ার লেন্স (Game Theory & World Lens)

| বাস্তব সমস্যা | গেম থিওরি ধারণা | বাস্তব কৌশল ও সমাধান |
| :--- | :--- | :--- |
| **Last-Mile Delivery খরচ** | **Economies of Scale & Fixed vs Marginal Cost** | একটি ভ্যান বা মোটরসাইকেলে ১ কেজি ওষুধ পাঠাতে চালক ও জ্বালানির মার্জিনাল খরচ বেশি; কিন্তু ডক-ভিত্তিক স্বয়ংক্রিয় ড্রোনে প্রাথমিক খরচ বেশি হলেও প্রতি ট্রিপের মার্জিনাল খরচ নেমে আসে কয়েক টাকায়। |
| **আকাশসীমা ও গোপনীয়তা (Privacy)** | **Tragedy of the Commons & Trust Equilibrium** | যদি ডেলিভারি ড্রোন মানুষের বাড়ির ছাদ দিয়ে নিচু হয়ে ক্যামেরা চালু রেখে ওড়ে, তবে মানুষ ড্রোন নিষিদ্ধ করার দাবি তুলবে। সমাধান: উচ্চতায় ওড়া, ক্যামেরা শুধু ল্যান্ডিংয়ের সময় নিচে তাক করা, এবং নিঃশব্দ প্রপেলার ব্যবহার। |
| **রোগী ও হাসপাতালের জরুরি সরবরাহ** | **Asymmetric Payoff (Life vs Cost)** | হাওরে সাপে কাটা রোগী বা প্রসূতির রক্ত/ওষুধ পৌঁছাতে ১০ মিনিট দেরি হলে অপূরণীয় ক্ষতি, অথচ ড্রোন সিস্টেমের খরচ তার তুলনায় নগণ্য। এখানে **Expected Value** বিশাল। |

---

## ৬. নৈতিকতা ও ধার্মিকতার নোঙর (Ethical & Moral Anchor)

ইসলাম ও সর্বজনীন মানবিক নৈতিকতায় মানুষের জীবন রক্ষা করা সর্বোচ্চ মর্যাদার কাজ (*"যে ব্যক্তি একজন মানুষের জীবন রক্ষা করল, সে যেন সমগ্র মানবজাতির জীবন রক্ষা করল"* — সূরা আল-মায়েদা, ৫:৩২)। আবার মানুষের ঘরের গোপনীয়তা (*পর্দা ও প্রাইভেসি*) রক্ষা করাও আমানত।
- **নৈতিক ইঞ্জিনিয়ারিং নীতি:** ডেলিভারি বা ২৪/৭ টেদার্ড ড্রোন ডিজাইন করার সময় মানুষের গোপনীয়তা রক্ষায় **Privacy-by-Design** (যেমন অপ্রয়োজনীয় ভিডিও রেকর্ড না করা, শুধু AprilTag ডিটেক্ট করে ফ্রেম ডিলিট করে দেওয়া) এবং **Fail-Safe Hardware** (ব্যাকআপ ব্যাটারি ও 0V চার্জিং প্যাড) নিশ্চিত করা একজন প্রকৃত প্রকৌশলীর ইমানি ও পেশাগত দায়িত্ব।

---

## ৭. আল্ট্রা-ক্রিয়েটিভিটি ও ক্রস-ডোমেইন সিন্থেসিস (Cross-Domain Synthesis)

- **Biology (মৌমাছির চাক) + Robotics:** মৌমাছিরা যেমন নির্দিষ্ট চাকে ফিরে মধু জমা দিয়ে আবার বের হয়, **Drone-in-a-Box** হলো আধুনিক রোবোটিক মৌচাক।
- **Power Grid (High-Voltage Transmission) + Drones:** বাংলাদেশের জাতীয় গ্রিডে যেমন ২,৩০,০০০ ভোল্টে বিদ্যুৎ এনে বাড়ির কাছে ২২০ ভোল্ট করা হয় ($I^2 R$ লস কমাতে), ঠিক একই পদার্থবিজ্ঞান কাজ করে **Tethered Drone**-এর ৪০০ ভোল্ট কেবলে!
- **বাংলাদেশের হাওর ও চরাঞ্চলের জন্য উদ্ভাবন:** বর্ষায় হাওরে সোলার-চালিত **ESP Charging Dock** + **Tethered Emergency Wi-Fi/LoRa Relay Drone** স্থাপন করলে বন্যায় মোবাইল টাওয়ার ডুবে গেলেও পুরো উপজেলার জরুরি যোগাযোগ ও ওষুধ ডেলিভারি সচল রাখা সম্ভব।

---

## ৮. শূন্য থেকে তৈরি করার চ্যালেঞ্জ (Build-from-Scratch Challenge)

### ৳০ হোম এক্সপেরিমেন্ট (Zero-Cost Experiment: "ফোন ক্যামেরা ও কাগজের AprilTag Precision Landing সিমুলেটর")
তোমার কাছে ড্রোন না থাকলেও একদম **০ টাকায়** প্রিসিশন ল্যান্ডিংয়ের মূল বিজ্ঞান হাতে-কলমে পরীক্ষা করতে পারো:
1. একটি সাদা কাগজে কালো মার্কার বা কলম দিয়ে ১০×১০ সেমি একটি বড় **বোল্ড ক্রস (+) বা কালো বর্গক্ষেত্র** আঁকো—এটাই তোমার **Landing Pad**।
2. কাগজটি মেঝেতে রাখো। তোমার স্মার্টফোনের ক্যামেরা ওপেন করে **Grid Lines (৩×৩ গ্রিড)** চালু করো।
3. ফোনটি মাটি থেকে ১.৫ মিটার ওপরে ধরে নিচে তাক করো। লক্ষ্য করো: ওপরে থাকলে কাগজটি ফ্রেমের খুব ছোট জায়গা জুড়ে থাকে (ছোট নড়াচড়াতেও অনেক দূর সরে যায়), কিন্তু যত নিচে নামবে (৩০ সেমি), কাগজটি পুরো স্ক্রিন জুড়ে বড় হয়ে যাবে!
4. এবার শুধু স্ক্রিনের মাঝখানের ঘরটার দিকে তাকিয়ে (বাইরের মেঝে না দেখে) ধীরে ধীরে ফোনটি নিচে নামাও এবং চেষ্টা করো যেন কালো চিহ্নটি সবসময় মাঝের ঘরেই থাকে। তুমি নিজের হাতে যে সূক্ষ্ম সংশোধন করলে, সেটাই ড্রোনের **Visual Servoing PID Loop**!

### পরবর্তী প্র্যাকটিক্যাল প্রজেক্ট (ESP + Relay)
একটি **ESP** বোর্ড, একটি **Rain Sensor**, একটি **Micro-Switch** এবং একটি **LED** (চার্জার বোঝাতে) নিয়ে ব্রেডবোর্ডে ডক কন্ট্রোলারের সেফটি লজিক তৈরি করো—যেন সুইচ চাপা না থাকলে (অর্থাৎ ড্রোন না বসলে) কোনো অবস্থাতেই চার্জার LED জ্বলতে না পারে।

---

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. সাধারণ GPS-এর নির্ভুলতা ২–৫ মিটার হওয়া সত্ত্বেও কীভাবে একটি ড্রোন ৬০ সেন্টিমিটার চওড়া চার্জিং প্যাডে নিখুঁতভাবে নামে?
2. Tethered Drone-এ ২৪ ভোল্টের বদলে ৪০০ ভোল্ট DC পাঠানো হলে তারের পাওয়ার লস এবং ওজনের ওপর কী প্রভাব পড়ে?
3. চার্জিং ডকে ড্রোন না থাকা অবস্থায় চার্জিং প্যাডে ভোল্টেজ বন্ধ (0V) রাখা কেন অত্যন্ত জরুরি?
4. ডেলিভারি ড্রোন উঠোনে ল্যান্ড না করে Winch দিয়ে পার্সেল নামিয়ে দিলে কোন দুটি বড় ঝুঁকি কমে?
5. Tethered Drone-এর নিচের জেনারেটর হঠাৎ বন্ধ হয়ে গেলে ড্রোনটি কীভাবে নিরাপদে নিচে নামবে?

---

## ১০. মাস্টারি চেকলিস্ট (Mastery Checklist)

- [ ] Precision Landing-এ GPS (Coarse) এবং AprilTag/IR (Fine) ধাপের পার্থক্য বুঝেছি।
- [ ] $P_{\text{loss}} = I^2 R$ সূত্র দিয়ে Tethered Drone-এ High-Voltage DC পাঠানোর গাণিতিক যুক্তি ব্যাখ্যা করতে পারি।
- [ ] Contact Pad বনাম Inductive Wireless Charging Dock-এর সুবিধা ও সীমাবদ্ধতা জানি।
- [ ] Winch Delivery-তে Tension Sensor এবং Weak-Link Safety Fuse-এর কাজ বুঝেছি।
- [ ] ৳০ কাগজ ও স্মার্টফোন গ্রিড এক্সপেরিমেন্টটি নিজে করে Visual Servoing অনুভব করেছি।

---

## নেভিগেশন (Navigation)

| পূর্ববর্তী অধ্যায় | মূল তালিকা | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 13: Drone Acoustics, Wind Shear ও Counter-UAS](../13-counter-uas-drone-acoustics-weather-and-safety-engineering/lesson-13-drone-acoustics-weather-aerodynamics-and-counter-uas-safety.md) | [Part 11 Home](../README.md) | শীঘ্রই আসছে (Lesson 15) |
