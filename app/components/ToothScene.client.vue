<template>
  <canvas ref="canvasEl" class="tooth-canvas" aria-hidden="true" />
</template>

<script setup lang="ts">
import * as THREE from 'three'
import { RoomEnvironment } from 'three/examples/jsm/environments/RoomEnvironment.js'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const canvasEl = ref<HTMLCanvasElement | null>(null)

let renderer: THREE.WebGLRenderer
let tick: () => void = () => {}
let ctx: gsap.Context
let onResize: () => void

// Procedural molar: rounded-box crown with four cusps and a cross fissure,
// a narrowed neck, and two curved, splayed roots.
function buildTooth() {
  const group = new THREE.Group()
  const inner = new THREE.Group()
  group.add(inner)

  const enamel = new THREE.MeshPhysicalMaterial({
    color: '#f6f3ec',
    roughness: 0.2,
    clearcoat: 1,
    clearcoatRoughness: 0.12,
  })

  const smooth = (a: number, b: number, v: number) => {
    const t = Math.min(Math.max((v - a) / (b - a), 0), 1)
    return t * t * (3 - 2 * t)
  }

  // Crown: sphere pushed into a rounded box (superellipsoid), then sculpted.
  const crownGeo = new THREE.SphereGeometry(1, 128, 96)
  const pos = crownGeo.attributes.position as THREE.BufferAttribute
  const n = 3.4
  const cusps: [number, number][] = [[0.4, 0.36], [-0.4, 0.36], [0.4, -0.36], [-0.4, -0.36]]
  for (let i = 0; i < pos.count; i++) {
    let x = pos.getX(i), y = pos.getY(i), z = pos.getZ(i)
    const k = (Math.abs(x) ** n + Math.abs(y) ** n + Math.abs(z) ** n) ** (1 / n)
    x /= k; y /= k; z /= k
    x *= 0.95; y *= 0.72; z *= 0.85

    // Neck: taper the lower third toward the root.
    const neck = 1 - 0.3 * smooth(-0.1, -0.72, y)
    x *= neck; z *= neck

    // Cusps and fissure on the biting surface.
    const w = smooth(0.3, 0.72, y)
    let h = 0
    for (const [cx, cz] of cusps) h += Math.exp(-((x - cx) ** 2 + (z - cz) ** 2) / 0.1)
    const groove = Math.min(Math.exp(-(x * x) / 0.012) + Math.exp(-(z * z) / 0.012), 1)
    y += w * (0.2 * Math.min(h, 1.1) - 0.12 * groove)

    pos.setXYZ(i, x, y, z)
  }
  crownGeo.computeVertexNormals()
  inner.add(new THREE.Mesh(crownGeo, enamel))

  // Centre the whole tooth so it rotates about its middle.
  inner.position.y = -0.1
  group.rotation.set(0.15, 0.3, 0)
  return group
}

onMounted(() => {
  const canvas = canvasEl.value!
  const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches

  renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5))
  renderer.toneMapping = THREE.ACESFilmicToneMapping

  const scene = new THREE.Scene()
  const pmrem = new THREE.PMREMGenerator(renderer)
  scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture

  const key = new THREE.DirectionalLight('#ffffff', 2.2)
  key.position.set(3, 4, 5)
  scene.add(key)
  const rim = new THREE.DirectionalLight('#7fe3dc', 1.4)
  rim.position.set(-4, 1, -3)
  scene.add(rim)

  const camera = new THREE.PerspectiveCamera(35, 1, 0.1, 100)
  camera.position.set(0, 0.2, 9)

  const tooth = buildTooth()
  scene.add(tooth)

  const sparkles = new THREE.Points(
    new THREE.BufferGeometry().setAttribute(
      'position',
      new THREE.BufferAttribute(
        new Float32Array(Array.from({ length: 240 }, () => (Math.random() - 0.5) * 12)),
        3,
      ),
    ),
    new THREE.PointsMaterial({ color: '#9ff0ea', size: 0.03, transparent: true, opacity: 0.7 }),
  )
  scene.add(sparkles)

  let fit = 1 // pull the camera back on narrow screens
  onResize = () => {
    const w = window.innerWidth, h = window.innerHeight
    renderer.setSize(w, h, false)
    camera.aspect = w / h
    // Keep the tooth visible on narrow screens.
    fit = w < 700 ? 1.35 : 1
    camera.updateProjectionMatrix()
  }
  onResize()
  window.addEventListener('resize', onResize)

  gsap.registerPlugin(ScrollTrigger)

  const state = { zoom: 7.5, lookY: 0 }
  ctx = gsap.context(() => {
    if (!reduced) {
      const tl = gsap.timeline({
        scrollTrigger: {
          trigger: '#scroll-root',
          start: 'top top',
          end: 'bottom bottom',
          scrub: 0.6,
        },
        defaults: { ease: 'none' },
      })
      // Each property is driven by one tween at a time, so nothing fights.
      tl.to(tooth.rotation, { y: Math.PI * 3, duration: 1 }, 0)
        .to(tooth.rotation, { x: 0.55, z: 0.12, duration: 0.55 }, 0)
        .to(tooth.rotation, { x: 0.15, z: 0, duration: 0.3 }, 0.7)
        .to(state, { zoom: 5.6, lookY: 0, duration: 0.5, ease: 'power1.inOut' }, 0)
        .to(state, { zoom: 4.6, lookY: 0.1, duration: 0.3, ease: 'power1.inOut' }, 0.5)
        .to(state, { zoom: 9, lookY: -1, duration: 0.2, ease: 'power1.inOut' }, 0.8)
    }
  })

  // Render from GSAP's ticker so scroll updates and drawing share one frame.
  const clock = new THREE.Clock()
  tick = () => {
    const t = clock.getElapsedTime()
    if (!reduced) {
      tooth.position.y = Math.sin(t * 0.9) * 0.06
      sparkles.rotation.y = t * 0.03
    }
    camera.position.set(0, state.lookY + 0.2, state.zoom * fit)
    camera.lookAt(0, state.lookY, 0)
    renderer.render(scene, camera)
  }
  gsap.ticker.add(tick)
})

onBeforeUnmount(() => {
  gsap.ticker.remove(tick)
  window.removeEventListener('resize', onResize)
  ctx?.revert()
  renderer?.dispose()
})
</script>

<style scoped>
.tooth-canvas {
  position: fixed;
  inset: 0;
  width: 100vw;
  height: 100vh;
  z-index: 0;
  pointer-events: none;
}
</style>
