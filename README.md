<div align="center">

# ⚡ Zenith Optimizer — Rise of Kingdoms Calculator

**เครื่องมือคำนวณกิจกรรม Zenith of Power เกม Rise of Kingdoms (TH / EN)**  
*A sleek, verified Rise of Kingdoms Zenith of Power troop training, T4 → T5 upgrade, speedup & resource calculator.*

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Cloudflare%20Pages-F38020?style=for-the-badge&logo=cloudflarepages&logoColor=white)](https://zenith-calculator.pages.dev)
[![Language](https://img.shields.io/badge/Language-TH%20%7C%20EN-3B82F6?style=for-the-badge)](https://zenith-calculator.pages.dev)
[![Stack](https://img.shields.io/badge/Zero%20Dependencies-HTML%20%2F%20CSS%20%2F%20JS-A855F7?style=for-the-badge)](./index.html)

[🇹🇭 ภาษาไทย](#-ภาษาไทย) • [🇺🇸 English](#-english) • [📊 สูตรคำนวณ / Verified Formulas](#-verified-rok-formulas--สูตรคำนวณเกมจริง)

</div>

---

## 🇹🇭 ภาษาไทย

**Zenith Optimizer** คือเว็บแอปสำหรับช่วยวางแผนดันอันดับกิจกรรม **Zenith of Power** ในเกม *Rise of Kingdoms* โดยใช้สูตรเวลาฝึกและต้นทุนทรัพยากรที่ตรงกับในเกมจริง 100% (ตรวจสอบเทียบกับ `rok-calculator.com`)

### ✨ ฟีเจอร์หลัก
- **🌐 รองรับ 2 ภาษา (TH / EN):** กดสลับภาษาไทย-อังกฤษได้ทันทีที่มุมขวาบน ครอบคลุมทั้งหน้าเว็บ หน่วยนับ และข้อความสรุปผลที่คัดลอก พร้อมจำค่าภาษาไว้ในเบราว์เซอร์
- **⬆️ ช่องกรอกจำนวน T4 รออัปเกรดขึ้น T5 (Existing T4 → T5 Stockpile):** กรอกจำนวนทหาร T4 ที่ดองไว้แยก 4 สาย (ราบ / ม้า / ธนู / รถศึก) ระบบจะคำนวณ Power ที่ได้ (`× 6`), เวลาเร่ง (`40s base`), และทรัพยากรอัปเกรด แล้วหักลบออกจากเป้าหมายหลักให้อัตโนมัติ
- **🎯 เป้าหมายพลัง & การหักลบอัจฉริยะ:** ปุ่มลัดเป้าหมายยอดนิยม (`5M`, `10M`, `15M`, `20M`, `30M`) พร้อมหักลบพลังจากสิ่งก่อสร้าง (Building), งานวิจัย (Research) และ T4 → T5 เพื่อหาพลังสุทธิที่ต้องฝึกเพิ่มจริง
- **⚡ ปุ่มลัดบัฟความเร็วฝึก (Interactive Buff Toggles):** กดเปิด/ปิดบัฟ `Duke (+10%)`, `King (+10%)`, `Germany (+5%)`, `Rune (+10% / +15%)` เพื่อบวกเข้ากับความเร็วฝึกรวมได้ทันที พร้อมแสดงเวลาฝึกจริงต่อตัว
- **📊 ปรับสัดส่วนทหาร 4 สายแบบเรียลไทม์:** มาพร้อม Slider + ช่องกรอกตัวเลข, แถบสีแสดงสัดส่วน, ปุ่ม Preset ยอดนิยม และปุ่ม **Auto-Balance 100%**
- **📋 แถบสรุปผลแบบ Sticky & ปุ่มคัดลอก:** แสดงยอดรวม **เวลาเร่ง (Speedups)**, **จำนวนทหารรวม** และ **ทรัพยากรแยกชนิด (เสบียง / ไม้ / หิน / ทอง)** ของทั้งส่วนอัปเกรด + ส่วนฝึกสด พร้อมปุ่มกดคัดลอกส่งเข้าแชทกิลด์หรือ Discord ได้ทันที
- **💾 บันทึกค่าอัตโนมัติ (Auto-Save):** ข้อมูลที่กรอกไว้ไม่หายเมื่อรีเฟรชหน้าเว็บ

---

## 🇺🇸 English

**Zenith Optimizer** is a modern, dark-mode web calculator built specifically for the **Zenith of Power** event in *Rise of Kingdoms*, powered by 100% verified in-game training times and resource costs (verified against `rok-calculator.com`).

### ✨ Key Features
- **🌐 Instant Bilingual Switcher (TH / EN):** Seamlessly toggle between Thai and English with persistent `localStorage` preference, including localized units, tooltips, and copied summary text.
- **⬆️ Existing T4 → T5 Upgrade Stockpile Planner:** Input your pre-trained T4 troops across all 4 troop types (Infantry, Cavalry, Archer, Siege). Upgrade power (`6 Power/unit`), speedups (`40s base`), and exact upgrade resources are calculated and automatically deducted from your main Zenith goal.
- **🎯 Smart Target Power & Deductions:** Quick bracket chips (`5M`, `10M`, `15M`, `20M`, `30M`) plus Building, Research, and T4 → T5 Upgrade power deductions to calculate your exact remaining fresh training requirement.
- **⚡ Interactive Training Speed Buff Toggles:** One-click toggle chips for `Duke (+10%)`, `King (+10%)`, `Germany (+5%)`, and `Rune (+10% / +15%)` with live per-unit actual training time previews.
- **📊 Troop Ratio Sliders & Auto-Balance:** Synced range sliders and numeric inputs, quick presets, a live 4-color stacked distribution bar, and a one-click **Auto-Balance 100%** button.
- **📋 Sticky Summary Dashboard & One-Click Copy:** Combines both T4 → T5 Upgrades and Fresh Training into a single live summary for **Total Speedups**, **Total Troops**, and **Total Resources (Food / Wood / Stone / Gold)**—ready to copy and share to alliance chat or Discord.
- **💾 Auto-Save & Reset:** Automatically saves your current configuration in `localStorage`.

---

## 📊 Verified RoK Formulas / สูตรคำนวณเกมจริง

**Training Speed Formula / สูตรเวลาเร่งหลังหักบัฟ:**
```js
TotalSeconds = Math.ceil(TotalBaseSeconds / (1 + TrainingSpeedBonusPercent / 100))
```

| Tier / Action | Power / Unit | Base Time | Infantry (F/W/S/G) | Cavalry (F/W/S/G) | Archer (F/W/S/G) | Siege (F/W/S/G) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **T5 Fresh (ฝึก T5 สด)** | `10` | `120s` | `800 / 800 / 0 / 400` | `800 / 0 / 600 / 400` | `0 / 800 / 600 / 400` | `500 / 500 / 400 / 400` |
| **T4 → T5 Upgrade (อัปเกรด)** | `6` | `40s` | `500 / 500 / 0 / 380` | `500 / 0 / 375 / 380` | `0 / 500 / 375 / 380` | `300 / 300 / 250 / 380` |
| **T4 Fresh (ฝึก T4 สด)** | `4` | `80s` | `300 / 300 / 0 / 20` | `300 / 0 / 225 / 20` | `0 / 300 / 225 / 20` | `200 / 200 / 150 / 20` |

---

## 🚀 Usage / วิธีใช้งาน

- **Online (Recommended):** Open **[https://zenith-calculator.pages.dev](https://zenith-calculator.pages.dev)**
- **Local:** Clone this repository and open `index.html` directly in any modern browser — no build step or server required!

```bash
git clone https://github.com/suppawit19413/Zenith_calculator.git
cd Zenith_calculator
# Open index.html in your browser
```

---

<div align="center">
Made for Rise of Kingdoms Governors 🏆 • Deployed on Cloudflare Pages
</div>
