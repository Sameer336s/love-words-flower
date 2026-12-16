# Rebuild prompt — "Love Words Flower" (sentence-built peony-rose, React Three Fiber + GLSL)

Paste this whole message into an AI coding agent that has a terminal and a filesystem
(Claude Code, Cursor, Codex, Windsurf, an agent with a shell, etc.). It is written to be
executed, not summarised.

---

## 0 · Mission

Build a browser piece called **Love Words Flower**: a peony-rose made **only of sentences**
that mean "I love you", in **117 languages**, each written in its own script. About 22,000
sentences gather out of the dark, form a tiny bud, rise on a growing stem and open layer by
layer into a full bloom above a black mirror. **There is no flower model.** Every petal, leaf,
sepal, the stem and the spiral centre are sentences. Remove the text and nothing remains.

## 1 · Fidelity contract (read before writing a single line)

1. Reproduce **every file below byte for byte**. Same file paths, same file names, same
   import specifiers, same numbers, same comments, same blank lines, same key order.
2. Do **not** refactor, rename, reformat, "clean up", lint-fix, prettier-ise, tree-shake,
   reorder, modernise, memoise further, extract components, add TypeScript, add types,
   add error handling, add tests, add comments of your own, or remove any comment that is
   already there.
3. Do **not** change, bump, add or remove a single dependency or version in `package.json`.
   Do not add `three-stdlib`, `leva`, `zustand`, `tailwind`, a UI library, an animation
   library other than `gsap`, or any second post-processing stack.
4. Do **not** "fix" the strings in `languageData.json`. They are already correct, including
   the right-to-left ones and the duplicated-looking vowel marks of the Indic entries.
   They are exactly what the atlas needs.
5. Do **not** replace the GLSL with stock materials, `Text`/`Text3D` from drei, sprite
   labels, canvas textures per sentence, or an HTML overlay. The look depends on the custom
   vertex shader in `src/shaders/wordShaders.js`.
6. Do **not** delete the odd-looking details that make it work: `frustumCulled={false}`,
   `alphaToCoverage: true`, `renderOrder`, `instanceCount`, the `four` set of vec4
   attributes, `mixContrast`/`mixStrength={62}` on the mirror, `dpr={[1, 2]}`, the
   `Math.min(dt, 0.05)` clamp, the `key={playId}` remount, the `guard++ < 500` loop bound,
   the `1e-6`/`1e-14`/`1e-9` epsilons, the `smoothstep`-based thresholds.
7. If a file would be too long to emit in one message, split it — but the final bytes on disk
   must be identical to the text given here.
8. When you are done, run the checks in section 4. If a check fails, fix the **transcription**,
   never the design.

## 2 · Target tree

```
love-words-flower/
├─ package.json
├─ index.html
├─ vite.config.js
├─ README.md
├─ tools/
│  └─ build_fonts.py
└─ src/
   ├─ main.jsx
   ├─ styles.css
   ├─ App.jsx
   ├─ components/
   │  ├─ Experience.jsx
   │  ├─ TypographyFlower.jsx
   │  ├─ CameraController.jsx
   │  ├─ ReflectiveFloor.jsx
   │  └─ ParticleSystem.jsx
   ├─ animations/
   │  └─ growthTimeline.js
   ├─ shaders/
   │  └─ wordShaders.js
   ├─ utils/
   │  ├─ fonts.js
   │  ├─ textAtlas.js
   │  ├─ typographyPlacement.js
   │  ├─ petalCoordinates.js
   │  └─ languageData.json
   └─ fonts/
      └─ manifest.json
```

Node.js 18+ required. All 21 files are given in full in section 3. Create them in this order:
config, entry, components, animation, shaders, utils, fonts, tools.

## 3 · The files

Each file is complete. Nothing is elided. Copy the contents of each code block exactly.

### 3.1 · `package.json`

Dependencies and scripts. Version numbers are exact — do not bump, widen or reorder them.

````json
{
  "name": "love-words-flower",
  "version": "1.0.0",
  "description": "",
  "scripts": {
    "start": "npm install && vite --open",
    "dev": "vite",
    "build": "vite build",
    "build:single": "vite build --mode single --outDir dist-single",
    "preview": "vite preview",
    "fonts": "python3 tools/build_fonts.py"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "@react-three/drei": "^9.122.0",
    "@react-three/fiber": "^8.18.0",
    "@react-three/postprocessing": "^2.19.1",
    "gsap": "^3.15.1",
    "postprocessing": "^6.39.6",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "three": "^0.169.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.7.0",
    "vite": "^5.4.21",
    "vite-plugin-singlefile": "^2.3.4"
  },
  "private": true,
  "type": "module"
}
````

### 3.2 · `index.html`

The page. One root div, one module script. Nothing else.

````html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>The language of love</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
````

### 3.3 · `vite.config.js`

Vite config plus the one-file build mode.

````js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import { viteSingleFile } from 'vite-plugin-singlefile'

// `npm run build:single` produces one self-contained HTML file (fonts inlined)
export default defineConfig(({ mode }) => ({
  plugins: [react(), ...(mode === 'single' ? [viteSingleFile()] : [])],
  build: { assetsInlineLimit: mode === 'single' ? 100_000_000 : 4096, chunkSizeWarningLimit: 2000 },
}))
````

### 3.4 · `src/main.jsx`

Starts React.

````jsx
import { createRoot } from 'react-dom/client'
import App from './App'
import './styles.css'

createRoot(document.getElementById('root')).render(<App />)
````

### 3.5 · `src/styles.css`

Full-screen dark stage.

````css
html, body, #root { margin: 0; height: 100%; background: #050205; overflow: hidden; }
canvas { display: block; touch-action: none; }
````

### 3.6 · `src/App.jsx`

Fonts -> glyph atlas -> flower guides -> the 3D scene. Press R to replay.

````jsx
import { useEffect, useState } from 'react'
import { Canvas } from '@react-three/fiber'
import languages from './utils/languageData.json'
import { loadFonts } from './utils/fonts'
import { buildAtlas } from './utils/textAtlas'
import { buildFlower } from './utils/petalCoordinates'
import Experience from './components/Experience'

// No titles, captions, counts or controls on screen: the sentences are the only text.
// (Press R to replay the growth.)
export default function App() {
  const [data, setData] = useState(null)
  const [playId, setPlayId] = useState(0)

  useEffect(() => {
    loadFonts().then((stacks) => {
      const atlas = buildAtlas(languages, stacks)
      const small = Math.min(window.innerWidth, window.innerHeight) < 700
      const t0 = performance.now()
      const flower = buildFlower(atlas.entries, { density: small ? 0.6 : 1 })
      console.info(`[flower] ${flower.count} sentences · ${flower.languages} languages · ${(performance.now() - t0) | 0} ms`)
      setData({ atlas, flower })
    })
    const onKey = (e) => (e.key === 'r' || e.key === 'R') && setPlayId((n) => n + 1)
    window.addEventListener('keydown', onKey)
    return () => window.removeEventListener('keydown', onKey)
  }, [])

  return (
    <Canvas
      dpr={[1, 2]}
      gl={{ antialias: false, powerPreference: 'high-performance' }}
      camera={{ fov: 38, near: 0.05, far: 250, position: [3, 2, 4] }}
    >
      {data && <Experience key={playId} atlas={data.atlas} flower={data.flower} playId={playId} />}
    </Canvas>
  )
}
````

### 3.7 · `src/components/Experience.jsx`

Scene, lights, fog, bloom + vignette, the master timeline and its uniforms.

````jsx
import { useEffect, useLayoutEffect, useMemo, useState } from 'react'
import { useFrame } from '@react-three/fiber'
import { EffectComposer, Bloom, Vignette } from '@react-three/postprocessing'
import * as THREE from 'three'
import TypographyFlower from './TypographyFlower'
import ReflectiveFloor from './ReflectiveFloor'
import ParticleSystem from './ParticleSystem'
import CameraController from './CameraController'
import { createGrowthTimeline } from '../animations/growthTimeline'
import { STEM } from '../utils/petalCoordinates'

function Lighting() {
  // lights for the glossy floor; the sentences carry their own pink key / champagne rim in-shader
  return (
    <>
      <ambientLight intensity={1} color="#ffe6ee" />
      <pointLight position={[3, 8, 5]} intensity={40} distance={30} color="#ffb3c8" />
      <spotLight position={[-6, 10, -4]} angle={0.5} penumbra={1} intensity={60} color="#ffe2b8" />
    </>
  )
}

export default function Experience({ atlas, flower, playId }) {
  const [free, setFree] = useState(false)
  const uniforms = useMemo(
    () => ({
      uTime: { value: 0 }, uGrow: { value: 0 }, uAssemble: { value: 0 }, uBudScale: { value: 0.16 },
      uBloom: { value: 0 }, uLeaf: { value: 0 }, uLeafOpen: { value: 0 }, uSway: { value: 0 }, uDust: { value: 0 },
      uB0: { value: STEM.P0 }, uB1: { value: STEM.P1 }, uB2: { value: STEM.P2 }, uB3: { value: STEM.P3 },
      uHeadBase: { value: flower.headBase },
    }),
    [flower]
  )
  const cam = useMemo(() => ({}), [])

  useLayoutEffect(() => {
    setFree(false)
    const tl = createGrowthTimeline(uniforms, cam, { onComplete: () => setFree(true) })
    // dev helpers: ?seek=12 jumps into the growth, &pause freezes it there
    const q = new URLSearchParams(window.location.search)
    const seek = Number(q.get('seek'))
    if (seek && playId === 0) {
      tl.seek(seek)
      if (q.has('pause')) tl.pause()
    }
    return () => tl.kill()
  }, [uniforms, cam, playId])

  useFrame((_, dt) => {
    uniforms.uTime.value += Math.min(dt, 0.05)
  })

  return (
    <>
      <color attach="background" args={['#070306']} />
      <fogExp2 attach="fog" args={['#070306', 0.03]} />
      <Lighting />
      <TypographyFlower atlas={atlas} flower={flower} uniforms={uniforms} />
      <ParticleSystem uniforms={uniforms} />
      <ReflectiveFloor />
      <CameraController cam={cam} uniforms={uniforms} free={free} />
      <EffectComposer multisampling={4}>
        <Bloom mipmapBlur luminanceThreshold={0.86} luminanceSmoothing={0.2} intensity={0.35} radius={0.6} />
        <Vignette eskil={false} offset={0.3} darkness={0.6} />
      </EffectComposer>
    </>
  )
}
````

### 3.8 · `src/components/TypographyFlower.jsx`

All ~22,000 sentences: one InstancedBufferGeometry, 2 draw calls.

````jsx
import { useMemo } from 'react'
import * as THREE from 'three'
import { solidVertex, solidFragment, glowVertex, glowFragment } from '../shaders/wordShaders'

/**
 * The whole flower — stem, leaves, sepals, every petal and the spiral centre — is one
 * InstancedBufferGeometry of sentence quads, drawn in two passes. No flower mesh exists.
 */
