<script lang="ts">
  import { onMount } from 'svelte'
  import { Button } from '$lib/components/ui/button'
  import Brand from '$lib/components/Brand.svelte'

  const nav = [
    ['#probleme', 'Le problème'],
    ['#fonctionnement', 'Comment ça marche'],
    ['#offre', 'Offre'],
    ['#faq', 'FAQ'],
  ]

  let hidden = $state(false)

  onMount(() => {
    let lastY = window.scrollY

    const onScroll = () => {
      const y = window.scrollY

      if (y < 80) {
        hidden = false
      } else if (y > lastY + 4) {
        hidden = true
      } else if (y < lastY - 4) {
        hidden = false
      }

      lastY = y
    }

    window.addEventListener('scroll', onScroll, { passive: true })
    return () => window.removeEventListener('scroll', onScroll)
  })
</script>

<header
  class="sticky top-0 z-50 border-b bg-background py-4 transition-transform duration-300 ease-out"
  class:-translate-y-full={hidden}
>
  <nav class="page flex items-center gap-8">
    <Brand />
    <div class="ml-auto hidden items-center gap-8 text-sm text-muted-foreground md:flex">
      {#each nav as [href, label]}
        <a {href} class="transition-colors hover:text-foreground">{label}</a>
      {/each}
    </div>
    <Button href="#inscription" size="lg" class="ml-auto md:ml-0">Liste d’attente</Button>
  </nav>
</header>
