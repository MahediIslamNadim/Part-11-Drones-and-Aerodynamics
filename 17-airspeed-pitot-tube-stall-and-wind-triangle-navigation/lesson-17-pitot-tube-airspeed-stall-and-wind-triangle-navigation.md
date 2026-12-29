# Lesson 17: Pitot Tube (Airspeed বনাম Groundspeed), Aerodynamic Stall ও Wind Triangle Navigation — উড়ন্ত বিমান বা Fixed-Wing ড্রোন বাতাসে থেমে না থেকেও হঠাৎ পড়ে যায় কেন?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে আপনি GPS Groundspeed বনাম True Airspeed-এর জীবন-মরণ পার্থক্য, Pitot-Static Tube-এর পদার্থবিজ্ঞান, Aerodynamic Stall (Critical Angle of Attack) থেকে বাঁচার কৌশল এবং তীব্র পাশ্ব-বাতাসে (Crosswind) Wind Triangle মেনে নিখুঁত ড্রোন নেভিগেশন করতে পারবেন।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-11-Drones-and-Aerodynamics` |
| **Difficulty Tier** | `Level 0: Kids → Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫৫ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 06: Fixed-Wing ও VTOL ড্রোন](../06-fixed-wing-and-vtol/lesson-06-quadcopter-vs-fixed-wing-vtol-and-aerodynamics-lift.md), [Lesson 13: Wind Shear ও সেফটি](../13-counter-uas-drone-acoustics-weather-and-safety-engineering/lesson-13-drone-acoustics-weather-aerodynamics-and-counter-uas-safety.md), [Lesson 16: Ground Effect ও VRS](../16-coaxial-rotors-ground-effect-and-vortex-ring-state/lesson-16-coaxial-rotors-ground-effect-and-vortex-ring-state.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-03-Core-Science` (Fluid Dynamics), `Part-07-PCB-and-Embedded` (`ESP` + Pressure Sensor), `Part-10-Robotics-Mechanics-Control` |
| **Audio / Visual লিংক** | [অডিও স্ক্রিপ্ট (Plain Text)](lesson-17-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ধরুন আপনার একটি দীর্ঘ-পাল্লার Fixed-Wing বা VTOL ড্রোন মাটির সাপেক্ষে ঘণ্টায় ৫০ কিমি বেগে (GPS Speed = 50 km/h) উড়ছে। হঠাৎ পেছন থেকে ঘণ্টায় ৪০ কিমি বেগে ঝোড়ো বাতাস (Tailwind) বইতে শুরু করল। GPS স্ক্রিনে দেখাচ্ছে ড্রোন এখনো ৫০ কিমি বেগে উড়ছে—কিন্তু পরমুহূর্তেই ডানা দুটি সমস্ত Lift হারিয়ে ড্রোনটি পাথরের মতো খাড়া নিচে আছড়ে পড়ল! GPS-এ ৫০ কিমি গতি থাকার পরও ড্রোনটা আকাশে ভেসে থাকতে পারল না কেন? আর বিমানের নাকের সামনে ছোট্ট একটা ধাতব নল (Pitot Tube) কীভাবে প্রাণ বাঁচায়?
* **প্রচলিত ভুল ধারণা (Common Myth):** নতুন ড্রোন পাইলটরা প্রায়ই মনে করেন “ড্রোনে তো ভালো GPS আছে, তাই Airspeed Sensor (Pitot Tube) লাগানোর দরকার কী?” অথবা ভাবেন “ইঞ্জিন বন্ধ হলেই কেবল বিমান Stall করে।” বাস্তবে **ডানা মাটিকে চেনে না—ডানা কেবল তার ওপর দিয়ে বয়ে যাওয়া বাতাসের গতি (Airspeed) চেনে!** আর Stall হওয়ার মূল কারণ কম গতি নয়, বরং **Critical Angle of Attack ($\alpha_{\text{crit}}$)** অতিক্রম করে যাওয়া—যেকোনো গতিতেই বিমান Stall করতে পারে!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরো তুমি একটি চলন্ত সিঁড়ি (Escalator) বা নদীর স্রোতের অনুকূলে নৌকা নিয়ে যাচ্ছ। নদী নিজেই যদি ঘণ্টায় ১০ কিমি বেগে বয়, আর তুমি বৈঠা না বেয়েই বসে থাকো, তবুও পাড়ের মানুষ দেখবে তোমার নৌকা ১০ কিমি বেগে যাচ্ছে (**Groundspeed**)। কিন্তু পানির সাপেক্ষে তোমার নৌকা একদম স্থির (**Water/Airspeed = 0**), তাই হালের কোনো কাজ হচ্ছে না! আকাশেও ঠিক তাই: বাতাস হলো সেই অদৃশ্য নদী। ডানার ওপর দিয়ে বাতাস পর্যাপ্ত জোরে না বইলে ডানা ড্রোনকে ধরে রাখতে পারে না। আর **Pitot Tube** হলো যেন চলন্ত গাড়ির জানালা দিয়ে হাত বের করে বাতাসের ধাক্কা অনুভব করা—হাতে যত জোরে বাতাস লাগছে, Airspeed তত বেশি!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো কাগজের প্লেন বানিয়ে ছুড়েছ? প্লেনটার নাকটা যদি খুব বেশি উপরের দিকে উঁচু করে ছুড়ে দাও, দেখবে ওটা একটু উঠেই হঠাৎ থেমে গিয়ে নাক নিচু করে ধপাস করে পড়ে যায়! একে বলে স্টল। বাতাস তখন ডানার পিঠ ছেড়ে আলাদা হয়ে যায়।"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

নিরাপদ উড্ডয়ন ও নেভিগেশনের তিনটি মৌলিক পদার্থবিজ্ঞান নিয়ম:

1. **Airspeed বনাম Groundspeed:**
   - **Groundspeed ($V_g$):** মাটির সাপেক্ষে ড্রোন কত দ্রুত চলছে (GPS এটি মাপে)।
   - **Airspeed ($V_a$):** আশেপাশের বাতাসের সাপেক্ষে ড্রোন কত দ্রুত চলছে (Pitot Tube এটি মাপে)।
   - যদি Headwind (সামনে থেকে বাতাস) থাকে, তবে $V_g = V_a - V_w$ (কম মাটি পার হলেও ডানায় প্রচুর Lift থাকে)। আর Tailwind (পেছন থেকে বাতাস) থাকলে $V_g = V_a + V_w$—এখানেই বিপদ! $V_g = 50\text{ km/h}$ হলেও যদি $V_w = 40\text{ km/h}$ পেছন থেকে বয়, তবে ডানার ওপর বাতাসের বেগ $V_a = 10\text{ km/h}$, যা Stall Speed-এর নিচে!
2. **Pitot-Static Tube কীভাবে কাজ করে (Bernoulli's Principle):**
   একটি Pitot Tube-এ দুটি ছিদ্র থাকে:
   - **সামনের ছিদ্র (Stagnation / Total Pressure, $P_t$):** সরাসরি বাতাসের ধাক্কা খায়, তাই এটি Static Pressure + বাতাসের গতি-চাপ (Dynamic Pressure, $q$) মাপে।
   - **পাশের ছিদ্র (Static Pressure, $P_s$):** শুধু আশেপাশের বাতাসের স্থির চাপ মাপে।
   একটি Differential Pressure Sensor (যেমন `MS4525DO`, যা `ESP`-এর `I2C` বাসে যুক্ত হয়) এই দুইয়ের পার্থক্য $\Delta P = P_t - P_s = \frac{1}{2}\rho V_a^2$ মেপে সরাসরি Airspeed বের করে!
3. **Aerodynamic Stall ও Wind Triangle (Crabbing):**
   - ডানা ও আগত বাতাসের মধ্যকার কোণকে বলে **Angle of Attack ($\alpha$)**। সাধারণত $\alpha \approx 15^\circ\text{–}18^\circ$ ছাড়িয়ে গেলে ডানার উপরের মসৃণ বায়ুপ্রবাহ (Boundary Layer) ভেঙে গিয়ে ঘূর্ণি তৈরি করে (Flow Separation)—ফলে হঠাৎ Lift ধপ করে কমে যায় এবং Drag বহুগুণ বেড়ে যায়। এটাই **Stall**।
   - **Wind Triangle:** যখন বাতাস পাশ (Crosswind) থেকে বয়, তখন সোজা উত্তরে যেতে চাইলে ড্রোনের নাককে কিছুটা বাতাসের দিকে বাঁকিয়ে (Crab Angle $\beta$) উড়তে হয়, যাতে বাতাসের ধাক্কা আর ড্রোনের গতির ভেক্টর যোগফল ঠিক লক্ষ্যবিন্দু বরাবর থাকে!

```mermaid
flowchart LR
    A["Oncoming Airflow (Airspeed Va)"] --> B["Pitot Tube Front Port (Total Pressure Pt)"]
    A --> C["Static Side Ports (Static Pressure Ps)"]
    B --> D["Differential Pressure Sensor (Delta P = Pt - Ps)"]
    C --> D
    D --> E["ESP Flight Controller (Calculate Va = sqrt(2*DeltaP/rho))"]
    E --> F{"Va < Stall Speed?"}
    F -- "Yes (Danger!)" --> G["Auto-Pitch Down + Throttle Up (Stall Recovery)"]
    F -- "No (Safe)" --> H["Wind Triangle Crab Angle Navigation"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **১. Pitot-Static Airspeed সমীকরণ (Incompressible Flow):**
  $$P_t - P_s = \frac{1}{2} \rho V_a^2 \implies V_a = \sqrt{\frac{2(P_t - P_s)}{\rho}}$$
  যেখানে সমুদ্রপৃষ্ঠে বায়ুর ঘনত্ব $\rho_0 \approx 1.225\text{ kg/m}^3$। উচ্চতা বাড়লে $\rho$ কমে যায়—তাই Pitot সেন্সর যা দেখায় তা হলো **Indicated Airspeed (IAS)**, আর প্রকৃত ঘনত্ব $\rho$ দিয়ে সংশোধন করলে পাওয়া যায় **True Airspeed (TAS)**। মজার বিষয় হলো, ডানার Lift-ও $\rho V^2$-এর সমানুপাতিক, তাই **Stall সবসময় একই IAS-এ ঘটে!**

* **২. Stall Speed ($V_{\text{stall}}$) সমীকরণ:**
  $$L = W = \frac{1}{2} \rho V_{\text{stall}}^2 S C_{L,\max} \implies V_{\text{stall}} = \sqrt{\frac{2 W}{\rho S C_{L,\max}}}$$
  এখানে $W$ হলো ড্রোনের ওজন (নিউটন), $S$ হলো ডানার ক্ষেত্রফল ($\text{m}^2$), এবং $C_{L,\max}$ হলো সর্বোচ্চ Lift Coefficient (সাধারণত $1.2\text{–}1.6$)। খেয়াল করুন: ড্রোনে ভারী ক্যামেরা বা ব্যাটারি চাপালে ($W$ বাড়লে) $V_{\text{stall}}$ বেড়ে যায়!

* **৩. Wind Triangle ও Crab Angle ($\beta$) সূত্র:**
  যদি পাশ্ব-বাতাসের উপাংশ $V_{\text{cross}}$ হয় এবং ড্রোনের Airspeed $V_a$ হয়, তবে সোজা পথে থাকতে প্রয়োজনীয় Crab Angle:
  $$\beta = \arcsin\left(\frac{V_{\text{cross}}}{V_a}\right)$$

* **৪. বায়ুগতি ও নেভিগেশন সেন্সরের তুলনামূলক টেবিল:**

| সেন্সর / প্যারামিটার | কী মাপে? | ড্রোনের কোন সিদ্ধান্তে অপরিহার্য? | প্রধান দুর্বলতা (Failure Mode) |
| :--- | :--- | :--- | :--- |
| **GPS / GNSS** | Groundspeed ($V_g$) ও অবস্থান | ওয়েপয়েন্ট নেভিগেশন, RTH | বাতাসের গতি জানে না; জ্যামিং বা ইনডোরে কাজ করে না |
| **Pitot-Static Tube** | Airspeed ($V_a$ / IAS) | Fixed-Wing/VTOL Stall প্রতিরোধ ও থ্রটল কন্ট্রোল | বরফ, বৃষ্টির পানি বা পোকা ঢুকে নল আটকে যাওয়া |
| **Barometer** | Static Pressure ($P_s$) → উচ্চতা | Altitude Hold | তাপমাত্রা ও আবহাওয়ার চাপ বদলালে Drift হয় |
| **AoA Vane / Sensor** | সরাসরি Angle of Attack ($\alpha$) | যাত্রীবাহী বিমান ও অ্যাডভান্সড UAV Stall সতর্কতা | যান্ত্রিক ক্ষতি (যেমন Boeing 737 MAX MCAS দুর্ঘটনা!) |

* **Python সিমুলেশন (Pitot Airspeed, Stall Speed ও Crosswind Crab Angle ক্যালকুলেটর):**

```python
import math

def pitot_airspeed(delta_p_pa, rho=1.225):
    # Differential Pressure (Pa) থেকে Airspeed (m/s)
    if delta_p_pa <= 0:
        return 0.0
    return math.sqrt(2.0 * delta_p_pa / rho)

def stall_speed(mass_kg, wing_area_m2, cl_max=1.35, rho=1.225):
    weight_n = mass_kg * 9.81
    return math.sqrt((2.0 * weight_n) / (rho * wing_area_m2 * cl_max))

def wind_triangle(airspeed_ms, course_deg, wind_speed_ms, wind_from_deg):
    # Crosswind ও Headwind উপাংশ থেকে Crab Angle ও Groundspeed নির্ণয়
    rel_rad = math.radians(wind_from_deg - course_deg)
    v_cross = wind_speed_ms * math.sin(rel_rad)
    v_head = wind_speed_ms * math.cos(rel_rad)
    if abs(v_cross) >= airspeed_ms:
        return None, None  # বাতাস ড্রোনের চেয়েও জোরে, পথে থাকা অসম্ভব!
    crab_rad = math.asin(v_cross / airspeed_ms)
    ground_speed = airspeed_ms * math.cos(crab_rad) - v_head
    return math.degrees(crab_rad), ground_speed

v_stall = stall_speed(mass_kg=2.5, wing_area_m2=0.35)
v_pitot = pitot_airspeed(delta_p_pa=180.0)  # 180 Pa সেন্সর রিডিং
crab, gs = wind_triangle(airspeed_ms=v_pitot, course_deg=0, wind_speed_ms=7.0, wind_from_deg=90)

print(f"২.৫ কেজি Fixed-Wing ড্রোনের Stall Speed : {v_stall:.2f} m/s ({v_stall*3.6:.1f} km/h)")
print(f"Pitot (180 Pa) অনুযায়ী Airspeed        : {v_pitot:.2f} m/s ({v_pitot*3.6:.1f} km/h)")
print(f"৯০° পাশ্ব-বাতাসে (7 m/s) Crab Angle     : {crab:.1f}° | Groundspeed: {gs:.2f} m/s")
```

* **Edge Cases ও Failure Modes (বাস্তবে কেন দুর্ঘটনা ঘটে?):**
  1. **Pitot Tube Icing / Blockage (Air France 447 ট্র্যাজেডি):** ২০০৯ সালে আটলান্টিকের ওপর Air France 447 বিমানের Pitot Tube বরফে জমে যাওয়ায় Airspeed রিডিং ভুল দেখায়, অটোপাইলট বন্ধ হয়ে যায় এবং পাইলটরা বিভ্রান্ত হয়ে নাক উঁচু করে রাখায় বিমানটি Deep Stall-এ পড়ে সাগরে বিধ্বস্ত হয়। এজন্য বড় বিমান ও পেশাদার UAV-তে **Heated Pitot Tube** এবং **Synthetic Airspeed (EKF Wind Estimator)** থাকে।
  2. **Spin (অসম Stall):** বাঁক নেওয়ার সময় (Banking) ভেতরের ডানা বাইরের ডানার চেয়ে ধীর চলে, ফলে ভেতরের ডানা আগে Stall করে এবং ড্রোন কর্কস্ক্রু-র মতো ঘুরতে ঘুরতে নিচে পড়ে (**Aerodynamic Spin**)।
  3. **Tailwind-এ RTH (Return-to-Home) ব্যাটারি ফাঁদ:** ড্রোন বাতাসের অনুকূলে গেলে Groundspeed দারুণ দেখায়, কিন্তু ফেরার পথে Headwind-এর মুখোমুখি হলে Groundspeed অর্ধেক হয়ে যায় এবং মাঝপথেই ব্যাটারি শেষ হয়ে ড্রোন হারিয়ে যায়!

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | ড্রোন নির্মাতা (খরচ কমাতে চায়), এভিয়েশন রেগুলেটর (শূন্য দুর্ঘটনা চায়) এবং পাইলট/অপারেটর (দ্রুত ও নিরাপদ মিশন চায়)। |
| **Dominant Strategy** | **Sensor Redundancy + Graceful Degradation**: Pitot Tube + GPS + IMU-কে EKF-এ ফিউশন করা, যাতে Pitot আটকে গেলেও ফ্লাইট কন্ট্রোলার সাথে সাথে Synthetic Airspeed-এ সরে গিয়ে নিরাপদে ল্যান্ড করতে পারে। |
| **Red-Ocean / Exploitation Trap** | সস্তা Fixed-Wing ড্রোন কিটে Pitot Tube বাদ দিয়ে শুধু GPS দিয়ে বিক্রি করা হয়। শান্ত বাতাসে তা ভালো উড়লেও প্রথম ঝোড়ো দিনে বা Tailwind-এ সেটি Stall করে ভেঙে যায়—কম দামের লোভে পুরো এয়ারফ্রেম ও ক্যামেরা হারাতে হয়। |
| **Second-Order Effects** | বিমান চলাচলের ইতিহাসে প্রতিটি বড় Pitot বা AoA ব্যর্থতা (যেমন AF447, 737 MAX) পুরো বিশ্বকে **Single-Point-of-Failure** নিষিদ্ধ করতে এবং Triple-Modular Redundancy (তিনটি স্বাধীন সেন্সরের ভোটিং) বাধ্যতামূলক করতে শিখিয়েছে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** পাখিরা কোনো Pitot Tube বা কম্পিউটার ছাড়াই ডানার পালকের সূক্ষ্ম স্নায়ু দিয়ে বাতাসের চাপ ও Angle of Attack অনুভব করে—স্টল হওয়ার আগেই পালক (Alula) মেলে ধরে বায়ুপ্রবাহ ঠিক রাখে! প্রকৃতির এই নিখুঁত ডিজাইন আমাদের সৃষ্টিকর্তার প্রজ্ঞার সামনে বিনয়ী করে।
* **নৈতিক সীমারেখা (Red Lines):** মানুষের জীবনের সাথে জড়িত কোনো এভিয়েশন বা ড্রোন সিস্টেমে খরচ বাঁচানোর জন্য নিরাপত্তা সেন্সর (যেমন দ্বিতীয় AoA বা Pitot Redundancy) বাদ দেওয়া বা ত্রুটি গোপন করা চরম অনৈতিক ও আমানতের খেয়ানত।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যখন কোনো হার্ডওয়্যার বা সফটওয়্যার প্রজেক্ট বানাই, তখন কি আমি শুধু “সব ঠিক থাকলে কী হবে” তা টেস্ট করি, নাকি “একটা সেন্সর নষ্ট হলে সিস্টেমটা কীভাবে নিরাপদে থামবে” তাও আগেভাগে ভেবে রাখি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:**
  - **Pitot Tube ↔ মানুষের রক্তচাপ ও শিরা-ধমনির প্রবাহ (Hemodynamics):** Bernoulli-র সেই একই চাপ-বেগ সমীকরণ ($P + \frac{1}{2}\rho v^2 = \text{const}$) দিয়ে ডাক্তাররা ডপলার আল্ট্রাসাউন্ডে হার্টের ভালভ কতটুকু সরু (Stenosis) হয়েছে তা মাপেন!
  - **Wind Triangle ↔ নদী পার হওয়ার নৌকা (Part 02 Vectors):** স্রোতের নদীতে সোজা ওপারে যেতে মাঝি যেমন নৌকার গলুই স্রোতের দিকে বাঁকিয়ে ধরেন, পাইলট আকাশে ঠিক সেই একই ভেক্টর যোগফল (Crab Angle) ব্যবহার করেন।
* **"What If?" চ্যালেঞ্জ:** ধরুন আপনি একটি `ESP`-ভিত্তিক সস্তা Fixed-Wing ড্রোন বানাচ্ছেন যাতে Pitot Tube নেই, কিন্তু আছে একটি GPS ও একটি পাওয়ার সেন্সর (মোটরের Current/RPM)। আপনি কি বৃত্তাকারে ১ বার চক্কর (360° Loiter) দিয়ে সর্বোচ্চ ও সর্বনিম্ন Groundspeed-এর পার্থক্য থেকে বাতাসের বেগ ও দিক বের করে নিতে পারবেন? (হ্যাঁ—এটাই ArduPilot-এর **Wind Estimation** কৌশল!)

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও `Feynman Test`):**
   - **কাগজের গ্লাইডার Stall ও Bernoulli টেস্ট (৳০):** (ক) একটি লম্বা সরু কাগজের ফালি ঠোঁটের নিচে ধরে ওপর দিয়ে ফুঁ দিন—কাগজটি নিচে না নেমে ওপরে উঠে আসবে (উপরের বাতাসের বেগ বেশি হওয়ায় চাপ কম)। (খ) একটি সাধারণ কাগজের প্লেন বানিয়ে প্রথমে সমান্তরালভাবে ছুড়ুন (মসৃণ গ্লাইড করবে), এরপর ঠিক ৩০°–৪০° কোণে নাক উঁচু করে ছুড়ুন—দেখবেন সেটি হঠাৎ ওপরে থেমে গিয়ে নাক নিচু করে ধপাস করে পড়ে যাচ্ছে! এটাই **Critical Angle of Attack Stall**। এবার একজন বন্ধুকে নদীর নৌকার উদাহরণ দিয়ে Airspeed বনাম Groundspeed বোঝান (`Feynman Test`)।
2. **Level 2–3 (Builder / Engineer):**
   - উপরের Python কোডটি ব্যবহার করে একটি ড্রোনের জন্য “Headwind Return-to-Home Safety Checker” বানান: ড্রোনটি $15\text{ m/s}$ Airspeed-এ উড়তে পারে এবং তার ব্যাটারি ২০ মিনিট চলে। যদি $8\text{ m/s}$ বাতাস বয়, তবে বাতাসের অনুকূলে ড্রোনটি সর্বোচ্চ কত কিমি দূর পর্যন্ত গিয়ে নিরাপদে ফেরত আসতে পারবে (Point of No Return)? পাশাপাশি `ESP`-এর সাথে `I2C` Differential Pressure Sensor (`MS4525DO`) কানেক্ট করে Airspeed ক্যালিব্রেশন করার ব্লক-ডায়াগ্রাম আঁকুন।
3. **PhD+ (Research & Invention):**
   - একটি Fixed-Wing UAV-তে Pitot Tube হঠাৎ ০ পা রিডিং দিতে শুরু করলে Extended Kalman Filter (EKF) কীভাবে GPS Groundspeed, Accelerometer এবং মোটরের Thrust Model ব্যবহার করে ৫০০ মিলিসেকেন্ডের মধ্যে **Pitot Fault Detection & Isolation (FDI)** সম্পন্ন করে Synthetic Airspeed-এ সুইচ করবে, তার গাণিতিক ইনোভেশন-টেস্ট ($\chi^2$ residual check) রূপরেখা তৈরি করুন।

## ৯. Self-Check Questions (নিজেকে যাচাই করুন)

1. **প্রশ্ন ১:** যদি একটি ড্রোনের Stall Speed হয় ৪০ km/h এবং সেটি পেছনের বাতাসে (Tailwind = 35 km/h) উড়তে থাকে, তবে আকাশে ভেসে থাকতে তার সর্বনিম্ন GPS Groundspeed কত হতে হবে?
   <details><summary>উত্তর দেখুন</summary>কমপক্ষে ৭৫ km/h-এর বেশি! কারণ $V_a = V_g - V_{\text{tail}} = 75 - 35 = 40\text{ km/h}$। এর নিচে নামলেই ডানায় Airspeed ৪০ km/h-এর কম হয়ে যাবে এবং ড্রোন Stall করবে।</details>
2. **প্রশ্ন ২:** Pitot-Static Tube-এ সামনের ছিদ্র ও পাশের ছিদ্র—দুটি আলাদা ছিদ্রের দরকার হয় কেন?
   <details><summary>উত্তর দেখুন</summary>সামনের ছিদ্র মাপে Total Pressure ($P_s + \frac{1}{2}\rho V^2$), আর পাশের ছিদ্র মাপে শুধু আশেপাশের Static Pressure ($P_s$)। দুটির পার্থক্য নিলে উচ্চতা বা আবহাওয়ার চাপ $P_s$ কাটাকাটি হয়ে যায় এবং শুধু বাতাসের গতিজনিত Dynamic Pressure ($\frac{1}{2}\rho V^2$) পাওয়া যায়।</details>
3. **প্রশ্ন ৩:** একটি ড্রোন যখন সোজা উত্তরে যেতে চায় কিন্তু পূর্ব দিক থেকে তীব্র বাতাস বয়, তখন ড্রোনটির নাক কোন দিকে ঘোরানো থাকবে?
   <details><summary>উত্তর দেখুন</summary>উত্তর-পূর্ব দিকে (বাতাসের উৎসের দিকে কিছুটা বাঁকানো — Crab Angle), যাতে বাতাসের পশ্চিমমুখী ধাক্কা কাটাকাটি হয়ে ড্রোন সোজা উত্তরে এগোতে পারে।</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (নদীর নৌকার উদাহরণ দিয়ে Airspeed বনাম Groundspeed বোঝাতে পারি)।
- [ ] Pitot-Static সমীকরণ, Stall Speed ও Wind Triangle Crab Angle-এর গণিত বুঝেছি।
- [ ] Pitot Icing, Tailwind RTH ফাঁদ ও Sensor Redundancy-র গুরুত্ব জানি।
- [ ] **৳০ কাগজের প্লেন Stall এক্সপেরিমেন্ট** বা Python সিমুলেশন সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 16: Ground Effect, Vortex Ring State (VRS) ও Coaxial Rotors](../16-coaxial-rotors-ground-effect-and-vortex-ring-state/lesson-16-coaxial-rotors-ground-effect-and-vortex-ring-state.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 18 (আসছে...)` |
