# Butterchurn Visualization Pipeline - Dokumentacja Techniczna

Dokument opisuje kompletny pipeline wizualizacji Butterchurn - portu MilkDrop do WebGL.
Przeznaczony do pomocy przy portowaniu do egui/Rust.

## Spis Tresci

1. [Architektura Ogolna](#1-architektura-ogolna)
2. [Format Presetow](#2-format-presetow)
3. [Ladowanie i Kompilacja Presetow](#3-ladowanie-i-kompilacja-presetow)
4. [Przetwarzanie Audio](#4-przetwarzanie-audio)
5. [WebGL Context i Framebuffery](#5-webgl-context-i-framebuffery)
6. [Mesh Warp - Siatka Deformacji](#6-mesh-warp---siatka-deformacji)
7. [Pipeline Renderowania](#7-pipeline-renderowania)
8. [Shadery GLSL](#8-shadery-glsl)
9. [Blending Presetow](#9-blending-presetow)
10. [Kluczowe Klasy](#10-kluczowe-klasy)
11. [Wskazowki dla Portu Rust/egui](#11-wskazowki-dla-portu-rustegui)

---

## 1. Architektura Ogolna

### Diagram Przeplywu Danych

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           WEJSCIE                                       │
├─────────────────────────────────────────────────────────────────────────┤
│  Audio Input (Web Audio API)     │   Preset JSON                        │
│         │                        │         │                            │
│         ▼                        │         ▼                            │
│  ┌──────────────┐               │  ┌──────────────────┐                │
│  │AudioProcessor│               │  │ WASM/JS Compile  │                │
│  │  FFT + Split │               │  │  (eel-wasm)      │                │
│  └──────┬───────┘               │  └────────┬─────────┘                │
│         │                        │           │                          │
│         ▼                        │           ▼                          │
│  ┌──────────────┐               │  ┌──────────────────┐                │
│  │ AudioLevels  │               │  │ Variable Pools   │                │
│  │bass/mid/treb │               │  │ (WebAssembly.    │                │
│  │ + attenuation│               │  │  Global)         │                │
│  └──────┬───────┘               │  └────────┬─────────┘                │
└─────────┼───────────────────────┴───────────┼──────────────────────────┘
          │                                   │
          ▼                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        EQUATIONS EXECUTION                              │
├─────────────────────────────────────────────────────────────────────────┤
│  1. init_eqs()     - Raz przy ladowaniu presetu                        │
│  2. frame_eqs()    - Kazda klatka (globalVars -> mdVSFrame)            │
│  3. pixel_eqs()    - Dla kazdego wierzcholka siatki (mesh)             │
│         │                                                               │
│         ▼                                                               │
│  ┌──────────────────────┐                                              │
│  │ warpUVs + warpColor  │ - Tablica UV dla deformacji siatki           │
│  └──────────┬───────────┘                                              │
└─────────────┼───────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        RENDER PIPELINE                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  prevTexture ──┬──► [Warp Shader] ──► targetFrameBuffer                │
│                │           │                                            │
│                │           ▼                                            │
│                │    [Blur Shaders x3] ──► blurTexture1/2/3             │
│                │           │                                            │
│                │           ▼                                            │
│                │    [Motion Vectors]                                    │
│                │    [Custom Shapes x4]                                  │
│                │    [Custom Waves x4]                                   │
│                │    [Basic Waveform]                                    │
│                │    [Darken Center]                                     │
│                │    [Borders]                                           │
│                │           │                                            │
│                │           ▼                                            │
│                └──► [Comp Shader] ──► Output/FXAA                      │
│                            │                                            │
│                            ▼                                            │
│                     Canvas 2D Output                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Glowne Komponenty

| Plik | Klasa | Odpowiedzialnosc |
|------|-------|------------------|
| `src/index.js` | `Butterchurn` | Entry point, fabryka Visualizer |
| `src/visualizer.js` | `Visualizer` | Orkiestracja, ladowanie presetow |
| `src/rendering/renderer.js` | `Renderer` | Renderowanie WebGL, petla render |
| `src/audio/audioProcessor.js` | `AudioProcessor` | FFT, analiza audio |
| `src/audio/audioLevels.js` | `AudioLevels` | Ekstrakcja bass/mid/treb |

---

## 2. Format Presetow

### Struktura JSON Presetu

```javascript
{
  // === GLOBALNE PARAMETRY BAZOWE ===
  "baseVals": {
    // Parametry decay/motion
    "decay": 0.98,          // Zanikanie poprzedniej klatki (0-1)
    "zoom": 1.0,            // Zoom centralny
    "zoomexp": 1.0,         // Eksponent zoom (wplywa na rozklad)
    "rot": 0.0,             // Rotacja (radiany)
    "warp": 1.0,            // Intensywnosc warp
    "warpanimspeed": 1.0,   // Predkosc animacji warp
    "warpscale": 1.0,       // Skala warp

    // Przesuniecie/skalowanie
    "cx": 0.5, "cy": 0.5,   // Centrum rotacji/zoom
    "sx": 1.0, "sy": 1.0,   // Skalowanie X/Y
    "dx": 0.0, "dy": 0.0,   // Przesuniecie X/Y

    // Waveform
    "wave_mode": 0,         // Tryb fali (0-7)
    "wave_x": 0.5,          // Pozycja X fali
    "wave_y": 0.5,          // Pozycja Y fali
    "wave_r": 1.0,          // Kolor R
    "wave_g": 1.0,          // Kolor G
    "wave_b": 1.0,          // Kolor B
    "wave_a": 0.8,          // Alpha
    "wave_mystery": 0.0,    // Parametr "mystery"
    "wave_dots": 0,         // Rysuj jako punkty
    "wave_thick": 0,        // Gruba linia

    // Motion vectors
    "mv_x": 12.0, "mv_y": 9.0,    // Ilosc wektorow
    "mv_dx": 0.0, "mv_dy": 0.0,   // Offset
    "mv_l": 0.9,                   // Dlugosc
    "mv_r": 1.0, "mv_g": 1.0, "mv_b": 1.0, "mv_a": 1.0,

    // Borders
    "ob_size": 0.01,              // Zewnetrzna ramka
    "ob_r": 0, "ob_g": 0, "ob_b": 0, "ob_a": 0,
    "ib_size": 0.01,              // Wewnetrzna ramka
    "ib_r": 0.25, "ib_g": 0.25, "ib_b": 0.25, "ib_a": 0,

    // Efekty post-process
    "brighten": 0,
    "darken": 0,
    "solarize": 0,
    "invert": 0,
    "gammaadj": 2.0,
    "darken_center": 0,

    // Blur
    "b1n": 0, "b1x": 1, "b1ed": 0.25,
    "b2n": 0, "b2x": 1,
    "b3n": 0, "b3x": 1,

    // Inne
    "wrap": 1,              // Wrap texture
    "echo_zoom": 2,
    "echo_alpha": 0,
    "echo_orient": 0,
  },

  // === ROWNANIA (EEL lub JavaScript) ===
  // Wersja EEL (kompilowana do WASM):
  "init_eqs_eel": "q1 = 0; q2 = rand(100);",
  "frame_eqs_eel": "zoom = 1.01 + 0.02*bass_att; rot = 0.01*sin(time);",
  "pixel_eqs_eel": "warp = warp + rad*0.1;",

  // Wersja JavaScript (fallback):
  "init_eqs_str": "a.q1 = 0; a.q2 = Math.random()*100;",
  "frame_eqs_str": "a.zoom = 1.01 + 0.02*a.bass_att; a.rot = 0.01*Math.sin(a.time);",
  "pixel_eqs_str": "a.warp = a.warp + a.rad*0.1;",

  // === CUSTOM SHAPES (max 4) ===
  "shapes": [
    {
      "baseVals": {
        "enabled": 1,
        "sides": 4,           // Liczba bokow
        "x": 0.5, "y": 0.5,   // Pozycja
        "rad": 0.1,           // Promien
        "ang": 0,             // Kat
        "r": 1, "g": 0, "b": 0, "a": 1,       // Kolor wnetrza
        "r2": 0, "g2": 1, "b2": 0, "a2": 0,   // Kolor zewnetrzny
        "border_r": 1, "border_g": 1, "border_b": 1, "border_a": 0.1,
        "thickoutline": 0,
        "textured": 0,
        "tex_zoom": 1, "tex_ang": 0,
        "additive": 0,
        "num_inst": 1,        // Liczba instancji
      },
      "init_eqs_eel": "...",
      "frame_eqs_eel": "..."
    }
    // ... do 4 shapes
  ],

  // === CUSTOM WAVES (max 4) ===
  "waves": [
    {
      "baseVals": {
        "enabled": 1,
        "samples": 512,       // Liczba probek
        "sep": 0,             // Separacja L/R
        "scaling": 1.0,
        "smoothing": 0.5,
        "r": 1, "g": 1, "b": 1, "a": 1,
        "spectrum": 0,        // 0=waveform, 1=spectrum
        "usedots": 0,
        "thick": 0,
        "additive": 0,
      },
      "init_eqs_eel": "...",
      "frame_eqs_eel": "...",
      "point_eqs_eel": "..."  // Wykonywane dla kazdego punktu
    }
    // ... do 4 waves
  ],

  // === SHADERY GLSL ===
  "warp": "shader_body { ret = texture(sampler_main, uv).rgb * decay; }",
  "comp": "shader_body { ret = texture(sampler_main, uv).rgb; }"
}
```

### Zmienne Dostepne w Rownaniach

#### Zmienne Globalne (tylko do odczytu)
```
frame       - Numer klatki
time        - Czas od startu (sekundy)
fps         - Klatki na sekunde
bass        - Poziom basu (wzgledem sredniej)
mid         - Poziom srednich
treb        - Poziom wysokich
bass_att    - Bas z atenuacja (attack/release)
mid_att     - Mid z atenuacja
treb_att    - Treb z atenuacja
meshx       - Szerokosc siatki mesh
meshy       - Wysokosc siatki mesh
aspectx     - Aspect ratio X
aspecty     - Aspect ratio Y
pixelsx     - Szerokosc tekstury w pikselach
pixelsy     - Wysokosc tekstury w pikselach
```

#### Zmienne Per-Pixel (w pixel_eqs)
```
x, y        - Pozycja (0-1)
rad         - Odleglosc od centrum
ang         - Kat od centrum (radiany)
```

#### Zmienne Q (q1-q32)
Uzytkownik moze uzywac q1-q32 do przekazywania wartosci miedzy:
- init_eqs -> frame_eqs -> pixel_eqs -> shadery GLSL

#### Zmienne T (t1-t8)
Lokalne dla shapes/waves, resetowane miedzy instancjami.

---

## 3. Ladowanie i Kompilacja Presetow

### Sciezka WASM (wydajna)

```
src/visualizer.js:loadWASMPreset() (linia 475-686)
```

1. **Tworzenie Pool'i Zmiennych**
```javascript
// Kazda zmienna to WebAssembly.Global
const wasmVarPools = {
  perFrame: {
    zoom: new WebAssembly.Global({ value: "f64", mutable: true }, 1.0),
    bass: new WebAssembly.Global({ value: "f64", mutable: true }, 0),
    // ... wszystkie baseVals + globals + q1-q32
  },
  perVertex: {
    // To samo + x, y, rad, ang
  },
  shapePerFrame0..3: { /* shape vars */ },
  wavePerFrame0..3: { /* wave vars */ }
};
```

2. **Kompilacja EEL do WASM**
```javascript
import { loadModule } from "eel-wasm";

const mod = await loadModule({
  pools: wasmVarPools,
  functions: {
    presetInit: { pool: "perFrame", code: preset.init_eqs_eel },
    perFrame: { pool: "perFrame", code: preset.frame_eqs_eel },
    perPixel: { pool: "perVertex", code: preset.pixel_eqs_eel },
  },
  eelVersion: 2,
});

// Wynik: mod.exports.presetInit(), mod.exports.perFrame(), mod.exports.perPixel()
```

3. **AssemblyScript dla Pixel Equations**
```javascript
// Optymalizacja: pixel_eqs wykonywane w WASM dla calej siatki naraz
preset.pixel_eqs_wasm(
  runVertEQs,      // bool: czy uruchamiac per-vertex
  mesh_width,
  mesh_height,
  time,
  warpanimspeed,
  warpscale,
  aspectx,
  aspecty
);
```

### Sciezka JavaScript (fallback)

```javascript
// src/visualizer.js:loadJSPreset() (linia 688-749)
preset.init_eqs = new Function("a", `${preset.init_eqs_str} return a;`);
preset.frame_eqs = new Function("a", `${preset.frame_eqs_str} return a;`);
preset.pixel_eqs = new Function("a", `${preset.pixel_eqs_str} return a;`);
```

---

## 4. Przetwarzanie Audio

### AudioProcessor (`src/audio/audioProcessor.js`)

```javascript
class AudioProcessor {
  constructor(context) {
    this.numSamps = 512;        // Wynikowa liczba probek
    this.fftSize = 1024;        // Rozmiar FFT

    // Web Audio API
    this.analyser = context.createAnalyser();
    this.analyser.fftSize = 1024;
    this.analyser.smoothingTimeConstant = 0.0;  // Bez wygladzania

    // Stereo split
    this.splitter = context.createChannelSplitter(2);
    this.analyserL = context.createAnalyser();
    this.analyserR = context.createAnalyser();
  }

  processAudio() {
    // 1. Pobierz dane z Web Audio (0-255)
    this.analyser.getByteTimeDomainData(this.timeByteArray);

    // 2. Konwertuj na signed (-128 do 127)
    for (let i = 0; i < this.fftSize; i++) {
      this.timeArray[i] = this.timeByteArray[i] - 128;
    }

    // 3. Smoothing sasiadow
    this.tempTimeArrayL[i] = 0.5 * (
      this.timeByteArraySignedL[i] +
      this.timeByteArraySignedL[i-1]
    );

    // 4. Downsampling 2x (1024 -> 512)
    if (i % 2 === 0) {
      this.timeArrayL[j] = this.tempTimeArrayL[i];
    }

    // 5. FFT
    this.freqArray = this.fft.timeToFrequencyDomain(this.timeArray);
  }
}
```

### AudioLevels (`src/audio/audioLevels.js`)

```javascript
class AudioLevels {
  constructor() {
    // Zakresy czestotliwosci (przy 44100 Hz)
    // Bass:  20 Hz - 320 Hz
    // Mid:   320 Hz - 2800 Hz
    // Treb:  2800 Hz - 11025 Hz

    this.val = [0, 0, 0];      // Aktualne wartosci
    this.imm = [0, 0, 0];      // Natychmiastowe
    this.att = [1, 1, 1];      // Z atenuacja (attack/release)
    this.avg = [1, 1, 1];      // Srednia krotkoterminowa
    this.longAvg = [1, 1, 1];  // Srednia dlugoterminowa
  }

  updateAudioLevels(fps, frame) {
    // Sumowanie FFT bins w zakresach
    for (let j = this.starts[i]; j < this.stops[i]; j++) {
      this.imm[i] += this.audio.freqArray[j];
    }

    // Attack/release dynamics
    if (this.imm[i] > this.avg[i]) {
      rate = 0.2;   // Szybki attack
    } else {
      rate = 0.5;   // Wolniejszy release
    }
    this.avg[i] = this.avg[i] * rate + this.imm[i] * (1 - rate);

    // Normalizacja wzgledem dlugiej sredniej
    this.val[i] = this.imm[i] / this.longAvg[i];
    this.att[i] = this.avg[i] / this.longAvg[i];
  }
}
```

---

## 5. WebGL Context i Framebuffery

### Inicjalizacja Kontekstu

```javascript
// src/visualizer.js:28-34
this.gl = canvas.getContext("webgl2", {
  alpha: false,           // Bez przezroczystosci
  antialias: false,       // AA wylaczone (FXAA opcjonalne)
  depth: false,           // Bez depth buffer
  stencil: false,         // Bez stencil buffer
  premultipliedAlpha: false,
});
```

### Framebuffery i Tekstury

```javascript
// src/rendering/renderer.js:72-112

// === GLOWNE FRAMEBUFFERY ===
this.prevFrameBuffer     // Poprzednia klatka (input do warp)
this.targetFrameBuffer   // Aktualna klatka (output warp)
this.compFrameBuffer     // Composition (po wszystkich efektach)

// === TEKSTURY ===
this.prevTexture         // Bound do prevFrameBuffer
this.targetTexture       // Bound do targetFrameBuffer
this.compTexture         // Bound do compFrameBuffer

// === BLUR TEKSTURY (kaskadowe) ===
// Kazdy BlurShader ma wlasna teksture
this.blurTexture1        // 50% rozdzielczosci
this.blurTexture2        // 12.5% rozdzielczosci
this.blurTexture3        // 6.25% rozdzielczosci
```

### Konfiguracja Tekstur

```javascript
// src/rendering/renderer.js:766-823
bindFrameBufferTexture(targetFrameBuffer, targetTexture) {
  gl.texImage2D(
    gl.TEXTURE_2D, 0,
    gl.RGBA,                    // Format
    this.texsizeX,              // Szerokosc
    this.texsizeY,              // Wysokosc
    0,
    gl.RGBA,
    gl.UNSIGNED_BYTE,
    new Uint8Array(width * height * 4)
  );

  gl.generateMipmap(gl.TEXTURE_2D);

  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR_MIPMAP_LINEAR);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);

  // Anisotropic filtering jesli dostepne
  if (this.anisoExt) {
    gl.texParameterf(gl.TEXTURE_2D,
      this.anisoExt.TEXTURE_MAX_ANISOTROPY_EXT,
      maxAnisotropy
    );
  }
}
```

---

## 6. Mesh Warp - Siatka Deformacji

### Budowanie Geometrii Siatki

```javascript
// src/rendering/shaders/warp.js:98-139
buildPositions() {
  const gridX = this.mesh_width;   // Default: 48
  const gridY = this.mesh_height;  // Default: 36

  // Wierzcholki: (gridX+1) x (gridY+1) = 49x37 = 1813
  const vertices = [];
  for (let iy = 0; iy <= gridY; iy++) {
    for (let ix = 0; ix <= gridX; ix++) {
      // Pozycja w przestrzeni clip (-1 do 1)
      const x = (ix / gridX) * 2 - 1;
      const y = (iy / gridY) * 2 - 1;
      vertices.push(x, -y, 0);
    }
  }

  // Indeksy: 2 trojkaty na kwadrat = gridX * gridY * 6
  const indices = [];
  for (let iy = 0; iy < gridY; iy++) {
    for (let ix = 0; ix < gridX; ix++) {
      const a = ix + (gridX + 1) * iy;
      const b = ix + (gridX + 1) * (iy + 1);
      const c = ix + 1 + (gridX + 1) * (iy + 1);
      const d = ix + 1 + (gridX + 1) * iy;
      indices.push(a, b, d);  // Trojkat 1
      indices.push(b, c, d);  // Trojkat 2
    }
  }
}
```

### Obliczanie Warp UV

```javascript
// src/rendering/renderer.js:420-651
runPixelEquations(presetEquationRunner, mdVSFrame, globalVars, blending) {
  for (let iz = 0; iz <= gridZ; iz++) {
    for (let ix = 0; ix <= gridX; ix++) {
      // 1. Pozycja normalizowana
      const x = (ix / gridX) * 2.0 - 1.0;  // -1 do 1
      const y = (iz / gridZ) * 2.0 - 1.0;

      // 2. Promien i kat
      const rad = Math.sqrt(x*x*aspectx*aspectx + y*y*aspecty*aspecty);
      const ang = Math.atan2(y * aspecty, x * aspectx);

      // 3. Uruchom pixel equations (modyfikuja zoom, warp, rot, etc.)
      if (presetEquationRunner.runVertEQs) {
        mdVSVertex.x = x * 0.5 * aspectx + 0.5;
        mdVSVertex.y = y * -0.5 * aspecty + 0.5;
        mdVSVertex.rad = rad;
        mdVSVertex.ang = ang;
        mdVSVertex = presetEquationRunner.runPixelEquations(mdVSVertex);
      }

      // 4. Zoom transform
      const zoom2V = zoom ** (zoomExp ** (rad * 2.0 - 1.0));
      let u = x * 0.5 * aspectx / zoom2V + 0.5;
      let v = -y * 0.5 * aspecty / zoom2V + 0.5;

      // 5. Scale transform
      u = (u - cx) / sx + cx;
      v = (v - cy) / sy + cy;

      // 6. Warp transform (sinusoidalne znieksztalcenie)
      if (warp !== 0) {
        const warpTime = time * warpanimspeed;
        u += warp * 0.0035 * Math.sin(warpTime*0.333 + x*warpf0 - y*warpf3);
        v += warp * 0.0035 * Math.cos(warpTime*0.375 - x*warpf2 + y*warpf1);
        // ... wiecej harmonicznych
      }

      // 7. Rotation transform
      const cosRot = Math.cos(rot);
      const sinRot = Math.sin(rot);
      const u2 = u - cx;
      const v2 = v - cy;
      u = u2 * cosRot - v2 * sinRot + cx;
      v = u2 * sinRot + v2 * cosRot + cy;

      // 8. Translation
      u -= dx;
      v -= dy;

      // 9. Aspect correction
      u = (u - 0.5) / aspectx + 0.5;
      v = (v - 0.5) / aspecty + 0.5;

      // 10. Zapisz do tablicy
      this.warpUVs[offset] = u;
      this.warpUVs[offset + 1] = v;
    }
  }
}
```

---

## 7. Pipeline Renderowania

### Glowna Petla Render

```javascript
// src/rendering/renderer.js:825-1107
render({ audioLevels, elapsedTime } = {}) {
  // === 1. TIMING ===
  this.calcTimeAndFPS(elapsedTime);
  this.frameNum += 1;

  // === 2. AUDIO ===
  this.audio.sampleAudio();
  this.audioLevels.updateAudioLevels(this.fps, this.frameNum);

  // === 3. GLOBAL VARS ===
  const globalVars = {
    frame: this.frameNum,
    time: this.time,
    fps: this.fps,
    bass: this.audioLevels.bass,
    bass_att: this.audioLevels.bass_att,
    mid: this.audioLevels.mid,
    mid_att: this.audioLevels.mid_att,
    treb: this.audioLevels.treb,
    treb_att: this.audioLevels.treb_att,
    meshx: this.mesh_width,
    meshy: this.mesh_height,
    aspectx: this.invAspectx,
    aspecty: this.invAspecty,
    pixelsx: this.texsizeX,
    pixelsy: this.texsizeY,
  };

  // === 4. FRAME EQUATIONS ===
  const mdVSFrame = this.presetEquationRunner.runFrameEquations(globalVars);

  // === 5. PIXEL EQUATIONS ===
  this.runPixelEquations(this.presetEquationRunner, mdVSFrame, globalVars, false);

  // === 6. SWAP BUFFERS ===
  [this.targetTexture, this.prevTexture] = [this.prevTexture, this.targetTexture];
  [this.targetFrameBuffer, this.prevFrameBuffer] = [this.prevFrameBuffer, this.targetFrameBuffer];

  gl.bindTexture(gl.TEXTURE_2D, this.prevTexture);
  gl.generateMipmap(gl.TEXTURE_2D);

  // === 7. WARP PASS ===
  this.bindFrambufferAndSetViewport(this.targetFrameBuffer, this.texsizeX, this.texsizeY);
  gl.clear(gl.COLOR_BUFFER_BIT);
  gl.enable(gl.BLEND);
  gl.blendFunc(gl.SRC_ALPHA, gl.ONE_MINUS_SRC_ALPHA);

  this.warpShader.renderQuadTexture(
    false,                     // blending
    this.prevTexture,          // input texture
    this.blurTexture1/2/3,     // blur textures
    blurMins, blurMaxs,        // blur parameters
    mdVSFrame,                 // frame variables
    this.presetEquationRunner.mdVSQAfterFrame,  // Q variables
    this.warpUVs,              // deformation UVs
    this.warpColor             // blend colors
  );

  // === 8. BLUR PASSES ===
  if (this.numBlurPasses > 0) {
    this.blurShader1.renderBlurTexture(this.targetTexture, ...);
    if (this.numBlurPasses > 1) {
      this.blurShader2.renderBlurTexture(this.blurTexture1, ...);
      if (this.numBlurPasses > 2) {
        this.blurShader3.renderBlurTexture(this.blurTexture2, ...);
      }
    }
  }

  // === 9. CUSTOM ELEMENTS (na targetFrameBuffer) ===
  this.motionVectors.drawMotionVectors(mdVSFrame, this.warpUVs);

  this.customShapes.forEach((shape, i) => {
    shape.drawCustomShape(...);
  });

  this.customWaveforms.forEach((waveform, i) => {
    waveform.drawCustomWaveform(
      this.audio.timeArrayL,
      this.audio.timeArrayR,
      this.audio.freqArrayL,
      this.audio.freqArrayR,
      ...
    );
  });

  this.basicWaveform.drawBasicWaveform(...);
  this.darkenCenter.drawDarkenCenter(mdVSFrame);
  this.outerBorder.drawBorder(...);
  this.innerBorder.drawBorder(...);

  // === 10. COMPOSITION PASS ===
  this.renderToScreen();
}
```

### Composition Pass

```javascript
// src/rendering/renderer.js:1109-1185
renderToScreen() {
  // Bind output (screen lub compFrameBuffer jesli FXAA)
  if (this.outputFXAA) {
    this.bindFrambufferAndSetViewport(this.compFrameBuffer, ...);
  } else {
    this.bindFrambufferAndSetViewport(null, this.width, this.height);
  }

  // Renderuj comp shader
  this.compShader.renderQuadTexture(
    false,
    this.targetTexture,
    this.blurTexture1/2/3,
    blurMins, blurMaxs,
    mdVSFrame,
    this.presetEquationRunner.mdVSQAfterFrame,
    this.warpColor
  );

  // Opcjonalne FXAA
  if (this.outputFXAA) {
    gl.bindTexture(gl.TEXTURE_2D, this.compTexture);
    gl.generateMipmap(gl.TEXTURE_2D);
    this.bindFrambufferAndSetViewport(null, this.width, this.height);
    this.outputShader.renderQuadTexture(this.compTexture);
  }
}
```

---

## 8. Shadery GLSL

### Warp Shader - Vertex

```glsl
// src/rendering/shaders/warp.js:176-192
#version 300 es
precision highp float;

in vec2 aPos;        // Pozycja wierzcholka (-1 do 1)
in vec2 aWarpUv;     // Obliczone warp UV
in vec4 aWarpColor;  // Kolor blendingu

out vec2 uv;         // UV dla samplera
out vec2 uv_orig;    // Oryginalne UV (0-1)
out vec4 vColor;     // Kolor

void main() {
  gl_Position = vec4(aPos, 0.0, 1.0);
  uv_orig = aPos * 0.5 + 0.5;  // Konwersja -1..1 do 0..1
  uv = aWarpUv;                // Zdeformowane UV
  vColor = aWarpColor;
}
```

### Warp Shader - Fragment

```glsl
// src/rendering/shaders/warp.js:196-326
#version 300 es
precision highp float;

// === INPUTS ===
in vec2 uv;          // Zdeformowane UV (z pixel_eqs)
in vec2 uv_orig;     // Oryginalne UV
in vec4 vColor;      // Blending color

out vec4 fragColor;

// === SAMPLERY ===
uniform sampler2D sampler_main;       // Poprzednia klatka
uniform sampler2D sampler_fw_main;    // Filter wrap
uniform sampler2D sampler_fc_main;    // Filter clamp
uniform sampler2D sampler_blur1/2/3;  // Blur levels
uniform sampler2D sampler_noise_lq/mq/hq;  // Procedural noise
uniform sampler3D sampler_noisevol_lq/hq;  // 3D noise

// === UNIFORMY ===
uniform float time, frame, fps;
uniform float decay;
uniform float bass, mid, treb;
uniform float bass_att, mid_att, treb_att;
uniform vec4 texsize;  // (width, height, 1/width, 1/height)
uniform vec4 aspect;

// === Q VARIABLES (packed jako vec4) ===
uniform vec4 _qa;  // q1, q2, q3, q4
uniform vec4 _qb;  // q5, q6, q7, q8
// ... do _qh (q29-q32)

#define q1 _qa.x
#define q2 _qa.y
// ...

// === BLUR PARAMS ===
uniform float blur1_min, blur1_max;
uniform float scale1, bias1;
// ...

// === RANDOM ===
uniform vec4 rand_frame;   // Random per frame
uniform vec4 rand_preset;  // Random per preset (stale)

// === ROAM (animowane wartosci) ===
uniform vec4 slow_roam_cos;  // cos(time * 0.005/0.008/0.013/0.022)
uniform vec4 roam_cos;       // cos(time * 0.3/1.3/5.0/20.0)
uniform vec4 slow_roam_sin;
uniform vec4 roam_sin;

float PI = 3.14159265359;

// === USER SHADER HEADER (z presetu) ===
${fragShaderHeaderText}

void main() {
  vec3 ret;

  // Pomocnicze zmienne
  float rad = length(uv_orig - 0.5);
  float ang = atan(uv_orig.x - 0.5, uv_orig.y - 0.5);

  // === USER SHADER BODY (z presetu) ===
  ${fragShaderText}
  // Typowy kod:
  // ret = texture(sampler_main, uv).rgb * decay;

  fragColor = vec4(ret, 1.0) * vColor;
}
```

### Comp Shader

Struktura bardzo podobna do warp shader, ale:
- Nie uzywa warpUVs (renderuje fullscreen quad)
- Stosowany po wszystkich efektach
- Moze stosowac dodatkowe post-processing

### Przykladowe Shader Bodies

```glsl
// Prosty decay
shader_body {
  ret = texture(sampler_main, uv).rgb * decay;
}

// Z blur sampling
shader_body {
  vec3 blur = texture(sampler_blur1, uv).rgb;
  ret = texture(sampler_main, uv).rgb * 0.9 + blur * 0.1;
}

// Feedback z modulacja
shader_body {
  float wave = sin(uv.x * 10.0 + time);
  vec2 offset = vec2(wave * 0.01, 0.0);
  ret = texture(sampler_main, uv + offset).rgb * decay;
}
```

---

## 9. Blending Presetow

### Inicjalizacja Blendingu

```javascript
// src/rendering/renderer.js:191-277
loadPreset(preset, blendTime) {
  // Utworz pattern blendingu
  this.blendPattern.createBlendPattern();

  this.blending = true;
  this.blendStartTime = this.time;
  this.blendDuration = blendTime;
  this.blendProgress = 0;

  // Zachowaj poprzedni preset
  this.prevPresetEquationRunner = this.presetEquationRunner;
  this.prevPreset = this.preset;
  this.preset = preset;

  // Swap shadery
  [this.prevWarpShader, this.warpShader] = [this.warpShader, this.prevWarpShader];
  [this.prevCompShader, this.compShader] = [this.compShader, this.prevCompShader];
}
```

### Blend Pattern

Kazdy wierzcholek ma losowy offset czasowy dla plynnego przejscia:
```javascript
// src/rendering/blendPattern.js
createBlendPattern() {
  for (let i = 0; i < numVertices; i++) {
    this.vertInfoA[i] = random() * 2 - 1;  // Kierunek blendingu
    this.vertInfoC[i] = random() * 0.7;    // Offset czasowy
  }
}
```

### Interpolacja Frame Equations

```javascript
// src/rendering/renderer.js:653-724
static mixFrameEquations(blendProgress, mdVSFrame, mdVSFramePrev) {
  // Smooth interpolation (cosine ease)
  const mix = 0.5 - 0.5 * Math.cos(blendProgress * Math.PI);
  const mix2 = 1 - mix;

  // Interpoluj wartosci float
  mixedFrame.decay = mix * mdVSFrame.decay + mix2 * mdVSFramePrev.decay;
  mixedFrame.zoom = mix * mdVSFrame.zoom + mix2 * mdVSFramePrev.zoom;
  mixedFrame.rot = mix * mdVSFrame.rot + mix2 * mdVSFramePrev.rot;
  // ... wszystkie parametry

  // Snap switch dla wartosci dyskretnych (w polowie blendingu)
  const snapPoint = 0.5;
  mixedFrame.wave_mode = mix < snapPoint ? mdVSFramePrev.wave_mode : mdVSFrame.wave_mode;
  mixedFrame.wave_dots = mix < snapPoint ? mdVSFramePrev.wave_dots : mdVSFrame.wave_dots;

  return mixedFrame;
}
```

### Dual Rendering podczas Blendingu

```javascript
// src/rendering/renderer.js:927-969
if (this.blending) {
  // 1. Renderuj poprzedni preset
  this.prevWarpShader.renderQuadTexture(
    false,  // bez blendingu alpha
    this.prevTexture,
    ...
    this.prevMDVSFrame,
    this.prevPresetEquationRunner.mdVSQAfterFrame,
    this.warpUVs,
    this.warpColor  // alpha = 1
  );

  // 2. Renderuj nowy preset z alpha blending
  this.warpShader.renderQuadTexture(
    true,   // z blendingiem alpha
    this.prevTexture,
    ...
    mdVSFrameMixed,
    this.presetEquationRunner.mdVSQAfterFrame,
    this.warpUVs,
    this.warpColor  // alpha = blendProgress (per-vertex)
  );
}
```

---

## 10. Kluczowe Klasy

| Klasa | Plik | Opis |
|-------|------|------|
| **Visualizer** | `src/visualizer.js` | Glowny kontroler, ladowanie presetow, WASM/JS |
| **Renderer** | `src/rendering/renderer.js` | WebGL rendering, framebuffers, render loop |
| **AudioProcessor** | `src/audio/audioProcessor.js` | Web Audio API, FFT, stereo split |
| **AudioLevels** | `src/audio/audioLevels.js` | Ekstrakcja bass/mid/treb |
| **PresetEquationRunner** | `src/equations/presetEquationRunner.js` | JavaScript equation execution |
| **PresetEquationRunnerWASM** | `src/equations/presetEquationRunnerWASM.js` | WASM variable management |
| **WarpShader** | `src/rendering/shaders/warp.js` | Geometry deformation shader |
| **CompShader** | `src/rendering/shaders/comp.js` | Composition shader |
| **BlurShader** | `src/rendering/shaders/blur/blur.js` | Cascade blur |
| **BasicWaveform** | `src/rendering/waves/basicWaveform.js` | Standard waveform display |
| **CustomWaveform** | `src/rendering/waves/customWaveform.js` | User-defined waveforms |
| **CustomShape** | `src/rendering/shapes/customShape.js` | User-defined shapes |
| **MotionVectors** | `src/rendering/motionVectors/motionVectors.js` | Motion vector field |
| **Noise** | `src/noise/noise.js` | Procedural noise textures |
| **BlendPattern** | `src/rendering/blendPattern.js` | Preset transition pattern |

---

## 11. Wskazowki dla Portu Rust/egui

### Architektura Zalecana

```rust
// Glowne moduly
mod audio {
    pub struct AudioProcessor { ... }
    pub struct AudioLevels { ... }
}

mod preset {
    pub struct Preset { ... }
    pub struct BaseVals { ... }
    pub struct CustomShape { ... }
    pub struct CustomWave { ... }
}

mod equations {
    // Interpretator EEL lub kompilator do WASM
    pub trait EquationRunner { ... }
}

mod renderer {
    pub struct Renderer { ... }
    pub struct WarpShader { ... }
    pub struct CompShader { ... }
    pub struct BlurShader { ... }
}
```

### Kluczowe Roznice dla Rust

1. **WebAssembly.Global -> normalne zmienne**
   - W Rust nie potrzebujesz WebAssembly.Global
   - Uzyj zwyklych `f64` w strukturach

2. **EEL equations**
   - Opcja 1: Parser + interpreter w Rust
   - Opcja 2: Kompilacja EEL do GLSL w CPU
   - Opcja 3: Uzycie `eel-wasm` przez wasm-bindgen

3. **egui Integration**
```rust
use egui_glow::EguiGlow;

impl App {
    fn update(&mut self, ctx: &egui::Context, frame: &mut eframe::Frame) {
        // Renderuj wizualizacje do tekstury
        self.visualizer.render(frame.gl());

        // Wyswietl teksture w egui
        egui::Image::new(self.viz_texture, size).paint_at(ui, rect);
    }
}
```

4. **Audio w Rust**
   - Uzyj `cpal` dla audio input
   - Uzyj `rustfft` dla FFT
   - Implementacja `AudioProcessor` jest prosta do przeportowania

5. **Mesh Generation**
   - Uzyj `lyon` lub recznie generuj vertices/indices
   - Format identyczny jak w JS (patrz `buildPositions()`)

6. **Shadery**
   - Shadery GLSL sa kompatybilne (WebGL2 = OpenGL ES 3.0)
   - Tylko zmien version na `#version 300 es` lub `#version 330 core`

### Przykladowa Struktura Projektu

```
butterchurn-rs/
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── audio/
│   │   ├── mod.rs
│   │   ├── processor.rs
│   │   └── levels.rs
│   ├── preset/
│   │   ├── mod.rs
│   │   ├── parser.rs
│   │   └── types.rs
│   ├── equations/
│   │   ├── mod.rs
│   │   ├── eel_parser.rs
│   │   └── runner.rs
│   ├── renderer/
│   │   ├── mod.rs
│   │   ├── warp.rs
│   │   ├── comp.rs
│   │   ├── blur.rs
│   │   └── shapes.rs
│   └── egui_integration.rs
└── shaders/
    ├── warp.vert
    ├── warp.frag
    ├── comp.vert
    ├── comp.frag
    └── blur.frag
```

### Krytyczne Aspekty do Zachowania

1. **Feedback Loop**: Poprzednia klatka -> transformacja -> nowa klatka
2. **Mesh deformacja**: Warp UV obliczane per-wierzcholek
3. **Audio normalizacja**: bass/mid/treb wzgledem dlugiej sredniej
4. **Blending presetow**: Plynne przejscie z pattern'em per-vertex
5. **Kolejnosc renderowania**: Warp -> Blur -> Elements -> Comp

---

*Dokument wygenerowany na podstawie analizy Butterchurn v2.x*
