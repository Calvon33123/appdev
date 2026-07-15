<template>
  <div class="page-shell">
    <div class="ambient ambient-one" />
    <div class="ambient ambient-two" />
    <div class="ambient ambient-three" />

    <header class="topbar">
      <nav class="navbar glass-panel" :class="{ 'nav-open': menuOpen }">
        <a class="brand" href="#hero" @click.prevent="scrollToSection('hero')">
          <span class="brand-mark">CJ</span>
          <span class="brand-text">Calvin</span>
        </a>

        <button class="menu-toggle" type="button" aria-label="Toggle navigation" @click="toggleMenu">
          <span />
          <span />
          <span />
        </button>

        <ul class="nav-links" :class="{ 'is-open': menuOpen }">
          <li v-for="item in navItems" :key="item.id">
            <a
              :href="`#${item.id}`"
              :class="{ active: activeSection === item.id }"
              @click.prevent="scrollToSection(item.id)"
            >
              {{ item.label }}
            </a>
          </li>
        </ul>
      </nav>
    </header>

    <main>
      <section id="hero" class="section hero reveal">
        <div class="hero-copy">
          <p class="eyebrow">BSIT Student • Future Web Developer • Tech Enthusiast</p>
          <h1>
            Hi, I'm <span>Calvin John C. Panla-an</span>
          </h1>
          <p class="hero-description">
            I enjoy creating modern web applications, learning new technologies, inspecting PC hardware,
            gaming, and streaming.
          </p>
          <div class="hero-actions">
            <a class="btn btn-primary" href="#projects" @click.prevent="scrollToSection('projects')">
              View Projects
            </a>
            <a class="btn btn-secondary" href="#contact" @click.prevent="scrollToSection('contact')">
              Contact Me
            </a>
          </div>
          <div class="scroll-indicator" aria-label="Scroll to next section">
            <span />
          </div>
        </div>

        <div class="hero-visual glass-panel">
          <div class="orb orb-cyan" />
          <div class="orb orb-purple" />
          <div class="grid-panel" />
          <img class="profile-image" src="/Profile2.png" alt="Portrait of Calvin John C. Panla-an" />
          <div class="hero-badge">
            <p>Available for collaboration</p>
            <strong>Building clean digital experiences</strong>
          </div>
        </div>
      </section>

      <section id="about" class="section reveal">
        <div class="section-heading">
          <p class="section-tag">About Me</p>
          <h2>Crafting thoughtful digital experiences.</h2>
        </div>

        <div class="glass-panel about-card">
          <div class="about-copy">
            <p>
              I am a BSIT student with a strong interest in web development, technology, and designing modern
              interfaces that feel intuitive and polished.
            </p>
            <div class="info-list">
              <div v-for="info in aboutInfo" :key="info.label" class="info-item">
                <span class="info-icon">{{ info.icon }}</span>
                <div>
                  <strong>{{ info.label }}</strong>
                  <p>{{ info.value }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="projects" class="section reveal">
        <div class="section-heading">
          <p class="section-tag">Projects</p>
          <h2>Selected work with a modern edge.</h2>
        </div>

        <div class="project-card glass-panel">
          <div class="project-icon">⚡</div>
          <div class="project-body">
            <h3>Nuxt One Page</h3>
            <p>
              A futuristic personal portfolio built with Nuxt 4, focused on smooth motion, elegant glassmorphism,
              and a polished single-page experience.
            </p>
            <div class="tech-stack">
              <span v-for="tech in projectTech" :key="tech">{{ tech }}</span>
            </div>
          </div>
        </div>
      </section>

      <section id="hobbies" class="section reveal">
        <div class="section-heading">
          <p class="section-tag">Hobbies</p>
          <h2>Passions beyond the screen.</h2>
        </div>

        <div class="hobby-grid">
          <article v-for="hobby in hobbies" :key="hobby.title" class="hobby-card glass-panel">
            <div class="hobby-icon">{{ hobby.icon }}</div>
            <h3>{{ hobby.title }}</h3>
            <p>{{ hobby.description }}</p>
          </article>
        </div>
      </section>

      <section id="faq" class="section reveal">
        <div class="section-heading">
          <p class="section-tag">FAQ</p>
          <h2>Frequently asked questions.</h2>
        </div>

        <div class="faq-list">
          <article v-for="item in faqItems" :key="item.question" class="faq-item glass-panel">
            <button class="faq-question" type="button" @click="toggleFaq(item.question)">
              <span>{{ item.question }}</span>
              <span class="faq-toggle">{{ activeFaq === item.question ? '−' : '+' }}</span>
            </button>
            <div v-show="activeFaq === item.question" class="faq-answer">
              <p>{{ item.answer }}</p>
            </div>
          </article>
        </div>
      </section>

      <section id="contact" class="section reveal">
        <div class="section-heading">
          <p class="section-tag">Contact</p>
          <h2>Let's create something meaningful.</h2>
        </div>

        <div class="contact-card glass-panel">
          <div class="contact-details">
            <h3>Calvin John C. Panla-an</h3>
            <p>Consolatrix College of Toledo City, Inc.</p>
            <a :href="`mailto:${email}`">{{ email }}</a>
          </div>
          <a class="btn btn-primary contact-btn" :href="`mailto:${email}`">Contact Me</a>
        </div>
      </section>
    </main>

    <footer class="footer">
      <p>© 2026 Calvin John C. Panla-an</p>
      <p>Made with Nuxt 4</p>
      <div class="social-links" aria-label="Social links">
        <a href="#hero" @click.prevent="scrollToSection('hero')">✦</a>
        <a href="#projects" @click.prevent="scrollToSection('projects')">⚡</a>
        <a href="#contact" @click.prevent="scrollToSection('contact')">✉</a>
      </div>
    </footer>

    <button v-if="showBackToTop" class="back-to-top" type="button" aria-label="Back to top" @click="scrollToSection('hero')">
      ↑
    </button>
  </div>
</template>

<script setup lang="ts">
const navItems = [
  { id: 'about', label: 'About Me' },
  { id: 'projects', label: 'Projects' },
  { id: 'hobbies', label: 'Hobbies' },
  { id: 'faq', label: 'FAQ' },
  { id: 'contact', label: 'Contact' }
]

const aboutInfo = [
  { label: 'Name', value: 'Calvin John C. Panla-an', icon: '◉' },
  { label: 'School', value: 'Consolatrix College of Toledo City, Inc.', icon: '◌' },
  { label: 'Age', value: '20', icon: '◎' },
  { label: 'Email', value: 'panlaancalvin33123@gmail.com', icon: '✉' }
]

const projectTech = ['Nuxt 4', 'Vue 3', 'TypeScript', 'CSS']
const hobbies = [
  {
    title: 'PC Hardware Inspection',
    description: 'Enjoy diagnosing, inspecting, and learning about computer hardware components.',
    icon: '🖥'
  },
  {
    title: 'Gaming',
    description: 'Passionate about playing games and exploring immersive digital worlds.',
    icon: '🎮'
  },
  {
    title: 'Streaming',
    description: 'Enjoy streaming gameplay and interacting with online communities.',
    icon: '📹'
  }
]

const faqItems = [
  {
    question: 'Who are you?',
    answer: 'I am Calvin John C. Panla-an, a BSIT student passionate about web development and technology.'
  },
  {
    question: 'What technologies are you learning?',
    answer: 'Nuxt, Vue, HTML, CSS, JavaScript, and modern web development.'
  },
  {
    question: 'What are your hobbies?',
    answer: 'PC hardware inspection, gaming, and streaming.'
  },
  {
    question: 'Are you available for collaboration?',
    answer: 'Yes. Feel free to contact me through my email.'
  }
]

const email = 'panlaancalvin33123@gmail.com'
const activeSection = ref('hero')
const activeFaq = ref('')
const menuOpen = ref(false)
const showBackToTop = ref(false)

const toggleMenu = () => {
  menuOpen.value = !menuOpen.value
}

const scrollToSection = (id: string) => {
  const target = document.getElementById(id)
  if (target) {
    target.scrollIntoView({ behavior: 'smooth', block: 'start' })
    menuOpen.value = false
  }
}

const toggleFaq = (question: string) => {
  activeFaq.value = activeFaq.value === question ? '' : question
}

onMounted(() => {
  const revealItems = Array.from(document.querySelectorAll<HTMLElement>('.reveal'))
  if ('IntersectionObserver' in window) {
    const revealObserver = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.classList.add('is-visible')
            revealObserver.unobserve(entry.target)
          }
        })
      },
      { threshold: 0.15 }
    )

    revealItems.forEach((item) => revealObserver.observe(item))
  } else {
    revealItems.forEach((item) => item.classList.add('is-visible'))
  }

  const sections = Array.from(document.querySelectorAll<HTMLElement>('main section[id]'))
  const sectionObserver = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          activeSection.value = entry.target.id
        }
      })
    },
    { threshold: 0.55 }
  )

  sections.forEach((section) => sectionObserver.observe(section))

  const handleScroll = () => {
    showBackToTop.value = window.scrollY > 600
  }

  window.addEventListener('scroll', handleScroll, { passive: true })
  handleScroll()

  onBeforeUnmount(() => {
    window.removeEventListener('scroll', handleScroll)
  })
})

