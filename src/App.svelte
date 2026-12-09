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
