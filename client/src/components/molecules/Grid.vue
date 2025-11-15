<script setup lang="ts">
import { useSlots } from 'vue';

const slots = useSlots();

const baseClasses = 'grid gap-4';
const smClasses = 'grid-cols-1 px-4'
const mdClasses = 'md:grid-cols-6 md:px-6';
const lgClasses = 'lg:grid-cols-8 lg:px-8';
</script>

<template>
	<div :class="[baseClasses, smClasses, mdClasses, lgClasses]">
		<div v-if="slots.left"
			class="hidden md:block w-full min-h-screen md:col-span-1 md:col-start-1 lg:col-span-2 lg:col-start-1">
			<slot name="left" />
		</div>
		<div class="w-full min-h-screen md:col-span-4 md:col-start-2 lg:col-span-4 lg:col-start-3">
			<slot />
		</div>
		<div v-if="slots.right"
			class="hidden md:block w-full min-h-screen md:col-span-1 md:col-start-6 lg:col-span-2 lg:col-start-7">
			<slot name="right" />
		</div>
	</div>
</template>