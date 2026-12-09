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

<section class="overflow-hidden pt-16 md:pt-24 lg:pl-[max(20px,calc(50%-600px))]">
  <div class="flex flex-col gap-12 lg:flex-row lg:items-center">
    <div class="flex shrink-0 flex-col gap-6 px-5 `lg:w-130 lg:px-0">
      <h1 class="text-h1-m text-heading md:text-h1">Vos consultants facturent dès le premier jour</h1>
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

    <div class="relative ml-5 min-w-0 flex-1 lg:ml-0" aria-hidden="true">
      <div class="overflow-hidden rounded-l-3xl border-y border-l bg-card py-2 pl-2">
        <div class="overflow-hidden rounded-l-2xl border-y border-l bg-card">
          <div class="flex items-center gap-3 border-b px-6 py-4">
            <span class="text-heading">Arrivées · agence Lyon</span>
            <span class="ml-auto font-mono text-pill whitespace-nowrap text-muted-foreground">4 à venir</span>
          </div>
          <div class="flex flex-col gap-6 py-6 pl-6">
            <div class="flex items-end gap-6 whitespace-nowrap">
              <div class="flex flex-col gap-1">
                <span class="text-h4 text-heading">Camille Roux</span>
                <span class="text-sm text-muted-foreground">Développeuse Java · mission Arvel Assurances</span>
              </div>
              <span class="font-mono text-pill text-primary">4 sur 4 prêts</span>
            </div>
            <div class="flex gap-2 text-sm whitespace-nowrap">
              {#each days as [day, date, label]}
                {@const billable = !day.startsWith('J-')}
                <div
                  class={[
                    'flex w-24 shrink-0 flex-col gap-1 rounded-md p-3',
                    billable ? 'bg-primary text-primary-foreground' : 'border text-foreground',
                  ]}
                >
                  <span class={['font-mono text-pill', !billable && 'text-muted-foreground']}>{day}</span>
                  <span>{date}</span>
                  <span class={!billable ? 'text-muted-foreground' : ''}>{label}</span>
                </div>
              {/each}
            </div>
            <div class="rounded-l-lg border-y border-l bg-background">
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
        class="pointer-events-none absolute inset-y-0 right-0 w-1/4 max-w-49.5 bg-linear-to-r from-transparent via-background/75 via-55% to-background"
      ></div>
    </div>
  </div>
</section>
