<script lang="ts">
  import Nav from '$lib/components/sections/Nav.svelte'
  import Hero from '$lib/components/sections/Hero.svelte'
  import Probleme from '$lib/components/sections/Probleme.svelte'
  import Cout from '$lib/components/sections/Cout.svelte'
  import Fonctionnement from '$lib/components/sections/Fonctionnement.svelte'
  import Pourquoi from '$lib/components/sections/Pourquoi.svelte'
  import Offre from '$lib/components/sections/Offre.svelte'
  import Faq from '$lib/components/sections/Faq.svelte'
  import Footer from '$lib/components/sections/Footer.svelte'
</script>

<Nav />
<main id="top">
  <Hero />
  <Probleme />
  <Cout />
  <Fonctionnement />
  <Pourquoi />
  <Offre />
  <Faq />
</main>
<Footer />
