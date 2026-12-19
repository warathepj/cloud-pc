# รายงานการทดลอง: Qwen3-4B บน Rust Candle + OpenCode + Task Manager

วันที่ทดลอง: 19 ธันวาคม 2026 (UTC)
สภาพแวดล้อม: GitHub Codespaces, 4 vCPU, RAM 16 GB, CPU-only

---

## 1. สรุปผู้บริหาร

| Phase | สถานะ | หมายเหตุ |
| --- | --- | --- |
| 1. เตรียมเครื่องและ toolchain | ผ่าน | Rust 1.100.1, Node.js v22.24.0, npm 10.9.9, SQLite 3.46.1, OpenCode v2.6.4 |
| 2. ติดตั้ง/รัน Qwen3-4B ด้วย Rust Candle | ผ่าน | Release build สำเร็จ, โหลด GGUF + tokenizer ได้, server ทำงานที่ `127.0.0.1:8080` |
| 3. ทดสอบ OpenAI-compatible API | ผ่าน | `/v1/models`, non-stream, streaming SSE, tool calling, context-limit error |
| 4. ตั้งค่า OpenCode ให้ใช้ Candle server | ผ่าน | ใช้ project config `~/task-manager/opencode.json` (V2 schema) |
| 5. ให้ OpenCode/Qwen สร้าง Task Manager | ผ่าน | สร้างครบและแก้บั๊กสำเร็จในรอบที่ 4 (Qwen เขียน `public/index.html` ใหม่เอง) |
| 6. รันและทดสอบแอป Task Manager | ผ่าน | Backend REST + SQLite + persistence ผ่าน; frontend ผ่าน jsdom UI test ครบทุก flow |

**สรุปสั้น:** Candle OpenAI-compatible server ใช้งานได้จริงกับ OpenCode และ Qwen3-4B บน CPU 4 cores แม้จะช้า (generate ~3.5–4.5 tok/s) และ Qwen3-4B ต้องใช้ prompt บอกบั๊กอย่างเจาะจงหลายรอบ แต่สุดท้าย Qwen ก็แก้ Task Manager ทั้ง backend และ frontend ได้เองจนผ่านการทดสอบทั้งหมด

---

## 2. สภาพแวดล้อมและ Toolchain

### 2.1 Hardware / OS

- CPU: 4 vCPU
- RAM: 15 GiB usable (~16 GB)
- Disk:
  - `/workspaces`: 32 GB overlay, เหลือ ~25 GB
  - `/tmp`: 118 GB, เหลือ ~107 GB
- GPU: ไม่มี (CPU-only)

### 2.2 Versions

```text
rustc 1.100.1 (20ddd0171 2026-11-25)
cargo 1.100.1 (3acc79c0f 2026-11-05)
node v22.24.0
npm 10.9.9
sqlite3 3.46.1
opencode v2.6.4
```

### 2.3 การตั้งค่า Environment

เพิ่มใน `~/.bashrc`:

```bash
export CARGO_TARGET_DIR=/tmp/cargo-target
export HF_HOME=/tmp/hf-cache
export RAYON_NUM_THREADS=4
export PATH=/home/vscode/.opencode/bin:$PATH
```

แก้ปัญหา `opencode: command not found` โดยสร้าง symlink:

```text
/usr/local/bin/opencode -> /home/vscode/.opencode/bin/opencode
```

### 2.4 โฟลเดอร์งาน

```text
/home/vscode/qwen-candle-srv/
├── Cargo.toml
├── Cargo.lock
├── server.log
├── server.pid
├── models/
│   ├── Qwen3-4B-Q4_K_M.gguf   (2.4 GB)
│   └── tokenizer.json          (11 MB)
└── src/main.rs

/home/vscode/task-manager/
├── opencode.json
├── package.json
├── package-lock.json
├── server.js
├── task-manager.db
├── README.md
├── node_modules/               (~20 MB)
└── public/index.html
```

Repository `/workspaces/cloud-pc` ไม่ถูกแก้ไข ยกเว้นการสร้างรายงานไฟล์นี้

---

## 3. Phase 2: Rust Candle Server

### 3.1 Model

