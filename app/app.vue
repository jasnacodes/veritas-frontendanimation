<template>
  <div id="scroll-root">
    <NuxtRouteAnnouncer />
    <ClientOnly>
      <ToothScene />
    </ClientOnly>

    <header class="nav">
      <span class="logo">Veritas <small>Dental</small></span>
      <a class="btn" href="#book">Book a visit</a>
    </header>

    <main>
      <section class="panel hero">
        <div class="copy" data-reveal>
          <p class="eyebrow">Modern dental care</p>
          <h1>Healthy smiles, <br />beautifully made.</h1>
          <p>Gentle, precise dentistry. Scroll to take a closer look.</p>
        </div>
        <div class="scroll-hint" aria-hidden="true">Scroll ↓</div>
      </section>

      <section class="panel right">
        <div class="copy" data-reveal>
          <p class="eyebrow">01 · Prevention</p>
          <h2>Cleaning &amp; check-ups</h2>
          <p>Regular care keeps small problems small. Thorough cleans, digital X-rays and clear advice.</p>
        </div>
      </section>

      <section class="panel left">
        <div class="copy" data-reveal>
          <p class="eyebrow">02 · Restoration</p>
          <h2>Fillings &amp; crowns</h2>
          <p>Tooth-coloured materials matched to your smile, shaped to fit your bite.</p>
        </div>
      </section>

      <section class="panel right">
        <div class="copy" data-reveal>
          <p class="eyebrow">03 · Replacement</p>
          <h2>Implants &amp; braces</h2>
          <p>Long-term solutions for missing or crooked teeth, planned with you step by step.</p>
        </div>
      </section>

      <section id="book" class="panel center">
        <div class="copy" data-reveal>
          <h2>Ready when you are.</h2>
          <p>Book online and we’ll confirm your appointment on WhatsApp.</p>
          <a class="btn big" href="#">Book an appointment</a>
        </div>
      </section>
    </main>
  </div>
</template>

<script setup lang="ts">
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

let ctx: gsap.Context

onMounted(() => {
  gsap.registerPlugin(ScrollTrigger)
  const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (reduced) return

  ctx = gsap.context(() => {
    gsap.utils.toArray<HTMLElement>('[data-reveal]').forEach((el) => {
      gsap.from(el.children, {
        y: 40,
        opacity: 0,
        duration: 0.9,
        stagger: 0.12,
        ease: 'power3.out',
        scrollTrigger: { trigger: el, start: 'top 75%', toggleActions: 'play none none reverse' },
      })
    })
  })
})

onBeforeUnmount(() => ctx?.revert())
</script>

<style>
:root {
  --teal: #0f8f8a;
  --ink: #0e2a2b;
  --bg: #eef6f5;
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  font-family: system-ui, -apple-system, 'Segoe UI', sans-serif;
  color: var(--ink);
  background: #fff;
  background-attachment: fixed;
}
#scroll-root { position: relative; }
main { position: relative; z-index: 1; }

.nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 10;
  display: flex; justify-content: space-between; align-items: center;
  padding: 1rem 5vw;
}
.logo { font-weight: 700; font-size: 1.25rem; letter-spacing: .02em; }
.logo small { font-weight: 400; color: var(--teal); }

.btn {
  background: var(--teal); color: #fff; text-decoration: none;
  padding: .65rem 1.2rem; border-radius: 999px; font-weight: 600;
}
.btn:hover { background: #0b7a76; }
.btn:focus-visible { outline: 3px solid var(--ink); outline-offset: 3px; }
.btn.big { display: inline-block; margin-top: 1rem; padding: .9rem 1.8rem; font-size: 1.05rem; }

.panel {
  min-height: 130vh;
  display: flex; align-items: center; padding: 0 8vw;
}
.panel.right { justify-content: flex-end; }
.panel.center { justify-content: center; align-items: flex-end; text-align: center; min-height: 100vh; padding-bottom: 12vh; }
.panel.hero { min-height: 100vh; position: relative; }

.copy { max-width: 24rem; }
.eyebrow { color: var(--teal); font-weight: 600; letter-spacing: .12em; text-transform: uppercase; font-size: .8rem; margin: 0 0 .75rem; }
h1 { font-size: clamp(2.4rem, 4.6vw, 3.8rem); line-height: 1.05; margin: 0 0 1rem; }
.panel.hero .copy { max-width: 21rem; }
h2 { font-size: clamp(1.9rem, 4vw, 3rem); line-height: 1.1; margin: 0 0 1rem; }
p { font-size: 1.1rem; line-height: 1.6; margin: 0 0 .5rem; }

.scroll-hint { position: absolute; bottom: 2rem; left: 50%; transform: translateX(-50%); font-size: .9rem; color: var(--teal); }

@media (max-width: 700px) {
  .panel, .panel.right { justify-content: flex-start; align-items: flex-end; padding-bottom: 12vh; }
  .panel.center { padding-bottom: 12vh; }
}
</style>
