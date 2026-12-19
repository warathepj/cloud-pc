นี่คือ **Dev Checklist** แบบครบจบตั้งแต่เริ่มเตรียมเครื่องใน **GitHub Codespaces (4-core, RAM 16 GB, Disk 32 GB)** ไปจนถึงให้ **OpenCode** สร้างแอป **Task Manager (Node.js + HTML + SQLite)** และเทสใช้งานจริงครับ

---

### Phase 1: เตรียม Codespaces และกันพื้นที่ดิสก์เต็ม

* [ ] เช็กสเปก, toolchain และพื้นที่ว่างจริง (`/tmp` อาจมีขนาดจำกัดในบาง Codespaces):
```bash
nproc && free -h && df -h /workspaces /tmp
rustc --version && cargo --version && node -v && npm -v
```


* [ ] ย้าย cache ของ Cargo และ Hugging Face ไปที่คุมง่าย (ถ้า `/tmp` เล็ก ให้ย้าย `HF_HOME` ไป `/workspaces` แทน):
```bash
export CARGO_TARGET_DIR=/tmp/cargo-target
export HF_HOME=/tmp/hf-cache
export RAYON_NUM_THREADS=4
```


* [ ] สร้างโฟลเดอร์แยกสำหรับงาน:
```bash
mkdir -p ~/qwen-candle-srv ~/task-manager

```



---

### Phase 2: ติดตั้งและรัน Qwen3 ด้วย Rust Candle

* [ ] **เลือกโมเดลให้เหมาะกับ 4-core CPU:** แนะนำ **Qwen3 4B (`Q4_K_M` GGUF)** (~2.5 GB) จะเหลือ RAM และดิสก์ให้ build Rust + Node.js สบายกว่า 8B
* [ ] **ดาวน์โหลดและเช็กไฟล์โมเดล:** โหลดไฟล์ `.gguf` และ `tokenizer.json` ให้ครบพร้อมเช็กขนาดไฟล์
* [ ] **สร้างโปรเจกต์ Rust Server:** เพราะ OpenCode ต้องคุยผ่าน **OpenAI-compatible HTTP API** (`/v1/chat/completions`) ไม่ใช่แค่รัน CLI จบแล้วออก
* ใช้ `candle-core` + `candle-nn` + `candle-transformers` (โมดูล `quantized_qwen3`) เวอร์ชันตรงชุดกัน
* ใช้ `axum` + `tokio` เปิดพอร์ต เช่น `[http://127.0.0.1:8080](http://127.0.0.1:8080)`
* จัดการ **ChatML template**, **stop tokens** (`<|im_end|>`, `<|endoftext|>`), **thinking mode** (ปิดด้วย `/no_think` หรือ strip `<think>...</think>`), และจำกัด `context_length` / KV cache (เช่น `4096`–`8192`) เพื่อกัน OOM/ช้าบน CPU


* [ ] **Build แบบ `--release` เท่านั้น** (โหมด debug บน CPU จะช้ามาก):
```bash
cd ~/qwen-candle-srv
cargo build --release

```


* [ ] **รัน Server เบื้องหลัง** และเปิดทิ้งไว้ในเทอร์มินัลแยก (หรือ `nohup`):
* เช็กว่าโหลด `.gguf` + `tokenizer.json` ผ่าน ไม่มี error เรื่อง tensor naming หรือ metadata



---

### Phase 3: ทดสอบ Local Inference API (Smoke Test)

* [ ] ยิง `curl` เช็ก `/v1/models`, non-stream และ streaming (SSE) ก่อนเอาไปต่อกับ OpenCode:
```bash
curl http://127.0.0.1:8080/v1/models

curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen3-4b",
    "messages": [{"role": "user", "content": "Reply with OK only"}],
    "max_tokens": 16
  }'

curl -N http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen3-4b",
    "messages": [{"role": "user", "content": "Reply with OK only"}],
    "max_tokens": 16,
    "stream": true
  }'
```