export default function TypographyFlower({ atlas, flower, uniforms }) {
  const geometry = useMemo(() => {
    const base = new THREE.PlaneGeometry(1, 1, 8, 1)
    const g = new THREE.InstancedBufferGeometry()
    g.index = base.index
    g.setAttribute('position', base.getAttribute('position'))
    g.setAttribute('uv', base.getAttribute('uv'))
    const four = new Set(['iUV', 'iShape', 'iFrom', 'iColor', 'iMeta'])
    for (const [k, arr] of Object.entries(flower.attributes)) {
      g.setAttribute(k, new THREE.InstancedBufferAttribute(arr, four.has(k) ? 4 : 3))
    }
    g.instanceCount = flower.count
    return g
  }, [flower])

  const [solid, glow] = useMemo(() => {
    const u = { ...uniforms, uMap: { value: atlas.texture }, uAtlasSize: { value: new THREE.Vector2(atlas.canvas.width, atlas.canvas.height) } }
    return [
      new THREE.ShaderMaterial({ uniforms: u, vertexShader: solidVertex, fragmentShader: solidFragment, side: THREE.DoubleSide, alphaToCoverage: true }),
      new THREE.ShaderMaterial({
        uniforms: u, vertexShader: glowVertex, fragmentShader: glowFragment, side: THREE.DoubleSide,
        transparent: true, depthWrite: false, blending: THREE.AdditiveBlending,
      }),
    ]
  }, [uniforms, atlas])

  return (
    <group>
      <mesh geometry={geometry} material={solid} frustumCulled={false} renderOrder={1} />
      <mesh geometry={geometry} material={glow} frustumCulled={false} renderOrder={2} />
    </group>
  )
}
````

### 3.9 · `src/components/CameraController.jsx`

Scripted camera while it grows, then free orbit and zoom.

````jsx
import { useEffect, useMemo, useRef } from 'react'
import { useFrame, useThree } from '@react-three/fiber'
import { OrbitControls } from '@react-three/drei'
import * as THREE from 'three'
import { STEM } from '../utils/petalCoordinates'

const DEG = Math.PI / 180

/**
 * Scripted cinematography while the flower grows (values tweened by the master timeline),
 * then hands over to mouse/touch orbit + zoom with a slow auto-orbit.
 */
export default function CameraController({ cam, uniforms, free }) {
  const { camera, size } = useThree()
  const controls = useRef()
  const target = useRef(new THREE.Vector3(0, 1, 0))
  const curve = useMemo(() => new THREE.CubicBezierCurve3(STEM.P0, STEM.P1, STEM.P2, STEM.P3), [])
  const tmp = useMemo(() => new THREE.Vector3(), [])

  const view = useMemo(() => new URLSearchParams(window.location.search).get('view')?.split(',').map(Number), [])

  useFrame(() => {
    if (free) return
    if (view) Object.assign(cam, { radius: view[0], az: view[1], el: view[2], ty: view[3], follow: 0 })
    // follow the bud as the stem lifts it; keep the whole sculpture in frame on any aspect
    curve.getPoint(uniforms.uGrow.value, tmp)
    tmp.y += 0.3 + 0.5 * uniforms.uBudScale.value
    const fixed = new THREE.Vector3(0, cam.ty, 0)
    target.current.copy(fixed).lerp(tmp, cam.follow)
    const aspect = size.width / size.height
    const r = cam.radius / Math.min(1, aspect * 0.95)
    const az = cam.az * DEG, el = cam.el * DEG
    camera.position.set(
      target.current.x + r * Math.cos(el) * Math.sin(az),
      Math.max(0.25, target.current.y + r * Math.sin(el)),
      target.current.z + r * Math.cos(el) * Math.cos(az)
    )
    camera.lookAt(target.current)
  })

  useEffect(() => {
    if (free && controls.current) {
      controls.current.target.copy(target.current)
      controls.current.update()
    }
  }, [free])

  return (
    <OrbitControls
      ref={controls}
      enabled={free}
      enableDamping
      dampingFactor={0.06}
      autoRotate={free}
      autoRotateSpeed={0.35}
      minDistance={2.5}
      maxDistance={30}
      maxPolarAngle={Math.PI / 2 - 0.04}
      enablePan={false}
    />
  )
}
````

### 3.10 · `src/components/ReflectiveFloor.jsx`

Glossy black mirror floor with soft contact shadows.

````jsx
import { useMemo } from 'react'
import * as THREE from 'three'
import { MeshReflectorMaterial } from '@react-three/drei'

// soft noise used to ripple the reflection very slightly, like polished lacquer
function useNoiseTexture() {
  return useMemo(() => {
    const s = 128, c = document.createElement('canvas')
    c.width = c.height = s
    const g = c.getContext('2d'), img = g.createImageData(s, s)
    for (let i = 0; i < s * s; i++) {
      const v = 110 + Math.random() * 40
      img.data.set([v, v, v, 255], i * 4)
    }
    g.putImageData(img, 0, 0)
    const t = new THREE.CanvasTexture(c)
    t.wrapS = t.wrapT = THREE.RepeatWrapping
    t.repeat.set(6, 6)
    return t
  }, [])
}

function useShadowTexture() {
  return useMemo(() => {
    const c = document.createElement('canvas')
    c.width = c.height = 256
    const g = c.getContext('2d')
    const grd = g.createRadialGradient(128, 128, 0, 128, 128, 128)
    grd.addColorStop(0, 'rgba(0,0,0,0.85)')
    grd.addColorStop(0.35, 'rgba(0,0,0,0.45)')
    grd.addColorStop(1, 'rgba(0,0,0,0)')
    g.fillStyle = grd
    g.fillRect(0, 0, 256, 256)
    return new THREE.CanvasTexture(c)
  }, [])
}

/** Glossy black planar mirror (real re-rendered reflection) with soft contact shadows. */
export default function ReflectiveFloor() {
  const noise = useNoiseTexture()
  const shadow = useShadowTexture()
  return (
    <group>
      <mesh rotation-x={-Math.PI / 2} position-y={0}>
        <planeGeometry args={[400, 400]} />
        <MeshReflectorMaterial
          resolution={1024}
          blur={[160, 40]}
          mixBlur={0.25}
          mixStrength={62}
          mixContrast={1.05}
          mirror={0.97}
          depthScale={0.35}
          minDepthThreshold={0.35}
          maxDepthThreshold={1.6}
          distortion={0.06}
          distortionMap={noise}
          color="#1a1418"
          metalness={0}
          roughness={0.75}
        />
      </mesh>
      {/* contact shadows: tight at the stem's foot, broad and faint under the bloom */}
      <mesh rotation-x={-Math.PI / 2} position={[0, 0.004, 0]} renderOrder={0}>
        <planeGeometry args={[1.6, 1.6]} />
        <meshBasicMaterial map={shadow} transparent depthWrite={false} toneMapped={false} />
      </mesh>
      <mesh rotation-x={-Math.PI / 2} position={[0.05, 0.003, 0.1]} renderOrder={0}>
        <planeGeometry args={[7, 7]} />
        <meshBasicMaterial map={shadow} transparent opacity={0.45} depthWrite={false} toneMapped={false} />
      </mesh>
    </group>
  )
}
````

### 3.11 · `src/components/ParticleSystem.jsx`

The warm dust drifting in the air.

````jsx
import { useMemo } from 'react'
import * as THREE from 'three'

/** Fine, slow, warm dust in the air — light motes only, never words. */
export default function ParticleSystem({ uniforms, count = 700 }) {
  const [geometry, material] = useMemo(() => {
    const pos = new Float32Array(count * 3), seed = new Float32Array(count)
    for (let i = 0; i < count; i++) {
      const a = Math.random() * Math.PI * 2, r = 2 + Math.pow(Math.random(), 0.7) * 16
      pos.set([Math.cos(a) * r, Math.random() * 13, Math.sin(a) * r], i * 3)
      seed[i] = Math.random()
    }
    const g = new THREE.BufferGeometry()
    g.setAttribute('position', new THREE.BufferAttribute(pos, 3))
    g.setAttribute('seed', new THREE.BufferAttribute(seed, 1))
    const m = new THREE.ShaderMaterial({
      uniforms: { uTime: uniforms.uTime, uDust: uniforms.uDust, uPx: { value: Math.min(window.devicePixelRatio, 2) } },
      transparent: true, depthWrite: false, blending: THREE.AdditiveBlending,
      vertexShader: `
        attribute float seed; uniform float uTime, uDust, uPx; varying float vA; varying float vS;
        void main() {
          vec3 p = position;
          p.y = mod(p.y + uTime * (0.05 + seed * 0.08), 13.0);
          p.x += sin(uTime * 0.21 + seed * 40.0) * 0.35;
          p.z += cos(uTime * 0.17 + seed * 23.0) * 0.35;
          vec4 mv = viewMatrix * vec4(p, 1.0);
          gl_PointSize = (1.2 + seed * 2.4) * uPx * (9.0 / -mv.z);
          vA = uDust * (0.25 + 0.75 * pow(0.5 + 0.5 * sin(uTime * (0.7 + seed) + seed * 60.0), 2.0)) * smoothstep(0.0, 1.0, p.y);
          vS = seed;
          gl_Position = projectionMatrix * mv;
        }`,
      fragmentShader: `
        varying float vA; varying float vS;
        void main() {
          float d = length(gl_PointCoord - 0.5);
          float a = smoothstep(0.5, 0.0, d) * vA * 0.5;
          vec3 c = mix(vec3(1.0, 0.72, 0.82), vec3(1.0, 0.86, 0.62), vS);
          gl_FragColor = vec4(c * a, 1.0);
        }`,
    })
    return [g, m]
  }, [count, uniforms])
  return <points geometry={geometry} material={material} frustumCulled={false} />
}
````

### 3.12 · `src/animations/growthTimeline.js`

The 30-second GSAP timeline: flower + camera.

````js
import gsap from 'gsap'

/**
 * One master timeline (~30 s) drives the flower AND the camera, so they stay in step.
 *
 *  0–5   a tiny closed bud of sentences appears on a short stem
 *  5–10  the bud grows, the stem rises, sentences keep arriving, sepals and leaves form
 *  10–16 outer petals unfold one by one
 *  16–23 inner petals assemble and bloom; the spiral centre forms
 *  23–27 full bloom settles
 *  27–30 cinematic reveal with the mirror reflection, then free orbit
 */
export const DURATION = 30

