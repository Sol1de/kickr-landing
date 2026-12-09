<script lang="ts">
  import CostVsGain from '$lib/components/visuals/CostVsGain.svelte'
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
  <CostVsGain />
</section>
