<script lang="ts">
  import * as Card from '$lib/components/ui/card'
  import SectionHeader from '$lib/components/SectionHeader.svelte'
  import Lock from '@lucide/svelte/icons/lock'
  import Laptop from '@lucide/svelte/icons/laptop'
  import FileText from '@lucide/svelte/icons/file-text'
  import Check from '@lucide/svelte/icons/check'

  const lost = [
    { icon: Lock, label: 'Accès' },
    { icon: Laptop, label: 'Poste' },
    { icon: FileText, label: 'Docs' },
  ]

  const stats = [
    { value: '450 - 1 800 €', text: 'de jours non facturés par arrivée, au TJM de 450 à 600 €' },
    { value: '6 - 8 h', text: 'de RH, d’IT et de manager mobilisées par arrivée' },
  ]
</script>

<section class="page flex flex-col gap-12 pt-16 md:pt-32">
  <div class="max-w-180">
    <SectionHeader title="1 à 3 jours non facturés à chaque arrivée" lede="Un consultant qui attend ses accès ou installe son poste ne facture pas. La perte se lit directement dans les CRA." />
  </div>

  <Card.Root class="gap-4 p-5 md:p-8">
    <div class="grid grid-cols-5 items-center gap-2 md:grid-cols-[148px_repeat(5,minmax(0,1fr))_148px]">
      <span class="hidden md:block"></span>
      {#each ['lun.', 'mar.', 'mer.', 'jeu.', 'ven.'] as d}
        <span class="text-center font-mono text-pill text-muted-foreground">{d}</span>
      {/each}
      <span class="hidden md:block"></span>

      <span class="col-span-5 pt-4 text-h4 text-foreground md:col-span-1 md:pt-0">Sans Kickr</span>
      {#each lost as cell}
        <div class="flex h-24 flex-col items-center justify-center gap-2 rounded-lg border text-sm text-muted-foreground">
          <cell.icon class="size-6 text-heading" strokeWidth={1.75} />{cell.label}
        </div>
      {/each}
      <div class="col-span-2 flex h-24 flex-col items-center justify-center gap-2 rounded-lg bg-primary text-sm text-primary-foreground">
        <Check class="size-6" strokeWidth={1.75} />Facturé
      </div>
      <div class="col-span-5 flex flex-col items-end md:col-span-1">
        <span class="text-h2 text-heading">2 j</span>
        <span class="text-sm text-muted-foreground">facturés sur 5</span>
      </div>

      <span class="col-span-5 pt-4 text-h4 text-heading md:col-span-1 md:pt-0">Avec Kickr</span>
      <div class="col-span-5 flex h-24 flex-col items-center justify-center gap-2 rounded-lg bg-primary text-sm text-primary-foreground">
        <Check class="size-6" strokeWidth={1.75} />Facturé
      </div>
      <div class="col-span-5 flex flex-col items-end md:col-span-1">
        <span class="text-h2 text-primary">5 j</span>
        <span class="text-sm text-muted-foreground">facturés sur 5</span>
      </div>
    </div>
    <p class="pt-2 text-sm text-muted-foreground">
      Cas haut de l’estimation : 3 jours perdus à attendre les accès, installer le poste et chercher les docs.
    </p>
  </Card.Root>

  <div class="grid gap-6 md:grid-cols-[2fr_1fr_1fr]">
    <div class="flex flex-col gap-2 border-t pt-6">
      <span class="text-h1-m whitespace-nowrap text-primary md:text-h1">12 k - 56 k €</span>
      <p class="text-muted-foreground">par an pour une ESN de 150 salariés, en jours non facturés et en temps d’équipe</p>
    </div>
    {#each stats as s}
      <div class="flex flex-col gap-2 border-t pt-6">
        <span class="text-h3 whitespace-nowrap text-heading">{s.value}</span>
        <p class="text-muted-foreground">{s.text}</p>
      </div>
    {/each}
  </div>
  <p class="-mt-4 text-sm text-muted-foreground">
    Estimations Kickr, à confirmer par les premières mesures. Jours perdus par arrivée : hypothèse. TJM : Silkhom 2025 et
    Le Monde Informatique. Temps par arrivée : Kolonell (éditeur). Taux d’arrivées : 14 à 19 % par an.
  </p>
</section>