export function createGrowthTimeline(u, cam, { onComplete } = {}) {
  const set = {
    uGrow: 0.06, uAssemble: 0, uBudScale: 0.16, uBloom: 0, uLeaf: 0, uLeafOpen: 0, uSway: 0, uDust: 0,
  }
  for (const [k, v] of Object.entries(set)) u[k].value = v
  Object.assign(cam, { radius: 4.2, az: 32, el: 13, follow: 1, ty: 1.2 })

  const tl = gsap.timeline({ defaults: { lazy: false }, onComplete })
  tl.to(u.uDust, { value: 1, duration: 4, ease: 'sine.out' }, 0)
    .to(u.uAssemble, { value: 1, duration: 22, ease: 'none' }, 0.4)
    .to(u.uBudScale, { value: 1, duration: 10, ease: 'power1.inOut' }, 0.4)
    .to(u.uGrow, { value: 1, duration: 13.5, ease: 'sine.inOut' }, 1.0)
    .to(u.uLeaf, { value: 1, duration: 8.5, ease: 'sine.inOut' }, 4.5)
    .to(u.uLeafOpen, { value: 1, duration: 7.5, ease: 'sine.inOut' }, 8.5)
    .to(u.uBloom, { value: 1, duration: 13, ease: 'sine.inOut' }, 10)
    .to(u.uSway, { value: 1, duration: 4, ease: 'sine.inOut' }, 22)
    // camera: three-quarter on the bud, follow the growth, circle the bloom, then reveal
    .to(cam, { radius: 7.2, az: 68, el: 14, duration: 10, ease: 'sine.inOut' }, 0)
    .to(cam, { radius: 9.2, az: 112, el: 19, duration: 6, ease: 'sine.inOut' }, 10)
    .to(cam, { radius: 10.5, az: 162, el: 30, follow: 0.6, ty: 5.6, duration: 7, ease: 'sine.inOut' }, 16)
    .to(cam, { radius: 23, az: 206, el: 6, follow: 0, ty: 1.4, duration: 4, ease: 'sine.inOut' }, 23)
    .to(cam, { radius: 21, az: 236, el: 5, ty: 0.6, duration: 3, ease: 'sine.inOut' }, 27)
  return tl
}
````

### 3.13 · `src/shaders/wordShaders.js`

GLSL: flight, assembly, unfolding, bending, growth, sway, light, and the electric neon glow.

````js
// Every sentence is one instanced quad. The vertex shader flies it along a curved path,
// lands it on its petal/leaf/stem guide, unfolds it about its hinge, bends it onto the
// surface, carries the head up the growing stem and lights it. Two passes share it:
//   SOLID — the sentences themselves (alpha-to-coverage glyphs)
//   GLOW  — a faint additive trail on sentences while they travel

const vertex = /* glsl */ `
  attribute vec3 iPos0, iPos1, iTan0, iTan1, iNrm0, iNrm1, iHinge;
  attribute vec4 iUV, iShape, iFrom, iColor, iMeta;

  uniform float uTime, uGrow, uAssemble, uBudScale, uBloom, uLeaf, uLeafOpen, uSway;
  uniform vec3 uB0, uB1, uB2, uB3, uHeadBase;

  varying vec2 vUv;
  varying vec4 vRect;
  varying vec3 vColor;
  varying float vVis, vFly, vElec;
  varying vec3 vNeon;

  vec3 bez(float t) {
    float s = 1.0 - t;
    return s*s*s*uB0 + 3.0*s*s*t*uB1 + 3.0*s*t*t*uB2 + t*t*t*uB3;
  }
  mat3 rotZX(float az, float ax) {
    float cz = cos(az), sz = sin(az), cx = cos(ax), sx = sin(ax);
    return mat3(cz, sz, 0., -sz, cz, 0., 0., 0., 1.) * mat3(1., 0., 0., 0., cx, sx, 0., -sx, cx);
  }

  void main() {
    float comp = iMeta.x;
    float seed = iColor.w;
    vUv = uv;
    vRect = iUV;
    vec2 p = position.xy;
    float len = iShape.x, h = iShape.y;

    // ---- where in its life is this sentence?
    float local, uo, raw, rate;
    if (comp < 0.5) {                    // stem: sentences arrive just behind the growing tip
      raw = (uGrow * 1.07 - iFrom.w) / 0.07; rate = 1.5;
      uo = 1.0;
    } else if (comp < 1.5) {             // leaves
      raw = (uLeaf - iFrom.w * 0.72) / 0.28; rate = 3.5;
      uo = smoothstep(0.0, 1.0, clamp((uLeafOpen - iMeta.y * 0.6) / 0.4, 0.0, 1.0));
    } else {                             // centre, petals, sepals
      raw = (uAssemble - iFrom.w * 0.94) / 0.06; rate = 1.8;
      uo = comp < 2.5 ? 1.0 : smoothstep(0.0, 1.0, clamp((uBloom - iMeta.y) / 0.26, 0.0, 1.0));
    }
    local = clamp(raw, 0.0, 1.0);
    // electric charge: full while a sentence flies in, then it cools down into the flower's colour
    vElec = raw < 1.0 ? 1.0 : exp(-(raw - 1.0) * rate);
    vNeon = comp < 1.5 ? vec3(0.18, 1.0, 0.42) : mix(vec3(1.0, 0.1, 0.5), vec3(1.0, 0.28, 0.78), seed);

    // ---- unfold: rotate about the petal/leaf hinge, preserving distance
    vec3 d0 = iPos0 - iHinge, d1 = iPos1 - iHinge;
    vec3 target = iHinge + normalize(mix(d0, d1, uo) + 1e-6) * mix(length(d0), length(d1), uo);
    vec3 T = normalize(mix(iTan0, iTan1, uo));
    vec3 N = normalize(mix(iNrm0, iNrm1, uo));
    N = normalize(N - dot(N, T) * T);

    // ---- the head rides the tip of the growing stem; the bud itself grows
    float scale = 1.0;
    if (comp > 1.5) {
      target = bez(uGrow) + uBudScale * (target - uHeadBase);
      scale = uBudScale;
    }

    // ---- gentle breathing sway about the base of the stem
    float sw = iMeta.z * uSway;
    mat3 R = rotZX(sw * 0.028 * sin(uTime * 0.5), sw * 0.02 * sin(uTime * 0.37 + 1.3));
    target = R * target; T = R * T; N = R * N;
    vec3 B = cross(N, T);

    len *= scale; h *= scale;
    vec3 surf = T * (p.x * len) + B * (p.y * h)
              + N * (iShape.z * scale * 4.0 * p.x * p.x + iShape.w * scale * 4.0 * p.y * p.y);

    // ---- the journey: a curved path from the surrounding dark into place
    float e = 1.0 - pow(1.0 - local, 3.0);
    vec3 O = target + iFrom.xyz;
    if (O.y < 0.2) O.y = 0.2 + fract(seed * 13.0);
    vec3 swirl = vec3(sin(seed * 81.0), 0.4 + cos(seed * 37.0) * 0.5, cos(seed * 53.0)) * 0.9;
    vec3 C = mix(O, target, 0.45) + swirl + cross(normalize(target - O + 1e-5), vec3(0.0, 1.0, 0.0)) * 1.1;
    vec3 pos = (1.0 - e) * (1.0 - e) * O + 2.0 * (1.0 - e) * e * C + e * e * target;

    vec3 camRight = vec3(viewMatrix[0][0], viewMatrix[1][0], viewMatrix[2][0]);
    vec3 camUp    = vec3(viewMatrix[0][1], viewMatrix[1][1], viewMatrix[2][1]);
    float settle = smoothstep(0.55, 1.0, local);
    vec3 bill = (camRight * p.x * len + camUp * p.y * h) * mix(0.35, 1.0, e);
    vec3 wp = pos + mix(bill, surf, settle);

    vVis = smoothstep(0.02, 0.45, local);
    vFly = 1.0 - settle;

    // ---- light: soft pink key, champagne rim, low ambient
    vec3 V = normalize(cameraPosition - wp);
    vec3 L = normalize(vec3(0.45, 0.85, 0.55));
    float diff = abs(dot(N, L));
    float rim = pow(1.0 - abs(dot(N, V)), 3.0);
    vec3 base = iColor.rgb;
    vColor = base * (0.28 + 0.8 * diff) * vec3(1.0, 0.95, 0.97)
           + vec3(1.0, 0.86, 0.62) * rim * 0.12 * (0.3 + dot(base, vec3(0.33)));
    if (wp.y < 0.0) vVis = 0.0;

    gl_Position = projectionMatrix * viewMatrix * vec4(wp, 1.0);
  }
`

const fragHead = /* glsl */ `
  uniform sampler2D uMap;
  uniform vec2 uAtlasSize;
  varying vec2 vUv;
  varying vec4 vRect;
  varying vec3 vColor;
  varying float vVis, vFly, vElec;
  varying vec3 vNeon;
  vec2 atlasUv() {
    float x = gl_FrontFacing ? vUv.x : 1.0 - vUv.x;   // readable from behind as well
    return vec2(mix(vRect.x, vRect.z, x), mix(vRect.y, vRect.w, vUv.y));
  }
`

export const solidVertex = vertex
export const solidFragment = fragHead + /* glsl */ `
  void main() {
    if (vVis < 0.002) discard;
    vec2 uv = atlasUv();
    float a = texture2D(uMap, uv).a;
    // keep thin strokes from vanishing in small mip levels
    vec2 dx = dFdx(uv * uAtlasSize), dy = dFdy(uv * uAtlasSize);
    float lod = max(0.0, 0.5 * log2(max(dot(dx, dx), dot(dy, dy))));
    a *= 1.0 + lod * 0.28;
    float th = mix(1.0, 0.42, vVis);
    float cov = smoothstep(th - 0.14, th + 0.14, a);
    if (cov < 0.01) discard;
    vec3 col = vColor * (1.0 + 0.45 * vFly) + vec3(1.0, 0.9, 0.75) * 0.1 * vFly;
    col = mix(col, vNeon * 1.45, vElec * 0.92);
    gl_FragColor = vec4(col, cov);
  }
`

export const glowVertex = vertex
export const glowFragment = fragHead + /* glsl */ `
  void main() {
    float g = max(vFly * 0.35, vElec * 0.5);
    if (g < 0.01 || vVis < 0.01) discard;
    float halo = texture2D(uMap, atlasUv(), 2.5).a;
    gl_FragColor = vec4(mix(vColor, vNeon, vElec) * halo * g * vVis, 1.0);
  }
`
````

### 3.14 · `src/utils/fonts.js`

Loads the subset fonts, one CSS font stack per script.

````js
// Loads the subsetted Noto / Cormorant faces (one family per subset file) and
// returns a CSS font stack for each script key, e.g. stacks.jp -> '"lw-jp-0","lw-jp-1",serif'.
import manifest from '../fonts/manifest.json'

const urls = import.meta.glob('../fonts/*.woff2', { eager: true, query: '?url', import: 'default' })

const FALLBACK = '"Nirmala UI","Noto Sans","Segoe UI","Yu Gothic","Malgun Gothic","Microsoft YaHei","Leelawadee UI",serif'

export async function loadFonts() {
  const stacks = {}
  await Promise.all(
    manifest.map(async (m) => {
      const url = urls[`../fonts/${m.file}`]
      ;(stacks[m.key] ||= []).push(m.family)
      try {
        const face = new FontFace(m.family, `url(${url})`, { weight: '600', style: 'normal' })
        await face.load()
        document.fonts.add(face)
      } catch (e) {
        console.warn('font failed', m.family, e)
      }
    })
  )
  for (const k in stacks) {
    stacks[k] = stacks[k].sort().map((f) => `"${f}"`).join(',') + ',' + FALLBACK
  }
  return stacks
}
````

### 3.15 · `src/utils/textAtlas.js`

Draws every sentence once into a texture (correct shaping for every script).

