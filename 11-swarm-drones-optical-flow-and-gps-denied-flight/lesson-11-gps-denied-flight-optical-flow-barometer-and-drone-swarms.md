# Lesson 11: GPS-Denied Flight, Optical Flow, Barometer Fusion ও Drone Swarms — জিপিএস ছাড়া ঘরের ভেতর ড্রোন ওড়ে ও ঝাঁক বেঁধে কাজ করে কীভাবে?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে কীভাবে **Optical Flow**, **ToF Laser Rangefinder**, এবং **Barometer** সেন্সর একত্র করে **GPS** ছাড়াই ঘরের ভেতর বা দুর্যোগকবলিত এলাকায় ড্রোন স্থির রাখা যায়, এবং কীভাবে শত শত ড্রোন (**Drone Swarms**) নিজেদের মধ্যে সংঘর্ষ না করে একসাথে আকাশে কাজ করে।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-11-Drones-and-Aerodynamics` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+ (Long-Form Edition)` |
| **আনুমানিক সময়** | `৬৫ মিনিট পড়া + ৯০ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 03: Roll, Pitch, Yaw ও IMU](../03-flight-control-and-stability/lesson-03-roll-pitch-yaw-imu-and-flight-controller.md), [Lesson 05: RC Radio ও GPS RTH](../05-radio-telemetry-and-failsafes/lesson-05-rc-radio-telemetry-gps-rth-and-failsafes.md), [Lesson 10: DIY ESP Flight Controller](../10-esp-flight-controller-and-telemetry/lesson-10-building-your-own-esp-mini-drone-firmware-and-pid-loop.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-07-PCB-and-Embedded`, `Part-10-Robotics-Mechanics-Control`, `Part-16-Applied-AI-Vision-Edge` |
| **Audio / Visual লিংক** | [Lesson 11 অডিও স্ক্রিপ্ট](lesson-11-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ঘরের ছাদের নিচে, সুড়ঙ্গের ভেতর, কিংবা গভীর বনের মধ্যে **GPS** স্যাটেলাইটের সিগন্যাল কাজ করে না—আবার যুদ্ধ বা দুর্যোগ এলাকায় **GPS Jamming** হতে পারে। তবুও আধুনিক মিনি-ড্রোন বা **DJI**-এর মতো ড্রোন ঘরের ভেতর হাত ছেড়ে দিলেও এক জায়গায় পাথরের মতো স্থির হয়ে ভেসে থাকে কীভাবে? আর রাতের আকাশে যখন ১,০০০ ড্রোন একসাথে উড়ে আলোর ছবি আঁকে (**Drone Light Show**), তখন তারা একজন আরেকজনের সাথে ধাক্কা খায় না কেন?
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই ভাবেন ড্রোন স্থির থাকার জন্য বুঝি শুধু **GPS** বা **IMU** (Accelerometer/Gyroscope)-ই যথেষ্ট। আসলে **IMU** শুধু কাত হওয়া মাপে—এটি একাই কখনো বলতে পারে না ড্রোন বাতাসে ভেসে ধীরে ধীরে ডানে সরে যাচ্ছে কি না! **GPS** না থাকলে ড্রোনকে স্থির রাখতে হলে নিচের মাটির নড়াচড়া দেখার জন্য **Optical Flow** সেন্সর (কম্পিউটারের অপটিক্যাল মাউসের মতো) এবং উচ্চতা মাপার জন্য **ToF Laser** ও **Barometer** লাগে।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** তুমি কি কখনো কম্পিউটারের অপটিক্যাল মাউসের নিচের লাল বা অদৃশ্য আলোটা দেখেছ? মাউসটা টেবিলের ওপর একটু সরালেই নিচের ছোট্ট ক্যামেরাটি টেবিলের সূক্ষ্ম দাগগুলো সরে যেতে দেখে বুঝে ফেলে মাউস কোন দিকে কতটুকু নড়ল! ড্রোনের পেটের নিচে ঠিক অমনই একটি **Optical Flow** ক্যামেরা লাগানো থাকে। ঘরের ভেতর **GPS** না থাকলেও ড্রোন নিচের মেঝের টাইলস বা কার্পেটের দাগ দেখে বুঝতে পারে সে একটুও ডানে বা বাঁয়ে সরে যাচ্ছে কি না—আর সাথে সাথে মোটর ঘুরিয়ে নিজেকে আগের জায়গায় ফিরিয়ে আনে! আর **Drone Swarm** হলো আকাশে উড়ে যাওয়া শালিক বা পরিযায়ী পাখির ঝাঁকের মতো: প্রতিটি পাখি পুরো ঝাঁকের ম্যাপ জানে না, সে শুধু নিজের কাছের ২–৩টি পাখির সাথে নির্দিষ্ট দূরত্ব বজায় রেখে উড়ে চলে!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো অন্ধকারে নয়, কিন্তু জানালা বন্ধ ঘরে হাঁটার সময় মেঝের দিকে তাকিয়ে বুঝতে পেরেছ তুমি কতটুকু এগোলে? ড্রোনও যখন ঘরের ভেতর ওড়ে, তখন আকাশের স্যাটেলাইট দেখতে পায় না—তাই সে মেঝের দিকে তাকিয়ে নিজের জায়গা ঠিক রাখে! ভাবো তো, মেঝেটা যদি একদম আয়নার মতো চকচকে বা অন্ধকার হয়, তবে ড্রোনের কী সমস্যা হবে?"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

**GPS-Denied Navigation** তিনটি মৌলিক সমস্যার সমাধান করে: অনুভূমিক বেগ ($v_x, v_y$) নির্ণয়, সঠিক উচ্চতা ($z$) নির্ণয়, এবং একাধিক ড্রোনের মধ্যে সংঘর্ষ এড়ানো।

1. **মৌলিক নিয়ম ১ (Optical Flow + Rangefinder জুটি):** **Optical Flow** ক্যামেরা শুধু জানে নিচের দৃশ্যটি প্রতি সেকেন্ডে কত পিক্সেল বা কত রেডিয়ান কোণে ($\omega_{\text{flow}}$) সরে গেল। কিন্তু একই কৌণিক সরণ ১ মিটার উচ্চতায় যতটা দূরত্ব বোঝায়, ১০ মিটার উচ্চতায় তার ১০ গুণ দূরত্ব বোঝায়! তাই **Optical Flow**-কে সঠিক বেগে রূপান্তর করতে অবশ্যই একটি **ToF (Time-of-Flight) Laser** বা **Ultrasonic Rangefinder** দিয়ে মাটি থেকে উচ্চতা ($h$) মাপতে হয়।
2. **মৌলিক নিয়ম ২ (Gyro Compensation — কাত হওয়া বাদ দেওয়া):** ড্রোন যখন এক জায়গায় দাঁড়িয়েই সামনের দিকে কাত (**Pitch**) হয়, তখনো নিচের ক্যামেরায় মেঝের দৃশ্য সরে যেতে দেখা যায়—যদিও ড্রোন আসলে এক ইঞ্চিও নড়েনি! তাই **Flight Controller** সবসময় **Optical Flow**-এর পাঠ থেকে **Gyroscope**-এর ঘূর্ণন বেগ ($\omega_{\text{gyro}}$) বিয়োগ করে আসল স্থানান্তর (**Translational Velocity**) বের করে।
3. **মৌলিক নিয়ম ৩ (Barometer + Accelerometer Altitude Fusion):** বাতাসের চাপ (**Barometer**) দিয়ে উচ্চতা মাপা যায়, কিন্তু ঘরের ভেতর দরজা খুললে বা প্রপেলারের বাতাস মেঝেতে ধাক্কা খেয়ে ওপরে উঠলে (**Ground Effect**) চাপের রিডিং নড়ে যায়। তাই নিচু উচ্চতায় (০–৪ মিটার) **ToF Laser** এবং উঁচু আকাশে **Barometer + Vertical Accelerometer** (Complementary বা Kalman Filter) মিলিয়ে উচ্চতা স্থির রাখা হয়।
4. **মৌলিক নিয়ম ৪ (Boids Rules ও Decentralized Swarm):** **Drone Swarm** দুইভাবে চলে: (ক) সেন্ট্রাল কম্পিউটার থেকে প্রি-প্ল্যানড পথ (যেমন **Light Show**), অথবা (খ) **Decentralized Swarm**, যেখানে প্রতিটি ড্রোন **ESP-NOW** বা **UWB (Ultra-Wideband)** দিয়ে আশেপাশের ড্রোনের অবস্থান জেনে তিনটি নিয়ম মানে: **Separation** (খুব কাছে যেও না), **Alignment** (একই দিকে চলো), এবং **Cohesion** (দলছুট হয়ো না)।

```mermaid
flowchart LR
    A["Optical Flow Camera (পিক্সেল সরণ)"] --> D["Gyro Compensation ও Velocity Fusion"]
    B["IMU Gyroscope (কাত হওয়ার হার)"] --> D
    C["ToF Laser ও Barometer (উচ্চতা h)"] --> D
    D --> E["Position Hold PID / MPC (ESP Flight Controller)"]
    E --> F["4x BLDC Motors (স্থির Hover বা Swarm Formation)"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

### ক. Gyro-Compensated Optical Flow বেগের সমীকরণ

ধরো **Optical Flow** ক্যামেরা $x$-অক্ষ বরাবর কৌণিক প্রবাহ $\dot{\phi}_x$ (rad/s) মাপল, **Gyroscope** একই অক্ষে পিচ রেট $\omega_y$ (rad/s) মাপল, এবং **ToF Laser** মাটি থেকে উচ্চতা $h$ (মিটার) মাপল। তাহলে ড্রোনের প্রকৃত অনুভূমিক বেগ ($v_x$):

$$v_x = h \cdot \left(\dot{\phi}_x - \omega_y\right)$$

**গাণিতিক উদাহরণ:** ধরো একটি ইনডোর ড্রোন $h = 2.0\text{ m}$ উচ্চতায় উড়ছে। **Optical Flow** সেন্সর মাপল $\dot{\phi}_x = 0.35\text{ rad/s}$, আর একই মুহূর্তে ড্রোন সামান্য কাত হওয়ায় **Gyroscope** দেখাল $\omega_y = 0.15\text{ rad/s}$। তাহলে ড্রোনের প্রকৃত অনুভূমিক বেগ:

$$v_x = 2.0 \times (0.35 - 0.15) = 2.0 \times 0.20 = 0.40\text{ m/s}$$

যদি **Gyroscope** বিয়োগ করা না হতো, তবে ড্রোন ভাবত সে $0.70\text{ m/s}$ বেগে ছুটছে এবং অতিরিক্ত উল্টো ধাক্কা দিয়ে দুলতে (**Oscillate**) শুরু করত!

### খ. Barometric Altitude Formula (বাতাসের চাপ থেকে উচ্চতা)

সমুদ্রপৃষ্ঠের চাপ $P_0 \approx 1013.25\text{ hPa}$ এবং বর্তমান চাপ $P$ হলে উচ্চতা:

$$h = 44330 \cdot \left[1 - \left(\frac{P}{P_0}\right)^{0.1903}\right]$$

প্রতি প্রায় $1\text{ hPa}$ চাপ কমলে উচ্চতা প্রায় $8.3\text{ m}$ বাড়ে—তাই সেন্টিমিটার-স্তরের নিখুঁত উচ্চতার জন্য আধুনিক **BMP390** বা **MS5611** ব্যারোমিটার লাগে।

### গ. GPS-Denied পজিশনিং সেন্সরের তুলনামূলক ছক

| সেন্সর প্রযুক্তি | কার্যকর পাল্লা | শক্তি ও ওজন | প্রধান সুবিধা | প্রধান ব্যর্থতার ক্ষেত্র (Failure Mode) |
| :--- | :--- | :--- | :--- | :--- |
| **Optical Flow (PMW3901) + ToF (VL53L1X)** | 0.1 – 4 m উচ্চতা | অতি কম (<5g, **ESP**-এ চলে) | সস্তা, ইনডোর হোভারিংয়ে চমৎকার | অন্ধকার ঘর, একরঙা মসৃণ মেঝে বা পানির ওপর ব্যর্থ |
| **Barometer (BMP280 / MS5611)** | 0 – 9,000 m | অতি কম (<1g) | আলো বা মাটির ওপর নির্ভরশীল নয় | বাতাসের ঝাপটা, এসি চালু হলে বা **Ground Effect**-এ ড্রিফট |
| **UWB (Ultra-Wideband) Anchors** | 0 – 50 m (ইনডোর) | মাঝারি | অন্ধকারেও ১০ সেমি নির্ভুল, **Swarm**-এ সেরা | ঘরে আগে থেকে ৩–৪টি অ্যাংকর বসাতে হয় |
| **Visual-Inertial Odometry (VIO / T265)** | অসীম (টেক্সচার থাকলে) | বেশি (কম্পিউট লাগে) | ৩ডি পজিশন ও ম্যাপ দুটোই দেয় | প্রচণ্ড ধোঁয়া, কুয়াশা বা দ্রুত গতির মোশন ব্লার |

### ঘ. Python কোড: Optical Flow Velocity Fusion ও 2D Drone Swarm Separation সিমুলেটর

```python
import math

def compute_ground_velocity(flow_rad_s, gyro_rad_s, height_m):
    # Gyro-compensated horizontal velocity
    true_angular_motion = flow_rad_s - gyro_rad_s
    return height_m * true_angular_motion

def swarm_separation_vector(my_pos, neighbors, safe_dist=1.5):
    vx, vy = 0.0, 0.0
    for nx, ny in neighbors:
        dx = my_pos[0] - nx
        dy = my_pos[1] - ny
        dist = math.hypot(dx, dy)
        if 0 < dist < safe_dist:
            strength = (safe_dist - dist) / safe_dist
            vx += (dx / dist) * strength
            vy += (dy / dist) * strength
    return round(vx, 3), round(vy, 3)

# ১. Optical Flow বেগ নির্ণয়
vx = compute_ground_velocity(flow_rad_s=0.35, gyro_rad_s=0.15, height_m=2.0)
print(f"ড্রোনের প্রকৃত অনুভূমিক বেগ: {vx:.2f} m/s")

# ২. Drone Swarm সংঘর্ষ এড়ানোর ভেক্টর
me = (0.0, 0.0)
others = [(0.8, 0.0), (0.0, 1.0), (5.0, 5.0)]
repulse_x, repulse_y = swarm_separation_vector(me, others, safe_dist=1.5)
print(f"সংঘর্ষ এড়াতে সরে যাওয়ার ভেক্টর: vx={repulse_x}, vy={repulse_y}")
```

### ঙ. Edge Cases ও Failure Modes (বাস্তব ইঞ্জিনিয়ারিংয়ের বিপদ)

1. **Featureless Surface ও Low Light:** একরঙা সাদা টাইলস, স্বচ্ছ কাচ, বা শান্ত পানির ওপর **Optical Flow** কোনো টেক্সচার খুঁজে পায় না—ফলে ড্রোন হঠাৎ একদিকে ভেসে গিয়ে দেওয়ালে ধাক্কা খেতে পারে। এজন্য ইনডোর ড্রোনে নিচের দিকে একটি ছোট্ট **LED** আলো যোগ করা হয়।
2. **Propwash ও Barometer Drift:** প্রপেলারের তীব্র বাতাস সরাসরি ব্যারোমিটার চিপের ওপর পড়লে চিপটি মিথ্যা চাপ মাপে এবং ড্রোন ওপর-নিচে লাফাতে থাকে। তাই **Barometer**-এর ওপর সবসময় কালো খোলা-ছিদ্রযুক্ত **Open-Cell Foam** লাগানো বাধ্যতামূলক।
3. **RF Congestion (Swarm-এ সিগন্যাল জ্যাম):** ১০০টি ড্রোন একসাথে একই ২.৪ GHz চ্যানেলে **Wi-Fi** বা **ESP-NOW** ব্রডকাস্ট করলে প্যাকেট কলিশন হয়। এজন্য বড় **Swarm**-এ **TDMA** (সময় ভাগ করে কথা বলা) এবং **Local Fail-Safe Landing** ব্যবহার করা হয়।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | দুর্যোগ উদ্ধার বা বড় কৃষি জমিতে একটি দামি ও ভারী ড্রোনের চেয়ে ১০টি সস্তা ছোট ড্রোনের **Swarm** অনেক দ্রুত এলাকা সার্চ করতে পারে—একটি নষ্ট হলেও মিশন থামে না (**Fault Tolerance**)। |
| **Dominant Strategy** | কোনো একক সেন্সরের ওপর ১০০% নির্ভর না করে **Multi-Sensor Redundancy** (**GPS + Optical Flow + Barometer + IMU**) রাখা হলো নিরাপদ অটোনোমাস ফ্লাইটের সেরা কৌশল। |
| **Red-Ocean / Exploitation Trap** | খোলা মাঠে ভালো ওড়া ড্রোন ঘরের ভেতর চালিয়ে অনেকেই দুর্ঘটনা ঘটান, কারণ **GPS** লক হঠাৎ চলে গিয়ে বা রিফ্লেক্ট হয়ে (**Multipath Error**) ড্রোন ছিটকে যায়। |
| **Second-Order Effects** | **GPS-Denied** ও **Swarm** প্রযুক্তি গুদাম ব্যবস্থাপনা (**Warehouse Inventory**), খনির ভেতর উদ্ধারকাজ, এবং পরিবেশবান্ধব নির্ভুল কৃষি স্প্রেয়িংয়ে নতুন শিল্প বিপ্লব আনছে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** হাজার হাজার মৌমাছি বা পরিযায়ী পাখি কোনো স্যাটেলাইট বা সেন্ট্রাল সার্ভার ছাড়াই কেবল নিজেদের আশপাশ দেখে নিখুঁত জ্যামিতিক বিন্যাসে উড়ে চলে—প্রকৃতির সেই **Decentralized Intelligence** থেকেই আজকের **Drone Swarm** অ্যালগরিদম শেখা হয়েছে।
* **নৈতিক সীমারেখা (Red Lines):** **GPS-Denied** ড্রোন ও **Swarm** প্রযুক্তিকে কখনোই মানুষের গোপনীয়তা লঙ্ঘন বা নিরপরাধ মানুষের ক্ষতির কাজে ব্যবহার করা যাবে না; বাংলাদেশের **CAAB** ড্রোন নীতিমালা ও জননিরাপত্তা মেনে দুর্যোগ উদ্ধার, কৃষি এবং শিক্ষামূলক গবেষণায় এটি ব্যবহার করতে হবে।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যখন কোনো দলগত প্রজেক্টে কাজ করি, তখন কি আমি **Swarm**-এর মতো নিজের দায়িত্ব নিখুঁতভাবে পালন করে দলের ভারসাম্য রক্ষা করি, নাকি অন্যের ওপর সব দায় চাপিয়ে দিই?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** ড্রোনের **Optical Flow** আর মৌমাছির চোখের দৃষ্টি-বিজ্ঞান হুবহু এক! মৌমাছি কখনো আল্ট্রাসনিক বা জিপিএস দিয়ে দূরত্ব মাপে না—ওড়ার সময় দুই পাশের ফুল ও পাতা কত দ্রুত পেছনে সরে যাচ্ছে (**Optic Flow**), তা দেখেই সে সুড়ঙ্গের ঠিক মাঝখান দিয়ে ওড়ে এবং মসৃণভাবে ফুলে ল্যান্ড করে।
* **"What If?" চ্যালেঞ্জ:** একটি **ESP**, একটি সস্তা **PMW3901 Optical Flow** মডিউল, এবং একটি **VL53L1X ToF Laser** দিয়ে কীভাবে বন্যা বা ভূমিকম্পে ধসে পড়া ভবনের ভেতর (যেখানে কোনো **GPS** নেই) উড়ে গিয়ে আটকে পড়া মানুষের খোঁজ দেওয়ার মতো একটি মিনি-রেসকিউ ড্রোন তৈরি করা যায়?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ হোম এক্সপেরিমেন্ট ও Feynman Test):** একটি কম্পিউটারের অপটিক্যাল মাউস নাও। প্রথমে সাধারণ কাঠের টেবিল বা কাগজের ওপর মাউস নাড়িয়ে দেখো কার্সার একদম নিখুঁতভাবে নড়ছে। এবার একটি স্বচ্ছ কাচের প্লেট বা আয়নার ওপর মাউস নাড়িয়ে দেখো কার্সার আর নড়ছে না বা লাফাচ্ছে! এটাই ঠিক সেই কারণ যেজন্য **Optical Flow** ড্রোন স্বচ্ছ পানির বা মসৃণ আয়নার ওপর স্থির থাকতে পারে না। এটি ৫ বছরের শিশুকে গল্প করে বোঝাও।
2. **Level 2–3 (Builder / Engineer):** একটি **ESP** বোর্ডে **I2C** দিয়ে একটি **BMP280** ব্যারোমিটার যুক্ত করো। প্রথমে খালি চিপের ওপর মুখ দিয়ে হালকা ফুঁ দাও এবং সিরিয়াল প্লটারে উচ্চতার পাঠ কতটা লাফিয়ে ওঠে দেখো। এরপর চিপের ওপর এক টুকরো পাতলা ফোম (স্পঞ্জ) বসিয়ে আবার ফুঁ দাও—দেখবে নয়েজ প্রায় ৮০% কমে গেছে!
3. **PhD+ (Research & Invention):** **ETH Zurich** বা **UPenn GRASP Lab**-এর **Agile Autonomous Drone Flight in Cluttered Environments** বিষয়ক একটি রিসার্চ পেপার পড়ো এবং কীভাবে **Event Camera** (যা সাধারণ ক্যামেরার চেয়ে ১০০ গুণ দ্রুত মোশন ধরে) দিয়ে অন্ধকার ও উচ্চ গতিতেও **Optical Flow** চালানো যায় তার একটি সংক্ষিপ্ত নোট তৈরি করো।

## ৯. নিজেকে যাচাই করার প্রশ্ন (Self-Check Questions)

1. **Optical Flow** সেন্সরের সাথে একটি **ToF Laser Rangefinder** থাকা কেন বাধ্যতামূলক?
2. ড্রোন এক জায়গায় দাঁড়িয়ে সামান্য কাত (**Pitch**) হলে **Optical Flow**-এর পাঠ থেকে **Gyroscope**-এর মান বিয়োগ না করলে কী ঘটবে?
3. ড্রোনের **Barometer** চিপের ওপর পাতলা **Open-Cell Foam** লাগানো হয় কেন?
4. **Decentralized Drone Swarm**-এ **Boids**-এর তিনটি মূল নিয়ম কী কী?

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (অপটিক্যাল মাউসের উদাহরণ দিয়ে **Optical Flow** বোঝাতে পারি)।
- [ ] **Gyro-Compensated Optical Flow** সমীকরণ ($v_x = h(\dot{\phi}_x - \omega_y)$) নিজে হিসাব করতে পারি।
- [ ] **Featureless Surface**, **Barometer Propwash**, এবং **Swarm Separation** বুঝেছি।
- [ ] **৳০ হোম এক্সপেরিমেন্ট** সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 10: DIY ESP Flight Controller ও 250 Hz PID](../10-esp-flight-controller-and-telemetry/lesson-10-building-your-own-esp-mini-drone-firmware-and-pid-loop.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 12 (আসছে)` |
