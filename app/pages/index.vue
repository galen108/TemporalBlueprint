<template>
  <div>
    <UPageHero
      title="Temporal Blueprint"
      description="Exploring the Future-Human Hypothesis, the Intertemporal Elite Pact, and the Statistical Architecture of Belief."
      :links="[{
        label: 'Explore the Theory',
        to: '#theory',
        trailingIcon: 'i-lucide-arrow-down',
        size: 'xl'
      }, {
        label: 'Statistical Breakdown',
        to: '#statistics',
        icon: 'i-lucide-bar-chart',
        size: 'xl',
        color: 'neutral',
        variant: 'subtle'
      }]"
    />

    <UPageSection
      id="theory"
      title="The Time-Traveling Future Human Theory"
      description="A widely discussed hypothesis in UFO lore, suggesting that 'gray aliens' are actually our distant descendants."
    >
      <UPageGrid>
        <UPageCard
          icon="i-lucide-microscope"
          title="Scientific Future-Human Theory"
          description="Dr. Michael P. Masters suggests 'gray aliens' are biological anthropologists from our future returning to study their evolutionary past."
        />
        <UPageCard
          icon="i-lucide-users"
          title="The Intertemporal Elite Pact"
          description="A fringe offshoot suggesting world elites make deals with future humans for technology or geopolitical leverage."
        />
        <UPageCard
          icon="i-lucide-binary"
          title="Rendlesham Forest Incident"
          description="Interpreted as a future-human time-loop mechanism involving a binary text transmission and a 2100 'Point of No Return'."
        />
      </UPageGrid>
    </UPageSection>

    <UPageSection
      id="statistics"
      title="The Statistical Breakdown"
      description="Estimating the global belief pool through the belief funnel."
    >
      <div class="flex flex-col items-center gap-4 max-w-2xl mx-auto">
        <div class="w-full p-4 border rounded-lg text-center bg-neutral-50 dark:bg-neutral-900">
          <div class="text-sm text-neutral-500 uppercase">Global Population</div>
          <div class="text-2xl font-bold">8+ Billion</div>
        </div>
        <UIcon name="i-lucide-arrow-down" class="w-6 h-6 text-neutral-400" />
        <div class="w-full p-4 border rounded-lg text-center bg-neutral-50 dark:bg-neutral-900">
          <div class="text-sm text-neutral-500 uppercase">Believe Aliens Exist</div>
          <div class="text-2xl font-bold">~4.8 Billion</div>
        </div>
        <UIcon name="i-lucide-arrow-down" class="w-6 h-6 text-neutral-400" />
        <div class="w-full p-4 border rounded-lg text-center bg-neutral-50 dark:bg-neutral-900">
          <div class="text-sm text-neutral-500 uppercase">Believe Aliens Have Visited Earth</div>
          <div class="text-2xl font-bold">~1.5–2 Billion</div>
        </div>
        <UIcon name="i-lucide-arrow-down" class="w-6 h-6 text-neutral-400" />
        <div class="w-full p-4 border rounded-lg text-center bg-neutral-50 dark:bg-neutral-900">
          <div class="text-sm text-neutral-500 uppercase">Believe 'Future Humans' Hypothesis</div>
          <div class="text-2xl font-bold">~10–15 Million</div>
        </div>
        <UIcon name="i-lucide-arrow-down" class="w-6 h-6 text-neutral-400" />
        <div class="w-full p-4 border rounded-lg text-center ring-2 ring-primary-500 bg-primary-50 dark:bg-primary-900/20">
          <div class="text-sm text-primary-500 uppercase font-semibold">Believe 'Intertemporal Elite Pact'</div>
          <div class="text-2xl font-bold">50k–250k</div>
          <div class="text-xs text-neutral-500 mt-1">Less than 0.003% of global population</div>
        </div>
      </div>
    </UPageSection>

    <UPageSection
      title="Sociological Mirroring"
      description="Why the size of the belief community mirrors the very 'continuation class' it describes."
      align="right"
    >
      <template #features>
        <UPageFeature
          icon="i-lucide-layers"
          title="Natural Scale of Hierarchies"
          description="Human organizations naturally scale in predictable ratios. A 10% core emerges to manage the other 90%."
        />
        <UPageFeature
          icon="i-lucide-database"
          title="Real-World Continuity Leaks"
          description="COG data (like Mount Weather) suggests a survival class of 40k-60k personnel, hardcoding these numbers into lore."
        />
        <UPageFeature
          icon="i-lucide-git-merge"
          title="Dunbar’s Number & Subcultures"
          description="A group of 4k-6k active creators represents the limit of an interconnected subculture before fragmentation."
        />
      </template>
    </UPageSection>

    <UPageSection
      id="probability"
      title="The Mathematical Product"
      description="Using Bayes' Theorem to calculate the probability of the literal thesis."
    >
      <div class="grid md:grid-cols-2 gap-8 items-center">
        <div>
          <p class="mb-4">For the literal hypothesis to be true, it requires eight independent, unproven anomalies to simultaneously coexist.</p>
          <ul class="space-y-2 text-sm">
            <li class="flex justify-between"><span>Time travel possible:</span> <span class="font-mono">~0.001%</span></li>
            <li class="flex justify-between"><span>Rendlesham binary verified:</span> <span class="font-mono">~0.01%</span></li>
            <li class="flex justify-between"><span>Evolution into 'Grays':</span> <span class="font-mono">~0.1%</span></li>
            <li class="flex justify-between"><span>6,000-year Elite Caste:</span> <span class="font-mono">~1%</span></li>
            <li class="flex justify-between"><span>2100 Point of No Return:</span> <span class="font-mono">~50%</span></li>
          </ul>
          <div class="mt-6 p-4 border rounded-lg bg-neutral-900 text-white font-mono text-center">
            Total Probability ≈ 5 × 10⁻¹⁹
          </div>
        </div>
        <UPageCard
          title="Symbolic Truth: 100%"
          description="While literal probability is near zero, the thesis functions as a perfect symbolic blueprint of modern power structures."
          icon="i-lucide-sigma"
        >
          <template #footer>
            <p class="text-xs text-neutral-500">The dynamics of elite control and technological optimization are factually happening right now.</p>
          </template>
        </UPageCard>
      </div>
    </UPageSection>

    <UPageSection
      title="Ancient Echoes"
      description="The battle over elite structures spans back to 30,000 BCE."
    >
      <div class="grid md:grid-cols-3 gap-6">
        <UPageCard
          title="30,000 BCE"
          description="Upper Paleolithic humans used 'Reverse Dominance Hierarchies' to prevent the rise of proto-elites."
        />
        <UPageCard
          title="10,000 BCE"
          description="The Agricultural Revolution created a 'Point of No Return' by birthing property and permanent states."
        />
        <UPageCard
          title="Modern Era"
          description="Davos and G7 represent the modern evolution of ancient councils and priesthoods."
        />
      </div>
    </UPageSection>

    <UPageSection
      title="The 1.75% Anomaly"
      description="Project Blue Book and the hidden aerospace tier."
    >
      <div class="grid md:grid-cols-2 gap-12">
        <div class="prose dark:prose-invert">
          <h3>Decoding the Word Games</h3>
          <p>By blending 'identifiable' and 'unidentified' aircraft into a single 3.5% block, the Air Force buried experimental tech in plain sight.</p>
          <p>Administrative bucket: <strong>"Unidentified Aircraft"</strong> allowed admitting a craft exists without breaching national security by naming it.</p>
        </div>
        <div class="space-y-4">
          <div class="p-6 border rounded-xl">
            <h4 class="font-bold mb-2">The Missing Trillions</h4>
            <p class="text-sm">Trillions of dollars in 'unacknowledged' Special Access Programs (SAPs) fund parallel tiers of advanced technology.</p>
          </div>
          <div class="p-6 border rounded-xl bg-primary-50 dark:bg-primary-900/10 border-primary-200 dark:border-primary-800">
            <h4 class="font-bold mb-2">3.5% → 1.75%</h4>
            <p class="text-sm">Statistically, roughly 221 cases in Blue Book were likely man-made exotic prototypes hidden under bureaucratic semantics.</p>
          </div>
        </div>
      </div>
    </UPageSection>

    <UPageSection>
      <UPageCTA
        title="Explore the Historical Blueprint"
        description="From ancient burial sites to modern black-budget aerospace platforms."
        variant="subtle"
        :links="[{
          label: 'Historical Data',
          to: '#',
          color: 'neutral'
        }, {
          label: 'Missing Trillions Analysis',
          to: '#',
          color: 'neutral',
          variant: 'outline'
        }]"
      />
    </UPageSection>
  </div>
</template>
