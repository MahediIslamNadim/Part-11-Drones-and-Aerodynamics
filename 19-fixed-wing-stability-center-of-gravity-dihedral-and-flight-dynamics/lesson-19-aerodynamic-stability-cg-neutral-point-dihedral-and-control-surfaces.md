# Lesson 19: Aerodynamic Stability (CG বনাম Neutral Point), Dihedral Angle ও Control Surfaces — কাগজের বিমানের নাক ভারী হলে সোজা ওড়ে, আর পেছন ভারী হলেই উল্টে পড়ে কেন?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে যেকোনো Fixed-Wing ড্রোন বা বিমান কীভাবে কম্পিউটার ছাড়াই প্রাকৃতিকভাবে সোজা থাকে, কেন **Center of Gravity (`CG`)** অবশ্যই **Neutral Point (`NP`)**-এর সামনে থাকতে হয়, এবং **Dihedral Angle** ও **Control Surfaces (Aileron, Elevator, Rudder)** কীভাবে বাতাসে ড্রোনকে নিয়ন্ত্রণ করে।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-11-Drones-and-Aerodynamics` |
| **Difficulty Tier** | `Level 0: Zero Intuition` -> `Level 3: Aerospace & Drone Engineer / PhD+` |
| **আনুমানিক সময়** | `৫০ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 06: Quadcopter, Fixed-Wing ও VTOL ড্রোন](../06-fixed-wing-and-vtol/lesson-06-quadcopter-vs-fixed-wing-vtol-and-aerodynamics-lift.md), [Lesson 17: Pitot Tube, Airspeed ও Stall](../17-airspeed-pitot-tube-stall-and-wind-triangle-navigation/lesson-17-pitot-tube-airspeed-stall-and-wind-triangle-navigation.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-03-Core-Science` (Torques & Aerodynamics), `Part-07-PCB-and-Embedded` (`ESP` Servo Mixing), `Part-17-CAD-and-Product-Design` (Airframe Layout) |
| **Audio / Visual লিংক** | [Lesson 19 Audio Script (Plain-Text বাংলা)](lesson-19-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ছোটবেলায় কাগজের বিমান বানিয়ে ছোড়ার সময় নিশ্চয়ই দেখেছ—কোনো কোনো বিমান সুন্দর সোজা গ্লাইড করে অনেক দূর চলে যায়, আবার কোনো বিমান ছুড়লেই নাক ওপরের দিকে তুলে ডিগবাজি খেয়ে (Flip) ধপ করে মাটিতে পড়ে যায়! কিন্তু বিমানটির নাকে একটি ছোট্ট পেপারক্লিপ আটকে দিলেই সেটি হঠাৎ জাদুর মতো সোজা উড়তে শুরু করে! পাইলটদের মধ্যে একটি বিখ্যাত প্রবাদ আছে: ***"A nose-heavy plane flies poorly; a tail-heavy plane flies ONCE!"*** অর্থাৎ নাক ভারী বিমান একটু কষ্টে ওড়ে, কিন্তু পেছন ভারী বিমান জীবনে মাত্র একবারই ওড়ে—তারপর ক্র্যাশ করে! কেন?
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই মনে করেন বিমানের ডানা একদম সমতল (Flat) হলেই সবচেয়ে ভালো ভারসাম্য থাকবে, আর ব্যাটারি বা ওজন বিমানের একদম মাঝখানে রাখাই সবচেয়ে নিরাপদ। আসলে ডানাকে সামান্য `V`-আকৃতিতে ওপরের দিকে কাত করে (**Dihedral Angle**) রাখলে বিমান নিজেই গড়িয়ে যাওয়া থেকে সোজা হয়ে যায়, আর ওজনের কেন্দ্র (**`CG`**) সবসময় ডানার সামনের এক-তৃতীয়াংশের কাছাকাছি (`25%–33%` Chord) রাখতে হয়!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** একটি **ব্যাডমিন্টন শাটলকক (Feather Shuttlecock)** বা তীরের (Arrow) কথা ভাবো! শাটলককের ভারী কর্কের মাথাটি থাকে সামনে, আর হালকা পালকগুলো থাকে পেছনে। তুমি শাটলককটিকে উল্টো করে ছুড়লেও বাতাস সাথে সাথে হালকা পালকগুলোকে পেছনে ঠেলে দিয়ে ভারী মাথাটিকে সামনে ঘুরিয়ে আনে। একটি Fixed-Wing ড্রোনও ঠিক একটি শাটলককের মতো! এর ভারী ব্যাটারি ও মোটর (`CG`) থাকে সামনে, আর পেছনের লেজ (`Tail Stabilizer`) পালকের মতো কাজ করে। দমকা বাতাস ড্রোনের নাক ওপরে তুলে দিলে লেজের বাতাসের ধাক্কা নাকটিকে আবার সোজা নিচে নামিয়ে আনে। কিন্তু ভারী জিনিস পেছনে থাকলে শাটলককটি উল্টে যাওয়ার মতোই ড্রোনটিও আকাশে ডিগবাজি খেয়ে পড়ে যায়!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো ব্যাডমিন্টন খেলার কর্কটিকে উল্টো দিক থেকে ছুড়ে দেখেছ? কী হয় বলো তো? বাতাসে ঘুরেই ভারী মাথাটা সামনে চলে আসে! বিমান আর ফিক্সড-উইং ড্রোনের বেলাতেও ঠিক একই নিয়ম কাজ করে। ব্যাটারিটা সামনে রাখলে বাতাসই ড্রোনকে সোজা করে দেয়, কিন্তু ব্যাটারি পেছনে চলে গেলে ড্রোন আর নিজেকে সামলাতে পারে না!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (Longitudinal Pitch Stability — `CG` বনাম `Neutral Point`):** বিমানের সমস্ত ওজন যে বিন্দুতে কাজ করে তাকে বলে **Center of Gravity (`CG`)**। আর বাতাসের লিফট পরিবর্তনের (দমকা হাওয়া বা Angle of Attack বাড়লে) মোট কেন্দ্র যে বিন্দুতে কাজ করে তাকে বলে **Neutral Point (`NP`)**।
   * যদি **`CG` থাকে `NP`-এর সামনে** ($x_{CG} < x_{NP}$), তবে হঠাৎ দমকা হাওয়া নাক ওপরে তুললে পেছনে থাকা `NP`-এ বাড়তি লিফট তৈরি হয়ে নাকটিকে আবার **নিচে নামিয়ে সোজা করে দেয়** (**Static Stability**)।
   * যদি **`CG` চলে যায় `NP`-এর পেছনে** ($x_{CG} > x_{NP}$), তবে নাক একটু ওপরে উঠলেই বাড়তি লিফট নাকটিকে আরও ওপরে ঠেলে দেয়—যার ফলে পজিটিভ ফিডব্যাক হয়ে বিমান উল্টে (`Stall` & `Flip`) পড়ে যায়!
2. **মৌলিক নিয়ম ২ (Roll Stability — Dihedral Angle-এর জাদু):** বিমানের দুই ডানা যদি হালকা `V`-আকৃতিতে ওপরের দিকে তোলা থাকে (`3°–7°` **Dihedral Angle**), তবে বিমানটি হঠাৎ ডান দিকে কাত (Roll) হলে বাতাস নিচের (ডান) ডানায় বেশি কোণে আঘাত করে। ফলে নিচের ডানায় লিফট বেড়ে গিয়ে ডানাটিকে আবার ওপরে তুলে বিমানকে নিজে থেকেই সোজা করে দেয়!
3. **মৌলিক নিয়ম ৩ (Yaw Stability — Weathercock Effect):** বিমানের পেছনে খাড়া লেজ (**Vertical Stabilizer / Fin**) থাকে। বিমানের নাক বাম দিকে ঘুরে গেলে বাতাস পেছনের খাড়া লেজে ধাক্কা দিয়ে নাকটিকে আবার বাতাসের দিকে সোজা করে দেয়—ঠিক যেমন ছাদের ওপরের মোরগ-আকৃতির বাতাস-নির্দেশক (Weathervane) ঘুরে যায়।
4. **মৌলিক নিয়ম ৪ (Control Surfaces — বিমানের ৩টি স্টিয়ারিং):**
   * **Ailerons** (ডানার বাইরের প্রান্তে, বিপরীত দিকে নড়ে) -> **Roll** নিয়ন্ত্রণ করে।
   * **Elevator** (পেছনের আনুভূমিক লেজে) -> **Pitch** (নাক ওঠানো-নামানো) নিয়ন্ত্রণ করে।
   * **Rudder** (পেছনের খাড়া লেজে) -> **Yaw** (ডানে-বামে মোড় নেওয়া) নিয়ন্ত্রণ করে।
   * ফ্লাইং উইং (Flying Wing) ড্রোনে আলাদা লেজ থাকে না; ডানার পেছনের দুটি ফ্ল্যাপ একসাথে উঠলে-নামলে `Elevator` আর বিপরীত দিকে নড়লে `Aileron` হিসেবে কাজ করে—একে বলে **Elevon Mixing**।

```mermaid
flowchart LR
    A["দমকা বাতাস (Upward Gust +5 deg)"] --> B["Angle of Attack বৃদ্ধি"]
    B --> C["Neutral Point (NP)-এ বাড়তি Lift"]
    C --> D{"CG কি NP-এর সামনে?"}
    D -->|"হ্যাঁ (Static Margin > 0)"| E["Restoring Nose-Down Torque (ড্রোন নিজেই সোজা হয়!)"]
    D -->|"না (Static Margin < 0)"| F["Divergent Nose-Up Torque (উল্টে ক্র্যাশ!)"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র:**
  ১. **স্ট্যাটিক মার্জিন (Static Margin — SM):**
  $$SM = \frac{x_{NP} - x_{CG}}{\bar{c}}$$
  যেখানে $\bar{c}$ হলো ডানার গড় প্রস্থ (Mean Aerodynamic Chord)। সাধারণ Fixed-Wing ড্রোনের জন্য নিরাপদ ও আদর্শ Static Margin হলো **`5%` থেকে `15%`** ($0.05 \le SM \le 0.15$)।

  ২. **পিচিং মোমেন্ট স্থিতিশীলতার শর্ত (Pitching Moment Slope):**
  $$C_{m_\alpha} = \frac{\partial C_m}{\partial \alpha} = - C_{L_\alpha} \cdot SM < 0$$
  স্থিতিশীল উড্ডয়নের জন্য $C_{m_\alpha}$ অবশ্যই **ঋণাত্মক (Negative)** হতে হবে—অর্থাৎ নাক ওপরে উঠলে ($\Delta \alpha > 0$) বিমানের ওপর একটি নাক-নিচে-নামানোর টর্ক ($\Delta C_m < 0$) তৈরি হতে হবে।

  ৩. **Elevon Mixing সূত্র (Flying Wing `ESP` ড্রোনের জন্য):**
  $$\text{Left\_Servo} = \text{Pitch\_Cmd} + \text{Roll\_Cmd}, \qquad \text{Right\_Servo} = -\text{Pitch\_Cmd} + \text{Roll\_Cmd}$$

* **CG অবস্থান অনুযায়ী ফ্লাইট আচরণের তুলনামূলক ছক:**

| CG অবস্থান (`%` Chord) | Static Margin (`SM`) | ফ্লাইট আচরণ | উপযুক্ত ব্যবহার |
| :--- | :--- | :--- | :--- |
| **`20%` (অতি সামনে)** | `+0.20` (Over-Stable) | নাক ভারী, টার্ন নিতে ধীর, অবতরণে নাক তোলা কঠিন | নতুন শিক্ষার্থীদের গ্লাইডার |
| **`30%` (আদর্শ জোন)** | **`+0.10` (Ideal)** | **নিজে থেকেই সোজা হয়, আবার দ্রুত ও মসৃণভাবে ঘোরে** | **অধিকাংশ Fixed-Wing ও ম্যাপিং ড্রোন** |
| **`40%` (`NP`-এর ওপর)** | `0.00` (Neutral) | কোনো প্রাকৃতিক স্থিতিশীলতা নেই, যেদিকে ছাড়বে সেদিকেই যাবে | কেবল অ্যাক্রোব্যাটিক স্টান্ট প্লেন |
| **`50%` (পেছন ভারী)** | `-0.10` (Unstable!) | মুহূর্তেই নাক তুলে স্টল ও ক্র্যাশ! কম্পিউটার ছাড়া ওড়ানো অসম্ভব | কেবল Fly-by-Wire ফাইটার জেট (`F-16`, `F-22`) |

* **কোড / হার্ডওয়্যার / সিস্টেম ডিজাইন (যাচাইকৃত Python সিমুলেশন):**

```python
import math

def fixed_wing_stability_sim():
    # Small Fixed-Wing Drone (Wing chord c = 0.22 m, Neutral Point x_NP = 0.088 m = 40% chord)
    chord = 0.22          # meters (22 cm)
    x_np = 0.40 * chord   # 8.8 cm from leading edge
    cl_alpha = 4.8        # lift curve slope per radian
    alpha_gust_deg = 5.0  # upward wind gust increases AoA by +5 deg
    alpha_rad = math.radians(alpha_gust_deg)

    print("=== Fixed-Wing Static Margin & Gust Response (Chord = 22 cm, NP = 40%) ===")
    for cg_pct in [20, 30, 40, 50]:
        x_cg = (cg_pct / 100.0) * chord
        sm = (x_np - x_cg) / chord  # Static Margin = (x_NP - x_CG) / chord
        # Pitching moment slope: Cm_alpha = -CL_alpha * SM
        cm_alpha = -cl_alpha * sm
        delta_cm = cm_alpha * alpha_rad
        if sm > 0.15:
            status = "OVER-STABLE (Nose-heavy, sluggish)"
        elif sm >= 0.05:
            status = "IDEAL STABLE (Self-correcting!)"
        elif abs(sm) < 1e-6:
            status = "NEUTRAL (Zero restoring force)"
        else:
            status = "UNSTABLE! (Tail-heavy -> flips!)"
        print(f"CG at {cg_pct:2d}% chord -> SM = {sm:+.2f} | dCm (+5 deg gust) = {delta_cm:+.3f} | {status}")

fixed_wing_stability_sim()
```

**সিমুলেশনের বাস্তব আউটপুট (Verified Output):**
```text
=== Fixed-Wing Static Margin & Gust Response (Chord = 22 cm, NP = 40%) ===
CG at 20% chord -> SM = +0.20 | dCm (+5 deg gust) = -0.084 | OVER-STABLE (Nose-heavy, sluggish)
CG at 30% chord -> SM = +0.10 | dCm (+5 deg gust) = -0.042 | IDEAL STABLE (Self-correcting!)
CG at 40% chord -> SM = +0.00 | dCm (+5 deg gust) = -0.000 | NEUTRAL (Zero restoring force)
CG at 50% chord -> SM = -0.10 | dCm (+5 deg gust) = +0.042 | UNSTABLE! (Tail-heavy -> flips!)
```
ফলাফলটি একদম স্পষ্ট! `CG` যখন ডানার সামনের প্রান্ত থেকে `30%` দূরে (`SM = +0.10`), তখন `+5°` দমকা হাওয়া লাগলে `-0.042` ঋণাত্মক (Nose-Down) মোমেন্ট তৈরি হয়ে ড্রোনকে নিজে থেকেই সোজা করে ফেলে। কিন্তু `CG` পেছনে সরে `50%`-এ গেলেই (`SM = -0.10`) মোমেন্টটি ধনাত্মক (`+0.042`) হয়ে নাককে আরও ওপরে তুলে ড্রোনকে উল্টে দেয়!

* **Edge Cases ও Failure Modes:**
  1. **অতিরিক্ত Dihedral -> Dutch Roll:** ডানা খুব বেশি ওপরের দিকে বাঁকালে বিমান রোল আর ইয়াও (Yaw)-এর মধ্যে দুলুনিতে (`Dutch Roll`) পড়ে যায়—পাখির মতো এদিক-ওদিক দুলতে থাকে।
  2. **ফ্লাইট চলাকালীন CG সরে যাওয়া:** কৃষি স্প্রে ড্রোন বা কার্গো ড্রোনে তরল ওষুধ বা পার্সেল যদি সঠিকভাবে `CG`-এর ওপর বসানো না থাকে, তবে ট্যাংক খালি হওয়ার সাথে সাথে `CG` পেছনে সরে গিয়ে ড্রোন হঠাৎ অস্থিতিশীল হয়ে যেতে পারে!
  3. **Control Reversal:** উচ্চ গতিতে দুর্বল প্লাস্টিক/ফোম ডানা বাতাসের চাপে মুচড়ে গেলে Aileron উল্টো দিকে কাজ করতে পারে—তাই ডানার ভেতর অবশ্যই **Carbon Fiber Spar** দেওয়া হয়।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | যাত্রীবাহী বিমান ও ম্যাপিং ড্রোন (সর্বোচ্চ স্থিতিশীলতা ও নিরাপত্তা চায়) বনাম ফাইটার জেট ডিজাইনার (বজ্রগতিতে মোড় নেওয়া বা Maneuverability চায়)। |
| **Dominant Strategy** | যেকোনো `DIY Fixed-Wing` ড্রোন ওড়ানোর আগে আঙুলের ডগায় ডানার `25%–30%` Chord-এ ব্যালেন্স করে `CG` চেক করা—এতে ১ মিনিটের চেকিংয়ে ১০০% প্রথম-ফ্লাইট ক্র্যাশ এড়ানো যায়। |
| **Red-Ocean / Exploitation Trap** | অনেকেই ভাবেন শক্তিশালী `Flight Controller` বা `PID` থাকলেই যেকোনো ভারসাম্যহীন ড্রোন ওড়ানো যাবে। আসলে `CG` পেছনে থাকলে সার্ভো মোটর ১০০% ঘুরেও ড্রোনকে উল্টে যাওয়া থেকে বাঁচাতে পারে না! |
| **Second-Order Effects** | **Relaxed Static Stability** (ইচ্ছাকৃতভাবে কিছুটা অস্থিতিশীল করে সুপার-ফাস্ট কম্পিউটার দিয়ে সামলানো) কৌশলটিই `F-16`-এর মতো আধুনিক যুদ্ধবিমানকে অকল্পনীয় ক্ষিপ্রতা দিয়েছে—যেখানে কম্পিউটার প্রতি সেকেন্ডে শত শত বার কন্ট্রোল সারফেস নাড়িয়ে বিমানকে সোজা রাখে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** আকাশের চিল বা ঈগল পাখি কোনো কম্পিউটার, `IMU` বা ক্যালকুলেটর ছাড়াই বাতাসের দমকা হাওয়া অনুভব করে মুহূর্তেই তার ডানার `Dihedral` কোণ ও লেজের পালক ছড়িয়ে-গুটিয়ে ভারসাম্য রক্ষা করে। স্থিতিশীলতার (Balance/Mizan) এই সূত্র সমগ্র মহাবিশ্বেই বিস্তৃত।
* **নৈতিক সীমারেখা (Red Lines):** কোনো Fixed-Wing ড্রোন জনবসতি বা রাস্তার ওপর পরীক্ষা করা উচিত নয়—কারণ একটি মাত্র `CG` ভুলের কারণে ড্রোন নিয়ন্ত্রণ হারিয়ে নিরীহ মানুষের গায়ে পড়ে মারাত্মক দুর্ঘটনা ঘটাতে পারে। সর্বদা ফাঁকা মাঠে প্রি-ফ্লাইট `CG` ও কন্ট্রোল ডিরেকশন চেক করে ওড়াতে হবে।
* **আত্মমূল্যায়ন প্রশ্ন:** আমার ব্যক্তিগত জীবনেও কি আমি অপ্রয়োজনীয় ভারসাম্যহীনতা (অতিরিক্ত আবেগ বা তাড়াহুড়ো) ঝেড়ে ফেলে সঠিক ভারকেন্দ্র (`CG`)—অর্থাৎ নীতি, ধৈর্য ও দায়িত্ববোধের ওপর স্থির থাকি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** **উড়োজাহাজের `Static Margin` + ফাইন্যান্স/জীবনের Stability vs Agility ট্রেড-অফ!** খুব বেশি `Static Margin` (Over-Stable) যেমন বিমানকে নিরাপদ করলেও ধীরগতির ও অনমনীয় বানিয়ে দেয়, তেমনি `Negative Static Margin` দেয় চরম গতি কিন্তু সামান্য ভুলেই ধ্বংস! সেরা প্রকৌশলী ও সেরা সিদ্ধান্তগ্রহীতারা সবসময় **আদর্শ মধ্যম পন্থা (`Sweet Spot: +5% to +15%`)** বেছে নেন।
* **`ESP` সংযোগ (DIY Elevon Mixer + Auto-Level):** একটি মাত্র **`ESP`** + একটি `MPU6050` (`IMU`) + ২টি `SG90` সার্ভো মোটর দিয়ে তুমি একটি সস্তা থার্মোকল/ফোমবোর্ড ফ্লাইং উইংয়ের জন্য পূর্ণাঙ্গ **Elevon Mixer ও Auto-Stabilizer** বানাতে পারো—যেখানে `ESP` প্রতি `4 ms` (`250 Hz`) পরপর টিল্ট মেপে সার্ভো ঘুরিয়ে ড্রোনকে বাতাসে স্থির রাখবে!
* **"What If?" চ্যালেঞ্জ:** যদি একটি কৃষি-ম্যাপিং Fixed-Wing ড্রোনের ব্যাটারি ট্রে একটি ছোট `ESP`-চালিত স্ক্রু-স্লাইডারের ওপর বসানো হয়, যাতে বাতাসের গতি বা পেলোড বদলালেই ড্রোনটি আকাশে উড়তে উড়তেই নিজের `CG` স্বয়ংক্রিয়ভাবে সামনে-পেছনে সরিয়ে `Static Margin` নিখুঁত রাখে—তবে এর ফ্লাইট টাইম ও স্থায়িত্ব কতটা বাড়বে?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট — কাগজের বিমানের `CG` ও `Dihedral` ল্যাব):**
   * একটি সাধারণ `A4` কাগজ দিয়ে একটি ক্লাসিক **Dart Paper Airplane** বানাও।
   * **পরীক্ষা ১ (Tail-Heavy):** বিমানটির **পেছনের লেজে** ২টি পেপারক্লিপ (বা সামান্য ক্লে/টেপ) আটকে ছুড়ে দাও। দেখবে বিমানটি নাক ওপরের দিকে তুলে স্টল করে উল্টে পড়ে যাবে (`SM < 0`)!
   * **পরীক্ষা ২ (Nose-Heavy / Ideal CG):** এবার সেই পেপারক্লিপগুলো খুলে বিমানের **নাকে** লাগিয়ে ছুড়ে দাও। দেখবে বিমানটি তীরের মতো মসৃণ গ্লাইড করে ঘরের এক প্রান্ত থেকে অন্য প্রান্তে চলে যাবে (`SM > 0`)!
   * **পরীক্ষা ৩ (Dihedral Test):** ডানা দুটিকে নিচের দিকে বাঁকিয়ে (`Anhedral`) একবার এবং সামান্য `V`-আকৃতিতে ওপরের দিকে বাঁকিয়ে (`Dihedral`) আরেকবার ছোড়ো—সরাসরি দেখতে পাবে `Dihedral` কীভাবে বিমানটিকে গড়িয়ে যাওয়া থেকে বাঁচায়!
   * **Feynman Test:** এই ৩টি ফ্লাইট দেখিয়ে কাউকে সহজ ভাষায় বুঝিয়ে দাও—কেন *"Tail-heavy plane flies once"*।
2. **Level 2–3 (Builder / Engineer):**
   * উপরের Python কোডটি পরিবর্তন করে একটি **Swept Flying Wing** (`chord = 0.30 m`, `NP = 35%`) এবং একটি **Long-Range Glider** (`chord = 0.18 m`, `NP = 45%`)-এর জন্য আদর্শ `CG` অবস্থান (সেন্টিমিটারে) বের করো।
   * `ESP`-এ দুটি সার্ভো সংযুক্ত করে `Elevon Mixing` ফর্মুলা (`L = Pitch + Roll`, `R = -Pitch + Roll`) কোড করে সিরিয়াল মনিটরে টেস্ট করো।
3. **PhD+ (Research & Invention):**
   * **Longitudinal Dynamic Modes**—অর্থাৎ ধীরগতির **Phugoid Oscillation** (উচ্চতা ও গতির ঢেউ) বনাম দ্রুতগতির **Short-Period Pitch Oscillation** কীভাবে বিমানের `CG` এবং লেজের আয়তন (`Tail Volume Coefficient`, $V_H$) দ্বারা নিয়ন্ত্রিত হয়, তা বিশ্লেষণ করো।

## ৯. Self-Check Questions (নিজেকে যাচাই করো)

১. **প্রশ্ন:** একটি Fixed-Wing ড্রোনকে প্রাকৃতিকভাবে স্থিতিশীল (Statically Stable) হতে হলে `CG` এবং `Neutral Point (NP)`-এর সম্পর্ক কী হতে হবে?
<details>
<summary>উত্তর দেখো</summary>
`CG` অবশ্যই `Neutral Point (NP)`-এর সামনে থাকতে হবে ($x_{CG} < x_{NP}$), যাতে Static Margin ধনাত্মক (সাধারণত `5%–15%`) হয় এবং দমকা হাওয়ায় নাক উঠলে ড্রোন নিজে থেকেই নাক নামিয়ে সোজা হতে পারে।
</details>

২. **প্রশ্ন:** ডানায় সামান্য `Dihedral Angle` (`V`-আকৃতি) রাখলে কোন অক্ষের স্থিতিশীলতা বাড়ে?
<details>
<summary>উত্তর দেখো</summary>
**Roll Stability** বাড়ে। ড্রোন একপাশে কাত হলে নিচের ডানায় বাতাস বেশি কোণে লেগে বাড়তি লিফট তৈরি করে, যা ডানাটিকে আবার সোজা করে তোলে।
</details>

৩. **প্রশ্ন:** ফ্লাইং উইং (Flying Wing) ড্রোনে আলাদা `Elevator` ও `Aileron` না থাকা সত্ত্বেও সেটি কীভাবে Pitch ও Roll নিয়ন্ত্রণ করে?
<details>
<summary>উত্তর দেখো</summary>
**Elevon Mixing** ব্যবহার করে—ডানার পেছনের দুটি ফ্ল্যাপ একই সাথে ওপরে-নিচে নড়ে `Elevator` (Pitch) হিসেবে, আর বিপরীত দিকে নড়ে `Aileron` (Roll) হিসেবে কাজ করে।
</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] কাগজের বিমান ও পেপারক্লিপ দিয়ে ৳০ `CG` ও `Dihedral` পরীক্ষা করে `Feynman Test` পাস করেছি।
- [ ] `Center of Gravity (CG)`, `Neutral Point (NP)`, `Static Margin` ও `Dihedral Angle`-এর মূল যুক্তি বুঝেছি।
- [ ] Python সিমুলেশন চালিয়ে `CG = 30%` (আদর্শ) বনাম `CG = 50%` (উল্টে পড়া) যাচাই করেছি।
- [ ] `Game Theory` এবং নিরাপদ ফ্লাইট-টেস্টিংয়ের নৈতিক সীমারেখা বুঝেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 18: Autonomous Obstacle Avoidance, Potential Fields, A* ও RRT*](../18-autonomous-obstacle-avoidance-potential-fields-and-rrt-star/lesson-18-autonomous-obstacle-avoidance-potential-fields-and-rrt-star.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 20 (আসছে)` |
