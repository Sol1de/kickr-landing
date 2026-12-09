<script lang="ts">
  import SectionHeader from '$lib/components/SectionHeader.svelte'
  import ArrivalWeek from '$lib/components/visuals/ArrivalWeek.svelte'

  const stats = [
    { value: '450 - 1 800 €', text: 'de jours non facturés par arrivée, au TJM de 450 à 600 €' },
    { value: '6 - 8 h', text: 'de RH, d’IT et de manager mobilisées par arrivée' },
  ]
</script>

<section class="page flex flex-col gap-8 pt-16 md:gap-12 md:pt-32">
  <div class="max-w-180">
    <SectionHeader title="1 à 3 jours non facturés à chaque arrivée" lede="Un consultant qui attend ses accès ou installe son poste ne facture pas. La perte se lit directement dans les CRA." />
  </div>

  <ArrivalWeek />

  <div class="grid gap-6 md:grid-cols-[2fr_1fr_1fr]">
    <div class="flex flex-col gap-2 border-t pt-6">
      <span class="text-h2 whitespace-nowrap text-primary md:text-h1">585 - 1 980 €</span>
      <p class="text-muted-foreground">par an et par salarié, en jours non facturés et en temps d’équipe</p>
    </div>
    {#each stats as s}
      <div class="flex flex-col gap-2 border-t pt-6">
        <span class="text-h3 whitespace-nowrap text-heading">{s.value}</span>
        <p class="text-muted-foreground">{s.text}</p>
      </div>
    {/each}
  </div>
  <p class="text-sm md:-mt-4 text-muted-foreground">
    Estimations Kickr, à confirmer par les premières mesures. Jours perdus par arrivée : hypothèse. TJM : Silkhom 2025 et
    Le Monde Informatique. Temps par arrivée : Kolonell (éditeur).
  </p>
</section>
