<script lang="ts">
  import Nav from '$lib/components/sections/Nav.svelte'
  import Hero from '$lib/components/sections/Hero.svelte'
  import Problem from '$lib/components/sections/Problem.svelte'
  import Cost from '$lib/components/sections/Cost.svelte'
  import HowItWorks from '$lib/components/sections/HowItWorks.svelte'
  import WhyKickr from '$lib/components/sections/WhyKickr.svelte'
  import Pricing from '$lib/components/sections/Pricing.svelte'
  import Faq from '$lib/components/sections/Faq.svelte'
  import Cta from '$lib/components/sections/Cta.svelte'
  import Footer from '$lib/components/sections/Footer.svelte'
  import { Toaster } from 'svelte-sonner'
</script>

<Nav />
<main id="top">
  <Hero />
  <Problem />
  <Cost />
  <HowItWorks />
  <WhyKickr />
  <Pricing />
  <Faq />
  <Cta />
</main>
<Footer />
<Toaster
  theme="dark"
  position="top-right"
  duration={5000}
  style="--normal-bg: var(--color-card); --normal-text: var(--color-foreground); --normal-border: var(--color-border); --border-radius: var(--radius);"
  toastOptions={{ class: 'font-sans text-body', classes: { icon: 'text-primary' } }}
/>