- Model: `unsloth/Qwen3-4B-GGUF`, ไฟล์ `Qwen3-4B-Q4_K_M.gguf` (~2.5 GB decimal / 2.4 GiB)
- Tokenizer: `Qwen/Qwen3-4B/tokenizer.json`
- ลักษณะโมเดล: 36 layers, 32 attention heads, 8 KV heads, head_dim 128, hidden 2560, vocab 151936
- GGUF metadata: 398 tensors, 32 metadata entries

### 3.2 Dependencies (`Cargo.toml`)

- `candle-core = "0.11.1"`
- `candle-nn = "0.11.1"`
- `candle-transformers = "0.11.1"` (โมดูล `quantized_qwen3`)
- `tokenizers = "0.22"` (default-features = false, feature `fancy-regex`)
- `axum = "0.8"`, `tokio = "1"`, `async-stream`, `futures-util`
- `serde`, `serde_json`, `anyhow`, `tracing`, `tracing-subscriber`, `rand`

### 3.3 Build

```bash
cd ~/qwen-candle-srv
export CARGO_TARGET_DIR=/tmp/cargo-target
cargo build --release
```

ผลลัพธ์: build สำเร็จ (`--release` เท่านั้น) ได้ binary ขนาด ~13 MB ที่:

```text
/tmp/cargo-target/release/qwen-candle-srv
```

### 3.4 การรัน Server

```bash
cd ~/qwen-candle-srv
nohup env RAYON_NUM_THREADS=4 QWEN_CTX=6144 \
  /tmp/cargo-target/release/qwen-candle-srv \
  > /home/vscode/qwen-candle-srv/server.log 2>&1 &
echo $! > /home/vscode/qwen-candle-srv/server.pid
```

ค่า default ปัจจุบัน: `QWEN_CTX=6144` (รองรับกำหนดผ่าน env), bind `127.0.0.1:8080`
เวลาโหลดโมเดล: ~10–11 วินาที

### 3.5 ความสามารถของ Server

- Endpoints:
  - `GET /health`
  - `GET /v1/models`
  - `POST /v1/chat/completions`
- รองรับ ChatML และ Qwen3 tool-call template (`<tools>`, `<tool_call>` XML)
- ปิด thinking mode โดย default (`<think>\n\n</think>\n\n`) และ strip thinking จากประวัติ assistant
- หยุดเมื่อเจอ `<|im_end|>` (151645) หรือ `<|endoftext|>` (151643)
- รองรับ `stream: true` (SSE):
  - ส่ง role chunk ทันที
  - heartbeat comment ทุก 10 วินาทีระหว่าง prefill
  - content delta, tool_calls delta, finish chunk, optional usage chunk, `[DONE]`
- รองรับ tool calling:
  - แปลง `<tool_call>{"name":...,"arguments":...}</tool_call>` เป็น OpenAI `tool_calls`
  - รองรับหลาย tool calls ใน response เดียว
  - `finish_reason = "tool_calls"`
- รองรับ `temperature`, `top_p`, `top_k`, `seed`, `stop`, `max_tokens`/`max_completion_tokens`, `response_format`, `stream_options.include_usage`
- ตรวจ context limit และคืน OpenAI-shaped error (`400 invalid_request_error`)
- ใช้ mutex เดียวสำหรับ inference (กัน request ซ้อน) และยกเลิก generation เมื่อ client ปิด stream
- Sampling default: temperature 0.6, top_p 0.95, top_k 20, repeat penalty 1.1 (64 tokens ล่าสุด)
- ใช้ `RawInterleavedKvCache` ของ Candle โดยเริ่มต้นที่ context ที่กำหนด

---

## 4. Phase 3: ผลทดสอบ Local Inference API

| การทดสอบ | ผลลัพธ์ |
| --- | --- |
| `GET /v1/models` | คืน model `qwen3-4b` ถูกต้อง |
| `GET /health` | `{"status":"ok","model":"qwen3-4b","context_length":6144}` |
| Non-stream `"Reply with OK only"` | คืน `choices[0].message.content = "OK"` |
| Streaming SSE | ได้ role chunk, content `"OK"`, finish_reason `stop`, `[DONE]` |
| Streaming tool call | คืน `tool_calls` พร้อม `finish_reason = "tool_calls"` |
| Non-stream tool call | คืน `get_weather` arguments `{"city":"Bangkok"}` ถูกต้อง |
| Context overflow (>8192 ตอนทดสอบก่อนหน้า) | คืน HTTP 400 `invalid_request_error` |

