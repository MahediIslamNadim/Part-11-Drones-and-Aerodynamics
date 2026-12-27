# Lesson 10: নিজের ESP Mini-Drone Flight Controller ও 250 Hz PID কন্ট্রোল লুপ ডিজাইন

**পার্ট:** Part 11 — Drones & Aerodynamics  
**মডিউল:** 10 — DIY ESP Flight Controller & Real-Time Firmware  
**লেভেল:** Zero Level থেকে Flight Control Mastery  

---

## ১. হুক ও প্রচলিত ভুল ধারণা (Hook + Common Myth)

বাজার থেকে কেনা ড্রোন ওড়ানো তো যে কেউ পারে, কিন্তু কখনো কি ভেবেছো—মাত্র কয়েকশ টাকার একটি `ESP` চিপ, একটি `MPU6050` সেন্সর আর ৪টি ছোট `MOSFET` দিয়ে তুমি নিজেই শূন্য থেকে একটি আসল **Flight Controller** তৈরি করতে পারো? কিন্তু প্রথমবার যারা নিজের কোড লিখে ড্রোন ওড়াতে যায়, ৯০% ক্ষেত্রেই তাদের ড্রোন আকাশে ওঠার আগেই উল্টে পড়ে (`Instant Flip`)!

**প্রচলিত ভুল ধারণা (Common Myth):** "চারটি মোটরে সমান `PWM` স্পিড দিলেই ড্রোন সোজা আকাশে উড়ে যাবে, আর কোডের ভেতর `delay(50)` ব্যবহার করলে কোনো সমস্যা নেই।"

**আসল সত্য:** চারটি মোটর ও প্রপেলার কখনোই শতভাগ একরকম হয় না; তাই প্রতি **৪ মিলিসেকেন্ডে (`250 Hz`)** `ESP`-কে `IMU` পড়ে, ড্রোন কত ডিগ্রি হেলে গেছে তা হিসাব করে, `PID` চালিয়ে ৪টি মোটরের `PWM` আলাদা আলাদাভাবে বদলাতে হয়! আর লুপে `delay()` দিলে ড্রোন ১ সেকেন্ডেই উল্টে পড়বে।

---

## ২. একদম সহজ গল্পে বোঝা (ELI5 Story + Read-Aloud)

তুমি কখনো হাতের তালুর ওপর একটি লম্বা ঝাড়ু বা লাঠি খাড়া করে দাঁড় করিয়ে রাখার চেষ্টা করেছো? লাঠিটা যখনই ডানদিকে হেলে যায়, তুমি সাথে সাথে হাতটা ডানদিকে সরিয়ে তাকে সোজা করো। তুমি যদি চোখ বন্ধ করে ১ সেকেন্ড দেরি করো, লাঠিটা ধপাস করে মাটিতে পড়ে যাবে!

একটি কোয়াডকপ্টার ড্রোন হলো আকাশে ভাসমান সেই ঝাড়ুর মতো!
- **MPU6050 (`IMU`)** হলো ড্রোনের চোখ আর কানের ভারসাম্য যন্ত্র—যে প্রতি সেকেন্ডে ২৫০ বার বলে দেয় ড্রোনটা ডানে, বামে, সামনে নাকি পেছনে হেলেছে।
- **ESP** হলো ড্রোনের মস্তিষ্ক—যে `PID` অঙ্ক কষে ঠিক করে কোন মোটরকে একটু জোরে আর কোনটিকে একটু ধীরে ঘোরাতে হবে।
- **MOSFET** হলো চারটি সুপার-ফাস্ট হাত—যারা `ESP`-এর ছোট্ট 3.3V আদেশ শুনে ব্যাটারির ভারী কারেন্ট মোটরে পাঠিয়ে দেয়!

### 🎙️ Read-Aloud সারাংশ (শিশু বা নতুন শিক্ষার্থীর জন্য)
"একটি ড্রোন আকাশে সোজা হয়ে ভাসতে পারে কারণ তার ভেতরের ফ্লাইট কন্ট্রোলার প্রতি সেকেন্ডে অন্তত আড়াইশ বার নিজের ভারসাম্য পরীক্ষা করে। ইএসপি চিপ এমপিইউ ছয় হাজার পঞ্চাশ সেন্সর থেকে কোণ মেপে পিআইডি হিসাব করে এবং চারটি মসফেটের মাধ্যমে চারটি মোটরের গতি আলাদা আলাদাভাবে নিয়ন্ত্রণ করে। এই লুপে সামান্য দেরি বা মোটরের ভুল সংযোগ হলেই ড্রোন সাথে সাথে উল্টে পড়ে।"

