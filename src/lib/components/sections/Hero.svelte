<script lang="ts">
  import { Button } from '$lib/components/ui/button'
  import { Input } from '$lib/components/ui/input'
  import ArrivalsPreview from '$lib/components/visuals/ArrivalsPreview.svelte'

  let joined = $state(false)
</script>

<section class="overflow-hidden px-4 pt-8 md:px-5 md:pt-24 lg:pr-0 lg:pl-[max(20px,calc(50%-600px))]">
  <div class="flex flex-col gap-8 lg:flex-row lg:items-center lg:gap-12">
    <div class="flex shrink-0 flex-col gap-6 lg:w-130">
      <h1 class="text-h2 text-heading md:text-h1">Vos consultants facturent dès le premier jour</h1>
      <p class="text-body-l text-muted-foreground">
        Kickr prépare les accès, le poste, les docs et l’équipe avant l’arrivée. Le responsable delivery suit chaque
        arrivée depuis <strong class="font-normal text-heading">un seul outil</strong>.
      </p>
      <form
        id="inscription"
        class="flex flex-col gap-2 pt-4 sm:flex-row"
        onsubmit={(e) => {
          e.preventDefault()
          joined = true
        }}
      >
        {#if joined}
          <p class="text-body-l text-heading" role="status">Merci, vous serez prévenu à l’ouverture.</p>
        {:else}
          <label for="email" class="sr-only">Adresse e-mail professionnelle</label>
          <Input id="email" type="email" required autocomplete="email" placeholder="email@example.com" class="sm:w-66" />
          <Button type="submit" size="lg">Rejoindre la liste d’attente</Button>
        {/if}
      </form>
    </div>

    <ArrivalsPreview />
  </div>
</section>
