# Facebook Content — โพสต์เทคนิคเล่าประสบการณ์

> ไฟล์นี้เป็นเนื้อหาสำหรับโพสต์ Facebook ภาษาไทย แนวเล่าประสบการณ์จริงจากการทดลองใน GitHub Codespaces

---

## โพสต์หลัก

🚀 ลองของจริง: รัน Qwen3-4B บน CPU 4 cores ให้ OpenCode สร้างเว็บ Task Manager จนใช้งานผ่าน Cloudflare ได้!

ผมเพิ่งลอง workflow ที่อยากรู้มานาน:
เอา Local LLM ขนาด 4B มารันเองใน GitHub Codespaces (4 vCPU, RAM 16 GB, ไม่มี GPU) แล้วต่อกับ OpenCode ให้มันสร้างและแก้โค้ดแบบ end-to-end

สิ่งที่ทำมี 3 ชิ้นหลัก ๆ:

1️⃣ Rust Candle Server
เขียน OpenAI-compatible HTTP server ด้วย Rust + Axum + Candle
รองรับ `/v1/models`, `/v1/chat/completions`, streaming SSE และ tool calling
ใช้ Qwen3-4B แบบ Q4_K_M GGUF (~2.4 GiB) ที่ context 6144

2️⃣ OpenCode
ตั้งค่าให้ใช้ model `candle-local/qwen3-4b` ผ่าน project config schema V2
เปิดใช้ agent `task-coder` และให้ tool เฉพาะ `write` เพื่อลด prompt tokens บน CPU

3️⃣ Task Manager
สั่ง OpenCode/Qwen สร้างเว็บแอปด้วย Node.js + Express + SQLite + vanilla JS
มี CRUD ผ่าน `/api/tasks` (GET/POST/PATCH/DELETE), สร้างไฟล์ `.db` และตาราง `tasks` อัตโนมัติ

📊 ตัวเลขที่วัดได้บน CPU ล้วน:
• Generation: ~3.5–4.5 tok/s
• Prefill: ~11–20 tok/s
• RAM ระหว่าง inference: ~8.4–8.8 GB
• โหลดโมเดลครั้งแรก: ~10–12 วินาที
• แก้โค้ดหนึ่งรอบใช้เวลา ~5–16 นาที

🧠 บทเรียนจาก Qwen3-4B:
Qwen ไม่ได้เขียนโค้ดเป๊ะในครั้งแรก และต้องแก้หลายรอบ (รวม 4 รอบ)
รอบแรกมีปัญหาทั้ง `express.json()` ที่หายไป, endpoint `PATCH` ไม่ตรงสเปก, frontend ไม่โหลดข้อมูล
รอบสองมี syntax error
รอบสามผ่าน syntax แต่ยังมี stale state หลัง add/toggle/delete
รอบที่ 4 ก็ทำสำเร็จ เมื่อ prompt ระบุชัดเจนว่าให้สร้าง `loadTasks()` แล้ว fetch ข้อมูลใหม่ทุกครั้ง, ตั้ง `checkbox.checked` ให้ถูกต้อง และส่งค่า `done` ตามสถานะ checkbox

สรุปคือโมเดลเล็กทำได้ แต่ต้องสั่งให้ชัดและตรวจผลทุกครั้ง ไม่ปล่อยให้เดาเอง

✅ การทดสอบ:
• REST API + SQLite persistence + restart server ผ่าน
• กรณีค่าว่าง/ช่องว่างได้ `400` และไม่ crash
• ทดสอบ DOM/JS จริงด้วย jsdom ผ่านทุก flow: เพิ่ม, ติ๊ก done/undone, refresh แล้วข้อมูลอยู่, ลบ
• เปิด public ผ่าน Cloudflare Quick Tunnel (`cloudflared tunnel --url http://127.0.0.1:3000`) และทดสอบใช้งานจริงผ่าน URL สาธารณะได้

💡 สิ่งที่ได้จากการทดลองนี้:
Local LLM 4B บน CPU 4 cores ไม่ได้เร็วมาก แต่พอใช้ทดสอบ pipeline, tool calling และสร้าง prototype ได้จริง
สำคัญกว่าความเร็วคือ "ขอบเขตงาน" กับ "วิธีตรวจสอบผลลัพธ์" — ถ้าให้โมเดลทำทีละไฟล์และบอกบั๊กให้ตรงจุด มันก็ไปต่อได้

หลังทดสอบเสร็จ ผมเก็บเอกสาร/รายงานไว้ใน repo แล้วลบโฟลเดอร์ทดลอง (`~/task-manager` และ `~/qwen-candle-srv`) เพื่อคืนพื้นที่ Codespaces เรียบร้อยครับ

📚 ใครอยากดูขั้นตอนละเอียด/ผลการทดสอบครบทุก Phase มี checklist กับ report อยู่ใน repo (`cloud-pc`)

#LocalLLM #Qwen3 #Rust #Candle #OpenCode #AIcoding #GitHubCodespaces #Cloudflare #SelfHosted #DeveloperExperience

---

## หมายเหตุสำหรับผู้โพสต์

- URL ของ Cloudflare Quick Tunnel ที่ใช้ทดสอบ (`https://fixed-benjamin-insights-vic.trycloudflare.com`) ถูกปิดและใช้งานไม่ได้แล้ว จึงไม่ใส่ในเนื้อหาโพสต์
- โปรเจกต์ `task-manager` และ `qwen-candle-srv` ถูกลบหลังทดสอบแล้ว เหลือเอกสารและรายงานใน repo
- สามารถแนบภาพหน้าจอรายงาน/checklist หรือกราฟตัวเลข performance เพิ่มได้เพื่อเพิ่ม engagement
