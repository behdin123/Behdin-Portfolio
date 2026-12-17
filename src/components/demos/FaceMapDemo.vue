<template>
  <div class="facemap-demo">
    <div class="facemap-figure">
      <AnsigtOmraader
        id="demo-botox"
        :titel="ui.titel"
        :beskrivelse="ui.beskrivelse"
        :billedtekst="ui.billedtekst"
        :punkter="punkter"
        :foto="foto"
        :aktiv="aktiv"
        @vaelg="vaelg"
      />
    </div>
    <ol class="facemap-list">
      <li v-for="p in punkter" :key="p.id">
        <button type="button" :class="{ on: aktiv === p.id }" :aria-pressed="aktiv === p.id" @click="vaelg(p.id)">
          <span class="nr">{{ p.nr }}</span>{{ pick(p.navn) }}
        </button>
      </li>
    </ol>
  </div>
</template>

<script setup>
// Interaktivt SVG-kort over ansigtsområder fra dsklinik.dk (botox-siden).
// AnsigtOmraader.vue er kopieret fra DSK-sitet; data er de samme koordinater (fotoets 900 x 1240 px).
import { ref, computed, onMounted, onBeforeUnmount } from 'vue';
import AnsigtOmraader from './AnsigtOmraader.vue';
import { pick } from '@/js/lang';
import foto900 from '@/assets/demos/botox-omraader.webp';

const foto = {
  src: foto900, w: 900, h: 1240,
  alt: 'Ansigt med syv nummererede behandlingsområder',
};

const punkter = [
  { id: 'pandelinjer', nr: 1, navn: { dk: 'Pandelinjer', en: 'Forehead lines', de: 'Stirnfalten' },
    foto: { x: 450, y: 59, mark: 'M290 104 Q450 91 610 104 M275 137 Q450 123 625 137 M290 170 Q450 158 610 170', zone: [{ cx: 450, cy: 137, rx: 220, ry: 60 }] } },
  { id: 'bekymringsrynker', nr: 2, navn: { dk: 'Bekymringsrynker', en: 'Frown lines', de: 'Zornesfalte' },
    foto: { x: 450, y: 211, mark: 'M437 257 L441 311 M463 257 L459 311', zone: [{ cx: 450, cy: 284, rx: 52, ry: 46 }] } },
  { id: 'kragetaeer', nr: 3, navn: { dk: 'Kragetæer', en: 'Crow’s feet', de: 'Krähenfüße' },
    foto: { x: 852, y: 489, mark: 'M105 391 L50 371 M103 409 L45 411 M106 427 L55 451 M805 394 L860 374 M807 412 L866 414 M804 430 L856 454', zone: [{ cx: 75, cy: 411, rx: 60, ry: 62 }, { cx: 835, cy: 413, rx: 58, ry: 62 }] } },
  { id: 'brynloeft', nr: 4, navn: { dk: 'Brynløft', en: 'Brow lift', de: 'Brauenlifting' },
    foto: { x: 858, y: 179, mark: 'M800 251 L800 195 M782 213 L800 195 L818 213', zone: [{ cx: 795, cy: 241, rx: 60, ry: 42 }] } },
  { id: 'bunny-lines', nr: 5, navn: { dk: 'Bunny lines', en: 'Bunny lines', de: 'Bunny Lines' },
    foto: { x: 340, y: 487, mark: 'M418 439 L430 481 M482 439 L470 481', zone: [{ cx: 450, cy: 459, rx: 62, ry: 48 }] } },
  { id: 'sure-mundvige', nr: 6, navn: { dk: 'Sure mundvige', en: 'Downturned mouth corners', de: 'Hängende Mundwinkel' },
    foto: { x: 112, y: 907, mark: 'M205 827 Q199 857 190 887 M697 819 Q705 849 712 879', zone: [{ cx: 198, cy: 859, rx: 42, ry: 52 }, { cx: 705, cy: 851, rx: 42, ry: 52 }] } },
  { id: 'hagegrube', nr: 7, navn: { dk: 'Hagegrube', en: 'Chin dimpling', de: 'Kinnfalten' },
    foto: { x: 600, y: 1131, mark: 'M420 1069 L420.1 1069 M450 1059 L450.1 1059 M480 1069 L480.1 1069 M435 1099 L435.1 1099 M465 1099 L465.1 1099 M450 1125 L450.1 1125', zone: [{ cx: 450, cy: 1094, rx: 100, ry: 62 }] } },
];

const ui = computed(() => ({
  titel: pick({ dk: 'Syv behandlingsområder i ansigtet', en: 'Seven treatment areas of the face', de: 'Sieben Behandlungsbereiche im Gesicht' }),
  beskrivelse: punkter.map((p) => p.nr + ' ' + pick(p.navn)).join(', '),
  billedtekst: pick({ dk: 'Tryk på et nummer eller et område i listen.', en: 'Tap a number or an area in the list.', de: 'Tippe auf eine Nummer oder einen Bereich in der Liste.' }),
}));

// Kortet viser sig selv frem ved at gå området igennem, indtil brugeren selv vælger.
const aktiv = ref('');
let timer = null;
let i = 0;
function stopTour() { clearInterval(timer); timer = null; }
function vaelg(id) {
  stopTour();
  aktiv.value = aktiv.value === id ? '' : id;
}
onMounted(() => {
  if (window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
  timer = setInterval(() => {
    aktiv.value = punkter[i % punkter.length].id;
    i += 1;
  }, 2200);
});
onBeforeUnmount(stopTour);
</script>

<style lang="scss" scoped>
.facemap-demo {
  display: grid;
  grid-template-columns: minmax(0, 1.1fr) minmax(0, 1fr);
  gap: 1.6rem;
  align-items: center;
}

.facemap-figure { max-width: 440px; width: 100%; justify-self: center; }

.facemap-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 0.5rem;

  button {
    all: unset;
    box-sizing: border-box;
    width: 100%;
    display: flex;
    align-items: center;
    gap: 0.75rem;
    padding: 0.65rem 0.9rem;
    border-radius: 12px;
    cursor: pointer;
    border: 1px solid rgba(127, 127, 160, 0.25);
    transition: background 0.2s ease, border-color 0.2s ease;

    &:hover { border-color: #2d58a1; }
    &:focus-visible { outline: 2px solid #2d58a1; outline-offset: 2px; }
    &.on { background: rgba(45, 88, 161, 0.14); border-color: #2d58a1; }
  }

  .nr {
    flex: none;
    width: 1.7rem;
    height: 1.7rem;
    border-radius: 50%;
    display: grid;
    place-items: center;
    background: #2d58a1;
    color: #fff;
    font-weight: 700;
    font-size: 0.85rem;
  }
}

@media (max-width: 760px) {
  .facemap-demo { grid-template-columns: 1fr; }
  .facemap-list { grid-template-columns: 1fr 1fr; }
}
</style>
