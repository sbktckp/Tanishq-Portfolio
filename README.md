<h1 align="center">TANISHQ KANSAL · PORTFOLIO</h1>
<p align="center"><b>A personal portfolio for Tanishq Kansal, Managing Director of AxiomPrep and Academic Content Head at Examlytics.</b><br>A dark wine theme with a scroll-driven 3D particle journey that reshapes itself as you read.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/React_Three_Fiber-3D-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="React Three Fiber" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/GLSL-shaders-5586A4?style=for-the-badge" alt="GLSL shaders" />
</p>

<p align="center">
  <a href="https://tanishqk.in"><b>tanishqk.in</b></a> &nbsp;·&nbsp;
  <a href="#read-the-code-in-this-order">read the code</a>
</p>

<p align="center"><img src=".github/preview.png" alt="Tanishq Kansal portfolio" width="88%" /></p>

---

## WHAT THIS IS

A portfolio for an academic content lead who designs NEET and IIT-JEE assessments. It had to read as calm and corporate for recruiters and partners, yet feel memorable. The answer is a quiet page over a living background: 12,000 particles (5,000 on phones) that form a new shape for each section, morphing on the graphics card as the reader scrolls.

## WHAT I BUILT

| | |
|---|---|
| **A scroll-driven 3D journey** | Each page section has a matching particle formation. As a section climbs the screen, the particles morph from one shape to the next. |
| **Morphing on the GPU** | A custom shader holds the current shape in `position` and the next in `target`, and blends between them on the graphics card, so the CPU does almost nothing per frame. |
| **Deterministic shapes** | Formations use seeded random numbers, so every visit draws exactly the same shapes. |
| **Graceful fallbacks** | The 3D layer only loads when the browser supports WebGL and the reader has not asked for reduced motion. Everyone else gets the same page with a soft wine glow. |
| **Small, careful motion** | Glass cards that lean toward the cursor, count-up figures and section reveals, all respecting reduced motion. |
| **Practical contact** | Profile links, WhatsApp, calendar booking and a resume download. The resume's HTML source is in [`resume/`](resume/) so the PDF can be regenerated. |

## READ THE CODE IN THIS ORDER

1. **[`components/three/scenes.ts`](components/three/scenes.ts)**: the journey as data, one entry per page section, keyed by element id.
2. **[`components/three/formations.ts`](components/three/formations.ts)**: how each particle shape is generated from seeded randomness.
3. **[`components/three/shaders.ts`](components/three/shaders.ts)**: the vertex and fragment shaders that do the morph.
4. **[`components/three/Journey.tsx`](components/three/Journey.tsx)**: turning scroll position into a scene number (2.5 means halfway from scene 2 to 3) and driving the shader with it.
5. **[`components/three/Backdrop.tsx`](components/three/Backdrop.tsx)** with **[`lib/webgl.ts`](lib/webgl.ts)**: the WebGL and reduced-motion checks that decide whether 3D loads at all.
6. **[`lib/data.ts`](lib/data.ts)**: all of the portfolio's content in one typed file.

## RUN IT LOCALLY

```bash
git clone https://github.com/sbktckp/Tanishq-Portfolio.git
cd Tanishq-Portfolio
npm install
npm run dev      # http://localhost:3000
npm run build
```

No environment variables are needed.

## STRUCTURE

```
app/              layout, page, generated icons and Open Graph image
components/
  three/          the 3D journey: scenes, formations, shaders, backdrop
  motion/         CountUp, Reveal, TiltCard
  hero/           the hero and its basketball
lib/
  data.ts         every piece of content
  webgl.ts        WebGL support check
resume/           HTML source of the resume
```

## WHAT I LEARNED

- **Move per-frame work to the GPU.** Blending two shapes in a shader is far cheaper than updating thousands of positions in JavaScript.
- **Describe animation as data.** A list of scenes keyed to page ids made the journey easy to extend without touching the render loop.
- **Always have a calm fallback.** A portfolio has to work for a recruiter on an old laptop, not just on a gaming GPU.

---

<p align="center">Built by <a href="https://smit.website"><b>Smit Bharat Patil</b></a> for Tanishq Kansal.<br><sub>The content, photographs and resume belong to Tanishq Kansal. The code is shared so others can learn from it.</sub></p>
