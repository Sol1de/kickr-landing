<script lang="ts">
  import SectionHeader from '$lib/components/SectionHeader.svelte'
  import Laptop from '@lucide/svelte/icons/laptop'
  import KeyRound from '@lucide/svelte/icons/key-round'
  import RefreshCw from '@lucide/svelte/icons/refresh-cw'

  const reasons = [
    { icon: Laptop, title: 'Le guide est sur le poste', text: 'Kickr est installé sur l’ordinateur du consultant et l’accompagne au moment où il configure ses outils. Pas un lien perdu dans un e-mail.' },
    { icon: KeyRound, title: 'Les accès du client passent aussi par Kickr', text: 'En ESN, beaucoup d’accès sont créés par le client. Le manager les confie à Kickr, qui les transmet, avec l’historique de qui a reçu quoi.' },
    { icon: RefreshCw, title: 'Chaque mission compte comme une arrivée', text: 'Un consultant qui change de client refait un parcours : le manager le relance en quelques minutes.' },
  ]
</script>

<section class="page flex flex-col gap-12 pt-16 md:pt-32 lg:flex-row lg:gap-16">
  <div class="lg:w-114 lg:shrink-0">
    <SectionHeader title="Un seul outil à la place de trois" lede="Aujourd’hui, une ESN assemble un ERP de gestion, un outil de parcours et un connecteur de comptes." />
  </div>
  <ul class="flex-1">
    {#each reasons as r}
      <li class="flex gap-6 border-t py-6 last:border-b">
        <r.icon class="size-6 shrink-0 text-heading" strokeWidth={1.75} />
        <div class="flex flex-col gap-2">
          <h3 class="text-h4 text-heading">{r.title}</h3>
          <p class="text-muted-foreground">{r.text}</p>
        </div>
      </li>
    {/each}
  </ul>
</section>