````js
// Renders every "I love you" phrase once into a single texture atlas.
// The browser's own text shaper does the work, so Devanagari conjuncts, Bengali,
// Tamil, Thai, Khmer, Nastaliq Urdu and joined Arabic all render correctly.
import * as THREE from 'three'

const FONT_PX = 84
const CELL = 128 // atlas row height (px); every word instance has this aspect basis
const PAD = 16
const ATLAS_W = 4096

// per-script optical size tweaks so all languages read at a similar visual size
const SIZE = { latin: 1.18, greek: 1.06, urdu: 0.78, jp: 0.95, kr: 0.95, sc: 0.95, tc: 0.95, arabic: 1.1, hebrew: 1.05 }

export function buildAtlas(phrases, stacks) {
  const canvas = document.createElement('canvas')
  const ctx = canvas.getContext('2d')
  const measured = phrases.map((p) => {
    let px = FONT_PX * (SIZE[p.font] || 1)
    let m
    for (let i = 0; i < 6; i++) {
      ctx.font = `600 ${px}px ${stacks[p.font] || 'serif'}`
      ctx.direction = p.rtl ? 'rtl' : 'ltr'
      m = ctx.measureText(p.text)
      const ink = m.actualBoundingBoxAscent + m.actualBoundingBoxDescent
      if (ink <= CELL - PAD * 1.5) break
      px *= (CELL - PAD * 1.5) / ink
    }
    const inkW = Math.ceil(m.actualBoundingBoxLeft + m.actualBoundingBoxRight)
    return { ...p, px, m, w: inkW + PAD * 2 }
  })

  // shelf packing
  let x = 0, y = 0
  for (const e of measured) {
    if (x + e.w > ATLAS_W) { x = 0; y += CELL }
    e.x = x; e.y = y; x += e.w
  }
  const H = THREE.MathUtils.ceilPowerOfTwo(y + CELL)
  canvas.width = ATLAS_W
  canvas.height = H
  ctx.clearRect(0, 0, ATLAS_W, H)
  ctx.fillStyle = '#fff'
  ctx.textBaseline = 'alphabetic'

  const entries = measured.map((e, i) => {
    ctx.font = `600 ${e.px}px ${stacks[e.font] || 'serif'}`
    ctx.direction = e.rtl ? 'rtl' : 'ltr'
    ctx.textAlign = 'left'
    const m = ctx.measureText(e.text)
    // centre the ink box inside the cell
    const left = e.x + PAD + (e.rtl ? m.actualBoundingBoxLeft : m.actualBoundingBoxLeft)
    const base = e.y + CELL / 2 + (m.actualBoundingBoxAscent - m.actualBoundingBoxDescent) / 2
    ctx.fillText(e.text, e.rtl ? e.x + PAD + m.actualBoundingBoxLeft : left, base)
    return {
      id: i,
      lang: e.lang,
      text: e.text,
      aspect: e.w / CELL,
      // uv rect (u0, vBottom, u1, vTop) — texture uses flipY
      uv: [e.x / ATLAS_W, 1 - (e.y + CELL) / H, (e.x + e.w) / ATLAS_W, 1 - e.y / H],
    }
  })

  const texture = new THREE.CanvasTexture(canvas)
  texture.generateMipmaps = true
  texture.minFilter = THREE.LinearMipmapLinearFilter
  texture.magFilter = THREE.LinearFilter
  texture.anisotropy = 8
  texture.needsUpdate = true
  return { texture, entries, canvas }
}
````

### 3.16 · `src/utils/typographyPlacement.js`

Lays sentences end to end along the guides, packs GPU data.

````js
// Generic machinery for "drawing with sentences":
// a surface S(a, b, pose) -> world point is only a positioning guide (never rendered);
// sentences are laid end to end along lines on it, each with its own 3D frame and bend.
import * as THREE from 'three'

export const v3 = (x = 0, y = 0, z = 0) => new THREE.Vector3(x, y, z)
export const COMP = { STEM: 0, LEAF: 1, CENTRE: 2, PETAL: 3, SEPAL: 4 }

export function rng32(seed) {
  let a = seed >>> 0
  return () => {
    a = (a + 0x6d2b79f5) | 0
    let t = Math.imul(a ^ (a >>> 15), 1 | a)
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296
  }
}

/** Shuffled rotation through every language, so all cultures appear evenly everywhere. */
export class Picker {
  constructor(entries, rnd) {
    this.entries = entries
    this.rnd = rnd
    this.bag = []
  }
  refill() {
    const b = this.entries.slice()
    for (let i = b.length - 1; i > 0; i--) {
      const j = Math.floor(this.rnd() * (i + 1))
      ;[b[i], b[j]] = [b[j], b[i]]
    }
    this.bag.push(...b)
  }
  next(maxAspect = Infinity) {
    if (this.bag.length < 24) this.refill()
    for (let i = 0; i < 24; i++) {
      if (this.bag[i].aspect <= maxAspect) return this.bag.splice(i, 1)[0]
    }
    return null
  }
}

export const lerpColor = (stops, t) => {
  t = THREE.MathUtils.clamp(t, 0, 1)
  for (let i = 1; i < stops.length; i++) {
    if (t <= stops[i][0]) {
      const [t0, c0] = stops[i - 1], [t1, c1] = stops[i]
      return new THREE.Color(c0).lerp(new THREE.Color(c1), (t - t0) / (t1 - t0))
    }
  }
  return new THREE.Color(stops[stops.length - 1][1])
}

const E = 1e-3

/**
 * Lay sentences along one line of a surface.
 *  line(t) -> [a, b] in surface parameters; next(t) -> the neighbouring line (sets sentence height)
 *  or hScale(t) -> explicit height in world units.
 */
export function layLine(ctx, { S, line, next, t0, t1, fill = 1.3, minH = 0.012, maxH = 1, gap = 0.2, hScale = () => 1, decorate }) {
  const { picker, rnd } = ctx
  const at = (t, pose = 1) => S(...line(t), pose)
  const speed = (t) => at(t).distanceTo(at(t + E)) / E
  const heightAt = (t) => {
    if (!next) return hScale(t)
    const P = at(t), T = at(t + E).sub(at(t - E)).normalize()
    const d = S(...next(t), 1).sub(P)
    d.addScaledVector(T, -d.dot(T))
    return Math.min(maxH, d.length() * fill * hScale(t))
  }
  let t = t0 + rnd() * 0.05 * (t1 - t0)
  let guard = 0
  while (t < t1 && guard++ < 500) {
    const sp = speed(t)
    if (sp < 1e-5) break
    const h = heightAt(t) * (0.84 + rnd() * 0.3)
    if (h < minH) { t += (minH * 2.5) / sp; continue }
    const ph = picker.next(((t1 - t) * sp) / h)
    if (!ph) break
    const len = ph.aspect * h
    let dt = len / sp
    dt = len / speed(t + dt / 2)
    if (t + dt > t1) break
    pushWord(ctx, { S, line, ta: t, tb: t + dt, h, ph, decorate })
    t += dt + (gap * h) / sp
  }
}

export function pushWord(ctx, { S, line, ta, tb, h, ph, decorate }) {
  const tc = (ta + tb) / 2
  const [ac, bc] = line(tc)
  const poses = [0, 1].map((pose) => {
    const Pa = S(...line(ta), pose), Pb = S(...line(tb), pose)
    const P = S(ac, bc, pose)
    const Su = S(ac + E, bc, pose).sub(S(ac - E, bc, pose)).multiplyScalar(1 / (2 * E))
    const Sv = S(ac, bc + E, pose).sub(S(ac, bc - E, pose)).multiplyScalar(1 / (2 * E))
    const T = Pb.clone().sub(Pa).normalize()
    if (!isFinite(T.x) || T.lengthSq() < 0.5) T.set(1, 0, 0)
    const N = Su.clone().cross(Sv)
    if (N.lengthSq() < 1e-14) N.set(0, 0, 1)
    N.normalize().addScaledVector(T, -N.dot(T)).normalize()
    // bend along the reading direction and across the glyph height so text hugs the surface
    const cx = N.dot(Pa.clone().add(Pb).multiplyScalar(0.5).sub(P))
    const qa = Sv.dot(T), qb = -Su.dot(T)
    const Wq = Su.clone().multiplyScalar(qa).addScaledVector(Sv, qb)
    let cy = 0
    if (Wq.length() > 1e-9) {
      const s = h / 2 / Wq.length()
      const Pl = S(ac + qa * s, bc + qb * s, pose)
      const Pr = S(ac - qa * s, bc - qb * s, pose)
      cy = N.dot(Pl.add(Pr).multiplyScalar(0.5).sub(P))
    }
    return { P, T, N, cx, cy, len: Pa.distanceTo(Pb) }
  })
  const w = { pose: poses, h, ph, tc, ab: [ac, bc] }
  decorate(w)
  ctx.out.push(w)
}

/** Flatten sentence records into GPU instance attributes. */
export function pack(words, rnd) {
  const n = words.length
  const A = (k) => new Float32Array(n * k)
  const at = {
    iPos0: A(3), iPos1: A(3), iTan0: A(3), iTan1: A(3), iNrm0: A(3), iNrm1: A(3), iHinge: A(3),
    iUV: A(4), iShape: A(4), iFrom: A(4), iColor: A(4), iMeta: A(4),
  }
  words.forEach((w, i) => {
    const [p0, p1] = w.pose
    p0.P.toArray(at.iPos0, i * 3); p1.P.toArray(at.iPos1, i * 3)
    p0.T.toArray(at.iTan0, i * 3); p1.T.toArray(at.iTan1, i * 3)
    p0.N.toArray(at.iNrm0, i * 3); p1.N.toArray(at.iNrm1, i * 3)
    w.hinge.toArray(at.iHinge, i * 3)
    at.iUV.set(w.ph.uv, i * 4)
    at.iShape.set([p1.len, w.h, p1.cx, p1.cy], i * 4)
    // where the sentence starts its journey, relative to where it will land:
    // it drifts in from the nearby dark, mostly from the sides and slightly above
    const a = rnd() * Math.PI * 2, el = (rnd() - 0.35) * 1.1, rad = 1.4 + rnd() * 2.8
    at.iFrom.set([Math.cos(a) * Math.cos(el) * rad, Math.sin(el) * rad, Math.sin(a) * Math.cos(el) * rad, w.delay], i * 4)
    at.iColor.set([w.color.r, w.color.g, w.color.b, rnd()], i * 4)
    at.iMeta.set([w.comp, w.open ?? 0, w.sway ?? 0, w.aux ?? 0], i * 4)
  })
  return at
}
````

### 3.17 · `src/utils/petalCoordinates.js`

Invisible guides: stem, 3 leaves, 5 sepals, 72 petals, spiral centre.

````js
// Invisible positioning guides for the peony-rose. Nothing here is ever rendered:
// every surface below only tells sentences where to stand.
import * as THREE from 'three'
import { v3, COMP, rng32, Picker, lerpColor, layLine, pushWord, pack } from './typographyPlacement'