useHead({
  title: 'Calvin John C. Panla-an | Portfolio',
  meta: [
    { name: 'description', content: 'A futuristic one-page portfolio for Calvin John C. Panla-an.' },
    { name: 'theme-color', content: '#0F172A' }
  ]
})
</script>

<style scoped>
:global(html) {
  scroll-behavior: smooth;
}

:global(body) {
  margin: 0;
  background: linear-gradient(135deg, #020617 0%, #0f172a 45%, #111827 100%);
  color: #f8fafc;
  font-family: Inter, 'Segoe UI', Roboto, sans-serif;
}

:global(*) {
  box-sizing: border-box;
}

:global(a) {
  color: inherit;
  text-decoration: none;
}

.page-shell {
  position: relative;
  overflow-x: hidden;
  min-height: 100vh;
  background: radial-gradient(circle at top left, rgba(56, 189, 248, 0.19), transparent 24%),
    radial-gradient(circle at bottom right, rgba(139, 92, 246, 0.16), transparent 20%);
}

.ambient {
  position: fixed;
  border-radius: 999px;
  filter: blur(80px);
  opacity: 0.3;
  pointer-events: none;
  z-index: 0;
}

.ambient-one {
  width: 18rem;
  height: 18rem;
  top: 3rem;
  left: -5rem;
  background: #38bdf8;
}

.ambient-two {
  width: 21rem;
  height: 21rem;
  right: -6rem;
  top: 12rem;
  background: #8b5cf6;
}

.ambient-three {
  width: 16rem;
  height: 16rem;
  bottom: 10rem;
  left: 40%;
  background: #38bdf8;
}

.topbar {
  position: sticky;
  top: 0;
  z-index: 30;
  padding: 1rem 1rem 0;
}

.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0.9rem 1rem;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 999px;
  backdrop-filter: blur(20px);
  background: rgba(17, 24, 39, 0.72);
  box-shadow: 0 12px 40px rgba(2, 6, 23, 0.4);
  position: relative;
}

