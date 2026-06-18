# TH8 Decision Intelligence — Knowledge Hub

> คลังความรู้ด้าน AI, Enterprise Architecture และ Decision Intelligence สำหรับองค์กรไทย

🌐 **Live Site:** `https://[your-username].github.io/[repo-name]/`

---

## 📚 บทความทั้งหมด (6 คู่มือ)

| ไฟล์ | หัวข้อ | หมวด | เวลาอ่าน |
|------|--------|------|----------|
| [`th8-philosophy-framework.html`](th8-philosophy-framework.html) | TH8 วิสัยทัศน์ & ปรัชญา — Extension of Brain, Ikigai × AI, 3 เสาหลัก, DNA, Maturity Model, EPOCH, Triple Wins | ปรัชญา | ~25 นาที |
| [`design-thinking-fmcg.html`](design-thinking-fmcg.html) | Design Thinking × FMCG — 7 Frameworks (Empathy Map, Journey Map, VPC, Brainstorming, Project Canvas) | Framework | ~15 นาที |
| [`design-thinking-fmcg-ai-agents.html`](design-thinking-fmcg-ai-agents.html) | Design Thinking × AI Agent Version 2 — Bridge จาก Framework สู่ Multi-Agent Architecture, Roadmap 6 เดือน | AI Agent | ~30 นาที |
| [`ped-ai-framework.html`](ped-ai-framework.html) | เป็ด.AI — Duck-Shape Worker, SIT Framework, MCQ Framework, RAG→MCP Stack | Framework | ~20 นาที |
| [`th8-daas-positioning.html`](th8-daas-positioning.html) | จาก AI Tools สู่ DaaS — Tool Trap, AI=ไฟฟ้า, 98% Physical World, Data Moat, DJI Model | Business Model | ~20 นาที |
| [`th8-missing-pieces.html`](th8-missing-pieces.html) | Why Now + How We Work + ROI Proof + Team Credibility + AI Readiness Assessment | ส่วนที่ขาด | ~25 นาที |

---

## 🗺️ เส้นทางการอ่านตาม Role

### 👔 CEO / C-Suite (~35 นาที)
1. TH8 วิสัยทัศน์ & ปรัชญา
2. DaaS Business Model
3. Why Now + How We Work + ROI

### 🏗️ IT Director / Enterprise Architect (~55 นาที)
1. Design Thinking × FMCG (Basics)
2. Design Thinking × AI Agent (Deep)
3. Right Size AI + Maturity Model

### 🧑‍💼 HR / L&D Manager (~45 นาที)
1. เป็ด.AI — SIT & MCQ Framework
2. EPOCH + Work Types
3. AI Readiness Self-Assessment

### 🛠️ Product / Project Manager (~50 นาที)
1. Design Thinking Frameworks
2. เป็ด.AI + MCQ Work Design
3. Multi-Agent + Roadmap 6 เดือน

---

## 🚀 Deploy บน GitHub Pages (3 ขั้นตอน)

### ขั้นตอนที่ 1: สร้าง Repository

```bash
# สร้าง repo ใหม่บน GitHub แล้ว clone ลงเครื่อง
git clone https://github.com/[your-username]/[repo-name].git
cd [repo-name]
```

### ขั้นตอนที่ 2: Copy ไฟล์ทั้งหมดเข้า repo

```bash
# Copy ไฟล์ทั้งหมดจาก zip ที่ extract แล้ว
cp index.html ./
cp *.html ./
cp .nojekyll ./

# Commit และ push
git add .
git commit -m "Initial TH8 Knowledge Hub deployment"
git push origin main
```

### ขั้นตอนที่ 3: เปิด GitHub Pages

1. ไปที่ **Settings** ของ repo
2. เลือก **Pages** ในเมนูซ้าย
3. ใต้ **Source** เลือก **Deploy from a branch**
4. เลือก branch: **main** / folder: **/ (root)**
5. กด **Save**
6. รอประมาณ 1-3 นาที แล้วเว็บจะ live ที่ `https://[username].github.io/[repo-name]/`

---

## 📁 โครงสร้างไฟล์

```
/
├── index.html                          ← หน้าหลัก Knowledge Hub
├── th8-philosophy-framework.html       ← ปรัชญา & วิสัยทัศน์ TH8
├── design-thinking-fmcg.html           ← Design Thinking × FMCG
├── design-thinking-fmcg-ai-agents.html ← Design Thinking × AI Agent (Deep)
├── ped-ai-framework.html               ← เป็ด.AI Frameworks
├── th8-daas-positioning.html           ← DaaS Business Model
├── th8-missing-pieces.html             ← Why Now, How We Work, ROI
├── .nojekyll                           ← ปิด Jekyll processing
└── README.md                           ← ไฟล์นี้
```

---

## ⚙️ Technical Notes

- **ทุกไฟล์ Self-contained** — ใช้ Tailwind CDN + Google Fonts ไม่ต้องติดตั้ง dependencies
- **ทำงานแบบ Offline** — เปิดจาก `file://` ได้โดยตรง (Tailwind CDN ต้องการ internet สำหรับ first load)
- **ภาษาไทย** — Google Font Prompt รองรับครบทุกตัวอักษรไทย
- **Responsive** — ทุกหน้า responsive สำหรับ mobile, tablet, desktop
- **No Backend** — Static HTML ทั้งหมด เหมาะกับ GitHub Pages

---

## ✏️ เพิ่มบทความใหม่

1. สร้างไฟล์ `.html` ใหม่ในโฟลเดอร์เดียวกัน
2. เปิด `index.html` แล้วเพิ่ม Card ในส่วน `<div class="grid">`
3. ใส่ `data-cat` (หมวด) และ `data-keywords` (คำค้นหา) ให้ครบ
4. Commit และ push — GitHub Pages จะ update อัตโนมัติภายใน 1-3 นาที

---

## 🏷️ Tags & Categories

| Category key | หมวด |
|---|---|
| `philosophy` | ปรัชญา & วิสัยทัศน์ |
| `framework` | Frameworks & Tools |
| `aiagent` | AI Agent Architecture |
| `business` | Business Model & Strategy |

---

## 📜 License

© 2025 TH8 Decision Intelligence · All rights reserved  
สร้างด้วย ❤️ สำหรับองค์กรไทยยุค AI

---

*Knowledge Hub นี้เป็นส่วนหนึ่งของ TH8 Decision Intelligence Knowledge Universe — สร้างจากประสบการณ์จริงในอุตสาหกรรม FMCG, Manufacturing และ F&B*
