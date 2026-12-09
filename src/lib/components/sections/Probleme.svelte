<script lang="ts">
  import SectionHeader from '$lib/components/SectionHeader.svelte'
  import Lock from '@lucide/svelte/icons/lock'
  import Laptop from '@lucide/svelte/icons/laptop'
  import FileText from '@lucide/svelte/icons/file-text'
  import Users from '@lucide/svelte/icons/users'

  const problems = [
    { icon: Lock, title: 'Accès en attente', text: 'Comptes, outils, VPN, dépôts : le consultant attend ses accès, et ne facture pas.' },
    { icon: Laptop, title: 'Poste à installer', text: 'Quels outils, quelles versions, quelle configuration : il cherche seul.' },
    { icon: FileText, title: 'Docs éparpillées', text: 'Pas à jour, ou seulement dans la tête des collègues.' },
    { icon: Users, title: 'Équipe sollicitée', text: 'Les mêmes questions reviennent à chaque arrivée.' },
  ]
</script>

<section id="probleme" class="page flex flex-col gap-12 pt-16 md:pt-32 lg:flex-row lg:gap-16">
  <div class="lg:w-114 lg:shrink-0">
    <SectionHeader title="Une arrivée en ESN, aujourd’hui" lede="À chaque recrutement, et à chaque nouvelle mission, les mêmes blocages repoussent le premier jour facturable." />
  </div>
  <ul class="flex-1">
    {#each problems as p}
      <li class="flex gap-6 border-t py-6 last:border-b">
        <p.icon class="size-6 shrink-0 text-heading" strokeWidth={1.75} />
        <div class="flex flex-col gap-2">
          <h3 class="text-h4 text-heading">{p.title}</h3>
          <p class="text-muted-foreground">{p.text}</p>
        </div>
      </li>
    {/each}
  </ul>
</section>
