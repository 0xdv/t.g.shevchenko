<template>
  <div class="app">
    <header>
      <h1>Тарас Григорович Шевченко</h1>
      <p class="subtitle">1814 – 1861 · Поет, художник, мислитель</p>
    </header>

    <section class="timeline-section">
      <h2>Хронологія життя</h2>
      <VueTimeline :data="events" :config="config" />
    </section>

    <section v-if="selected" class="detail-card">
      <button class="close" @click="selected = null">✕</button>
      <h3>{{ selected.name }}</h3>
      <p class="dates">
        {{ fmt(selected.start) }}
        <template v-if="selected.end"> – {{ fmt(selected.end) }}</template>
      </p>
      <p class="desc">{{ selected.description }}</p>
    </section>

    <footer>
      <p>9 березня 1814 – день народження Тараса Шевченка 🕯️</p>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { VueTimeline } from 'vue-timeline-component'
import type { TimelineEvent, TimelineConfig } from 'vue-timeline-component'

interface ShevEvent extends TimelineEvent {
  description: string
}

const selected = ref<ShevEvent | null>(null)

const events: ShevEvent[] = [
  {
    name: 'Народження',
    start: new Date(1814, 2, 9),
    end: new Date(1814, 2, 9),
    description: 'Народився в с. Моринці Київської губернії у сім\'ї кріпаків.',
  },
  {
    name: 'Дитинство кріпака',
    start: new Date(1814, 2, 9),
    end: new Date(1829, 0, 1),
    description: 'Ранні роки в кріпацтві. Рано залишився без батьків, зазнав знущань.',
  },
  {
    name: 'Служба у Енгельгардта',
    start: new Date(1829, 0, 1),
    end: new Date(1838, 3, 22),
    description: 'Став кімнатним козачком пана Павла Енгельгардта. Навчався малярству.',
  },
  {
    name: 'Викуп з кріпацтва',
    start: new Date(1838, 3, 22),
    end: new Date(1838, 3, 22),
    description: 'Викуплений на волю завдяки К. Брюллову та В. Жуковському за 2500 карбованців.',
  },
  {
    name: 'Академія мистецтв',
    start: new Date(1838, 3, 22),
    end: new Date(1845, 8, 1),
    description: 'Навчався в Петербурзькій академії мистецтв у майстерні Карла Брюллова.',
  },
  {
    name: 'Кобзар',
    start: new Date(1840, 2, 1),
    end: new Date(1840, 3, 1),
    description: 'Вийшов перший «Кобзар» — збірка поезій, що стала символом українського духу.',
  },
  {
    name: 'Гайдамаки',
    start: new Date(1841, 0, 1),
    end: new Date(1841, 5, 1),
    description: 'Видано поему «Гайдамаки» — героїчна поема про козацьке повстання.',
  },
  {
    name: 'Подорожі Україною',
    start: new Date(1843, 0, 1),
    end: new Date(1847, 2, 1),
    description: 'Декілька поїздок в Україну. Знайомство з народним побутом, малярство.',
  },
  {
    name: 'Арешт і заслання',
    start: new Date(1847, 3, 5),
    end: new Date(1857, 7, 2),
    description: 'Заарештований за участь у Кирило-Мефодіївському братстві. 10 років заслання в Оренбурзьких степах з забороною писати і малювати.',
  },
  {
    name: 'Повернення з заслання',
    start: new Date(1857, 7, 2),
    end: new Date(1858, 2, 27),
    description: 'Звільнений із заслання після смерті Миколи I. Шлях через Нижній Новгород до Петербурга.',
  },
  {
    name: 'Останні роки',
    start: new Date(1858, 2, 27),
    end: new Date(1861, 1, 26),
    description: 'Жив переважно в Петербурзі. Поновив творчість, гравюри, «Букварь южнорусский». Мріяв про господу в Україні.',
  },
  {
    name: 'Смерть',
    start: new Date(1861, 1, 26),
    end: new Date(1861, 1, 26),
    description: 'Помер у Петербурзі на 47-му році життя. Похований на Чернечій горі у Каневі.',
  },
]

const config: TimelineConfig = {
  viewHeight: 380,
  onEventClick(event) {
    selected.value = event as ShevEvent
  },
}

function fmt(d: Date): string {
  return d.toLocaleDateString('uk-UA', { year: 'numeric', month: 'long', day: 'numeric' })
}
</script>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Georgia', serif;
  background: #fdf6e3;
  color: #333;
}

.app {
  max-width: 960px;
  margin: 0 auto;
  padding: 2rem 1rem;
}

header {
  text-align: center;
  margin-bottom: 2.5rem;
}

header h1 {
  font-size: 2.2rem;
  color: #1a1a1a;
  letter-spacing: 0.02em;
}

.subtitle {
  margin-top: 0.5rem;
  color: #777;
  font-style: italic;
  font-size: 1.05rem;
}

.timeline-section h2 {
  font-size: 1.25rem;
  color: #555;
  margin-bottom: 1rem;
  text-align: center;
  text-transform: uppercase;
  letter-spacing: 0.1em;
}

.detail-card {
  position: relative;
  margin-top: 1.5rem;
  background: #fff;
  border-left: 4px solid #c0392b;
  padding: 1.25rem 1.5rem;
  border-radius: 6px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  animation: fadeIn 0.2s ease;
}

.detail-card h3 {
  font-size: 1.3rem;
  margin-bottom: 0.3rem;
}

.detail-card .dates {
  font-size: 0.9rem;
  color: #999;
  margin-bottom: 0.75rem;
}

.detail-card .desc {
  line-height: 1.7;
  color: #444;
}

.close {
  position: absolute;
  top: 0.75rem;
  right: 0.75rem;
  background: none;
  border: none;
  font-size: 1rem;
  cursor: pointer;
  color: #aaa;
}

.close:hover {
  color: #333;
}

footer {
  margin-top: 3rem;
  text-align: center;
  color: #aaa;
  font-size: 0.9rem;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(6px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