ตัวอย่างผลลัพธ์ tool call:

```json
{
  "choices": [{
    "finish_reason": "tool_calls",
    "message": {
      "content": null,
      "role": "assistant",
      "tool_calls": [{
        "id": "call_...",
        "type": "function",
        "function": {
          "name": "get_weather",
          "arguments": "{\"city\":\"Bangkok\"}"
        }
      }]
    }
  }]
}
```

---

## 5. Phase 4: ตั้งค่า OpenCode

OpenCode ที่ติดตั้งคือ v2.6.4 ซึ่งใช้ V2 config schema จึงต่างจากตัวอย่าง V1 ใน checklist:

- ใช้ `providers` (ไม่ใช่ `provider`)
- ใช้ `package: "@opencode/ai/providers/openai-compatible"` (ไม่ใช่ `npm`)
- ใช้ `settings` (ไม่ใช่ `options`)
- ใช้ `limit.context` / `limit.output` และ `compatibility`

ไฟล์ `~/task-manager/opencode.json` ตั้งค่า:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "candle-local/qwen3-4b",
  "default_agent": "task-coder",
  "providers": {
    "candle-local": {
      "name": "Candle Local",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "http://127.0.0.1:8080/v1",
        "apiKey": "local-dummy-key",
        "headerTimeout": 1200000,
        "chunkTimeout": false,
        "timeout": 7200000
      },
      "models": {
        "qwen3-4b": {
          "name": "Qwen3 4B (Candle CPU)",
          "modelID": "qwen3-4b",
          "capabilities": {
            "tools": true,
            "input": ["text"],
            "output": ["text"]
          },
          "limit": {
            "context": 6144,
            "output": 2048
          },
          "compatibility": {
            "maxTokensField": "max_tokens",
            "streamUsage": false
          }
        }
      }
    }
  },
  "agents": {
    "task-coder": {
      "mode": "primary",
      "model": "candle-local/qwen3-4b",
      "steps": 10,
      "system": "You are a concise coding assistant. Use the write tool to create every requested file with complete working contents, one file per tool call. Keep code minimal and short. Write all requested files. Do not ask questions."
    }
  }
}
```

นอกจากนี้: ปิด plugin/tool ที่ไม่จำเป็นผ่าน `plugins` (`-opencode.tools`, `-opencode.tools.mcp-events`, `-opencode.tools.mcp-resources`, `-opencode.tool.*` หลายตัว) เพื่อลด prompt tokens และเหลือใช้เฉพาะ `write` tool รวมทั้ง deny `execute` ผ่าน permissions

### การเลือกโมเดล

- รัน `opencode` จาก `/home/vscode/task-manager`
- เลือก model reference: `candle-local/qwen3-4b`
- ชื่อในเมนู: `Candle Local → Qwen3 4B (Candle CPU)`
- CLI:

```bash
cd /home/vscode/task-manager
opencode run --standalone --agent task-coder \
  --model candle-local/qwen3-4b "ข้อความ"