.brand {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.brand-mark {
  display: grid;
  place-items: center;
  width: 2.2rem;
  height: 2.2rem;
  border-radius: 50%;
  background: linear-gradient(135deg, #38bdf8, #8b5cf6);
  box-shadow: 0 0 20px rgba(56, 189, 248, 0.35);
}

.nav-links {
  display: flex;
  gap: 1rem;
  list-style: none;
  margin: 0;
  padding: 0;
}

.nav-links a {
  position: relative;
  padding: 0.35rem 0;
  color: #cbd5e1;
  transition: color 0.25s ease;
}

.nav-links a::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: -0.15rem;
  width: 0;
  height: 2px;
  border-radius: 999px;
  background: linear-gradient(90deg, #38bdf8, #8b5cf6);
  transition: width 0.25s ease;
}

.nav-links a:hover::after,
.nav-links a.active::after {
  width: 100%;
}

.nav-links a:hover,
.nav-links a.active {
  color: #f8fafc;
  text-shadow: 0 0 18px rgba(56, 189, 248, 0.35);
}

.menu-toggle {
  display: none;
  flex-direction: column;
  gap: 0.25rem;
  border: none;
  background: transparent;
  cursor: pointer;
  padding: 0.25rem;
}

.menu-toggle span {
  width: 1.4rem;
  height: 2px;
  background: #f8fafc;
  border-radius: 999px;
}

main {
  position: relative;
  z-index: 1;
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1rem 4rem;
}

.section {
  padding: 4.5rem 0;
}

.hero {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  align-items: center;
  gap: 2rem;
  min-height: 90vh;
}

.eyebrow,
.section-tag {
  margin: 0 0 0.8rem;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: #7dd3fc;
  font-size: 0.8rem;
}

.hero h1,
.section-heading h2 {
  margin: 0;
  font-size: clamp(2rem, 4vw, 3.5rem);
  line-height: 1.08;
}

.hero h1 span {
  background: linear-gradient(90deg, #38bdf8, #8b5cf6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.hero-description {
  margin: 1rem 0 0;
  max-width: 38rem;
  color: #cbd5e1;
  font-size: 1.05rem;
  line-height: 1.8;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  margin-top: 1.4rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.85rem 1.2rem;
  border-radius: 999px;
  font-weight: 700;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.btn:hover {
  transform: translateY(-2px) scale(1.02);
}

.btn-primary {
  background: linear-gradient(90deg, #38bdf8, #8b5cf6);
  color: white;
  box-shadow: 0 10px 40px rgba(56, 189, 248, 0.25);
}

.btn-secondary {
  border: 1px solid rgba(255, 255, 255, 0.16);
  background: rgba(255, 255, 255, 0.05);
}

.scroll-indicator {
  display: inline-flex;
  margin-top: 2rem;
  width: 1.8rem;
  height: 2.9rem;
  border: 1px solid rgba(125, 211, 252, 0.45);
  border-radius: 999px;
  position: relative;
}

.scroll-indicator span {
  position: absolute;
  left: 50%;
  top: 0.4rem;
  width: 0.35rem;
  height: 0.7rem;
  transform: translateX(-50%);
  border-radius: 999px;
  background: linear-gradient(180deg, #38bdf8, #8b5cf6);
  animation: bounce 1.6s infinite;
}

.glass-panel {
  border: 1px solid rgba(255, 255, 255, 0.11);
  background: rgba(17, 24, 39, 0.7);
  box-shadow: 0 18px 45px rgba(2, 6, 23, 0.32);
  backdrop-filter: blur(24px);
}

.hero-visual {
  position: relative;
  min-height: 22rem;
  border-radius: 2rem;
  overflow: hidden;
  padding: 1rem;
  display: flex;
  align-items: flex-end;
  justify-content: center;
}

.profile-image {
  position: relative;
  z-index: 1;
  width: min(100%, 22rem);
  height: auto;
  border-radius: 1.5rem;
  object-fit: cover;
  box-shadow: 0 20px 50px rgba(2, 6, 23, 0.35);
  border: 1px solid rgba(255, 255, 255, 0.14);
}

.orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(10px);
  animation: drift 7s ease-in-out infinite;
}

.orb-cyan {
  width: 9rem;
  height: 9rem;
  top: 2rem;
  left: 2rem;
  background: rgba(56, 189, 248, 0.3);
}

.orb-purple {
  width: 11rem;
  height: 11rem;
  right: 2rem;
  bottom: 2rem;
  background: rgba(139, 92, 246, 0.35);
  animation-delay: 1.2s;
}

.grid-panel {
  position: absolute;
  inset: 0;
  background-image: linear-gradient(rgba(255, 255, 255, 0.06) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.06) 1px, transparent 1px);
  background-size: 28px 28px;
  mask-image: linear-gradient(180deg, rgba(0, 0, 0, 0.8), transparent 90%);
}

.hero-badge {
  position: relative;
  z-index: 1;
  padding: 1rem 1.2rem;
  border-radius: 1rem;
  background: rgba(2, 6, 23, 0.55);
  border: 1px solid rgba(255, 255, 255, 0.12);
}

.hero-badge p {
  margin: 0 0 0.35rem;
  color: #7dd3fc;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.24em;
}

.hero-badge strong {
  font-size: 1rem;
}

.about-card,
.project-card,
.contact-card,
.faq-item,
.hobby-card {
  border-radius: 1.5rem;
  padding: 1.4rem;
}

.about-card {
  display: grid;
  grid-template-columns: 1fr;
}

.about-copy p {
  color: #cbd5e1;
  line-height: 1.8;
}

.info-list {
  display: grid;
  gap: 1rem;
  margin-top: 1rem;
}

.info-item {
  display: flex;
  align-items: flex-start;
  gap: 0.8rem;
}

.info-icon {
  display: inline-grid;
  place-items: center;
  width: 2.1rem;
  height: 2.1rem;
  flex-shrink: 0;
  border-radius: 50%;
  background: rgba(56, 189, 248, 0.14);
  color: #7dd3fc;
}

.project-card {
  display: flex;
  gap: 1rem;
  align-items: flex-start;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.project-card:hover,
.hobby-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 20px 40px rgba(56, 189, 248, 0.14);
}

.project-icon {
  font-size: 2rem;
  color: #7dd3fc;
}

.project-body h3,
.hobby-card h3,
.contact-details h3 {
  margin: 0 0 0.5rem;
  font-size: 1.2rem;
}

.project-body p,
.hobby-card p,
.contact-details p,
.faq-answer p {
  margin: 0;
  color: #cbd5e1;
  line-height: 1.7;
}

.tech-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  margin-top: 1rem;
}

.tech-stack span {
  padding: 0.45rem 0.7rem;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.06);
  color: #f8fafc;
  font-size: 0.92rem;
}

.hobby-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
}

.hobby-card {
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.hobby-icon {
  font-size: 2rem;
  margin-bottom: 0.7rem;
}

.faq-list {
  display: grid;
  gap: 0.8rem;
}

.faq-question {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: transparent;
  color: #f8fafc;
  border: none;
  padding: 0;
  font-size: 1rem;
  font-weight: 600;
  text-align: left;
  cursor: pointer;
}

.faq-toggle {
  color: #7dd3fc;
  font-size: 1.2rem;
}

.faq-answer {
  padding-top: 0.8rem;
}

.contact-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}

.contact-details a {
  color: #7dd3fc;
}

.footer {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 1.2rem 1rem 2rem;
  max-width: 1200px;
  margin: 0 auto;
  color: #94a3b8;
  font-size: 0.95rem;
}

.social-links {
  display: flex;
  gap: 0.7rem;
}

.social-links a {
  display: grid;
  place-items: center;
  width: 2rem;
  height: 2rem;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.06);
}

