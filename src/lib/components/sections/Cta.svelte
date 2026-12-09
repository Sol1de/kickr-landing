<script lang="ts">
  import { Button } from '$lib/components/ui/button'
  import { Input } from '$lib/components/ui/input'

  let joined = $state(false)
</script>

<section class="bg-primary py-16 text-primary-foreground md:py-32">
  <div class="page flex flex-col gap-8 lg:flex-row lg:items-center lg:justify-between">
    <div class="flex flex-col gap-3 md:gap-4 lg:w-130">
      <h2 class="text-h3 md:text-h2">Le prochain consultant facture dès J1</h2>
      <p class="md:text-body-l">Inscrivez-vous pour être prévenu à l’ouverture. Un e-mail, pas de démo imposée.</p>
    </div>
    <form
      class="flex flex-col gap-2 sm:flex-row"
      onsubmit={(e) => {
        e.preventDefault()
        joined = true
      }}
    >
      {#if joined}
        <p class="text-body-l" role="status">Merci, vous serez prévenu à l’ouverture.</p>
      {:else}
        <label for="cta-email" class="sr-only">Adresse e-mail professionnelle</label>
        <Input id="cta-email" type="email" required autocomplete="email" placeholder="email@example.com" class="text-foreground focus-visible:ring-background/40 sm:w-66" />
        <!-- Dark button on the accent: the default lime ring would vanish here. -->
        <Button type="submit" size="lg" class="bg-background text-heading hover:bg-card focus-visible:ring-background/40">Rejoindre la liste d’attente</Button>
      {/if}
    </form>
  </div>
</section>
