# 🎣 NEWSOYES — Roblox Auto Fishing Macro (AHK)

<div align="center">

![AutoHotkey](https://img.shields.io/badge/Language-AutoHotkey%20v1.1-334455?style=for-the-badge&logo=autohotkey)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows)
![Target](https://img.shields.io/badge/Target-Roblox-black?style=for-the-badge&logo=roblox)
![Detection](https://img.shields.io/badge/Method-PixelSearch%20%26%20Dynamic%20Scaling-brightgreen?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

**High-performance, pixel-based automated fishing macro for Roblox games (e.g., Fisch / Fishing Simulators). Features dual shake minigame handling, real-time dynamic bar stabilization, and full on-screen HUD tooltips.**

*มาโครตกปลาอัตโนมัติความเร็วสูงสำหรับ Roblox ทำงานด้วยระบบตรวจจับสีพิกเซล (PixelSearch) พร้อมระบบคำนวณหลอดจับปลาแบบไดนามิก รองรับทั้งโหมดคลิกและเนวิเกชัน พร้อมคำอธิบายภาษาไทยและอังกฤษ*

</div>

---

## 📑 Table of Contents / สารบัญ

* [English Documentation](#-english-documentation)
  * [Overview](#-overview)
  * [Key Features](#-key-features)
  * [Workflow Architecture](#-workflow-architecture)
  * [Hotkey Controls](#-hotkey-controls)
  * [Recommended In-Game Settings](#-recommended-in-game-settings)
  * [Prerequisites & Installation](#-prerequisites--installation)
  * [Configuration Breakdown](#-configuration-breakdown)
  * [Troubleshooting & Calibration](#-troubleshooting--calibration)
* [เอกสารภาษาไทย](#-เอกสารภาษาไทย)
  * [ภาพรวมการทำงาน](#-ภาพรวมการทำงาน)
  * [คุณสมบัติเด่น](#-คุณสมบัติเด่น)
  * [แผนผังการทำงาน](#-แผนผังการทำงาน)
  * [ปุ่มลัดการควบคุม](#-ปุ่มลัดการควบคุม)
  * [การตั้งค่าภายในเกมที่แนะนำ](#-การตั้งค่าภายในเกมที่แนะนำ)
  * [ขั้นตอนการติดตั้งและรันสคริปต์](#-ขั้นตอนการติดตั้งและรันสคริปต์)
  * [คู่มือปรับแต่งตัวแปร (Configuration)](#-คู่มือปรับแต่งตัวแปร-configuration)
  * [การแก้ไขปัญหาเบื้องต้น](#-การแก้ไขปัญหาเบื้องต้น)
* [⚠️ Disclaimer & Credits](#️-disclaimer--credits)

---

# 🇬🇧 English Documentation

## 🌟 Overview

The **NEWSOYES Roblox Auto Fishing Macro** is an advanced AutoHotkey (v1.1) automation tool designed to eliminate manual grinding in Roblox fishing games. 

Unlike basic timed clickers, this script reads real-time screen pixels using `PixelSearch` and adapts to your current resolution through mathematically calibrated coordinates ($2560 / \text{Width}$). It controls the entire fishing loop: **Casting Rod $\rightarrow$ Shaking Phase $\rightarrow$ Bar Reeling Minigame $\rightarrow$ Auto-Recasting**.

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🔄 **Dual Shake Mechanics** | Toggle between **Navigation Mode** (virtual keyboard clicks `\`, `S`, `Enter` for zero mouse interference) and **Click Mode** (detects white circles on screen). |
| 🎚️ **Dynamic Bar Stabilization** | Automatically calculates the width and offset of the catch bar, adapting hold/release timings for smooth tracking. |
| 📐 **Resolution Scaling** | Calibrated to scale coordinate offsets automatically across different monitor resolutions (baseline: $2560\text{px}$). |
| 📊 **Real-Time HUD Tooltip** | Displays live hold/release milliseconds, failsafe timers, tracking pins, and current modes directly beside your game client. |
| 🛡️ **Built-in Failsafes** | Timeout monitors (`NavigationFailsafeTimer`, `ClickFailsafeTimer`) auto-reset the cycle if a bite or shake is missed. |

---

## 🔄 Workflow Architecture

```
                 [ Press 'P' to Start ]
                           │
                           ▼
               [ Cast Fishing Rod ]
               (Hold LClick: 500ms)
                           │
                           ▼
             ┌─────────────┴─────────────┐
             ▼                           ▼
     [ Shake: Navigation ]        [ Shake: Click ]
     (UI Select '\' + S + Enter)  (PixelSearch White Circles)
             │                           │
             └─────────────┬─────────────┘
                           │
                           ▼
          [ Bar Minigame: Pixel Detection ]
         ├─ Detect Fish Bar (0x5B4B43)
         ├─ Detect White Bar (0xFFFFFF)
         └─ Fallback: Detect Arrow (0x878584)
                           │
                           ▼
            [ Dynamic Math Timing Loop ]
       Hold / Release LButton based on Offset
                           │
                           ▼
            [ Catch Finished / Fish Lost ]
             Wait RodRecastDelay (2000ms)
                           │
                           └────────► Loop back to [ Cast Rod ]
```

---

## ⌨️ Hotkey Controls

| Hotkey | Action | Notes |
| :---: | :--- | :--- |
| <kbd>P</kbd> | **Start Macro** | Initiates the fishing loop immediately |
| <kbd>O</kbd> | **Reload Script** | Refreshes configuration and halts active execution |
| <kbd>M</kbd> | **Exit Macro** | Terminates AutoHotkey completely |

---

## 🎮 Recommended In-Game Settings

For `PixelSearch` to recognize game elements accurately, align your client with the following settings:

1. **Window Mode:** Run Roblox in **Fullscreen** (<kbd>F11</kbd>).
2. **Saturation & Brightness:** Disable external shader filters, shaders, and turn down high brightness/saturation mods.
3. **Camera Perspective:** Shift into third-person or top-down view looking at the water without UI clutter blocking the bar zone.
4. **Navigation UI Mode (If using Navigation Shake):**
   * Ensure Roblox UI Navigation is enabled in settings.
   * Default toggle key configured is `\` (Backslash).

---

## 📦 Prerequisites & Installation

1. **Install AutoHotkey v1.1:**
   * Download and install **AutoHotkey v1.1** (Deprecated/v1.1 Classic) from [autohotkey.com](https://www.autohotkey.com/). *(Note: This script uses v1 syntax; v2 is not compatible without translation).*
2. **Save the Script:**
   * Save the code into a file named `fishing_macro.ahk`.
3. **Run as Administrator:**
   * Right-click `fishing_macro.ahk` $\rightarrow$ Select **Run as administrator** (allows simulated inputs into Roblox).
4. **Focus Roblox:**
   * Tab into Roblox and press <kbd>P</kbd> to start.

---

## ⚙️ Configuration Breakdown

You can customize the top section of the script to fit your equipment and preferences:

```autohotkey
;======    General Settings    ======;
RodRecastDelay := 2000          ; Delay (ms) before recasting after catching
HoldRodCastDuration := 500      ; Charge time (ms) for casting line

;======    Shake Settings      ======;
ShakeMode := "Navigation"       ; "Navigation" (recommended) or "Click"
NavigationKey := "\"            ; Key used to activate Roblox UI Navigation
NavigationFailsafeTimer := 20   ; Seconds before forcing reset if stuck in shake

;======    Bar Minigame Tuning ======;
AutoBarSizeMultiplier := true   ; Automatically scales hold length based on bar size
StableLowestDelay := 20         ; Minimum mouse hold duration (ms)
StableHighestDelay := 200       ; Maximum mouse hold duration (ms)
RightStableMultiplier := 1.3    ; Sensitivity pulling bar right
LeftStableMultiplier := 1.0     ; Sensitivity pulling bar left
```

---

## 🔧 Troubleshooting & Calibration

* **The macro casts but does not shake:**
  * If using `Navigation`, check if your keyboard layout uses `\` for UI Navigation. If not, rebind `NavigationKey`.
  * If using `Click`, ensure white circles are visible on your screen and increase `WhiteCircleColorTolerance` slightly (e.g., from `1` to `3`).
* **The reeling bar misses the fish:**
  * Check your in-game graphics level (Level 1–3 recommended to reduce particle distortion).
  * Adjust `IncreaseIfCantFindFishBar` (default `2`) up to `5` if lighting changes cause miss-detection.
* **Roblox does not receive clicks:**
  * Always make sure the script is launched with **Run as administrator**.

---

# 🇹🇭 เอกสารภาษาไทย

## 🌟 ภาพรวมการทำงาน

**NEWSOYES Roblox Auto Fishing Macro** คือสคริปต์ช่วยเล่นอัตโนมัติสำหรับเกมตกปลาบนแพลตฟอร์ม Roblox (เช่น Fisch, Fishing Simulator) พัฒนาด้วยโปรแกรม AutoHotkey (AHK v1.1)

บอทตัวนี้ทำงานด้วยการสแกนหาเม็ดสีบนหน้าจอจริง (`PixelSearch`) และคำนวณตำแหน่งตามสัดส่วนความละเอียดหน้าจอ ($2560 / \text{Width}$) โดยอัตโนมัติ ทำให้ทำงานได้แม่นยำกว่ามาโครคลิกตามจังหวะเวลาทั่วไป ครอบคลุมตั้งแต่: **เหวี่ยงเบ็ด $\rightarrow$ แก้เกมเขย่า (Shake) $\rightarrow$ ดึงหลอดประคองปลา (Reel Bar) $\rightarrow$ เหวี่ยงเบ็ดรอบใหม่**

---

## ✨ คุณสมบัติเด่น

| คุณสมบัติ | รายละเอียด |
| :--- | :--- |
| 🎯 **ระบบ Shake 2 โหมด** | สลับได้ระหว่าง **Navigation** (กดปุ่มคีย์บอร์ด `\`, `S`, `Enter` โดยไม่ต้องขยับเมาส์) หรือ **Click** (คลิกวงกลมสีขาวอัตโนมัติ) |
| ⚖️ **ระบบคำนวณแรงดึงแบบไดนามิก** | คำนวณระยะห่างระหว่างจุดปลา (`0x5B4B43`) และแถบสีขาว (`0xFFFFFF`) แบบเรียลไทม์ เพื่อกด/ปล่อยเมาส์อย่างนุ่มนวล |
| 🖥️ **ปรับสเกลตามความละเอียดจอ** | มีตัวแปร `ResolutionScaling` คำนวณความกว้างจอเทียบกับ $2560\text{px}$ อัตโนมัติ |
| 🪟 **HUD แสดงสถานะแบบเรียลไทม์** | มี Tooltip บอกสถานะการทำงาน, เวลาที่กดค้าง (Hold ms), เวลาที่ปล่อย (Release ms) และตัวนับ Failsafe |
| ⏱️ **ระบบป้องกันค้าง (Failsafe)** | หากเกิดข้อผิดพลาด ปลากัดไม่ติด หรือสแกนไม่เจอ จะรีเซ็ตเพื่อเริ่มตกใหม่ภายในเวลาที่กำหนด |

---

## 🔄 แผนผังการทำงาน

```
                 [ กดปุ่ม 'P' เพื่อเริ่ม ]
                           │
                           ▼
                 [ เหวี่ยงเบ็ดตกปลา ]
               (กดคลิกซ้ายค้าง: 500ms)
                           │
                           ▼
             ┌─────────────┴─────────────┐
             ▼                           ▼
     [ Shake: Navigation ]        [ Shake: Click ]
     (กดปุ่ม '\' + S + Enter)     (ตรวจหาและคลิกวงกลมสีขาว)
             │                           │
             └─────────────┬─────────────┘
                           │
                           ▼
          [ มินิเกมหลอดปลา: ตรวจจับสีพิกเซล ]
         ├─ หาตำแหน่งตัวปลา (0x5B4B43)
         ├─ หาแถบสีขาวประคองปลา (0xFFFFFF)
         └─ กรณีสำรอง: หาตำแหน่งลูกศร (0x878584)
                           │
                           ▼
            [ คำนวณเวลาการคลิกเมาส์ ]
          กดคลิกซ้ายค้าง / ปล่อยเมาส์ตามระยะห่าง
                           │
                           ▼
               [ ตกปลาสำเร็จ / จบรอบ ]
               หน่วงเวลา RodRecastDelay (2000ms)
                           │
                           └────────► วนลูปกลับไป [ เหวี่ยงเบ็ด ]
```

---

## ⌨️ ปุ่มลัดการควบคุม

| ปุ่มลัด | ฟังก์ชัน | รายละเอียด |
| :---: | :--- | :--- |
| <kbd>P</kbd> | **เริ่มทำงาน (Start)** | สั่งให้มาโครเริ่มลูปการตกปลาทันที |
| <kbd>O</kbd> | **รีโหลด (Reload)** | โหลดการตั้งค่าสคริปต์ใหม่ และหยุดการทำงานรอบปัจจุบัน |
| <kbd>M</kbd> | **ปิดโปรแกรม (Exit)** | ปิดโปรแกรม AutoHotkey ทันที |

---

## 🎮 การตั้งค่าภายในเกมที่แนะนำ

เพื่อให้ระบบสแกนสี (`PixelSearch`) ทำงานได้แม่นยำ $100\%$ ควรตั้งค่าดังนี้:

1. **หน้าจอเกม:** เปิดแบบ **เต็มหน้าจอ (Fullscreen)** โดยกดปุ่ม <kbd>F11</kbd>
2. **กราฟิกและแสง:**
   * ปิด Shader หรือฟิลเตอร์เร่งสี (Saturation)
   * ตั้งค่าความสว่าง (Brightness) เป็นค่ามาตรฐาน
   * ปรับกราฟิกใน Roblox ลงมาประมาณระดับ 1–3 เพื่อป้องกันเอฟเฟกต์หมอก/แสงรบกวนสีหลอดตกปลา
3. **มุมกล้อง:** ซูมเข้าตัวละครหรือมองลงพื้นน้ำในมุมที่ไม่ให้แถบ UI อื่นๆ บังหลอดตกปลา
4. **โหมด Navigation (หากเลือก ShakeMode เป็น Navigation):**
   * ตรวจสอบว่าปุ่ม UI Navigation ของ Roblox เปิดใช้งานอยู่ (ค่าเริ่มต้นในสคริปต์คือปุ่ม `\`)

---

## 📦 ขั้นตอนการติดตั้งและรันสคริปต์

1. **ติดตั้งโปรแกรม AutoHotkey:**
   * ดาวน์โหลดและติดตั้ง **AutoHotkey v1.1** จาก [autohotkey.com](https://www.autohotkey.com/)
2. **บันทึกโค้ด:**
   * คัดลอกโค้ดทั้งหมด บันทึกเป็นไฟล์นามสกุล `.ahk` เช่น `fishing_newsoyes.ahk`
3. **เปิดใช้งานด้วยสิทธิ์ Administrator:**
   * คลิกขวาที่ไฟล์ `.ahk` $\rightarrow$ เลือก **Run as administrator** (จำเป็นสำหรับการส่งคำสั่งคลิกเข้าเกม Roblox)
4. **เข้าเกมและเริ่มใช้งาน:**
   * สลับหน้าต่างเข้าเกม Roblox ถือเบ็ดตกปลาไว้ แล้วกดปุ่ม <kbd>P</kbd>

---

## ⚙️ คู่มือปรับแต่งตัวแปร (Configuration)

ผู้ใช้สามารถแก้ไขค่าตัวแปรด้านบนสุดของสคริปต์ตามความเหมาะสม:

```autohotkey
;======    การตั้งค่าทั่วไป    ======;
RodRecastDelay := 2000          ; เวลารอหลังตกปลาเสร็จ ก่อนจะเหวี่ยงเบ็ดรอบถัดไป (ms)
HoldRodCastDuration := 500      ; เวลากดคลิกซ้ายค้างตอนเหวี่ยงเบ็ด (ms)

;======    การตั้งค่า Shake    ======;
ShakeMode := "Navigation"       ; เลือก "Navigation" (แนะนำ) หรือ "Click"
NavigationKey := "\"            ; ปุ่มที่ใช้เปิด UI Navigation ใน Roblox
NavigationFailsafeTimer := 20   ; เวลารอสูงสุด (วินาที) ถ้าค้างหน้านี้จะเริ่มตกใหม่

;======    การตั้งค่ามินิเกมหลอดปลา    ======;
AutoBarSizeMultiplier := true   ; เปิดคำนวณขนาดหลอดปลาตามสเกลอัตโนมัติ
StableLowestDelay := 20         ; เวลาคลิกค้างขั้นต่ำสุด (ms)
StableHighestDelay := 200       ; เวลาคลิกค้างสูงสุด (ms)
RightStableMultiplier := 1.3    ; ตัวคูณความเร็วการลากหลอดไปทางขวา
LeftStableMultiplier := 1.0     ; ตัวคูณความเร็วการปล่อยหลอดไปทางซ้าย
```

---

## 🔧 การแก้ไขปัญหาเบื้องต้น

* **เหวี่ยงเบ็ดได้ แต่ไม่ยอม Shake ให้:**
  * หากใช้ `Navigation`: ตรวจสอบว่าในเกม Roblox ปุ่มเปิด UI Navigation เป็นปุ่ม `\` หรือไม่
  * หากใช้ `Click`: ตรวจสอบว่าวงกลมสีขาวมองเห็นชัดเจนหรือไม่ ลองปรับค่า `WhiteCircleColorTolerance` ขึ้นเล็กน้อย (เช่น จาก 1 เป็น 3-5)
* **หลอดเขียว/ขาววิ่งตามตัวปลาไม่ทัน หรือวิ่งเลย:**
  * ปรับค่า `RightStableMultiplier` หรือ `LeftStableMultiplier` ขึ้น/ลงทีละ 0.1 - 0.2 เพื่อให้เหมาะกับเบ็ดของคุณ
  * ลดความละเอียดกราฟิกลงเหลือ 1 ขีด เพื่อให้เฟรมเรตคงที่
* **กดเริ่มแล้วไม่มีอะไรเกิดขึ้น:**
  * ตรวจสอบว่าหน้าต่าง Roblox ชื่อตรงกับ `#ifWinActive, Roblox` หรือไม่
  * ปิดโปรแกรมแล้วคลิกขวาเลือก **Run as administrator**

---

## ⚠️ Disclaimer & Credits

* **Developer Credit:** Created by **NEWSOYES** ([Facebook Profile](https://www.facebook.com/profile.php?id=100082332406943&locale=th_TH)).
* **Usage Policy:** This script is provided for educational and automation demonstration purposes. Automating gameplay may violate the Terms of Service (ToS) of certain platforms or games. Use at your own discretion.
