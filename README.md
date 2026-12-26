# agentOffice: Kantor AI Agent

> Simulasi kantor 3D berisi 15 agent AI di 8 divisi. Pengguna memberi perintah sebagai kepala IT, lalu agent bekerja langsung di folder proyek lokal.

![Seluruh gedung](docs/overview-tower.jpg)

## Fitur utama

- **Agent dengan tool:** membaca, menulis, dan mengedit berkas, menjalankan perintah, mencari di web, dan mengetes endpoint lokal.
- **Delegasi lintas divisi:** PM membagi tugas ke agent backend, frontend, QA, dan lainnya.
- **Memori proyek bersama:** hasil kerja satu agent bisa dibaca agent lain.
- **Kontrol pengguna:** status Git, diff per berkas, dan undo perubahan AI.
- **To-Do dan Auto-Pilot:** daftar tugas dijalankan berurutan.

| Mode jalan | Chat dengan agent |
|---|---|
| ![Mode jalan](docs/boss-mode-floor2.jpg) | ![Chat agent](docs/boss-chat-interaction.jpg) |

## Tech stack

| Lapis | Teknologi |
|---|---|
| Frontend | JavaScript, Three.js, Vite |
| Backend | Node.js, Express |
| Model AI | OpenAI-compatible, Ollama, llama.cpp, LM Studio, Anthropic Claude |

> Kode sumber tidak dipublikasikan. Nama agent pada gambar adalah tokoh fiktif.