```

ผลทดสอบเชื่อมต่อ: prompt `"Reply with OK only."` ผ่าน และได้คำตอบ `OK`

---

## 6. Phase 5: ให้ OpenCode/Qwen สร้างและแก้ Task Manager

### รอบที่ 1: สร้างแอปครั้งแรก

Prompt ตาม checklist (ดัดแปลงให้ใช้ `write` tool และสร้างทีละไฟล์):

> Create a simple Task Manager web app in this folder using Node.js, Express, SQLite (better-sqlite3 or sqlite3), and a single public/index.html with vanilla JS. Support: list tasks, add task, toggle done, delete task. Include package.json and instructions to run.

ผลลัพธ์ (ใช้เวลา ~10 นาที 20 วินาที):

- Qwen เรียก `write` tool 4 ครั้งใน response เดียว สร้าง:
  - `server.js`
  - `package.json`
  - `README.md`
  - `public/index.html`

ข้อบกพร่องที่ตรวจพบ:

1. `server.js` ไม่ได้ใช้ `express.json()` ทำให้ `req.body` เป็น `undefined` ใน `POST /api/tasks`
2. ไม่มี endpoint `PATCH /api/tasks/:id` (มีแต่ `PUT /api/tasks/:id/done` ซึ่งไม่ตรง checklist)
3. `public/index.html` ไม่โหลด task ตอนเปิดหน้า, `<li>` ไม่มี `id`, ทำให้ `toggleDone`/`deleteTask` หา element ไม่เจอ
4. Backend ไม่ตรวจค่าว่าง
5. UI ไม่ได้แสดงข้อมูลหลัง refresh

### รอบที่ 2: ให้ Qwen แก้ `server.js` และ `public/index.html`

Prompt ระบุ requirement ครบถ้วน (express.json, validation 400, PATCH, DELETE, checkbox, renderTasks ฯลฯ)

ผลลัพธ์ (ใช้เวลา ~16 นาที 15 วินาที):

- Qwen เขียน `server.js` ใหม่สำเร็จ (มี `express.json`, validation, `PATCH /api/tasks/:id`, `DELETE`)
- Qwen เขียน `public/index.html` ใหม่ แต่มี syntax error: ใช้ `task.forEach` แทน `tasks.forEach` และขาดวงเล็บปิด

### รอบที่ 3: ให้ Qwen แก้ syntax error ของ `public/index.html`

Prompt ระบุให้ใช้ `tasks.forEach` และตรวจ syntax

ผลลัพธ์ (ใช้เวลา ~7 นาที 47 วินาที):

- Qwen เขียน `public/index.html` ใหม่ ซึ่ง `node --check` ผ่าน (ไม่มี syntax error)
- แต่ยังมี logic bug: ทุก callback เรียก `renderTasks(tasks)` ด้วย array เดิมที่โหลดมาตอนเปิดหน้า แทนการ fetch ใหม่ (`loadTasks()`)

### รอบที่ 4: แก้ stale state และ checkbox bug (สำเร็จ)

Prompt ระบุเจาะจง: ใช้ `loadTasks()` fetch `GET /api/tasks` ใหม่ทุกครั้งใน callback ของ add/toggle/delete, ห้ามเรียก `renderTasks(tasks)` เก่า, ตั้ง `checkbox.checked = Boolean(task.done)`, ส่ง `done: checkbox.checked ? 1 : 0` เพื่อให้ undone ได้, และผูก event ด้วย `addEventListener` แทน `innerHTML`/`onclick`

ผลลัพธ์ (ใช้เวลา ~5 นาที 8 วินาที; ถูกตัดตอน final summary เท่านั้น ไม่กระทบไฟล์):

- Qwen เขียน `public/index.html` ใหม่ทั้งไฟล์ (`write:2874b`, 622 tokens) โดยเรียก `loadTasks()` หลัง add/toggle/delete ทุกครั้ง
- ตั้ง `checkbox.checked = Boolean(task.done)` และ toggle ส่ง `done: checkbox.checked ? 1 : 0`
- ใช้ `addEventListener` และ `span.textContent` ถูกต้อง, มี class `.done` (line-through)
- `node --check` ผ่าน และผ่าน jsdom UI test ทุกข้อ

ผลกระทบหลังรอบที่ 4: add/toggle done/undone/delete อัปเดต UI ทันทีโดยไม่ต้อง refresh และสถานะ persist หลัง refresh จริง

**สรุป Phase 5:** Qwen3-4B ผ่านการสร้างและแก้ Task Manager สำเร็จ แต่ต้องให้ prompt ที่ระบุบั๊กและ design อย่างชัดเจนเป็นรอบ ๆ (รวม 4 รอบ); เมื่อ prompt เจาะจงพอ โมเดลก็แก้ logic ได้เอง

---

## 7. Phase 6: รันและทดสอบ Task Manager

### 7.1 Backend (`server.js`)

ติดตั้ง dependencies:

```bash
cd /home/vscode/task-manager
npm install
```

ผลลัพธ์: สำเร็จ (191 packages, มี vulnerability warnings ตามปกติของ dependency เก่า)

รัน:

```bash
node server.js
```

Server ทำงานที่ port 3000 และมี log: `Server is running on port 3000`

### 7.2 ผลทดสอบ REST API + SQLite

| การทดสอบ | ผลลัพธ์ |
| --- | --- |
| `GET /api/tasks` ครั้งแรก | `200 []` |
| `POST /api/tasks` body `{"text":""}` | `400 {"error":"Text is required"}` |
| `POST /api/tasks` body `{}` | `400 {"error":"Text is required"}` |
| `POST /api/tasks` เพิ่ม Task A | `200 {"id":1,"text":"Test Task A","done":0}` |
| `POST /api/tasks` เพิ่ม Task B | `200 {"id":2,"text":"Test Task B","done":0}` |
| `GET /api/tasks` | คืน task A และ B |
| `PATCH /api/tasks/1` body `{"done":1}` | `200`, DB เปลี่ยนเป็น done = 1 |
| `GET /api/tasks` หลัง patch | Task A done = 1 |
| หยุดและเริ่ม `node server.js` ใหม่ | ข้อมูลยังอยู่ครบ (persistence ผ่าน) |
| `PATCH /api/tasks/2` done = 1 แล้ว done = 0 | DB เปลี่ยนตามถูกต้อง |
| `DELETE /api/tasks/1` | `200 OK`, ลบออกจาก DB |
| `DELETE /api/tasks/999` (ไม่มีอยู่) | `404 {"error":"Task not found"}` |
| สร้างไฟล์ DB และตารางอัตโนมัติ | `task-manager.db` ถูกสร้าง, schema: `tasks(id INTEGER PRIMARY KEY AUTOINCREMENT, text TEXT NOT NULL, done INTEGER NOT NULL DEFAULT 0)` |

หมายเหตุเล็กน้อย: `PATCH /api/tasks/:id` อัปเดต DB ถูกต้อง แต่ response body คืนค่า row ก่อนอัปเดต (minor API contract issue ไม่กระทบการทำงานหลัก)

### 7.3 Frontend (`public/index.html`)

- `node --check` ผ่าน (JavaScript syntax ถูกต้อง)
- มี input, ปุ่ม Add Task, checkbox, task text span, class `.done` (line-through), ปุ่ม Delete
- โหลด tasks ครั้งแรกด้วย `loadTasks()` ที่ fetch `GET /api/tasks` แล้วเรียก `renderTasks(tasks)`
- หลัง add/toggle/delete ทุก callback เรียก `loadTasks()` เพื่อ fetch ข้อมูลใหม่จาก server ไม่ใช้ state เก่า
- checkbox ตั้ง `checked = Boolean(task.done)` และส่ง `PATCH` body `{ done: checkbox.checked ? 1 : 0 }` ทำให้ติ๊ก done/undone ได้ถูกต้อง
- add handler trim ค่าและไม่ส่งถ้าว่าง/มีแต่ช่องว่าง, ล้าง input หลัง POST สำเร็จ

### 7.4 การทดสอบ UI ผ่าน jsdom

ไม่มี browser (Chromium/Chrome/Playwright) ติดตั้งใน environment นี้ จึงทดสอบ DOM + JavaScript จริงด้วย `jsdom` โหลด HTML จาก `http://127.0.0.1:3000/` แล้วจำลอง event (script: `/tmp/opencode/test-ui.mjs`) ผลลัพธ์ `ALL UI TESTS PASSED` (exit 0):

