<script lang="ts">
  import { Button } from '$lib/components/ui/button'
</script>

<main class="mx-auto flex min-h-svh max-w-[1200px] flex-col items-start justify-center gap-6 px-5 md:px-20">
  <h1 class="text-5xl font-semibold tracking-[-0.035em] text-heading md:text-[88px] md:leading-[92px]">
    Kickr<span class="text-primary">.</span>
  </h1>
  <p class="text-xl text-muted-foreground">Vos consultants facturent dès le premier jour.</p>
  <div class="flex gap-3">
    <Button>Rejoindre la liste d'attente</Button>
    <Button variant="outline">Voir comment ça marche</Button>
  </div>
</main>