---

## ৩. মূল নীতি থেকে বিশ্লেষণ (First Principles Breakdown)

### ৩.১ DIY ESP Mini-Drone হার্ডওয়্যার আর্কিটেকচার
1. **মস্তিষ্ক:** `ESP` মাইক্রোকন্ট্রোলার (Wi-Fi / `ESP-NOW` রিসিভার বিল্ট-ইন)।
2. **সেন্সর:** `MPU6050` (6-Axis Gyroscope + Accelerometer, `I2C` বাসে 400 kHz)।
3. **মোটর ড্রাইভার (৪টি):** Logic-Level N-Channel `MOSFET` (যেমন `SI2302` বা `AO3400`) + প্রতিটি মোটরের সাথে **1N5819 Schottky Flyback Diode** (ভোল্টেজ স্পাইক থামাতে) + প্রতিটি MOSFET-এর Gate-এ **10kΩ Pull-Down Resistor** (বুট হওয়ার সময় মোটর যেন হঠাৎ না ঘোরে!)।
4. **প্রপালশন ও পাওয়ার:** ৪টি `716` বা `8520` Coreless Brushed Motor (২টি CW, ২টি CCW) + `1S 3.7V 25C+` LiPo ব্যাটারি।

### ৩.২ 250 Hz (4 ms) Real-Time Control Loop
1. **Sensor Read (`I2C`):** Gyro (`°/s`) এবং Accelerometer (`g`) পড়া।
2. **Complementary Filter:** Accelerometer দীর্ঘমেয়াদে সঠিক কিন্তু ভাইব্রেশনে নয়েজি, আর Gyro দ্রুত কিন্তু সময়ের সাথে ড্রিফট করে। দুটোকে মেশানো:
   $$\theta = 0.98 \times (\theta_{\text{prev}} + \omega_{\text{gyro}} \cdot \Delta t) + 0.02 \times \theta_{\text{accel}}$$
3. **PID Controller:** টার্গেট কোণ (`Setpoint`) থেকে বর্তমান কোণ বিয়োগ করে `Roll`, `Pitch`, `Yaw` কারেকশন বের করা।
4. **X-Frame Motor Mixing:** ৪টি মোটরের চূড়ান্ত `PWM` (10–20 kHz) হিসাব করা।

```mermaid
flowchart LR
    A["250 Hz Timer (প্রতি 4 ms)"] --> B["MPU6050 (Gyro + Accel পড়া)"]
    B --> C["Complementary Filter (নিখুঁত Roll ও Pitch)"]
    C --> D["PID Controller (Target - Actual Error)"]
    E["ESP-NOW / Wi-Fi রিমোট কমান্ড"] --> D
    D --> F["X-Frame Motor Mixer (M1, M2, M3, M4)"]
    F --> G["4x MOSFET PWM (20 kHz) -> Coreless Motors"]
    G --> B
```

---

## ৪. গভীর গণিত, বিজ্ঞান ও প্রকৌশল স্তর (Deep Math, Science & Engineering)

### ৪.১ X-Frame Motor Mixing সমীকরণ
ধরো `M1` (Front-Left, CW), `M2` (Front-Right, CCW), `M3` (Rear-Right, CW), `M4` (Rear-Left, CCW):
$$M_1 = \text{Throttle} + \text{Pitch} + \text{Roll} - \text{Yaw}$$
$$M_2 = \text{Throttle} + \text{Pitch} - \text{Roll} + \text{Yaw}$$
$$M_3 = \text{Throttle} - \text{Pitch} - \text{Roll} - \text{Yaw}$$
$$M_4 = \text{Throttle} - \text{Pitch} + \text{Roll} + \text{Yaw}$$

### ৪.২ ESP (C++) ও Python ভেরিফিকেশন কোড

```python
def motor_mixer(throttle, pitch_cmd, roll_cmd, yaw_cmd, max_pwm=1023):
    m1 = throttle + pitch_cmd + roll_cmd - yaw_cmd  # Front-Left (CW)
    m2 = throttle + pitch_cmd - roll_cmd + yaw_cmd  # Front-Right (CCW)
    m3 = throttle - pitch_cmd - roll_cmd - yaw_cmd  # Rear-Right (CW)
    m4 = throttle - pitch_cmd + roll_cmd + yaw_cmd  # Rear-Left (CCW)
    clamp = lambda x: max(0, min(max_pwm, int(x)))
    return clamp(m1), clamp(m2), clamp(m3), clamp(m4)

# ড্রোন ডানদিকে হেলে গেলে Roll কারেকশন (বাম মোটর বাড়বে, ডান মোটর কমবে)
print("Hover + Roll Right Fix:", motor_mixer(throttle=500, pitch_cmd=0, roll_cmd=40, yaw_cmd=0))
```