| การทดสอบ UI | ผลลัพธ์ |
| --- | --- |
| เปิดหน้าและโหลดรายการจาก `GET /api/tasks` | ผ่าน (รายการว่างเริ่มต้น) |
| เพิ่ม task ด้วย input + ปุ่ม Add Task | ผ่าน, แสดงใน `<ul>`, trim ช่องว่าง, input ถูกล้าง, บันทึกใน backend |
| กด Add ด้วยค่าว่าง/ช่องว่าง | ผ่าน, ไม่เพิ่มรายการ, ไม่มี JS error |
| ติ๊ก checkbox (done) | ผ่าน, DB done=1, checkbox checked, `<span>` มี class `.done` |
| ยกเลิก checkbox (undone) | ผ่าน, DB done=0, checkbox unchecked, class `.done` ถูกเอาออก |
| Refresh/เปิดหน้าใหม่ | ผ่าน, ข้อมูลและสถานะ undone/done persist ตาม DB |
| คลิก Delete | ผ่าน, แถวหายจาก UI และข้อมูลถูกลบใน DB, ไม่มี JS error |
| Backend validation ผ่าน API | ผ่าน, whitespace-only คืน `400` |

Port 3000 เปิดฟังอยู่ (`*:3000`) และ server Candle เปิดที่ `127.0.0.1:8080`; `.devcontainer/devcontainer.json` มี `forwardPorts: [6080]` เท่านั้น การ forward port 3000 ทำผ่าน Codespaces Ports tab

