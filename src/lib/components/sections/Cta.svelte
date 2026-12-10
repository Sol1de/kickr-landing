<script lang="ts">
  import { Button } from '$lib/components/ui/button'
  import { Input } from '$lib/components/ui/input'
  import { toast } from 'svelte-sonner'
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
        toast.success('Merci, vous serez prévenu à l’ouverture.')
        e.currentTarget.reset()
      }}
    >
      <label for="cta-email" class="sr-only">Adresse e-mail professionnelle</label>
      <Input id="cta-email" type="email" required autocomplete="email" placeholder="email@example.com" class="text-foreground focus-visible:ring-background/40 sm:w-66" />
      <Button type="submit" size="lg" class="bg-background text-heading hover:bg-card focus-visible:ring-background/40">Rejoindre la liste d’attente</Button>
    </form>
  </div>
</section>
