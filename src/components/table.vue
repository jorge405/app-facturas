<script setup lang="ts">
import {computed} from 'vue'
const props = defineProps({
  // headers puede ser array de strings (labels) o array de objetos: { key: 'servicio', label: 'Servicio' }
  headers: {
    type: Array as () => (string | { key: string; label: string })[],
    default: () => []
  },
  // items es array de objetos con keys que coincidan con headers (usar minúsculas si headers son strings)
  items: {
    type: Array as () => Record<string, any>[],
    default: () => []
  },

  // Prop principal para controlar el ancho con clases Tailwind (ej: 'w-full', 'w-7xl', 'max-w-4xl')
  width: { type: String, default: 'w-full' },
  // Alias (si prefieres usar :with="..." como prop)
  with: { type: String, default: '' }
})

const tableWidth = computed(() => props.with || props.width)

// helper para detectar simple contenido HTML (para botones / badges pasados desde la vista)
const isHTML = (v: any) =>
  typeof v === 'string' && /<\/?[a-z][\s\S]*>/i.test(v)

</script>

<template>
  <div class="overflow-x-auto shadow-md sm:rounded-lg ">
    <table :class="`${tableWidth} table-fixed min-w-full border-collapse rounded-lg`">
      <!-- Cabecera: mantengo tus estilos con Tailwind -->
      <thead class="text-md text-sky-900 border-b-2 border-purple-400 bg-purple-700 shadow-md shadow-purple-400">
        <tr>
          <th
            v-for="(h, i) in headers"
            :key="i"
            class="p-5 text-md text-left font-medium font-Outfit text-sky-50"
          >
            {{ typeof h === 'object' ? h.label : h }}
          </th>
        </tr>
      </thead>

      <!-- Cuerpo -->
      <tbody>
        <!-- Estado vacío -->
        <tr v-if="items.length === 0">
          <td :colspan="headers.length" class="p-6 text-center text-sm text-gray-500">
            Datos no encontrados
          </td>
        </tr>

        <!-- Filas de datos -->
        <tr
          v-for="(item, rowIndex) in items"
          :key="rowIndex"
          class="border-b-2 border-gray-200 bg-white hover:bg-gray-50"
        >
          <td
            v-for="(h, colIndex) in headers"
            :key="colIndex"
            class="px-5 py-4 whitespace-normal align-top font-Outfit text-sky-900"
          >
            <!-- Si header es objeto usamos su key -->
            <template v-if="typeof h === 'object'">
              <span v-if="isHTML(item[h.key])" v-html="item[h.key]"></span>
              <span v-else>{{ item[h.key] }}</span>
            </template>

            <!-- Si header es string intentamos key minúscula o el nombre tal cual -->
            <template v-else>
              <span v-if="isHTML(item[(h as string).toLowerCase()])" v-html="item[(h as string).toLowerCase()]"></span>
              <span v-else-if="item[(h as string).toLowerCase()] !== undefined">{{ item[(h as string).toLowerCase()] }}</span>
              <span v-else-if="isHTML(item[h])" v-html="item[h]"></span>
              <span v-else>{{ item[h] }}</span>
            </template>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>