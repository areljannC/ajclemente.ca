<script setup lang="ts">
import Grid from '../molecules/Grid.vue';
</script>

<template>
	<Grid>
		<main class="w-full h-full flex flex-col">
			<section class="m-auto flex flex-col justify-center items-center text-center gap-4">
				<h1 class="text-4xl font-bold">404</h1>
				<p class="text-xl">Sorry, the page you are looking for could not be found.</p>
				<p>Redirecting you to the <a class="underline text-blue-400 hover:text-blue-500" href="/">home page</a> in 5 seconds...</p>
			</section>
		</main>
	</Grid>
</template>