.back-to-top {
  position: fixed;
  right: 1.2rem;
  bottom: 1.2rem;
  z-index: 40;
  border: none;
  width: 3rem;
  height: 3rem;
  border-radius: 50%;
  background: linear-gradient(135deg, #38bdf8, #8b5cf6);
  color: white;
  box-shadow: 0 10px 30px rgba(56, 189, 248, 0.28);
  cursor: pointer;
}

.reveal {
  opacity: 0;
  transform: translateY(28px);
  transition: opacity 0.7s ease, transform 0.7s ease;
}

.reveal.is-visible {
  opacity: 1;
  transform: translateY(0);
}

@keyframes drift {
  0%,
  100% {
    transform: translate3d(0, 0, 0);
  }
  50% {
    transform: translate3d(18px, -20px, 0);
  }
}

@keyframes bounce {
  0%,
  100% {
    transform: translateX(-50%) translateY(0);
  }
  50% {
    transform: translateX(-50%) translateY(8px);
  }
}

@media (max-width: 900px) {
  .hero {
    grid-template-columns: 1fr;
  }

  .hobby-grid {
    grid-template-columns: 1fr;
  }

  .contact-card {
    flex-direction: column;
    align-items: flex-start;
  }
}

@media (max-width: 760px) {
  .topbar {
    padding: 0.8rem 0.8rem 0;
  }

  .navbar {
    border-radius: 1.2rem;
    padding: 0.8rem 1rem;
  }

  .menu-toggle {
    display: flex;
  }

  .nav-links {
    position: absolute;
    top: calc(100% + 0.7rem);
    right: 0;
    left: 0;
    display: none;
    flex-direction: column;
    padding: 0.8rem;
    border-radius: 1rem;
    background: rgba(15, 23, 42, 0.95);
    border: 1px solid rgba(255, 255, 255, 0.1);
  }

  .nav-links.is-open {
    display: flex;
  }

  .section {
    padding: 3.5rem 0;
  }

  .footer {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>
