<script lang="ts">
  let { title, lede }: { title: string; lede?: string } = $props()
</script>

<div class="flex flex-col gap-3">
  <h2 class="text-h3 text-heading md:text-h2">{title}</h2>
  {#if lede}<p class="pt-3 text-body-l text-muted-foreground">{lede}</p>{/if}
</div>
