<script lang="ts">
  import SectionHeader from '$lib/components/SectionHeader.svelte'
  import ArrivalWeek from '$lib/components/visuals/ArrivalWeek.svelte'
</script>

<section class="page flex flex-col gap-12 pt-16 md:gap-16 md:pt-32">
  <div class="max-w-180">
    <SectionHeader title="1 à 3 jours non facturés à chaque arrivée" />
  </div>

  <ArrivalWeek />

  <div class="flex flex-col gap-2 border-t pt-6">
    <span class="text-h2 whitespace-nowrap text-primary md:text-h1">585 - 1 980 €</span>
    <p class="text-body-l text-muted-foreground">par salarié et par an</p>
  </div>
</section>
