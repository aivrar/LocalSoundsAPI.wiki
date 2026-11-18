# ACE-Step Music

**ACE-Step 3.5B** generates **songs with vocals and lyrics**, or instrumentals, **up to 60 seconds**, in nearly any genre. Write a style line, add lyrics, and it renders several takes. **CLAP** ranks them against your style description.

![ACE-Step panel with style and lyrics](images/ace-step.png)

> **Use ACE-Step for** songs, vocals, genre music and longer musical passages.
> **Use** [[Stable Audio|Stable-Audio]] for sound effects and short loops.

🔊 **Listen:** [ACE-Step sample: indie pop with vocals](samples/ace-step-indie-pop.mp3)

## Step by step

1. **Load the model** on a GPU (the first load downloads ~7.8 GB, plus the shared CLAP scorer).
2. **Write the prompt** (format below).
3. Set **duration**, **steps** and the number of **variants**.
4. Click **Generate**. The bar tracks progress across variants:

![ACE-Step generating](images/ace-step-progress.png)

5. Play the takes. The best CLAP match comes first:

![ACE-Step results](images/ace-step-result.png)

## Prompt format

The **first line is the style**; **every line after it is lyrics**. Section tags such as `[verse]` and `[chorus]` help structure the song:

```text
indie pop, 110bpm, warm electric guitar, soft synth pads, female vocals, dreamy, uplifting
[verse]
City lights are fading into blue
Every road I follow leads to you
[chorus]
We are running with the summer sun
Hearts on fire, we have only just begun
```

**Style line ideas**

| Genre | Style line |
|---|---|
| EDM | `edm drop, 128bpm, supersaw, punchy kick, sidechain, riser` |
| Lo-fi | `lo-fi hip-hop, 85bpm, dusty vinyl, mellow piano, rain ambiance` |
| Rock | `alternative rock, 140bpm, distorted guitars, live drums, male vocals, energetic` |
| Jazz | `smooth jazz, 90bpm, saxophone lead, upright bass, brushed drums` |
| Cinematic | `epic orchestral, 70bpm, strings, brass, taiko drums, heroic` |

**Instrumental:** write only the style line and add `instrumental` to it.

## Settings that matter

| Setting | Default | Guidance |
|---|---|---|
| **Duration** | 10 s (1–60) | Longer songs take proportionally longer. |
| **Steps** | 60 (10–200) | 60 is a good default; 80–100 adds polish. |
| **Guidance** | 3.5 (1–10) | How closely the style is followed. |
| **Variants** | 3 (1–4) | More takes to choose from. |
| **Seed** | random | Fix it to iterate on lyrics with the same feel. |
| **Scheduler** | euler | Leave as is unless experimenting. |

Advanced options (omega, guidance interval/decay, text/lyric guidance, ERG flags, OSS steps) are explained in [chapter 9 of the manual](https://github.com/aivrar/LocalSoundsAPI/blob/main/manual/09-ace-step-music.md).

## API

```bash
curl -X POST http://127.0.0.1:5006/ace_infer -H "Content-Type: application/json" -d "{\"prompt\": \"lo-fi hip-hop, 85bpm, mellow piano, instrumental\", \"duration\": 20, \"steps\": 60, \"num_waveforms_per_prompt\": 2, \"device\": \"0\"}"
```

Load first with `POST /ace_load` and `{"device": "0"}`. See [[API Reference|API-Reference]].
