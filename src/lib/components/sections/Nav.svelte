<script lang="ts">
  import { Button } from '$lib/components/ui/button'
  import Brand from '$lib/components/Brand.svelte'

  const nav = [
    ['#probleme', 'Le problème'],
    ['#fonctionnement', 'Comment ça marche'],
    ['#offre', 'Offre'],
    ['#faq', 'FAQ'],
  ]
</script>

<header class="border-b py-4">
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
