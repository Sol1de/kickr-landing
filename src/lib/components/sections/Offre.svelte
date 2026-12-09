<script lang="ts">
  import * as Card from '$lib/components/ui/card'
  import Check from '@lucide/svelte/icons/check'

  const included = ['Agent IA inclus, sans supplément à l’usage', 'Engagement annuel, budget prévisible', 'À partir de 50 salariés']
</script>

<section id="offre" class="page flex flex-col gap-8 pt-16 md:pt-32 lg:flex-row lg:items-center lg:gap-16">
  <div class="flex flex-col gap-6 lg:w-114 lg:shrink-0">
    <h2 class="text-h3 text-heading md:text-h2">Un prix par salarié</h2>
    <p class="flex items-baseline gap-3 whitespace-nowrap">
      <span class="text-stat text-primary">5 €</span>
      <span class="text-body-l text-muted-foreground">/ salarié / mois</span>
    </p>
    <ul class="flex flex-col gap-3">
      {#each included as item}
        <li class="flex items-center gap-3 text-foreground">
          <Check class="size-4 shrink-0 text-primary" strokeWidth={1.75} />{item}
        </li>
      {/each}
    </ul>
  </div>
  <Card.Root class="flex-1 gap-6 p-8">
    <span class="font-mono text-pill text-muted-foreground">Par salarié et par an</span>
    <!-- Mobile : libellé et valeur sur une ligne, barre dessous (row-start-2). Desktop : tout en ligne. -->
    <div class="grid grid-cols-[1fr_auto] items-center gap-x-4 gap-y-2 md:flex">
      <span class="text-muted-foreground md:w-16 md:shrink-0">Coût</span>
      <span class="col-span-2 row-start-2 h-8 w-[16%] rounded-md bg-muted-foreground md:h-10 md:w-15"></span>
      <span class="text-h4 text-heading">60 €</span>
    </div>
    <div class="grid grid-cols-[1fr_auto] items-center gap-x-4 gap-y-2 md:flex">
      <span class="text-muted-foreground md:w-16 md:shrink-0">Gain</span>
      <span class="col-span-2 row-start-2 flex h-8 min-w-0 shrink overflow-hidden rounded-md md:h-10 md:w-95">
        <span class="w-[22%] bg-primary"></span>
        <span class="flex-1 bg-primary/25"></span>
      </span>
      <span class="text-h4 whitespace-nowrap text-primary">82 – 376 €</span>
    </div>
    <p class="text-sm text-muted-foreground">
      Gain estimé : 585 à 1 980 € par arrivée, pour 14 à 19 % d’arrivées par an. Soit 1,4 à 6 fois le prix. Partie
      pleine : hypothèse basse.
    </p>
  </Card.Root>
</section>
