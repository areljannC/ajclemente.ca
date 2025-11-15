<script setup lang="ts">
import { defineProps } from 'vue';

const props = defineProps<{
	name: string;
}>();
</script>

<template>
	<div class="bg-gray-200 dark:bg-gray-700 transition-colors duration-200 px-2 py-1 rounded-full">
		<span class="text-sm">
			{{ props.name }}
		</span>
	</div>
</template>
