<script lang="ts">
  import * as Card from '$lib/components/ui/card'
  import Check from '@lucide/svelte/icons/check'

  const included = ['Agent IA inclus, sans supplément à l’usage', 'Engagement annuel, budget prévisible', 'À partir de 50 salariés']
</script>

<section id="offre" class="page flex flex-col gap-12 pt-16 md:pt-32 lg:flex-row lg:items-center lg:gap-16">
  <div class="flex flex-col gap-6 lg:w-114 lg:shrink-0">
    <h2 class="text-h3 text-heading md:text-h2">Un prix par salarié</h2>
    <p class="flex items-baseline gap-3 whitespace-nowrap">
      <span class="text-stat-m text-primary md:text-stat">5 €</span>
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
  <Card.Root class="flex-1 gap-6 p-5 md:p-8">
    <span class="font-mono text-pill text-muted-foreground">Par salarié et par an</span>
    <div class="flex items-center gap-4">
      <span class="w-16 shrink-0 text-muted-foreground">Coût</span>
      <span class="h-10 w-15 rounded-md bg-muted-foreground"></span>
      <span class="text-h4 text-heading">60 €</span>
    </div>
    <div class="flex items-center gap-4">
      <span class="w-16 shrink-0 text-muted-foreground">Gain</span>
      <span class="flex h-10 w-95 min-w-0 shrink overflow-hidden rounded-md">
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
