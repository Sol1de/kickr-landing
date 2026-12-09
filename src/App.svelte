<script lang="ts">
  import { Button } from '$lib/components/ui/button'
  import { Input } from '$lib/components/ui/input'
  import * as Card from '$lib/components/ui/card'
  import * as Accordion from '$lib/components/ui/accordion'
  import Lock from '@lucide/svelte/icons/lock'
  import Laptop from '@lucide/svelte/icons/laptop'
  import FileText from '@lucide/svelte/icons/file-text'
  import Users from '@lucide/svelte/icons/users'
  import Check from '@lucide/svelte/icons/check'
  import KeyRound from '@lucide/svelte/icons/key-round'
  import RefreshCw from '@lucide/svelte/icons/refresh-cw'
  import logo from './assets/kickr-logo-white.svg'

  const nav = [
    ['#probleme', 'Le problème'],
    ['#fonctionnement', 'Comment ça marche'],
    ['#offre', 'Offre'],
    ['#faq', 'FAQ'],
  ]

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

  const problems = [
    { icon: Lock, title: 'Accès en attente', text: 'Comptes, outils, VPN, dépôts : le consultant attend ses accès, et ne facture pas.' },
    { icon: Laptop, title: 'Poste à installer', text: 'Quels outils, quelles versions, quelle configuration : il cherche seul.' },
    { icon: FileText, title: 'Docs éparpillées', text: 'Pas à jour, ou seulement dans la tête des collègues.' },
    { icon: Users, title: 'Équipe sollicitée', text: 'Les mêmes questions reviennent à chaque arrivée.' },
  ]

  const lost = [
    { icon: Lock, label: 'Accès' },
    { icon: Laptop, label: 'Poste' },
    { icon: FileText, label: 'Docs' },
  ]

  const stats = [
    { value: '450 - 1 800 €', text: 'de jours non facturés par arrivée, au TJM de 450 à 600 €' },
    { value: '6 - 8 h', text: 'de RH, d’IT et de manager mobilisées par arrivée' },
  ]

  const steps = [
    { when: 'Avant l’arrivée', title: 'Le manager configure', text: 'Poste, rôle, outils, accès et parcours de formation, prédéfini ou personnalisé.' },
    { when: 'Avant l’arrivée', title: 'Kickr prépare les accès', text: 'Comptes créés automatiquement quand l’outil est supporté. Sinon, le manager les confie à Kickr, qui les transmet.' },
    { when: 'J1', title: 'Le consultant est guidé', text: 'Sur son poste, Kickr l’accompagne pas à pas : installation, accès, docs et formation.' },
    { when: 'Ensuite', title: 'Le manager suit', text: 'L’avancement de chaque arrivée, et qui a reçu quel accès, depuis un seul tableau de bord.' },
  ]

  const reasons = [
    { icon: Laptop, title: 'Le guide est sur le poste', text: 'Kickr est installé sur l’ordinateur du consultant et l’accompagne au moment où il configure ses outils. Pas un lien perdu dans un e-mail.' },
    { icon: KeyRound, title: 'Les accès du client passent aussi par Kickr', text: 'En ESN, beaucoup d’accès sont créés par le client. Le manager les confie à Kickr, qui les transmet, avec l’historique de qui a reçu quoi.' },
    { icon: RefreshCw, title: 'Chaque mission compte comme une arrivée', text: 'Un consultant qui change de client refait un parcours : le manager le relance en quelques minutes.' },
  ]

  const included = ['Agent IA inclus, sans supplément à l’usage', 'Engagement annuel, budget prévisible', 'À partir de 50 salariés']

  const faq = [
    ['Quand Kickr sera-t-il disponible ?', 'Kickr est en préparation. Les inscrits à la liste d’attente sont prévenus en premier, et les premières ESN inscrites se verront proposer un pilote gratuit de 3 mois.'],
    ['Combien coûte Kickr ?', '5 € par salarié et par mois, agent IA inclus, avec un engagement annuel. À partir de 50 salariés, soit 3 000 € par an.'],
    ['Faut-il installer quelque chose sur le poste ?', 'Oui : Kickr est préinstallé sur le poste. Il guide le consultant pas à pas dans l’installation de ses outils, ses accès et ses docs.'],
    ['Comment sont gérés les accès créés par le client ?', 'Le manager les reçoit, puis les confie à Kickr, qui les transmet au consultant. Vous savez ce qui a été donné, et à qui.'],
    ['Les changements de mission sont-ils inclus ?', 'Oui. L’abonnement est par salarié, pas par arrivée : un consultant qui change de client refait un parcours sans surcoût.'],
  ]

  let joined = $state(false)