### ৪.৩ Mini Brushed (ESP + MOSFET) বনাম Brushless (BLDC + ESC) ড্রোন

| বৈশিষ্ট্য | ESP + MOSFET Mini-Drone | BLDC + ESC Quadcopter |
| :--- | :--- | :--- |
| **মোটর ও ড্রাইভার** | Coreless Brushed + `SI2302` MOSFET | 3-Phase `BLDC` + `ESC` |
| **ওজন ও খরচ** | ৩৫–৫০ গ্রাম, অত্যন্ত কম খরচ (শেখার জন্য সেরা) | ৩০০ গ্রাম–১০+ কেজি, বেশি খরচ |
| **নিরাপত্তা** | ঘরের ভেতর নিরাপদে টেস্ট করা যায় | খোলা মাঠে উড়াতে হয় (প্রপেলার ধারালো) |
| **কন্ট্রোল PWM** | `10–20 kHz` High-Frequency PWM | `OneShot / DShot` ডিজিটাল প্রোটোকল |

### ৪.৪ প্রকৌশলের সূক্ষ্ম সীমাবদ্ধতা (Edge Cases)
1. **LiPo Voltage Sag ও ESP রিস্টার্ট:** চারটি মোটর একসাথে ফুল থ্রটলে চললে `1S 3.7V` ব্যাটারির ভোল্টেজ হঠাৎ `3.1V`-এ নেমে যেতে পারে, যাতে `ESP` Brownout রিস্টার্ট হয়ে ড্রোন আকাশ থেকে পড়ে যাবে! সমাধান: `25C+` হাই-ডিসচার্জ LiPo এবং `ESP`-এর পাওয়ার লাইনে আলাদা `Schottky Diode + 470µF Capacitor` বা ছোট `3.3V Buck-Boost` ব্যবহার করা।
2. **Pull-Down Resistor না দেওয়া:** `ESP` বুট হওয়ার সময় কিছু `GPIO` পিন মুহূর্তের জন্য হাই বা ফ্লোটিং থাকে। `10kΩ` Pull-Down না থাকলে পাওয়ার দেওয়ার সাথে সাথেই মোটর ফুল স্পিডে ঘুরে হাতে আঘাত করতে পারে!

---

## ৫. গেম থিওরি ও বিশ্বদৃষ্টি (Game Theory & World Lens)

| পরিস্থিতি | গেম থিওরির মূল ধারণা | বাস্তব ফলাফল |
| :--- | :--- | :--- |
| **রেডিমেড ড্রোন কেনা বনাম নিজের ESP Flight Controller বানানো** | **Consumer vs Creator Asymmetry** | রেডিমেড ড্রোন নষ্ট হলে ফেলে দিতে হয়, কিন্তু যে নিজে `PID` ও `Motor Mixing` কোড লিখেছে সে যেকোনো ড্রোন বা রোবট ডিজাইন ও মেরামত করতে পারে। |
| **প্রপেলার লাগিয়ে প্রথমবার কোড টেস্ট করা** | **Unnecessary Catastrophic Risk** | একটি সামান্য সাইনের ভুলে (`+Roll` এর বদলে `-Roll`) ড্রোন মুখের দিকে উড়ে আসতে পারে—তাই **সর্বদা প্রপেলার খুলে** টেস্ট করতে হয়। |

---

## ৬. নৈতিক ও আধ্যাত্মিক ভিত্তি (Ethical & Moral Anchor)

নিজের হাতে উড়ন্ত যন্ত্র তৈরি করা যেমন রোমাঞ্চকর, তেমনি এর সাথে যুক্ত আছে **নিরাপত্তা ও গোপনীয়তার আমানত**। কোড টেস্ট করার সময় নিজের ও আশেপাশের মানুষের চোখ-মুখ রক্ষা করা (প্রপেলার খুলে বেঞ্চ-টেস্ট), কখনোই অনুমতি ছাড়া অন্যের বাড়ি বা ব্যক্তিগত জায়গায় ড্রোন না ওড়ানো এবং কৃষি, শিক্ষা বা দুর্যোগ মোকাবেলার মতো কল্যাণকর কাজে ড্রোন প্রযুক্তি ব্যবহার করাই একজন নৈতিক প্রকৌশলীর আদর্শ।

