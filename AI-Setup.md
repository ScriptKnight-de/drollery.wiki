# AI setup

AI is optional. Nothing is bundled and nothing runs until you set it up.

| Job | What it does | What the model receives |
|---|---|---|
| Transcription | writes down speech, so it becomes searchable | the audio as a small MP3 |
| Naming and tagging | suggests title, description and tags | a preview picture and/or the transcript |

![AI settings](images/settings-ai.jpg)

## Add a model

**Settings > AI models > Add model**, pick a preset, adjust the address, save, and press **Test**.

![Adding a model](images/settings-ai-model-new.jpg)

Any OpenAI-compatible service works (Ollama, llama.cpp, LocalAI, OpenAI, OpenRouter, Groq ...). Drollery asks the server for
its model list, so you can pick the name instead of typing it. A model can also be a **command** on the server, for
example `whisper-cli -m /models/ggml-tiny.bin -f {input} -nt`.

> Command models added in the web interface are **off** until `allow_command_models = true` is set in
> [`config.toml`](Configuration#configtoml). If you already use one, add that line after updating to 0.31. Commands written in
> `config.toml` itself are not affected.

![Editing a model](images/settings-ai-model.jpg)

Then assign it under **What each model does**, and choose whether it runs automatically for new items.

## Local speech-to-text (Whisper)

With the project's Compose file:

```bash
echo 'COMPOSE_PROFILES=whisper' >> .env
docker compose up -d          # downloads the model once (about 460 MB)
```

Add a model with the **Whisper server** preset (`http://whisper:8000/v1`) and assign it to **Transcription**.

## Local tagging (Ollama)

Sized for 4 CPU cores and 4 GB of memory; the model is loaded only while it works.

```bash
echo 'COMPOSE_PROFILES=ollama' >> .env        # or: whisper,ollama
docker compose up -d
docker compose exec ollama ollama pull moondream
```

Add a model with the preset **Ollama (local vision)**, change the address to `http://ollama:11434/v1`, and assign it to
**Naming and tagging**.

| Model | Download (approx.) | Notes |
|---|---|---|
| `moondream` | 1.7 GB | small picture model |
| `llava-phi3` | 2.9 GB | better descriptions, tight on 4 GB |
| `qwen2.5:1.5b` | 1 GB | text only: tags from transcripts |

## Process what you already have

**Process all existing items** on the AI page runs the assigned models over the whole library. To do only some items,
[select them](Library-and-Search#selecting-several-items) and press **Run AI**. Keep **Jobs at the same time** at 1 on
small machines.

## Privacy

A local model keeps everything on your machine. With a cloud service, the pictures and transcripts you process are sent
to that company.