</script>

{#snippet brand()}
  <a href="#top" class="flex items-center gap-3 text-h4 text-heading">
    <img src={logo} alt="" width="28" height="28" />
    <span>Kickr<span class="text-primary">.</span></span>
  </a>
{/snippet}

{#snippet header(title: string, lede?: string)}
  <div class="flex flex-col gap-3">
    <h2 class="text-h3 text-heading md:text-h2">{title}</h2>
    {#if lede}<p class="pt-3 text-body-l text-muted-foreground">{lede}</p>{/if}
  </div>
{/snippet}

<header class="border-b py-4">
  <nav class="page flex items-center gap-8">
    {@render brand()}
    <div class="ml-auto hidden items-center gap-8 text-sm text-muted-foreground md:flex">
      {#each nav as [href, label]}
        <a {href} class="transition-colors hover:text-foreground">{label}</a>
      {/each}
    </div>
    <Button href="#inscription" size="lg" class="ml-auto md:ml-0">Liste d’attente</Button>
  </nav>
</header>

<main id="top">
  <section class="overflow-hidden pt-16 md:pt-24 lg:pl-[max(20px,calc(50%-600px))]">
    <div class="flex flex-col gap-12 lg:flex-row lg:items-center">
      <div class="flex shrink-0 flex-col gap-6 px-5 lg:w-[520px] lg:px-0">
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
            <Input id="email" type="email" required autocomplete="email" placeholder="vous@esn.fr" class="sm:w-66" />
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
          class="pointer-events-none absolute inset-y-0 right-0 w-1/4 max-w-[198px] bg-linear-to-r from-transparent via-background/75 via-55% to-background"
        ></div>
      </div>
    </div>
  </section>

  <section id="probleme" class="page flex flex-col gap-12 pt-16 md:pt-32 lg:flex-row lg:gap-16">
    <div class="lg:w-114 lg:shrink-0">
      {@render header('Une arrivée en ESN, aujourd’hui', 'À chaque recrutement, et à chaque nouvelle mission, les mêmes blocages repoussent le premier jour facturable.')}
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

  <section class="page flex flex-col gap-12 pt-16 md:pt-32">
    <div class="max-w-180">
      {@render header('1 à 3 jours non facturés à chaque arrivée', 'Un consultant qui attend ses accès ou installe son poste ne facture pas. La perte se lit directement dans les CRA.')}
    </div>

    <Card.Root class="gap-4 p-5 md:p-8">
      <div class="grid grid-cols-5 items-center gap-2 md:grid-cols-[148px_repeat(5,minmax(0,1fr))_148px]">
        <span class="hidden md:block"></span>
        {#each ['lun.', 'mar.', 'mer.', 'jeu.', 'ven.'] as d}
          <span class="text-center font-mono text-pill text-muted-foreground">{d}</span>
        {/each}
        <span class="hidden md:block"></span>

        <span class="col-span-5 pt-4 text-h4 text-foreground md:col-span-1 md:pt-0">Sans Kickr</span>
        {#each lost as cell}
          <div class="flex h-24 flex-col items-center justify-center gap-2 rounded-lg border text-sm text-muted-foreground">
            <cell.icon class="size-6 text-heading" strokeWidth={1.75} />{cell.label}
          </div>
        {/each}
        <div class="col-span-2 flex h-24 flex-col items-center justify-center gap-2 rounded-lg bg-primary text-sm text-primary-foreground">
          <Check class="size-6" strokeWidth={1.75} />Facturé
        </div>
        <div class="col-span-5 flex flex-col items-end md:col-span-1">
          <span class="text-h2 text-heading">2 j</span>
          <span class="text-sm text-muted-foreground">facturés sur 5</span>
        </div>

        <span class="col-span-5 pt-4 text-h4 text-heading md:col-span-1 md:pt-0">Avec Kickr</span>
        <div class="col-span-5 flex h-24 flex-col items-center justify-center gap-2 rounded-lg bg-primary text-sm text-primary-foreground">
          <Check class="size-6" strokeWidth={1.75} />Facturé
        </div>
        <div class="col-span-5 flex flex-col items-end md:col-span-1">
          <span class="text-h2 text-primary">5 j</span>
          <span class="text-sm text-muted-foreground">facturés sur 5</span>
        </div>
      </div>
      <p class="pt-2 text-sm text-muted-foreground">
        Cas haut de l’estimation : 3 jours perdus à attendre les accès, installer le poste et chercher les docs.
      </p>
    </Card.Root>

    <div class="grid gap-6 md:grid-cols-[2fr_1fr_1fr]">
      <div class="flex flex-col gap-2 border-t pt-6">
        <span class="text-h1-m whitespace-nowrap text-primary md:text-h1">12 k - 56 k €</span>
        <p class="text-muted-foreground">par an pour une ESN de 150 salariés, en jours non facturés et en temps d’équipe</p>
      </div>
      {#each stats as s}
        <div class="flex flex-col gap-2 border-t pt-6">
          <span class="text-h3 whitespace-nowrap text-heading">{s.value}</span>
          <p class="text-muted-foreground">{s.text}</p>
        </div>
      {/each}
    </div>
    <p class="-mt-4 text-sm text-muted-foreground">
      Estimations Kickr, à confirmer par les premières mesures. Jours perdus par arrivée : hypothèse. TJM : Silkhom 2025 et
      Le Monde Informatique. Temps par arrivée : Kolonell (éditeur). Taux d’arrivées : 14 à 19 % par an.
    </p>
  </section>

  <section id="fonctionnement" class="page flex flex-col gap-16 pt-16 md:pt-32">
    <div class="max-w-[720px]">
      {@render header('Préparé avant l’arrivée, guidé dès le premier jour', 'Une application préinstallée sur le poste du consultant, pilotée depuis un espace manager.')}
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

  <section class="page flex flex-col gap-12 pt-16 md:pt-32 lg:flex-row lg:gap-16">
    <div class="lg:w-114 lg:shrink-0">
      {@render header('Un seul outil à la place de trois', 'Aujourd’hui, une ESN assemble un ERP de gestion, un outil de parcours et un connecteur de comptes.')}
    </div>
    <ul class="flex-1">
      {#each reasons as r}
        <li class="flex gap-6 border-t py-6 last:border-b">
          <r.icon class="size-6 shrink-0 text-heading" strokeWidth={1.75} />
          <div class="flex flex-col gap-2">
            <h3 class="text-h4 text-heading">{r.title}</h3>
            <p class="text-muted-foreground">{r.text}</p>
          </div>
        </li>
      {/each}
    </ul>
  </section>

  <section id="offre" class="page flex flex-col gap-12 pt-16 md:pt-32 lg:flex-row lg:items-center lg:gap-16">
    <div class="flex flex-col gap-6 lg:w-114 lg:shrink-0">
      <h2 class="text-h3 text-heading md:text-h2">Un prix par salarié</h2>
      <p class="flex items-baseline gap-3 whitespace-nowrap">
        <span class="text-stat-m text-primary md:text-stat">5 €</span>
        <span class="text-body-l text-muted-foreground">/ salarié / mois</span>
      </p>
      <ul class="flex flex-col gap-3">
        {#each included as item}
          <li class="flex items-center gap-3 text-foreground">
            <Check class="size-4 shrink-0 text-primary" strokeWidth={1.75} />{item}
          </li>
        {/each}
      </ul>
    </div>
    <Card.Root class="flex-1 gap-6 p-5 md:p-8">
      <span class="font-mono text-pill text-muted-foreground">Par salarié et par an</span>
      <div class="flex items-center gap-4">
        <span class="w-16 shrink-0 text-muted-foreground">Coût</span>
        <span class="h-10 w-15 rounded-md bg-muted-foreground"></span>
        <span class="text-h4 text-heading">60 €</span>
      </div>
      <div class="flex items-center gap-4">
        <span class="w-16 shrink-0 text-muted-foreground">Gain</span>
        <span class="flex h-10 w-95 min-w-0 shrink overflow-hidden rounded-md">
          <span class="w-[22%] bg-primary"></span>
          <span class="flex-1 bg-primary/25"></span>
        </span>
        <span class="text-h4 whitespace-nowrap text-primary">82 – 376 €</span>
      </div>
      <p class="text-sm text-muted-foreground">
        Gain estimé : 585 à 1 980 € par arrivée, pour 14 à 19 % d’arrivées par an. Soit 1,4 à 6 fois le prix. Partie
        pleine : hypothèse basse.
      </p>
    </Card.Root>
  </section>

  <section id="faq" class="page flex flex-col gap-12 py-16 md:py-32 lg:flex-row lg:gap-16">
    <div class="lg:w-114 lg:shrink-0">
      {@render header('Questions fréquentes')}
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
</main>

<footer class="border-t py-12">
  <div class="page flex items-center">
    {@render brand()}
    <span class="ml-auto text-sm text-muted-foreground">© 2026 Kickr · en préparation</span>
  </div>
</footer>