const DEG = Math.PI / 180
const GOLDEN = 137.50776 * DEG
const clamp = THREE.MathUtils.clamp
const smooth = THREE.MathUtils.smoothstep

const PAL = {
  petal: [[0, '#3f0619'], [0.2, '#7c0f38'], [0.42, '#bf1f5c'], [0.64, '#e4517f'], [0.84, '#f594b1'], [1, '#fcd6df']],
  innerPetal: [[0, '#4a0626'], [0.4, '#9a1050'], [0.75, '#d43c78'], [1, '#f287ac']],
  edge: [[0, '#f6a9bf'], [0.55, '#fbc9d3'], [1, '#f1cf9f']],
  centre: [[0, '#fbedc8'], [0.5, '#ecc58a'], [1, '#c9607f']],
  stem: [[0, '#0d3524'], [0.5, '#1d6a45'], [1, '#4f9d6e']],
  leaf: [[0, '#13492f'], [0.45, '#2f8f5c'], [1, '#a8d8b0']],
  sepal: [[0, '#164a31'], [1, '#86c196']],
}

/** Stem guide: a gently S-curved cubic from the mirror floor up to the receptacle. */
export const STEM = {
  P0: v3(0, 0, 0),
  P1: v3(0.75, 2.2, -0.4),
  P2: v3(-0.6, 4.25, 0.4),
  P3: v3(0.05, 6.0, 0.12),
}

export function buildFlower(entries, { seed = 11, density = 1 } = {}) {
  const rnd = rng32(seed)
  const ctx = { rnd, picker: new Picker(entries, rnd), out: [] }
  const sp = (x) => x / Math.sqrt(density) // line spacing scales with density

  const stemCurve = new THREE.CubicBezierCurve3(STEM.P0, STEM.P1, STEM.P2, STEM.P3)
  const headBase = STEM.P3.clone()
  const axis = STEM.P3.clone().sub(STEM.P2).normalize().lerp(v3(0, 1, 0), 0.55).normalize()
  const headQ = new THREE.Quaternion().setFromUnitVectors(v3(0, 1, 0), axis)
  const headM = new THREE.Matrix4().compose(headBase, headQ, v3(1, 1, 1))
  const toWorld = (p) => p.applyMatrix4(headM)
  const sway = (P) => clamp(P.y / headBase.y, 0, 1.3)

  /* ------------------------------------------------ stem ---- */
  // parallel-transported frames along the *parametric* t, matching bez(t) in the shader
  const SEG = 300
  const frames = { normals: [], binormals: [] }
  {
    let Nn = v3(1, 0, 0)
    for (let i = 0; i <= SEG; i++) {
      const T = stemCurve.getTangent(i / SEG).normalize()
      Nn = Nn.clone().addScaledVector(T, -Nn.dot(T)).normalize()
      frames.normals.push(Nn)
      frames.binormals.push(T.clone().cross(Nn).normalize())
    }
  }
  const stemR = (t) => 0.075 + 0.045 * Math.pow(1 - t, 1.4) + 0.06 * Math.pow(1 - smooth(t, 0, 0.05), 2)
  const stemS = (rScale) => (t, ang) => {
    const tt = clamp(t, 0, 1)
    const C = stemCurve.getPoint(tt)
    const i = Math.round(tt * SEG)
    const r = stemR(tt) * rScale
    return C.addScaledVector(frames.normals[i], Math.cos(ang) * r).addScaledVector(frames.binormals[i], Math.sin(ang) * r)
  }
  for (const L of [{ n: 9, r: 1, tw: 1.7, c: 1 }, { n: 7, r: 0.7, tw: -1.25, c: 0.6 }]) {
    const S = stemS(L.r)
    for (let s = 0; s < L.n; s++) {
      const a0 = (s / L.n) * Math.PI * 2 + rnd() * 0.25
      layLine(ctx, {
        S, line: (t) => [t, a0 + L.tw * Math.PI * 2 * t],
        next: (t) => [t, a0 + (Math.PI * 2) / L.n + L.tw * Math.PI * 2 * t],
        t0: 0.004, t1: 0.995, fill: 1.25, maxH: 0.14,
        decorate: (w) => {
          const c = lerpColor(PAL.stem, w.tc + (rnd() - 0.5) * 0.18).multiplyScalar(L.c * (1 - 0.45 * smooth(w.tc, 0.85, 1)))
          Object.assign(w, { comp: COMP.STEM, color: c, delay: w.tc, hinge: w.pose[1].P.clone(), sway: sway(w.pose[1].P) })
        },
      })
    }
  }

  /* ------------------------------------------------ leaves ---- */
  const leaves = [
    { t: 0.24, az: 205, L: 2.3, W: 0.66, elev: [80, 26], droop: [4, 46], fold: [1.2, 0.34], twist: 0.35 },
    { t: 0.43, az: 28, L: 2.0, W: 0.58, elev: [82, 30], droop: [4, 42], fold: [1.2, 0.3], twist: -0.4 },
    { t: 0.62, az: 118, L: 1.45, W: 0.44, elev: [84, 36], droop: [4, 36], fold: [1.2, 0.34], twist: 0.3 },
  ]
  leaves.forEach((lf, li) => {
    const base = stemCurve.getPoint(lf.t)
    const D = v3(Math.cos(lf.az * DEG), 0, Math.sin(lf.az * DEG))
    base.addScaledVector(D, stemR(lf.t) * 0.8)
    const up = v3(0, 1, 0), Lt = D.clone().cross(up).normalize()
    const N = 72
    const mid = [0, 1].map((pose) => {
      const arr = []
      let x = 0, y = 0
      for (let i = 0; i <= N; i++) {
        const e = (lf.elev[pose] - lf.droop[pose] * Math.pow(i / N, 1.4)) * DEG
        arr.push([x, y, e])
        x += (Math.cos(e) * lf.L) / N
        y += (Math.sin(e) * lf.L) / N
      }
      return arr
    })
    const shape = (u) => Math.pow(Math.max(0, Math.sin(Math.PI * Math.pow(clamp(u, 0, 1), 0.62))), 0.85)
    const S = (u, v, pose) => {
      const f = clamp(u, 0, 1) * N, i = Math.min(N - 1, Math.floor(f)), k = f - i
      const A = mid[pose][i], B = mid[pose][i + 1]
      const x = A[0] + (B[0] - A[0]) * k, y = A[1] + (B[1] - A[1]) * k, e = A[2] + (B[2] - A[2]) * k
      const nUp = D.clone().multiplyScalar(-Math.sin(e)).addScaledVector(up, Math.cos(e))
      const tw = lf.twist * u
      const lat = Lt.clone().multiplyScalar(Math.cos(tw)).addScaledVector(nUp, Math.sin(tw))
      const nn = Lt.clone().multiplyScalar(-Math.sin(tw)).addScaledVector(nUp, Math.cos(tw))
      const w = lf.W * shape(u) * (pose === 0 ? 0.4 : 1)
      return base.clone().addScaledVector(D, x).addScaledVector(up, y).addScaledVector(lat, v * w)
        .addScaledVector(nn, lf.fold[pose] * Math.abs(v) * w * 0.8 + 0.04 * lf.W * Math.sin(u * 11 + v * 3) * v * v)
    }
    const hinge = S(0, 0, 1)
    const deco = (kind) => (w) => {
      const [u, v] = w.ab
      const tone = kind === 'rib' ? 0.92 : kind === 'edge' ? 0.85 : 0.38 + 0.5 * Math.abs(v)
      const c = lerpColor(PAL.leaf, tone + (rnd() - 0.5) * 0.1)
      if (kind === 'rib') c.multiplyScalar(1.1)
      Object.assign(w, {
        comp: COMP.LEAF, color: c, hinge, sway: sway(hinge),
        delay: clamp(li * 0.14 + u * 0.5 + Math.abs(v) * 0.16 + rnd() * 0.08, 0, 1), open: li * 0.2,
      })
    }
    layLine(ctx, { S, line: (t) => [t, 0], t0: 0.02, t1: 0.97, hScale: (t) => 0.035 + 0.045 * Math.sin(Math.PI * Math.min(1, t * 1.2)), decorate: deco('rib') })
    const veins = Math.round(30 * Math.sqrt(density)), kk = 0.38, du = 0.98 / veins
    for (const side of [-1, 1]) {
      for (let j = 0; j < veins; j++) {
        const u0 = j * du + 0.02
        layLine(ctx, {
          S, line: (t) => [u0 + kk * t, side * t], next: (t) => [u0 + du + kk * t, side * t],
          t0: 0.07, t1: Math.min(0.93, (0.995 - u0) / kk), fill: 1.6, minH: 0.014, maxH: 0.12, decorate: deco('vein'),
        })
      }
      // the leaf's contour, drawn by one continuous chain of sentences
      layLine(ctx, { S, line: (t) => [t, side * 0.985], t0: 0.03, t1: 0.985, hScale: () => 0.045, gap: 0.12, decorate: deco('edge') })
    }
  })

  /* ------------------------------------------------ head: shared petal guide ---- */
  // Rose petal outline: narrow claw at the base, broad rounded top.
  const petalShape = (u) => {
    const x = 2 * Math.pow(clamp(u, 0, 1), 1.3) - 1
    return Math.sqrt(Math.max(0, 1 - Math.pow(Math.abs(x), 2.4)))
  }
  const sepalShape = (u) => Math.pow(Math.max(0, Math.sin(Math.PI * Math.pow(clamp(u, 0, 1), 0.55))), 1.1)

  function petalGuide(P) {
    const N = 64
    const er = v3(Math.cos(P.theta), 0, Math.sin(P.theta))
    const cl = [0, 1].map((pose) => {
      const phi = P.phi[pose] * DEG, bend = P.bend[pose] * DEG
      const arr = []
      let rho = 0, y = 0
      for (let k = 0; k <= N; k++) {
        const a = phi + bend * Math.pow(k / N, 1.5)
        arr.push([rho, y, a])
        rho += (Math.sin(a) * P.L) / N
        y += (Math.cos(a) * P.L) / N
      }
      return arr
    })
    const up = v3(0, 1, 0)
    return (u, v, pose) => {
      const f = clamp(u, 0, 1) * N, k = Math.min(N - 1, Math.floor(f)), q = f - k
      const A = cl[pose][k], B = cl[pose][k + 1]
      const rho = P.r0 + A[0] + (B[0] - A[0]) * q, y = A[1] + (B[1] - A[1]) * q, a = A[2] + (B[2] - A[2]) * q
      const w = P.W * P.shape(u)
      const s = v * w
      // wrap the petal around the flower's axis (tight for inner petals = the rose spiral)
      const Rw = Math.max(rho, 0.1) / Math.max(P.wrap[pose], 0.05)
      const al = clamp(s / Rw, -2.6, 2.6)
      const c = er.clone().multiplyScalar(rho - Rw)
      const ea = v3(Math.cos(P.theta + al), 0, Math.sin(P.theta + al))
      const nin = ea.clone().multiplyScalar(-Math.cos(a)).addScaledVector(up, Math.sin(a))
      const cup = P.cup[pose] * w * v * v * (0.4 + 0.6 * u)
      const roll = P.roll[pose] * w * (smooth(u, 0.45, 1) * Math.pow(Math.abs(v), 2.5) + 0.45 * smooth(u, 0.8, 1))
      const ruffle = 0.05 * P.W * Math.sin(u * 11 + v * 4 + P.seed) * v * v * u
      return toWorld(c.addScaledVector(ea, Rw).addScaledVector(up, y + P.lift).addScaledVector(nin, cup - roll + ruffle))
    }
  }

  const TINTS = [new THREE.Color('#9e0f3e'), new THREE.Color('#c2187a'), new THREE.Color('#f7c8d2'), new THREE.Color('#f2d9bf')]
  function drawPetal(P, comp, palette, k, dBase, openDelay) {
    const S = petalGuide(P)
    // each petal gets its own nuance: raspberry, magenta, blush or ivory-champagne
    const tint = TINTS[Math.floor(rnd() * TINTS.length)], tintAmt = comp === COMP.PETAL ? 0.12 + rnd() * 0.22 : 0
    const hinge = S(0, 0, 1)
    const K = Math.round(clamp((2 * P.W) / sp(0.078), 5, 34))
    const sheets = k > 0.35 || comp === COMP.SEPAL ? [0, 1] : [0]
    for (const sheet of sheets) {
      const off = -0.024 * P.W
      const Ss = sheet
        ? (u, v, pose) => {
            const p = S(u, v, pose)
            const n = S(u + 1e-3, v, pose).sub(S(u - 1e-3, v, pose)).cross(S(u, v + 1e-3, pose).sub(S(u, v - 1e-3, pose))).normalize()
            return p.addScaledVector(n, off)
          }
        : S
      for (let j = 0; j < K; j++) {
        const v0 = -1 + ((j + 0.5 + sheet * 0.5) * 2) / K
        if (v0 >= 0.999) continue
        layLine(ctx, {
          S: Ss, line: (t) => [t, v0], next: (t) => [t, v0 + 2 / K], t0: 0.03, t1: 0.985,
          fill: 1.42, minH: 0.012, maxH: 0.13,
          decorate: (w) => {
            const u = w.tc
            const tone = 0.06 + u * 0.78 + Math.abs(v0) * 0.08 + (rnd() - 0.5) * 0.12
            const c = lerpColor(palette, tone)
            c.lerp(tint, tintAmt).multiplyScalar((0.55 + 0.45 * smooth(u, 0, 0.55)) * (sheet ? 0.55 : 1))
            Object.assign(w, { comp, color: c, hinge, delay: clamp(dBase + u * 0.06 + rnd() * 0.04, 0, 1), open: openDelay, sway: 1, aux: k })
          },
        })
      }
    }
    // the petal's silhouette, traced by a chain of sentences
    for (const side of [-1, 1]) {
      layLine(ctx, {
        S, line: (t) => [t, side * 0.975], t0: 0.04, t1: 0.995, hScale: () => (comp === COMP.SEPAL ? 0.04 : 0.032 + 0.03 * k), gap: 0.1,
        decorate: (w) => {
          const c = comp === COMP.SEPAL ? lerpColor(PAL.sepal, 0.9) : lerpColor(PAL.edge, rnd() * 0.7 + 0.3 * w.tc).lerp(tint, tintAmt).multiplyScalar(0.62 + 0.18 * k)
          Object.assign(w, { comp, color: c, hinge, delay: clamp(dBase + 0.03 + w.tc * 0.05, 0, 1), open: openDelay, sway: 1, aux: k })
        },
      })
    }
  }

  /* ------------------------------------------------ sepals ---- */
  for (let i = 0; i < 5; i++) {
    drawPetal({
      theta: (i / 5) * Math.PI * 2 + 0.3, r0: 0.34, L: 1.05 + rnd() * 0.2, W: 0.3, lift: -0.12, seed: rnd() * 6, shape: sepalShape,
      phi: [12, 118 + rnd() * 10], bend: [-14, 26], wrap: [0.9, 0.2], cup: [0.6, 0.3], roll: [0, 0],
    }, COMP.SEPAL, PAL.sepal, 0.5, 0.16 + rnd() * 0.06, rnd() * 0.04)
  }

  /* ------------------------------------------------ petals: phyllotaxis, inner -> outer ---- */
  const NP = 72
  for (let i = 0; i < NP; i++) {
    const k = i / (NP - 1)
    const j = () => (rnd() - 0.5)
    drawPetal({
      theta: i * GOLDEN + j() * 0.15,
      r0: 0.26 + 0.34 * k,
      L: (0.5 + 1.9 * Math.pow(k, 0.75)) * (0.92 + rnd() * 0.16),
      W: (0.34 + 0.98 * Math.pow(k, 0.62)) * (0.9 + rnd() * 0.2),
      lift: 0.16 * (1 - k) - 0.04,
      seed: rnd() * 6,
      shape: petalShape,
      phi: [3 + 16 * k, 5 + 100 * Math.pow(k, 1.3) + j() * 10],
      bend: [-(8 + 58 * Math.pow(k, 1.2)), -14 + 52 * k + j() * 8],
      wrap: [1.0, Math.max(0.12, 0.95 - 0.8 * k)],
      cup: [1.0, 0.95 - 0.5 * k],
      roll: [0, 0.4 * k],
    }, COMP.PETAL, k < 0.3 ? PAL.innerPetal : PAL.petal, k,
    (1 - k) * 0.66, clamp((1 - k) * 0.72 + rnd() * 0.05, 0, 1))
  }

  /* ------------------------------------------------ spiral centre ---- */
  const domes = [
    { R: 0.27, hgt: 0.16, lift: 0.08, arms: 5, turns: 3.6, dir: 1 },
    { R: 0.17, hgt: 0.12, lift: 0.17, arms: 4, turns: 2.6, dir: -1 },
  ]
  domes.forEach((d, di) => {
    const dome = (r) => d.hgt * Math.pow(Math.max(0, 1 - (r / d.R) ** 2), 0.7)
    const S = (r, ang) => toWorld(v3(r * Math.cos(ang), d.lift + dome(r), r * Math.sin(ang)))
    for (let a = 0; a < d.arms; a++) {
      const a0 = (a / d.arms) * Math.PI * 2 + di
      layLine(ctx, {
        S,
        line: (t) => [d.R * t, a0 + d.dir * d.turns * Math.PI * 2 * t],
        next: (t) => [d.R * t, a0 + (d.dir * Math.PI * 2) / d.arms + d.dir * d.turns * Math.PI * 2 * t],
        t0: 0.06, t1: 0.99, fill: 1.4, minH: 0.006, maxH: 0.05,
        hScale: (t) => 0.55 + 0.45 * t, // sentences shrink toward the heart of the spiral
        decorate: (w) => {
          const t = w.ab[0] / d.R
          const c = lerpColor(PAL.centre, t * 0.9 + (rnd() - 0.5) * 0.12).multiplyScalar(0.8 + 0.2 * t)
          Object.assign(w, { comp: COMP.CENTRE, color: c, hinge: w.pose[1].P.clone(), delay: clamp(0.92 - t * 0.14 - di * 0.02 + rnd() * 0.02, 0, 1), sway: 1 })
        },
      })
    }
  })

  const attributes = pack(ctx.out, rnd)
  const langs = new Set(ctx.out.map((w) => w.ph.lang))
  return { attributes, count: ctx.out.length, languages: langs.size, headBase }
}
````

