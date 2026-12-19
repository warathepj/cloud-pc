# cloud-pc

การทดลองรัน **Qwen3-4B** ด้วย **Rust Candle** บน GitHub Codespaces (4 vCPU, RAM 16 GB, CPU-only) แล้วเชื่อมต่อกับ **OpenCode** ผ่าน OpenAI-compatible API เพื่อให้ Qwen สร้างและแก้แอป **Task Manager** (Node.js + Express + SQLite + vanilla JS) จนทดสอบใช้งานจริงผ่าน Cloudflare Quick Tunnel

> สถานะสุดท้าย: ทดสอบผ่านครบทุก Phase ตาม `docs/checklist.md` และผู้ใช้ทดสอบ Task Manager ผ่าน URL สาธารณะแล้ว หลังจากนั้นได้ลบโฟลเดอร์โปรเจกต์ `~/task-manager` และ `~/qwen-candle-srv` ออกเพื่อคืนพื้นที่ โดยเก็บเอกสารและบันทึกผลไว้ใน repository นี้

---

## สรุปผลการทดสอบ

| Phase | สถานะ | สรุป |
| --- | --- | --- |
| 1. เตรียม Codespaces และ toolchain | ผ่าน | Rust 1.100.1, Node v22.24.0, npm 10.9.9, SQLite 3.46.1, OpenCode v2.6.4 |
| 2. ติดตั้ง/รัน Qwen3-4B ด้วย Rust Candle | ผ่าน | Release build สำเร็จ, โหลด GGUF + tokenizer ได้, server ที่ `127.0.0.1:8080` |
| 3. ทดสอบ OpenAI-compatible API | ผ่าน | `/v1/models`, non-stream, SSE streaming, tool calling, context-limit error |
| 4. ตั้งค่า OpenCode | ผ่าน | Project config V2 ชี้ไปที่ `candle-local/qwen3-4b` และทดสอบตอบ `OK` |
| 5. ให้ OpenCode/Qwen สร้าง Task Manager | ผ่าน | Qwen สร้างครบและแก้บั๊กเองสำเร็จในรอบที่ 4 |
| 6. รันและทดสอบ Task Manager | ผ่าน | REST API + SQLite persistence + jsdom UI test ผ่านครบ, ทดสอบ public ผ่าน Cloudflare Tunnel |

---

## สถาปัตยกรรมที่ทดลอง

```text
OpenCode (agent task-coder)
        │  OpenAI-compatible HTTP (/v1/chat/completions)
        ▼
Rust Candle Server (axum + tokio)
        │  candle-transformers::models::quantized_qwen3
        ▼
Qwen3-4B Q4_K_M GGUF + tokenizer.json
        │
        ▼
Task Manager (Express + sqlite3 + public/index.html)
        │
        ▼
Cloudflare Quick Tunnel → https://<random>.trycloudflare.com
```

### Candle Server

- Model: `Qwen3-4B-Q4_K_M.gguf` (~2.4 GiB) + `tokenizer.json` (~11 MB)
- Context: `QWEN_CTX=6144` (กำหนดผ่าน env)
- Dependencies หลัก: `candle-core` `candle-nn` `candle-transformers` `axum` `tokio` `tokenizers`
- Build แบบ release (`cargo build --release`) ให้ binary ~13 MB
- รองรับ:
  - `GET /health`, `GET /v1/models`, `POST /v1/chat/completions`
  - ChatML/Qwen3 template, stop tokens `<|im_end|>` / `<|endoftext|>`
  - ปิด thinking mode และ strip `...` จากประวัติ assistant
  - Streaming SSE (heartbeat ระหว่าง prefill, content/tool_calls delta, `[DONE]`)
  - Tool calling (`<tool_call>` JSON), หลาย tool calls ต่อ response
  - `temperature`, `top_p`, `top_k`, `seed`, `stop`, `max_tokens`, `response_format`
  - Context-limit error แบบ OpenAI (`400 invalid_request_error`)

### OpenCode Config

OpenCode v2.6.4 ใช้ schema V2 (`providers` / `settings` / `package: "@opencode/ai/providers/openai-compatible"`) แทนตัวอย่าง V1:

- Model reference: `candle-local/qwen3-4b`
- Agent: `task-coder` (primary), มีเฉพาะ tool `write`
- ปิด plugin/tool ที่ไม่จำเป็นเพื่อลด prompt tokens บน CPU
- รันจากโฟลเดอร์โปรเจกต์:

```bash
cd ~/task-manager
opencode
# เลือก Candle Local → Qwen3 4B (Candle CPU)
```

### Task Manager ที่ Qwen สร้าง

- Backend: `server.js` ใช้ Express + `sqlite3` สร้าง `task-manager.db` และตาราง `tasks(id, text, done)` อัตโนมัติ
- REST API:
  - `GET /api/tasks`
  - `POST /api/tasks` (คืน `400` เมื่อ `text` ว่าง/มีแต่ช่องว่าง)
  - `PATCH /api/tasks/:id` (ตั้งค่า `done`, คืน `404` เมื่อไม่พบ)
  - `DELETE /api/tasks/:id` (คืน `404` เมื่อไม่พบ)
