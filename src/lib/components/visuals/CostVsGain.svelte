<script lang="ts">
  import * as Card from '$lib/components/ui/card'
</script>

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
