# AI Task Scheduler

A small task-planning website whose application is written in C++17. The C++ server generates and serves the HTML/CSS interface directly from a string in `src/main.cpp`; there are no separate HTML or JavaScript source files.

Paste an email or chat message, optionally attach one screenshot, and ask a locally running Ollama model to extract actionable tasks. Tasks can be removed and are kept in memory while the server is running.

## Requirements

- CMake 3.20+
- A C++17 compiler
- Ollama with a vision-capable model, such as `gemma3:4b`
- Internet access during the first CMake configure, to download the C++ dependencies

## Run

```sh
ollama pull gemma3:4b
cmake -S . -B build
cmake --build build
./build/ai_task_scheduler
```

On Windows, run `build\Debug\ai_task_scheduler.exe` (or the matching configuration directory).

Open <http://127.0.0.1:8080>. To use a different model, set `OLLAMA_MODEL` before starting the server. Ollama is expected at `http://127.0.0.1:11434`.

The server binds to loopback only. Uploaded text and image contents are sent to the local Ollama service; nothing is sent to a hosted AI API by this app. Model results can be incorrect, so review tasks and dates. The task list is currently in memory and is cleared when the server restarts.
