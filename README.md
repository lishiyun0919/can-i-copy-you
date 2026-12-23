# can i copy you?

**两个模型，一具身体。一个读你的情绪，一个读你的动作。它们互不知道对方的存在。**

*Two models, one body. A face classifier reads your emotion. A pose classifier reads your action. They do not know about each other. Watch them disagree.*

An interactive art installation by **Shiyun Li (李诗韵)**
PhD Research · Department of the Arts, University of Bologna

→ [Live demo](https://lishiyun0919.github.io/can-i-copy-you/)

---

## What is this?

A browser-based installation where a single webcam feed is read simultaneously by two independent neural networks:

- **Face branch** — a Teachable Machine image classifier trained on Paul Ekman's 8 "basic emotions" (anger, contempt, disgust, fear, happiness, sadness, surprise, neutral)
- **Body branch** — a Teachable Machine pose classifier trained on 9 everyday actions (walking, jogging, hand waving, hand clapping, jumping, answering phone, handshake, sit/stand, body moving)

The two models share the same video frame but produce predictions in **incommensurable** category systems — one reports inner states, the other outer behaviors. A **contradiction index** (geometric mean of both confidences) shows how assertively the machine is splitting you into two incompatible descriptions.

All inference runs locally. No images leave your device.

## 这是什么？

一件浏览器端实时交互装置。同一个摄像头流被两个互不知道对方存在的神经网络同时读取：面部分类器按 Ekman 八种"基本情绪"给你贴标签，身体分类器按九种日常动作给你贴标签。两套标签系统不可通约（incommensurable）——一个在报告你的内在状态，一个在报告你的外在行为。屏幕中间的矛盾指数（contradiction index）显示机器以多高的自信度正在把你拆成两个人。

所有推理在本地完成，不上传任何数据。

---

## Setup / 部署

### 1. Clone

```bash
git clone https://github.com/lishiyun0919/can-i-copy-you.git
cd can-i-copy-you
```

### 2. Add your model files

Place Teachable Machine exports into two folders:

```
models/
├── face/
│   ├── model.json
│   ├── metadata.json
│   └── weights.bin
└── pose/
    ├── model.json
    ├── metadata.json
    └── weights.bin
```

> **Important**: The face model uses `@teachablemachine/image`; the pose model uses `@teachablemachine/pose`. They have different metadata formats. Do not mix them.

### 3. Add your reaction images

```
img/
├── FE ANGRY/       0.jpg, 1.jpg, ... up to 59.jpg
├── FE CONTEMPT/
├── FE DISGUST/
├── FE FEAR/
├── FE HAPPY/
├── FE NEUTRAL/
├── FE SAD/
├── FE SURPRISE/
├── answer phone/
├── body moving/
├── hand clapping/
├── hand shake/
├── hand waving/
├── jogging/
├── jumpping/
├── sit down, stand up/
└── walking/
```

Images are probed lazily at indices `0.jpg` through `59.jpg`. If you have more, change `PROBE_MAX` in `index.html`. If you have fewer, unused indices are silently skipped.

> **Note on folder names**: spaces and commas in folder names are URL-encoded automatically by the code (`encodeURIComponent`). If deploying to a server that doesn't support spaces in paths, rename folders and update `metadata.json` labels accordingly.

### 4. Serve locally

Webcam access requires HTTPS or localhost. The simplest way:

```bash
# Python 3
python3 -m http.server 8000

# then open http://localhost:8000
```

### 5. Deploy to GitHub Pages

```bash
git add .
git commit -m "initial commit"
git push origin main
```

Then go to **Settings → Pages → Source: main branch** and your site will be live at `https://lishiyun0919.github.io/can-i-copy-you/`.

> ⚠️ **GitHub Pages has a soft limit of ~1 GB per repo**. If your `img/` folder is very large, consider using [Git LFS](https://git-lfs.github.com/) or hosting images externally and updating `IMG_ROOT` in the code.

---

## Final folder structure

```
can-i-copy-you/
├── index.html              ← single-file application (HTML + CSS + JS)
├── README.md
├── LICENSE
├── og-image.png            ← social sharing preview (optional, create your own)
├── models/
│   ├── face/
│   │   ├── model.json
│   │   ├── metadata.json
│   │   └── weights.bin
│   └── pose/
│       ├── model.json
│       ├── metadata.json
│       └── weights.bin
└── img/
    ├── FE ANGRY/
    ├── FE CONTEMPT/
    ├── FE DISGUST/
    ├── FE FEAR/
    ├── FE HAPPY/
    ├── FE NEUTRAL/
    ├── FE SAD/
    ├── FE SURPRISE/
    ├── answer phone/
    ├── body moving/
    ├── hand clapping/
    ├── hand shake/
    ├── hand waving/
    ├── jogging/
    ├── jumpping/
    ├── sit down, stand up/
    └── walking/
```

---

## Technical notes

- **Single HTML file**: all CSS and JS are inline — no build step, no dependencies beyond the CDN-loaded TensorFlow.js and Teachable Machine libraries.
- **Shared webcam**: only one `getUserMedia()` call. Both models read the identical canvas frame via `Promise.all`, ensuring temporal alignment.
- **Smoothing**: a 15-frame sliding-window majority vote prevents label flicker. Reaction images only swap when the smoothed label changes.
- **Contradiction index**: `√(face_confidence × pose_confidence)`. High values mean both models are simultaneously asserting confident but incommensurable claims about the same body.
- **Image probing**: the code tries to load `0.jpg` through `59.jpg` for each label folder. Successfully loaded URLs are cached; 404s are silently ignored. No server-side directory listing required.
- **URL encoding**: folder names with spaces (e.g. `FE HAPPY`) are passed through `encodeURIComponent()` before being used in image URLs.

## Customization

| What | Where |
|---|---|
| Model paths | `FACE_DIR` and `POSE_DIR` constants at the top of the `<script>` block |
| Image folder root | `IMG_ROOT` |
| Image extension | `IMG_EXT` (default: `jpg`) |
| Max images per label | `PROBE_MAX` (default: `60`) |
| Smoothing sensitivity | `SMOOTH_N` (default: `15` frames; raise for more stability) |
| Colors | CSS custom properties in `:root` — `--accent` (face, red), `--accent2` (body, cyan) |

---

## Research context

This work is part of a doctoral research project at the University of Bologna (Department of the Arts) investigating the intersection of machine vision, visual culture, and data politics. The dual-model design is informed by:

- **Barrett et al. (2019)** — challenging the scientific basis of facial emotion recognition
- **Crawford & Paglen (2019)** — the politics of ML training-set taxonomies
- **Jack et al. (2012)** — cross-cultural divergence in emotion perception
- **Kuhn (1962)** — incommensurability between paradigms

A cross-cultural empirical study comparing European and Chinese audiences' experiences with this installation is in preparation.

→ Full artist statement and research protocol available upon request.

---

## License

The source code of this installation is released under the [MIT License](LICENSE).

The reaction images in `img/` and the trained model weights in `models/` are part of the artwork and are **not** covered by the MIT License. Please contact the artist for exhibition, reproduction, or redistribution.

---

## Contact

**Shiyun Li (李诗韵)**
[lishiyun.org](https://lishiyun.org)
Department of the Arts, University of Bologna