### 7.5 การเปิด Public ผ่าน Cloudflare Quick Tunnel

ติดตั้ง `cloudflared` v2026.12.2 (linux-amd64) ที่ `~/.local/bin/cloudflared` แล้วรัน:

```bash
nohup ~/.local/bin/cloudflared tunnel --no-autoupdate \
  --url http://127.0.0.1:3000 > /tmp/opencode/cloudflared.log 2>&1 &
```

ผลลัพธ์:
- Public URL: `https://fixed-benjamin-insights-vic.trycloudflare.com`
- ทดสอบจากภายนอกผ่าน tunnel: หน้าเว็บ `GET /` คืน `HTTP 200` (`<title>Task Manager</title>`), `GET /api/tasks` คืน `HTTP 200`
- ผู้ใช้เปิดทดสอบ Task Manager ผ่าน URL ดังกล่าวแล้วและรายงานว่าทดสอบผ่าน
- หมายเหตุ: Quick Tunnel เป็น URL ชั่วคราว ไม่มี authentication และไม่มี uptime guarantee; process จะหยุดเมื่อถูกหยุดหรือ container รีสตาร์ท
- หลังทดสอบเสร็จ ผู้ใช้สั่งลบโปรเจกต์ `~/task-manager` ทั้งหมด; จึงหยุด `cloudflared` และ `node server.js` แล้วลบโฟลเดอร์โปรเจกต์ (คง `/home/vscode/qwen-candle-srv` และรายงานนี้ไว้)

---

## 8. ประสิทธิภาพการ Inference (tokens/s)

วัดจาก Qwen3-4B Q4_K_M บน CPU 4 vCPU (`RAYON_NUM_THREADS=4`, context 6144):

| รายการ | ค่าโดยประมาณ |
| --- | --- |
| โหลดโมเดล | 10–11 วินาที |
| Prefill / prompt processing (prompt 700–2,500 tokens) | ~11–20 tok/s (ลดลงตามความยาว prompt) |
| Generation / decode | ~3.5–4.5 tok/s |
| Throughput รวม (prefill + output) | ~6–11 tok/s |
| RAM หลังโหลดโมเดล | ~4.1 GB RSS |
| RAM ระหว่าง/หลัง inference (ctx 6144) | ~8.4–8.8 GB RSS |
| พื้นที่ว่างระบบ | เหลือ RAM ~3.8 GB, ดิสก์ /workspaces เหลือ ~25 GB |

ตัวอย่างที่วัดจาก log:

- prompt 688 tokens + output 4 tokens: ~40 วินาที (~17 tok/s prefill)
- prompt 892 + output 614: ~197 วินาที (~7.6 tok/s รวม)
- prompt 1,677 + output 754: ~314 วินาที (~7.7 tok/s รวม)
- prompt 2,450 + output 170: ~233 วินาที (~11.2 tok/s รวม)
- prompt 1,033 + output 325 (ทดสอบภาษาไทยผ่าน TUI): ~144 วินาที (~9.4 tok/s รวม)

ข้อสังเกต: เมื่อ OpenCode ยิง title-generation request พร้อมกับ main request พร้อมกัน จะมีการรอคิวที่ mutex และทำให้ `elapsed_ms` ของบาง request รวมเวลารอคิวด้วย

---

## 9. ปัญหาและข้อเสนอแนะ

### ปัญหาที่พบ