### 3.18 · `src/utils/languageData.json`

117 "I love you" phrases, each in its own script. Every string is already correct — copy it exactly.

````json
[
  {
    "lang": "English",
    "text": "I Love You",
    "font": "latin"
  },
  {
    "lang": "Hindi",
    "text": "मैं तुमसे प्यार करता हूँ",
    "font": "devanagari"
  },
  {
    "lang": "Bengali",
    "text": "আমি তোমাকে ভালোবাসি",
    "font": "bengali"
  },
  {
    "lang": "French",
    "text": "Je t'aime",
    "font": "latin"
  },
  {
    "lang": "Spanish",
    "text": "Te amo",
    "font": "latin"
  },
  {
    "lang": "Portuguese",
    "text": "Eu te amo",
    "font": "latin"
  },
  {
    "lang": "Italian",
    "text": "Ti amo",
    "font": "latin"
  },
  {
    "lang": "German",
    "text": "Ich liebe dich",
    "font": "latin"
  },
  {
    "lang": "Japanese",
    "text": "愛してる",
    "font": "jp"
  },
  {
    "lang": "Korean",
    "text": "사랑해",
    "font": "kr"
  },
  {
    "lang": "Chinese (Simplified)",
    "text": "我爱你",
    "font": "sc"
  },
  {
    "lang": "Arabic",
    "text": "أحبك",
    "font": "arabic",
    "rtl": true
  },
  {
    "lang": "Russian",
    "text": "Я тебя люблю",
    "font": "latin"
  },
  {
    "lang": "Turkish",
    "text": "Seni seviyorum",
    "font": "latin"
  },
  {
    "lang": "Thai",
    "text": "ฉันรักคุณ",
    "font": "thai"
  },
  {
    "lang": "Greek",
    "text": "Σ' αγαπώ",
    "font": "greek"
  },
  {
    "lang": "Dutch",
    "text": "Ik hou van jou",
    "font": "latin"
  },
  {
    "lang": "Indonesian",
    "text": "Aku cinta kamu",
    "font": "latin"
  },
  {
    "lang": "Chinese (Traditional)",
    "text": "我愛你",
    "font": "tc"
  },
  {
    "lang": "Marathi",
    "text": "मी तुझ्यावर प्रेम करतो",
    "font": "devanagari"
  },
  {
    "lang": "Nepali",
    "text": "म तिमीलाई माया गर्छु",
    "font": "devanagari"
  },
  {
    "lang": "Tamil",
    "text": "நான் உன்னை காதலிக்கிறேன்",
    "font": "tamil"
  },
  {
    "lang": "Telugu",
    "text": "నేను నిన్ను ప్రేమిస్తున్నాను",
    "font": "telugu"
  },
  {
    "lang": "Gujarati",
    "text": "હું તને પ્રેમ કરું છું",
    "font": "gujarati"
  },
  {
    "lang": "Kannada",
    "text": "ನಾನು ನಿನ್ನನ್ನು ಪ್ರೀತಿಸುತ್ತೇನೆ",
    "font": "kannada"
  },
  {
    "lang": "Malayalam",
    "text": "ഞാൻ നിന്നെ സ്നേഹിക്കുന്നു",
    "font": "malayalam"
  },
  {
    "lang": "Punjabi",
    "text": "ਮੈਂ ਤੈਨੂੰ ਪਿਆਰ ਕਰਦਾ ਹਾਂ",
    "font": "gurmukhi"
  },
  {
    "lang": "Odia",
    "text": "ମୁଁ ତୁମକୁ ଭଲ ପାଏ",
    "font": "oriya"
  },
  {
    "lang": "Urdu",
    "text": "میں تم سے محبت کرتا ہوں",
    "font": "urdu",
    "rtl": true
  },
  {
    "lang": "Persian",
    "text": "دوستت دارم",
    "font": "arabic",
    "rtl": true
  },
  {
    "lang": "Hebrew",
    "text": "אני אוהב אותך",
    "font": "hebrew",
    "rtl": true
  },
  {
    "lang": "Sinhala",
    "text": "මම ඔයාට ආදරෙයි",
    "font": "sinhala"
  },
  {
    "lang": "Khmer",
    "text": "ខ្ញុំស្រលាញ់អ្នក",
    "font": "khmer"
  },
  {
    "lang": "Armenian",
    "text": "Ես քեզ սիրում եմ",
    "font": "armenian"
  },
  {
    "lang": "Georgian",
    "text": "მიყვარხარ",
    "font": "georgian"
  },
  {
    "lang": "Amharic",
    "text": "እወድሃለሁ",
    "font": "ethiopic"
  },
  {
    "lang": "Ukrainian",
    "text": "Я тебе кохаю",
    "font": "latin"
  },
  {
    "lang": "Kazakh",
    "text": "Мен сені сүйемін",
    "font": "latin"
  },
  {
    "lang": "Mongolian",
    "text": "Би чамд хайртай",
    "font": "latin"
  },
  {
    "lang": "Vietnamese",
    "text": "Anh yêu em",
    "font": "latin"
  },
  {
    "lang": "Filipino",
    "text": "Mahal kita",
    "font": "latin"
  },
  {
    "lang": "Malay",
    "text": "Saya cintakan awak",
    "font": "latin"
  },
  {
    "lang": "Swahili",
    "text": "Nakupenda",
    "font": "latin"
  },
  {
    "lang": "Zulu",
    "text": "Ngiyakuthanda",
    "font": "latin"
  },
  {
    "lang": "Polish",
    "text": "Kocham cię",
    "font": "latin"
  },
  {
    "lang": "Czech",
    "text": "Miluji tě",
    "font": "latin"
  },
  {
    "lang": "Hungarian",
    "text": "Szeretlek",
    "font": "latin"
  },
  {
    "lang": "Romanian",
    "text": "Te iubesc",
    "font": "latin"
  },
  {
    "lang": "Swedish",
    "text": "Jag älskar dig",
    "font": "latin"
  },
  {
    "lang": "Norwegian",
    "text": "Jeg elsker deg",
    "font": "latin"
  },
  {
    "lang": "Danish",
    "text": "Jeg elsker dig",
    "font": "latin"
  },
  {
    "lang": "Finnish",
    "text": "Minä rakastan sinua",
    "font": "latin"
  },
  {
    "lang": "Icelandic",
    "text": "Ég elska þig",
    "font": "latin"
  },
  {
    "lang": "Irish",
    "text": "Tá grá agam duit",
    "font": "latin"
  },
  {
    "lang": "Welsh",
    "text": "Rwy'n dy garu di",
    "font": "latin"
  },
  {
    "lang": "Catalan",
    "text": "T'estimo",
    "font": "latin"
  },
  {
    "lang": "Hawaiian",
    "text": "Aloha au iā ʻoe",
    "font": "latin"
  },
  {
    "lang": "Māori",
    "text": "Kei te aroha au ki a koe",
    "font": "latin"
  },
  {
    "lang": "Esperanto",
    "text": "Mi amas vin",
    "font": "latin"
  },
  {
    "lang": "Sanskrit",
    "text": "अहं त्वयि स्निह्यामि",
    "font": "devanagari"
  },
  {
    "lang": "Assamese",
    "text": "মই তোমাক ভাল পাওঁ",
    "font": "bengali"
  },
  {
    "lang": "Korean (formal)",
    "text": "사랑합니다",
    "font": "kr"
  },
  {
    "lang": "Lao",
    "text": "ຂ້ອຍຮັກເຈົ້າ",
    "font": "lao"
  },
  {
    "lang": "Burmese",
    "text": "ချစ်တယ်",
    "font": "myanmar"
  },
  {
    "lang": "Pashto",
    "text": "زه تا سره مینه لرم",
    "font": "arabic",
    "rtl": true
  },
  {
    "lang": "Yiddish",
    "text": "איך האב דיך ליב",
    "font": "hebrew",
    "rtl": true
  },
  {
    "lang": "Afrikaans",
    "text": "Ek het jou lief",
    "font": "latin"
  },
  {
    "lang": "Albanian",
    "text": "Të dua",
    "font": "latin"
  },
  {
    "lang": "Basque",
    "text": "Maite zaitut",
    "font": "latin"
  },
  {
    "lang": "Belarusian",
    "text": "Я цябе кахаю",
    "font": "latin"
  },
  {
    "lang": "Bulgarian",
    "text": "Обичам те",
    "font": "latin"
  },
  {
    "lang": "Croatian",
    "text": "Volim te",
    "font": "latin"
  },
  {
    "lang": "Serbian",
    "text": "Волим те",
    "font": "latin"
  },
  {
    "lang": "Macedonian",
    "text": "Те сакам",
    "font": "latin"
  },
  {
    "lang": "Slovak",
    "text": "Ľúbim ťa",
    "font": "latin"
  },
  {
    "lang": "Slovenian",
    "text": "Ljubim te",
    "font": "latin"
  },
  {
    "lang": "Estonian",
    "text": "Ma armastan sind",
    "font": "latin"
  },
  {
    "lang": "Latvian",
    "text": "Es tevi mīlu",
    "font": "latin"
  },
  {
    "lang": "Lithuanian",
    "text": "Aš tave myliu",
    "font": "latin"
  },
  {
    "lang": "Galician",
    "text": "Quérote",
    "font": "latin"
  },
  {
    "lang": "Luxembourgish",
    "text": "Ech hunn dech gär",
    "font": "latin"
  },
  {
    "lang": "Maltese",
    "text": "Inħobbok",
    "font": "latin"
  },
  {
    "lang": "Scottish Gaelic",
    "text": "Tha gaol agam ort",
    "font": "latin"
  },
  {
    "lang": "Faroese",
    "text": "Eg elski teg",
    "font": "latin"
  },
  {
    "lang": "Breton",
    "text": "Da garout a ran",
    "font": "latin"
  },
  {
    "lang": "Occitan",
    "text": "T'aimi",
    "font": "latin"
  },
  {
    "lang": "Corsican",
    "text": "Ti tengu caru",
    "font": "latin"
  },
  {
    "lang": "West Frisian",
    "text": "Ik hâld fan dy",
    "font": "latin"
  },
  {
    "lang": "Yoruba",
    "text": "Mo nifẹ rẹ",
    "font": "latin"
  },
  {
    "lang": "Igbo",
    "text": "A hụrụ m gị n'anya",
    "font": "latin"
  },
  {
    "lang": "Hausa",
    "text": "Ina son ka",
    "font": "latin"
  },
  {
    "lang": "Somali",
    "text": "Waan ku jeclahay",
    "font": "latin"
  },
  {
    "lang": "Xhosa",
    "text": "Ndiyakuthanda",
    "font": "latin"
  },
  {
    "lang": "Malagasy",
    "text": "Tiako ianao",
    "font": "latin"
  },
  {
    "lang": "Kinyarwanda",
    "text": "Ndagukunda",
    "font": "latin"
  },
  {
    "lang": "Tswana",
    "text": "Ke a go rata",
    "font": "latin"
  },
  {
    "lang": "Shona",
    "text": "Ndinokuda",
    "font": "latin"
  },
  {
    "lang": "Chichewa",
    "text": "Ndimakukonda",
    "font": "latin"
  },
  {
    "lang": "Lingala",
    "text": "Nalingi yo",
    "font": "latin"
  },
  {
    "lang": "Wolof",
    "text": "Dama la nob",
    "font": "latin"
  },
  {
    "lang": "Oromo",
    "text": "Sin jaalladha",
    "font": "latin"
  },
  {
    "lang": "Azerbaijani",
    "text": "Səni sevirəm",
    "font": "latin"
  },
  {
    "lang": "Uzbek",
    "text": "Men seni sevaman",
    "font": "latin"
  },
  {
    "lang": "Turkmen",
    "text": "Men seni söýýärin",
    "font": "latin"
  },
  {
    "lang": "Kyrgyz",
    "text": "Мен сени сүйөм",
    "font": "latin"
  },
  {
    "lang": "Tatar",
    "text": "Мин сине яратам",
    "font": "latin"
  },
  {
    "lang": "Tajik",
    "text": "Ман туро дӯст медорам",
    "font": "latin"
  },
  {
    "lang": "Kurdish (Kurmanji)",
    "text": "Ez ji te hez dikim",
    "font": "latin"
  },
  {
    "lang": "Javanese",
    "text": "Aku tresna marang kowe",
    "font": "latin"
  },
  {
    "lang": "Sundanese",
    "text": "Abdi bogoh ka anjeun",
    "font": "latin"
  },
  {
    "lang": "Cebuano",
    "text": "Gihigugma tika",
    "font": "latin"
  },
  {
    "lang": "Samoan",
    "text": "Ou te alofa ia te oe",
    "font": "latin"
  },
  {
    "lang": "Tongan",
    "text": "ʻOku ou ʻofa atu",
    "font": "latin"
  },
  {
    "lang": "Fijian",
    "text": "Au domoni iko",
    "font": "latin"
  },
  {
    "lang": "Haitian Creole",
    "text": "Mwen renmen ou",
    "font": "latin"
  },
  {
    "lang": "Quechua",
    "text": "Munakuyki",
    "font": "latin"
  },
  {
    "lang": "Guarani",
    "text": "Rohayhu",
    "font": "latin"
  }
]
````

