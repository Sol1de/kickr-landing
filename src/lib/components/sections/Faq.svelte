<script lang="ts">
  import * as Accordion from '$lib/components/ui/accordion'
  import SectionHeader from '$lib/components/SectionHeader.svelte'

  const faq = [
    ['Quand Kickr sera-t-il disponible ?', 'Kickr est en préparation. Les inscrits à la liste d’attente sont prévenus en premier, et les premières ESN inscrites se verront proposer un pilote gratuit de 3 mois.'],
    ['Combien coûte Kickr ?', '5 € par salarié et par mois, agent IA inclus, avec un engagement annuel. À partir de 50 salariés, soit 3 000 € par an.'],
    ['Faut-il installer quelque chose sur le poste ?', 'Oui : Kickr est préinstallé sur le poste. Il guide le consultant pas à pas dans l’installation de ses outils, ses accès et ses docs.'],
    ['Comment sont gérés les accès créés par le client ?', 'Le manager les reçoit, puis les confie à Kickr, qui les transmet au consultant. Vous savez ce qui a été donné, et à qui.'],
    ['Les changements de mission sont-ils inclus ?', 'Oui. L’abonnement est par salarié, pas par arrivée : un consultant qui change de client refait un parcours sans surcoût.'],
  ]
</script>

<section id="faq" class="page flex flex-col gap-12 py-16 md:py-32 lg:flex-row lg:gap-16">
  <div class="lg:w-114 lg:shrink-0">
    <SectionHeader title="Questions fréquentes" />
  </div>
  <Accordion.Root type="single" value="0" class="flex-1">
    {#each faq as [q, a], i}
      <Accordion.Item value={String(i)}>
        <Accordion.Trigger>{q}</Accordion.Trigger>
        <Accordion.Content>{a}</Accordion.Content>
      </Accordion.Item>
    {/each}
  </Accordion.Root>
</section>