---

## ৭. অতি-সৃজনশীলতা ও আন্তঃবিষয়ক সংযোগ (Ultra-Creativity & Cross-Domain Synthesis)

- **ESP-NOW লো-ল্যাটেন্সি রিমোট + লাইভ PID টিউনার:** Wi-Fi-এর বদলে দুটি `ESP` বোর্ডের মধ্যে **ESP-NOW** প্রোটোকল ব্যবহার করলে ল্যাটেন্সি `5 ms`-এর নিচে নেমে আসে এবং ব্যাটারিও বাঁচে। আর তোমার ফোনে একটি লোকাল ওয়েব ড্যাশবোর্ড দিয়ে ফ্লাইটের আগেই `Kp, Ki, Kd` মান টিউন করে `NVS`-এ সেভ করে রাখা যায়!

---

## ৮. হাতে-কলমে চ্যালেঞ্জ ও ৳০ এক্সপেরিমেন্ট (Build-from-Scratch Challenge)

### 🧪 ৳০ হোম এক্সপেরিমেন্ট: কাগজে X-Frame Motor Mixing ও Instant Flip ডিবাগিং
**উপকরণ:** একটি সাদা কাগজ ও কলম।
1. কাগজের মাঝখানে একটি `X` আঁকো এবং চার কোণায় লেখো `M1 (FL, CW)`, `M2 (FR, CCW)`, `M3 (RR, CW)`, `M4 (RL, CCW)`।
2. ধরে নাও `Throttle = 500`। এবার খাতায় হিসাব করে বের করো:
   - ড্রোনটিকে **সামনে কাত (`Pitch Forward`)** করতে হলে কোন দুটি মোটরের গতি বাড়বে আর কোন দুটি কমবে?
   - ড্রোনটি যদি ডানদিকে (`Yaw Clockwise`) ঘুরতে চায়, তবে `CW` আর `CCW` মোটরের মধ্যে কোন জোড়ার গতি বাড়বে? (মনে রেখো: নিউটনের ৩য় সূত্র অনুযায়ী প্রপেলার যেদিকে ঘোরে, ড্রোনের ফ্রেম তার উল্টো দিকে ঘুরতে চায়!)
3. এই লজিক টেবিলটি শতভাগ নির্ভুল হলেই কেবল হার্ডওয়্যারে হাত দেবে—এতে ৯০% `Instant Flip` বাগ শুরুতেই শেষ হয়ে যাবে!

---

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. একটি `ESP` Mini-Drone-এর কন্ট্রোল লুপে `delay(50)` ব্যবহার করলে ড্রোন কেন উল্টে পড়ে?
2. `MPU6050`-এর ডাটায় **Complementary Filter** কেন প্রয়োজন?
3. প্রতিটি `MOSFET`-এর সাথে **10kΩ Pull-Down Resistor** এবং **Flyback Diode** না লাগালে কী দুটি বিপদ ঘটতে পারে?
4. ফুল থ্রটলে `1S` LiPo ব্যাটারির **Voltage Sag** কীভাবে `ESP`-কে রিস্টার্ট করিয়ে দেয়?

---

## ১০. দক্ষতা যাচাই তালিকা (Mastery Checklist)

- [ ] আমি `ESP` + `MPU6050` + `MOSFET` Mini-Drone Flight Controller-এর পুরো ব্লক ডায়াগ্রাম আঁকতে পারি।
- [ ] আমি 250 Hz লুপ, Complementary Filter এবং X-Frame Motor Mixing সমীকরণ ব্যাখ্যা করতে পারি।
- [ ] আমি Pull-Down Resistor, Flyback Diode এবং Voltage Sag প্রতিরোধের গুরুত্ব বুঝি।
- [ ] আমি কাগজে ৳০ Motor Mixing ও Yaw-Torque যাচাইয়ের চ্যালেঞ্জটি সম্পন্ন করেছি।

---

## নেভিগেশন (Navigation)

| পূর্ববর্তী লেসন | সূচিপত্র | পরবর্তী লেসন |
| :--- | :--- | :--- |
| [Lesson 09: FPV Video, Antennas ও কৃষি স্প্রে ড্রোন](../09-fpv-digital-video-and-heavy-lift/lesson-09-fpv-video-links-antennas-payload-sizing-and-agri-drones.md) | [Part 11 README](../README.md) \| [Master Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | আসছে |