### 3.19 · `src/fonts/manifest.json`

Empty array = use the fonts already on the machine (option A).

````json
[]
````

### 3.20 · `tools/build_fonts.py`

Optional: rebuilds the exact subset fonts (option B).

````python
"""Subset Noto / Cormorant fonts to exactly the glyphs used by the language data.

Usage: python3 tools/build_fonts.py <fontsource-extract-dir>
Reads src/utils/languageData.json; writes src/fonts/*.woff2 and src/fonts/manifest.json
"""
import json, os, sys, glob, re
from fontTools.ttLib import TTFont
from fontTools import subset

ROOT = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
SRC = sys.argv[1]
OUT = os.path.join(ROOT, "src", "fonts")
os.makedirs(OUT, exist_ok=True)
for f in glob.glob(os.path.join(OUT, "*")):
    os.remove(f)

PKG = {
    "latin": "cormorant-garamond", "greek": "noto-serif", "devanagari": "noto-serif-devanagari",
    "bengali": "noto-serif-bengali", "jp": "noto-serif-jp", "kr": "noto-serif-kr", "sc": "noto-serif-sc",
    "tc": "noto-serif-tc", "arabic": "noto-naskh-arabic", "thai": "noto-serif-thai",
    "hebrew": "noto-serif-hebrew", "tamil": "noto-serif-tamil", "telugu": "noto-serif-telugu",
    "gujarati": "noto-serif-gujarati", "kannada": "noto-serif-kannada", "malayalam": "noto-serif-malayalam",
    "gurmukhi": "noto-serif-gurmukhi", "oriya": "noto-serif-oriya", "urdu": "noto-nastaliq-urdu",
    "sinhala": "noto-serif-sinhala", "khmer": "noto-serif-khmer", "armenian": "noto-serif-armenian",
    "georgian": "noto-serif-georgian", "ethiopic": "noto-serif-ethiopic",
    "lao": "noto-serif-lao", "myanmar": "noto-serif-myanmar",
}
FALLBACK = "noto-serif"