1. **PATCH response คืนค่าเก่า:** `PATCH /api/tasks/:id` อัปเดต DB ถูกต้อง แต่ response body คืน row ก่อนอัปเดต (minor API contract issue; UI เรียก `loadTasks()` ใหม่จึงไม่กระทบการทำงาน)
2. **OpenCode config ต่างจาก checklist:** เนื่องจาก OpenCode v2.6.4 ใช้ V2 schema (`providers`/`settings`)
3. **Prompt tokens ค่อนข้างสูง:** OpenCode ใส่ tool instruction เพิ่ม ~1,000 tokens ทำให้ prefill ช้าบน CPU; การปิด tool ที่ไม่จำเป็นช่วยลดได้บางส่วน
4. **Generation ช้า:** Qwen3-4B บน CPU 4 cores ใช้เวลา 5–16 นาทีต่อการแก้ไฟล์หนึ่งรอบ
5. **โมเดลต้องการ prompt เจาะจง:** Qwen3-4B แก้บั๊ก frontend สำเร็จหลังระบุชื่อฟังก์ชัน/เงื่อนไขให้ชัดเจน (ต้องใช้ 4 รอบ) หากปล่อยให้หาเองมักพลาด logic

### ข้อเสนอแนะ

- เมื่อให้โมเดลเล็กสร้าง/แก้โค้ด ควรระบุ requirement และจุดที่ผิดเป็นข้อ ๆ ชัดเจน แล้วตรวจด้วย `node --check` + UI/API test ทุกครั้ง
- ทดสอบ UI จริงด้วย jsdom หรือ browser headless เพื่อจับ bug เชิง state/event ที่ static check มองไม่เห็น
- หากต้องการความเร็วเพิ่ม: ลด `limit.output` / ปิด title generation / ใช้ context 4096–6144 / คง `RAYON_NUM_THREADS=4`
- หลีกเลี่ยงการรัน OpenCode หลาย session พร้อมกัน เพราะจะแย่ง CPU และคิว inference

---

## 10. วิธีรันระบบทั้งหมด

### 1) Candle Qwen3 Server

```bash
cd /home/vscode/qwen-candle-srv
nohup env RAYON_NUM_THREADS=4 QWEN_CTX=6144 \
  /tmp/cargo-target/release/qwen-candle-srv \
  > /home/vscode/qwen-candle-srv/server.log 2>&1 &
echo $! > /home/vscode/qwen-candle-srv/server.pid
curl http://127.0.0.1:8080/v1/models
```

### 2) OpenCode

```bash
cd /home/vscode/task-manager
opencode
# เลือก model: candle-local/qwen3-4b
```

### 3) Task Manager

```bash
cd /home/vscode/task-manager
npm install
npm start
# เปิด http://localhost:3000
```

### 4) หยุด Process

```bash
kill $(cat /home/vscode/qwen-candle-srv/server.pid)
pkill -f 'node server.js'
```

---

## 11. ไฟล์อ้างอิง

- `/home/vscode/qwen-candle-srv/src/main.rs` — Candle HTTP server
- `/home/vscode/qwen-candle-srv/Cargo.toml` — Rust dependencies
- `/home/vscode/qwen-candle-srv/server.log` — request/inference logs
- `/home/vscode/task-manager/README.md` — instructions ถูกสร้างโดย Qwen (ถูกลบพร้อมโปรเจกต์หลังทดสอบ)
- `/home/vscode/task-manager/` — โปรเจกต์ Task Manager ทั้งหมดถูก **ลบออกหลังผู้ใช้ทดสอบผ่าน** (รวม `server.js`, `public/index.html`, `task-manager.db`, `node_modules`, `opencode.json`, `package.json`)
- `/workspaces/cloud-pc/docs/checklist.md` — checklist ที่อัปเดตผลการทดสอบครบทุก Phase
- `/tmp/opencode/oc-build.log` — log การสร้างแอปครั้งแรก
- `/tmp/opencode/oc-fix1.log` — log การแก้รอบที่ 1
- `/tmp/opencode/oc-fix2.log` — log การแก้รอบที่ 2
- `/tmp/opencode/oc-fix3.log` — log การแก้รอบที่ 3
- `/tmp/opencode/oc-fix4.log` — log การแก้รอบที่ 4
- `/tmp/opencode/test-ui.mjs` — jsdom UI test script
