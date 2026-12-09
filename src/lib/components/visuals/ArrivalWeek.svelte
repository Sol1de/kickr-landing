<script lang="ts">
  import * as Card from '$lib/components/ui/card'
  import Lock from '@lucide/svelte/icons/lock'
  import Laptop from '@lucide/svelte/icons/laptop'
  import FileText from '@lucide/svelte/icons/file-text'
  import Check from '@lucide/svelte/icons/check'

  const lost = [
    { icon: Lock, label: 'Accès' },
    { icon: Laptop, label: 'Poste' },
    { icon: FileText, label: 'Docs' },
  ]
</script>

<Card.Root class="gap-6 p-8 md:gap-4">
  {#each [{ label: 'Sans Kickr', billed: 2 }, { label: 'Avec Kickr', billed: 5 }] as row}
    <div class="flex flex-col gap-3 md:hidden">
      <div class="flex items-baseline justify-between gap-4 whitespace-nowrap">
        <span class="text-h4 text-heading">{row.label}</span>
        <span class="flex items-baseline gap-1">
          <span class={['text-h3', row.billed === 5 ? 'text-primary' : 'text-heading']}>{row.billed} j</span>
          <span class="text-sm text-muted-foreground">facturés sur 5</span>
        </span>
      </div>
      <div class="flex gap-1">
        {#if row.billed < 5}<span class="h-3 rounded-full bg-border" style:flex={5 - row.billed}></span>{/if}
        <span class="h-3 rounded-full bg-primary" style:flex={row.billed}></span>
      </div>
    </div>
  {/each}
  <div class="hidden grid-cols-[148px_repeat(5,minmax(0,1fr))_148px] items-center gap-2 md:grid">
    <span></span>
    {#each ['lun.', 'mar.', 'mer.', 'jeu.', 'ven.'] as d}
      <span class="text-center font-mono text-pill text-muted-foreground">{d}</span>
    {/each}
    <span></span>

    <span class="text-h4 text-foreground">Sans Kickr</span>
    {#each lost as cell}
      <div class="flex h-24 flex-col items-center justify-center gap-2 rounded-lg border text-sm text-muted-foreground">
        <cell.icon class="size-6 text-heading" strokeWidth={1.75} />{cell.label}
      </div>
    {/each}
    <div class="col-span-2 flex h-24 flex-col items-center justify-center gap-2 rounded-lg bg-primary text-sm text-primary-foreground">
      <Check class="size-6" strokeWidth={1.75} />Facturé
    </div>
    <div class="flex flex-col items-end">
      <span class="text-h2 text-heading">2 j</span>
      <span class="text-sm text-muted-foreground">facturés sur 5</span>
    </div>

    <span class="text-h4 text-heading">Avec Kickr</span>
    <div class="col-span-5 flex h-24 flex-col items-center justify-center gap-2 rounded-lg bg-primary text-sm text-primary-foreground">
      <Check class="size-6" strokeWidth={1.75} />Facturé
    </div>
    <div class="flex flex-col items-end">
      <span class="text-h2 text-primary">5 j</span>
      <span class="text-sm text-muted-foreground">facturés sur 5</span>
    </div>
  </div>
  <p class="pt-2 text-sm text-muted-foreground">
    Cas haut de l’estimation : 3 jours perdus à attendre les accès, installer le poste et chercher les docs.
  </p>
</Card.Root>