def pkg_files(pkg):
    d = glob.glob(os.path.join(SRC, f"fontsource-{pkg}-[0-9]*", "package", "files"))[0]
    files = sorted(glob.glob(os.path.join(d, "*-normal.woff2")))
    for w in ("600", "500", "700", "400"):
        sel = [f for f in files if f"-{w}-normal" in f]
        if sel:
            return sel
    raise SystemExit("no files for " + pkg)


cmap_cache = {}
def cmap(path):
    if path not in cmap_cache:
        cmap_cache[path] = set(TTFont(path).getBestCmap().keys())
    return cmap_cache[path]


phrases = json.load(open(os.path.join(ROOT, "src", "utils", "languageData.json"), encoding="utf-8"))
need = {}
for p in phrases:
    need.setdefault(p["font"], set()).update(ord(c) for c in p["text"])

manifest = []
for key, chars in need.items():
    chars = set(chars) | {0x20}
    picks = {}  # file -> chars
    for pkg in (PKG[key], FALLBACK):
        for f in pkg_files(pkg):
            cov = chars & cmap(f)
            if not cov:
                continue
            # keep whole-script files (shaping) whenever they cover anything new
            new = cov - set().union(*picks.values()) if picks else cov
            if new - {0x20}:
                picks[f] = cov
        missing = chars - set().union(*picks.values())
        if not (missing - {0x20}):
            break
    missing = chars - set().union(*picks.values()) - {0x20}
    if missing:
        print("WARN", key, "missing", [chr(c) for c in missing])
    for i, (f, cov) in enumerate(picks.items()):
        name = f"lw-{key}-{i}"
        opts = subset.Options()
        opts.flavor = "woff2"
        opts.layout_features = ["*"]
        opts.name_IDs = ["*"]
        opts.notdef_outline = True
        font = TTFont(f)
        s = subset.Subsetter(options=opts)
        # include the whole script's chars present in the file so contextual forms survive
        s.populate(unicodes=sorted(cov))
        s.subset(font)
        outp = os.path.join(OUT, name + ".woff2")
        font.flavor = "woff2"
        font.save(outp)
        manifest.append({"family": name, "key": key, "file": name + ".woff2",
                         "bytes": os.path.getsize(outp), "src": os.path.basename(f)})

json.dump(manifest, open(os.path.join(OUT, "manifest.json"), "w"), indent=1)
tot = sum(m["bytes"] for m in manifest)
for m in manifest:
    print(f'{m["family"]:18} {m["bytes"]:7} {m["src"]}')
print("total", tot)
````

### 3.21 · `README.md`

Run instructions. Part of the project, keep as is.

````markdown
# Love Words Flower

A peony-rose made only of sentences that mean "I love you", in 117 languages, each in its own
script. About 22,000 sentences gather out of the dark, form a bud, rise on a growing stem and
open layer by layer into a full bloom above a black mirror. There is no flower model: every
petal, leaf and the stem are sentences.

## Run it

```bash
npm install
npm run dev        # open the localhost link it prints
```

It plays for 30 s, then you can drag to orbit and scroll to zoom. Press **R** to replay.
`?seek=18&pause` freezes any moment. `?view=radius,azimuth,elevation,targetY` pins a camera angle.

## One self-contained file

```bash
npm run build:single     # -> dist-single/index.html (JS + CSS + fonts inlined)
```

## Fonts

By default `src/fonts/manifest.json` is `[]`, so the flower uses the fonts already installed on
your computer (Windows and Mac cover most scripts). For the exact look, rebuild the subset
Noto / Cormorant fonts:

```bash
mkdir fontsrc && cd fontsrc
npm pack @fontsource/cormorant-garamond @fontsource/noto-serif @fontsource/noto-serif-devanagari
# ...the rest of the packages listed in the PDF...
# Windows PowerShell:
Get-ChildItem *.tgz | % { $d = $_.Name -replace '.tgz$',''; mkdir $d; tar -xzf $_.Name -C $d }
# Mac / Linux:  for f in *.tgz; do d="${f%.tgz}"; mkdir "$d"; tar -xzf "$f" -C "$d"; done
cd ..
pip install fonttools brotli
python tools/build_fonts.py fontsrc
```

## Structure

```
love-words-flower/
├─ package.json · index.html · vite.config.js
├─ tools/build_fonts.py
└─ src/
   ├─ main.jsx · styles.css · App.jsx
   ├─ components/  Experience · TypographyFlower · CameraController · ReflectiveFloor · ParticleSystem
   ├─ animations/  growthTimeline.js
   ├─ shaders/     wordShaders.js
   ├─ utils/       fonts · textAtlas · petalCoordinates · typographyPlacement · languageData.json
   └─ fonts/       manifest.json (+ .woff2 files with option B)
```

## Things to change

- **Add your own language or sentence:** add a line to `src/utils/languageData.json`.
- **Glow colours:** `vNeon` in `src/shaders/wordShaders.js` (green for stem/leaves, pinks for petals).
- **Petal count and shape:** the `NP` loop in `src/utils/petalCoordinates.js`.
- **Density:** `density` in `src/App.jsx` (phones use 0.6 automatically).
- **Timing and camera:** `src/animations/growthTimeline.js`. Mirror: `ReflectiveFloor.jsx`.

Original concept and code: Arpita Tech AI ("Love Words Flower"). If you make your own version, tag them.
````

## 4 · Build, run and verify

```bash
cd love-words-flower
npm install
npm run dev            # open the localhost URL it prints
```

Then, in order:

1. **Console line.** Within a second of load the browser console must print exactly one line
   of this shape, with a number of milliseconds at the end:
   `[flower] 21223 sentences · 117 languages · 5xx ms`
   A different sentence count (roughly 12,000–13,000) means you are at phone density; that
   only happens on viewports under 700 px. 117 languages is mandatory.
2. **Picture.** A pink peony-rose of dense text opens over a black mirror, with a green
   sentence-built stem and three leaves. No flower mesh, no flat cards, no missing petals.
3. **Timing.** The growth runs about 30 s: bud on a short stem, stem rises, leaves form,
   outer petals unfold, inner petals bloom, the spiral centre forms, camera pulls back to the
   reveal. Then drag orbits and scroll zooms. **R** replays.
4. **Freeze.** `?seek=18&pause` shows a mid-bloom still frame. `?view=9,112,19,5.6` pins a
   camera angle.
5. **No errors.** No page errors, no shader compile errors, no "THREE.WebGLProgram" warnings.
6. **One-file build.** `npm run build:single` writes `dist-single/index.html`, a single
   self-contained file (JS, CSS and any fonts inlined) that opens offline by double-click.
   Size should land around 1.1–1.2 MB.
7. **Console warnings that are fine:** `GPU stall due to ReadPixels` from the mirror, and
   `font failed` only if you are on option B and a face is missing.

## 5 · Fonts (do this exactly)

Ship `src/fonts/manifest.json` containing only `[]`. That is option A: the flower draws with
the fonts already installed on the machine (Windows and Mac cover most scripts) and needs no
font build. Nothing else goes in `src/fonts/` for option A.

Option B — only if asked for the exact reel look — is the optional `tools/build_fonts.py`:

```bash
mkdir fontsrc && cd fontsrc
npm pack @fontsource/cormorant-garamond @fontsource/noto-serif @fontsource/noto-serif-devanagari \
  @fontsource/noto-serif-bengali @fontsource/noto-serif-jp @fontsource/noto-serif-kr \
  @fontsource/noto-serif-sc @fontsource/noto-serif-tc @fontsource/noto-naskh-arabic \
  @fontsource/noto-serif-thai @fontsource/noto-serif-hebrew @fontsource/noto-serif-tamil \
  @fontsource/noto-serif-telugu @fontsource/noto-serif-gujarati @fontsource/noto-serif-kannada \
  @fontsource/noto-serif-malayalam @fontsource/noto-serif-gurmukhi @fontsource/noto-serif-oriya \
  @fontsource/noto-nastaliq-urdu @fontsource/noto-serif-sinhala @fontsource/noto-serif-khmer \
  @fontsource/noto-serif-armenian @fontsource/noto-serif-georgian @fontsource/noto-serif-ethiopic \
  @fontsource/noto-serif-lao @fontsource/noto-serif-myanmar
# Windows PowerShell:
Get-ChildItem *.tgz | % { $d = $_.Name -replace '.tgz$',''; mkdir $d; tar -xzf $_.Name -C $d }
# Mac / Linux:
for f in *.tgz; do d="${f%.tgz}"; mkdir "$d"; tar -xzf "$f" -C "$d"; done
cd ..
pip install fonttools brotli
python tools/build_fonts.py fontsrc
```

## 6 · How it works (so you understand what you must not break)

1. **Atlas.** Every sentence is drawn once by the browser into one texture, so Hindi, Tamil,
   Arabic, Thai and every other script is shaped correctly by the platform's own text engine.
2. **Guides.** `petalCoordinates.js` builds invisible surfaces: a curved stem, 3 leaves,
   5 sepals, 72 petals in a golden-angle spiral and a two-arm spiral centre. They are never
   drawn; they only tell sentences where to stand.
3. **Placement.** Sentences are laid end to end along lines on those surfaces, like
   handwriting, then packed into GPU attributes: position closed and open, direction, normal,
   hinge, arrival time, colour, component id.
4. **Shader.** One instanced quad per sentence. The vertex shader flies it in on a curved
   path, lands it, unfolds petals about their hinge, bends the text onto the surface, carries
   the head up the growing stem and adds a gentle sway.
5. **Electric glow.** While a sentence flies and lands it is "charged": neon green on the stem
   and leaves, hot pink on the petals, then it cools into the flower's colour (`vElec`, `vNeon`).
6. **Timeline.** One 30 s GSAP timeline drives the growth and the camera together, then hands
   over to free orbit.

## 7 · Optional knobs (change only if the user asks)

- Own language or sentence: one line in `src/utils/languageData.json` (with option B, re-run
  `build_fonts.py`).
- Glow colours: `vNeon` in `src/shaders/wordShaders.js` — green for stem/leaves, pinks for petals.
- Petal count and shape: the `NP` loop in `src/utils/petalCoordinates.js`.
- Density: `density` in `src/App.jsx` (phones use 0.6 automatically).
- Timing and camera: `src/animations/growthTimeline.js`. Mirror: `ReflectiveFloor.jsx`.

## 8 · Attribution

Original concept and code: Arpita Tech AI, "Love Words Flower" (React Three Fiber + GLSL,
117 languages). Keep the credit in `README.md`.

---

**Start now.** Create the tree, write the 21 files exactly as given, run `npm install` and
`npm run dev`, and confirm the console line and the bloom before you report back.
