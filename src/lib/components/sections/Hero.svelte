<script lang="ts">
  import { Button } from '$lib/components/ui/button'
  import { Input } from '$lib/components/ui/input'
  import Lock from '@lucide/svelte/icons/lock'
  import Laptop from '@lucide/svelte/icons/laptop'
  import FileText from '@lucide/svelte/icons/file-text'
  import Users from '@lucide/svelte/icons/users'
  import Check from '@lucide/svelte/icons/check'

  const days = [
    ['J-4', 'mar. 5', 'Accès'],
    ['J-3', 'mer. 6', 'Poste'],
    ['J-2', 'jeu. 7', 'Docs'],
    ['J-1', 'ven. 8', 'Équipe'],
    ['J1', 'lun. 11', 'Facturable'],
    ['J2', 'mar. 12', 'Facturable'],
    ['J3', 'mer. 13', 'Facturable'],
    ['J4', 'jeu. 14', 'Facturable'],
  ]
  const checklist = [
    { icon: Lock, title: 'Accès', detail: 'GitLab, Jira, Slack créés · VPN client transmis', when: 'J-4' },
    { icon: Laptop, title: 'Poste', detail: 'Laptop livré avec Kickr préinstallé', when: 'J-3' },
    { icon: FileText, title: 'Docs', detail: 'Parcours Java et guide de la mission Arvel', when: 'J-2' },
    { icon: Users, title: 'Équipe', detail: 'Binôme : Hugo Lefèvre · point lundi à 9 h 30', when: 'J-1' },
  ]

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

    <div class="relative min-w-0 flex-1" aria-hidden="true">
      <!-- Mobile : écran entier. Desktop : ouvert à droite, il sort de la page sous le fondu. -->
      <div class="overflow-hidden rounded-3xl border bg-card p-2 lg:rounded-r-none lg:border-r-0 lg:pr-0">
        <div class="overflow-hidden rounded-2xl border bg-card lg:rounded-r-none lg:border-r-0">
          <div class="flex items-center gap-3 border-b px-6 py-4">
            <span class="text-heading">Arrivées · agence Lyon</span>
            <span class="ml-auto font-mono text-pill whitespace-nowrap text-muted-foreground">4 à venir</span>
          </div>
          <div class="flex flex-col gap-6 p-6 lg:pr-0">
            <div class="flex items-end gap-6 lg:whitespace-nowrap">
              <div class="flex flex-col gap-1">
                <span class="text-h4 text-heading">Camille Roux</span>
                <span class="text-sm text-muted-foreground">Développeuse Java · mission Arvel Assurances</span>
              </div>
              <span class="font-mono text-pill whitespace-nowrap text-primary">4 sur 4 prêts</span>
            </div>
            <div class="flex gap-2 text-sm whitespace-nowrap">
              {#each days as [day, date, label]}
                {@const billable = !day.startsWith('J-')}
                <div
                  class={[
                    'flex-1 flex-col gap-1 rounded-md p-3 lg:w-24 lg:flex-none lg:shrink-0',
                    day === 'J-1' || day === 'J1' ? 'flex' : 'hidden lg:flex',
                    billable ? 'bg-primary text-primary-foreground' : 'border text-foreground',
                  ]}
                >
                  <span class={['font-mono text-pill', !billable && 'text-muted-foreground']}>{day}</span>
                  <span>{date}</span>
                  <span class={!billable ? 'text-muted-foreground' : ''}>{label}</span>
                </div>
              {/each}
            </div>
            <div class="rounded-lg border bg-background lg:rounded-r-none lg:border-r-0">
              {#each checklist as row, i}
                <div class={['flex items-center gap-4 p-4', i < checklist.length - 1 && 'border-b']}>
                  <row.icon class="size-5 shrink-0" strokeWidth={1.75} />
                  <div class="flex flex-1 flex-col gap-1">
                    <span>{row.title}</span>
                    <span class="text-sm text-muted-foreground">{row.detail}</span>
                  </div>
                  <span class="flex items-center gap-2 font-mono text-pill text-muted-foreground">
                    <Check class="size-4 text-primary" strokeWidth={1.75} />{row.when}
                  </span>
                </div>
              {/each}
            </div>
          </div>
        </div>
      </div>
      <div
        class="pointer-events-none absolute inset-y-0 right-0 hidden w-1/4 lg:block max-w-49.5 bg-linear-to-r from-transparent via-background/75 via-55% to-background"
      ></div>
    </div>
  </div>
</section>