- Frontend: `public/index.html` เป็น vanilla JS หน้าเดียว มี input, ปุ่ม Add Task, checkbox, task text และปุ่ม Delete
- Qwen ต้องแก้โค้ดผ่าน OpenCode 4 รอบ:
  1. สร้างไฟล์ครั้งแรก — ยังขาด `express.json()`, `PATCH` และ frontend โหลดข้อมูลไม่ครบ
  2. เขียน `server.js` / `public/index.html` ใหม่ — frontend มี syntax error
  3. แก้ syntax — ยังมี stale state (`renderTasks(tasks)` ใช้ข้อมูลเก่า)
  4. แก้ stale state + checkbox toggle สำเร็จ — ทุก callback เรียก `loadTasks()` และตั้ง `checkbox.checked = Boolean(task.done)`

---

## ผลทดสอบสำคัญ

### API / SQLite

- `GET /api/tasks` → `200 []` เริ่มต้น
- `POST /api/tasks` เพิ่ม/อ่าน task ผ่าน
- `POST` body `{"text":""}`, `{}` และ whitespace-only → `400 {"error":"Text is required"}` ไม่ crash
- `PATCH` done/undone อัปเดต DB จริง
- Restart server แล้วข้อมูลยังอยู่ (persistence)
- `DELETE` ลบจริง และ id ที่ไม่มีอยู่คืน `404`
- สร้างไฟล์ `.db` และตาราง `tasks` อัตโนมัติ

### UI (jsdom)

ทดสอบ DOM + JavaScript จริงด้วย `jsdom` โดยโหลดหน้าจาก server และจำลอง event ผลลัพธ์ `ALL UI TESTS PASSED`:

- โหลดรายการตอนเปิดหน้า
- เพิ่ม task, trim ช่องว่าง, ล้าง input, บันทึก backend
- ค่าว่าง/ช่องว่างถูก ignore โดยไม่มี JS error
- ติ๊ก done/undone อัปเดต UI ทันทีและตรงกับ DB
- Refresh แล้วสถานะ persist
- Delete ลบทั้งใน UI และ DB
- ไม่มี browser binary ใน environment จึงใช้ jsdom แทน browser จริง

### Public Access

- เปิดผ่าน Cloudflare Quick Tunnel (`cloudflared tunnel --url http://127.0.0.1:3000`)
- URL ที่ใช้ทดสอบ: `https://fixed-benjamin-insights-vic.trycloudflare.com`
- ตรวจจากภายนอกได้ `200` ทั้งหน้าเว็บและ `/api/tasks`
- ผู้ใช้ทดสอบผ่านแล้ว; tunnel ถูกหยุดและปิดหลังทดสอบ

---

## ประสิทธิภาพบน CPU 4 cores

| รายการ | ค่าโดยประมาณ |
| --- | --- |
| โหลดโมเดล | 10–12 วินาที |
| Prefill / prompt processing | ~11–20 tok/s |
| Generation / decode | ~3.5–4.5 tok/s |
| Throughput รวม | ~6–11 tok/s |
| RAM หลังโหลดโมเดล | ~4.1 GB RSS |
| RAM ระหว่าง/หลัง inference (ctx 6144) | ~8.4–8.8 GB RSS |

ต่อการแก้ไฟล์หนึ่งรอบใช้เวลา ~5–16 นาที ขึ้นกับความยาว prompt และ output

---

## โครงสร้าง repository

```text
cloud-pc/
├── README.md                 # ไฟล์นี้
├── report.md                 # รายงานการทดลองฉบับเต็ม (Phase 1–6, performance, Cloudflare, cleanup)
├── docs/
│   ├── checklist.md          # Dev Checklist พร้อมผลการทดสอบครบ 27 ข้อ
│   ├── report.md             # รายงานตรวจสอบ Qwen3 support ใน huggingface/candle
│   ├── 1.md                  # บันทึก: สเปก/ค่าใช้จ่าย Codespaces 4-core
│   ├── 2.md                  # บันทึก: Local LLM ที่เหมาะกับ Codespaces 4-core
│   ├── 3.md                  # บันทึก: Candle กับ Qwen3 บน CPU
│   ├── 4.md                  # บันทึก: วิธีเช็กเวอร์ชัน candle + Qwen3
│   ├── 5.md                  # บันทึก: วิธีดู dependency ของ candle-transformers
│   └── 6.md                  # บันทึก: วิธีดูโมดูล Qwen3 บน docs.rs
└── .devcontainer/
    └── devcontainer.json
```

## เอกสารที่ควรอ่าน

- [`docs/checklist.md`](docs/checklist.md) — ขั้นตอนและผลการทดสอบจริงครบทุก Phase
- [`report.md`](report.md) — รายละเอียดสถาปัตยกรรม, config, tokens/s, ปัญหา/ข้อเสนอแนะ, Cloudflare และ cleanup
- [`docs/report.md`](docs/report.md) — ผลตรวจสอบการรองรับ Qwen3 ใน Candle (`quantized_qwen3`, `qwen3`)

---

## หมายเหตุหลังทดสอบ

- `/home/vscode/task-manager` ถูกลบออกทั้งหมดหลังผู้ใช้ทดสอบผ่าน
- `/home/vscode/qwen-candle-srv` (รวมโมเดล GGUF, tokenizer, source, logs) ถูกลบออกหลังทดสอบเสร็จ
- Cloudflare tunnel และ server Task Manager ถูกหยุดแล้ว
- ยังคงเก็บ build cache และ log ที่ `/tmp/cargo-target`, `/tmp/hf-cache`, `/tmp/opencode` ไว้ (ไม่ใช่ตัวโปรเจกต์)
- ดูวิธีรันซ้ำได้ใน [`report.md`](report.md) หัวข้อ "วิธีรันระบบทั้งหมด"
