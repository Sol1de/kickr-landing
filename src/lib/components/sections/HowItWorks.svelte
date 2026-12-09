<script lang="ts">
  import SectionHeader from '$lib/components/SectionHeader.svelte'

  const steps = [
    { when: 'Avant l’arrivée', title: 'Le manager configure', text: 'Poste, accès et parcours, par rôle.' },
    { when: 'Avant l’arrivée', title: 'Kickr prépare les accès', text: 'Comptes créés ou confiés à Kickr.' },
    { when: 'J1', title: 'Le consultant est guidé', text: 'Installation, accès et docs, pas à pas.' },
    { when: 'Ensuite', title: 'Le manager suit', text: 'Chaque arrivée, sur un seul écran.' },
  ]
</script>

<section id="fonctionnement" class="page flex flex-col gap-8 pt-16 md:gap-16 md:pt-32">
  <div class="max-w-180">
    <SectionHeader title="Préparé avant l’arrivée, guidé dès le premier jour" />
  </div>
  <ol class="relative grid gap-8 md:grid-cols-4">
    <span class="absolute inset-x-0 top-1.5 hidden h-px bg-border md:block"></span>
    {#each steps as s, i}
      {@const j1 = s.when === 'J1'}
      <li class="relative flex gap-4 md:flex-col md:gap-3">
        {#if i < steps.length - 1}<span class="absolute top-2 -bottom-10 left-[5.5px] w-px bg-border md:hidden"></span>{/if}
        <span class={['relative mt-0.5 size-3 shrink-0 rounded-full md:mt-0', j1 ? 'bg-primary' : 'bg-muted-foreground']}></span>
        <div class="flex flex-col gap-2 md:gap-3">
          <span class={['font-mono text-pill', j1 ? 'text-primary' : 'text-muted-foreground']}>{s.when}</span>
          <h3 class="text-h4 text-heading">{s.title}</h3>
          <p class="text-muted-foreground">{s.text}</p>
        </div>
      </li>
    {/each}
  </ol>
</section>
