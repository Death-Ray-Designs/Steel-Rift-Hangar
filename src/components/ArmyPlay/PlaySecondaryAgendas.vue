<script setup lang="ts">
import { BButton } from 'bootstrap-vue-next';
import { computed } from 'vue';
import { usePlayStore } from '../../store/play-store';
import { useSecondaryAgendaStore } from '../../store/secondary-agenda-store';

const playStore = usePlayStore();
const secondaryAgendaStore = useSecondaryAgendaStore();

const max = computed(() => secondaryAgendaStore.max_secondary_agendas);
const selectedCount = computed(() => playStore.activeSecondaryAgendas.length);
const hasSelection = computed(() => selectedCount.value > 0);
const isEditMode = computed(() => !hasSelection.value || playStore.showAllSecondaryAgendas);

const visibleAgendas = computed(() => {
  if (isEditMode.value) {
    return playStore.availableSecondaryAgendas;
  }

  return playStore.activeSecondaryAgendas
    .map(id => playStore.availableSecondaryAgendas.find(item => item.id === id))
    .filter(item => item !== undefined);
});
</script>
<template>
  <div
    v-if="max > 0"
    class="section-container"
    :class="{'secondary-agenda-edit-mode': isEditMode}"
  >
    <h5 class="play-header d-flex align-items-center justify-content-between gap-2">
      <span>
        Secondary Agendas
        <small
          class="fw-normal"
          :class="selectedCount === max ? 'text-success' : ''"
        >
          ({{ selectedCount }}/{{ max }} chosen)
        </small>
      </span>
      <BButton
        v-if="hasSelection"
        variant="secondary"
        size="sm"
        :aria-pressed="playStore.showAllSecondaryAgendas"
        @click="playStore.showAllSecondaryAgendas = !playStore.showAllSecondaryAgendas"
      >
        {{ playStore.showAllSecondaryAgendas ? 'Save' : 'Change' }}
      </BButton>
    </h5>

    <div class="play-agenda-list">
      <div
        v-for="item in visibleAgendas"
        :key="item.id"
        class="play-agenda"
        :class="{
          selected: playStore.isSecondaryAgendaSelected(item.id),
          unavailable: !playStore.canSelectSecondaryAgenda(item.id),
        }"
      >
        <span class="play-agenda-body">
          <span class="h5 d-block">
            <span class="fw-bold d-block">{{ item.display_name }}</span>
            <span class="text-muted" v-if="item.type_display_name">
              (<span class="h6">{{ item.type_display_name }}<span
              v-if="item.subtype_display_name">: </span></span>{{ item.subtype_display_name }})
            </span>
          </span>
          <span class="d-block play-agenda-description">{{ item.description }}</span>
        </span>

        <BButton
          size="sm"
          class="w-100"
          :variant="playStore.isSecondaryAgendaSelected(item.id) ? 'danger' : 'primary'"
          :disabled="!playStore.canSelectSecondaryAgenda(item.id)"
          :aria-pressed="playStore.isSecondaryAgendaSelected(item.id)"
          :aria-label="`${playStore.isSecondaryAgendaSelected(item.id) ? 'Deselect' : 'Select'} ${item.display_name}`"
          @click="playStore.toggleSecondaryAgenda(item.id)"
          v-if="isEditMode"
        >
          {{ playStore.isSecondaryAgendaSelected(item.id) ? 'Deselect' : 'Select' }}
        </BButton>
      </div>
    </div>
  </div>
</template>
