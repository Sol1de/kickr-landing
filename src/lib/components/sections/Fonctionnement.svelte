<script lang="ts">
  import SectionHeader from '$lib/components/SectionHeader.svelte'

  const steps = [
    { when: 'Avant l’arrivée', title: 'Le manager configure', text: 'Poste, rôle, outils, accès et parcours de formation, prédéfini ou personnalisé.' },
    { when: 'Avant l’arrivée', title: 'Kickr prépare les accès', text: 'Comptes créés automatiquement quand l’outil est supporté. Sinon, le manager les confie à Kickr, qui les transmet.' },
    { when: 'J1', title: 'Le consultant est guidé', text: 'Sur son poste, Kickr l’accompagne pas à pas : installation, accès, docs et formation.' },
    { when: 'Ensuite', title: 'Le manager suit', text: 'L’avancement de chaque arrivée, et qui a reçu quel accès, depuis un seul tableau de bord.' },
  ]
</script>

<section id="fonctionnement" class="page flex flex-col gap-16 pt-16 md:pt-32">
  <div class="max-w-180">
    <SectionHeader title="Préparé avant l’arrivée, guidé dès le premier jour" lede="Une application préinstallée sur le poste du consultant, pilotée depuis un espace manager." />
  </div>
  <ol class="relative grid gap-8 md:grid-cols-4">
    <span class="absolute inset-x-0 top-1.5 hidden h-px bg-border md:block"></span>
    {#each steps as s}
      {@const j1 = s.when === 'J1'}
      <li class="relative flex flex-col gap-3">
        <span class={['size-3 rounded-full', j1 ? 'bg-primary' : 'bg-muted-foreground']}></span>
        <span class={['font-mono text-pill', j1 ? 'text-primary' : 'text-muted-foreground']}>{s.when}</span>
        <h3 class="text-h4 text-heading">{s.title}</h3>
        <p class="text-muted-foreground">{s.text}</p>
      </li>
    {/each}
  </ol>
</section>
