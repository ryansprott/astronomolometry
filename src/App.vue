<template>
  <div class="
    dark:bg-gray-900 
    dark:text-white 
    min-h-screen 
    flex 
    flex-col 
    items-center 
    justify-center
  ">
    <h1 class="
      text-4xl 
      font-bold 
      mb-4
    ">
      Moon and Sun Visualization
    </h1>
    <input class="
        mb-4 
        p-2 
        rounded
      "
      type="datetime-local" 
      v-model="datetime" 
      @change="updatePositions" 
    />
    <div class="
        relative 
        w-full 
        h-96 
        border 
        border-gray-700
      "
      id="positions" 
    >
      <!-- Horizontal line for 0° altitude -->
      <div class="
        absolute 
        w-full 
        h-px 
        bg-white 
        top-1/2
      "></div>
      <!-- Vertical line for 180° azimuth -->
      <div class="
        absolute 
        h-full 
        w-px 
        bg-white 
        left-1/2
      "></div>
      <!-- Yellow blob for sun -->
      <div
        v-if="sunPosition"
        :style="getStyle(sunPosition)"
        class="
          absolute 
          w-8 
          h-8 
          bg-yellow-500 
          rounded-full
        "
      ></div>
      <!-- Teal blob for moon -->
      <div
        v-if="moonPosition"
        :style="getStyle(moonPosition)"
        class="
          absolute 
          w-8 
          h-8 
          bg-teal-500 
          rounded-full
        "
      ></div>
    </div>
    <div 
      id="moon-phase" 
      class="mt-4"
    >
      Moon phase: {{ moonPhase }}
    </div>
  </div>
</template>

<script lang="ts" setup>
import { computed, onMounted, ref } from 'vue'
import { 
  convertEquatorialToHorizontal, 
  getLunarEquatorialCoordinate, 
  getLunarPhase, 
  getSolarEquatorialCoordinate 
} from '@observerly/astrometry'
import { get, set } from '@vueuse/core'
import dayjs from 'dayjs'

import type { 
  GeographicCoordinate, 
  HorizontalCoordinate, 
  Phase 
} from '@observerly/astrometry'

const latitude: number = 45.524722
const longitude: number = -123.112222

const datetime = ref<string>(dayjs().format('YYYY-MM-DDTHH:mm'))
const sunPosition = ref<HorizontalCoordinate>()
const moonPosition = ref<HorizontalCoordinate>()

const selectedDateTime = computed<Date>(() => new Date(get(datetime)));
const observer = computed<GeographicCoordinate>(() => ({ latitude, longitude }))
const moonPhase = computed<Phase>(() => getLunarPhase(get(selectedDateTime)))

const calculateSunPosition = (): HorizontalCoordinate => {
    return convertEquatorialToHorizontal(
      get(selectedDateTime), 
      get(observer), 
      getSolarEquatorialCoordinate(
        get(selectedDateTime)
      )
    )
}

const calculateMoonPosition = (): HorizontalCoordinate => {
    return convertEquatorialToHorizontal(
      get(selectedDateTime), 
      get(observer), 
      getLunarEquatorialCoordinate(
        get(selectedDateTime)
      )
    )
}

const updatePositions = (): void => {
  set(sunPosition, calculateSunPosition())
  set(moonPosition, calculateMoonPosition())
}

const getStyle = (position: HorizontalCoordinate): {
  top: string;
  left: string;
  transform: string;
} => {
  const top: number = ((90 - position.alt) / 180) * 100
  const left: number = (1 - (position.az / 360)) * 100
  return {
    top: `${top}%`,
    left: `${left}%`,
    transform: 'translate(-50%, -50%)',
  }
}

onMounted(updatePositions)
</script>