* [ ] ตรวจเกณฑ์ผ่าน 3 อย่าง:
1. ตอบกลับเป็น JSON มาตรฐาน OpenAI (`choices[0].message.content`)
2. ถ้าจะให้ OpenCode แก้/สร้างไฟล์อัตโนมัติ เช็กด้วยว่า Server ของเรารองรับ **streaming (SSE)** และ **tool calling / JSON format** ตามที่ OpenCode เรียกใช้หรือไม่
3. ดู `htop` / `free -h` ระหว่างเจนข้อความ (RAM ไม่ชน 16 GB และ Disk ไม่เต็ม)



---

### Phase 4: ตั้งค่าโมเดลใน OpenCode

* [ ] ติดตั้ง/อัปเดต OpenCode (ถ้ายังไม่มี)
* [ ] สร้างหรือแก้ไขไฟล์ config (`~/.config/opencode/opencode.json` หรือ `opencode.json` ในโฟลเดอร์โปรเจกต์ `~/task-manager`) เพื่อชี้ไปที่ Candle server แบบ OpenAI-compatible:
```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "candle-local": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Candle Local",
      "options": {
        "baseURL": "http://127.0.0.1:8080/v1",
        "apiKey": "local-dummy-key"
      },
      "models": {
        "qwen3-4b": {
          "name": "Qwen3 4B (Candle CPU)"
        }
      }
    }
  },
  "model": "candle-local/qwen3-4b"
}

```


* [ ] เปิด `opencode` ใน `~/task-manager` แล้วลองถามง่าย ๆ เพื่อยืนยันว่าเชื่อมต่อ `candle-local/qwen3-4b` ได้จริง (บน 4-core CPU อาจใช้เวลาตอบ 15–60 วินาที+ ระวังเรื่อง request timeout)

---

### Phase 5: ทดสอบให้ OpenCode สร้าง Simple Task Manager

* [ ] สั่ง prompt ให้ชัดและเล็กพอสำหรับโมเดล 4B บน CPU (จะได้ไม่ timeout):
> "Create a simple Task Manager web app in this folder using Node.js, Express, SQLite (`better-sqlite3` or `sqlite3`), and a single `public/index.html` with vanilla JS. Support: list tasks, add task, toggle done, delete task. Include `package.json` and instructions to run."


* [ ] ตรวจไฟล์ที่ OpenCode สร้างออกมา:
* [ ] `package.json` (มี `express` + driver SQLite)
* [ ] `server.js` (REST API: `GET /api/tasks`, `POST /api/tasks`, `PATCH /api/tasks/:id`, `DELETE /api/tasks/:id`)
* [ ] `public/index.html` (ฟอร์มเพิ่มงาน, รายการงาน, ปุ่มติ๊กเสร็จ, ปุ่มลบ)
* [ ] มีการสร้างไฟล์ฐานข้อมูล `.db` และตาราง `tasks` อัตโนมัติตอนเริ่ม server



---

### Phase 6: รันและทดสอบแอป Task Manager

* [ ] ติดตั้งแพ็กเกจและรันแอป:
```bash
cd ~/task-manager
npm install
node server.js

```


* [ ] เช็ก **Ports** tab ใน Codespaces เพื่อเปิดหน้าเว็บผ่าน Forwarded Port (เช่น `3000`)
* [ ] ทดสอบฟังก์ชันครบทั้ง 4 ข้อ:
* [ ] เพิ่ม Task ใหม่ -> โผล่ในหน้าเว็บ
* [ ] Refresh หน้าเว็บ -> ข้อมูลยังอยู่ (พิสูจน์ว่าลง SQLite จริง)
* [ ] กด Done / Undone -> สถานะเปลี่ยนและบันทึกหลัง refresh
* [ ] กด Delete -> ลบออกจาก DB จริง
* [ ] ส่งค่าว่าง (เช่น กด Add ตอน input ว่าง) -> ตรวจว่า backend/frontend handle error ได้ไม่ crash



---

---

จุดที่มักติดบ่อยที่สุดของ flow นี้คือ **Phase 3 (Candle server ที่ต้องแปลงเป็น OpenAI-compatible API + streaming/tool calling ให้ OpenCode คุยรู้เรื่อง)** ถ้าอยากได้โครงโค้ด `axum` + `candle` สำหรับ Phase 2–3 หรืออยากเริ่มไล่ทำทีละขั้น บอกได้เลยครับ!