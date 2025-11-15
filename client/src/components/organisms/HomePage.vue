<script setup lang="ts">
import Grid from '../molecules/Grid.vue';
</script>

<template>
	<Grid>
		<main class="w-full h-full flex flex-col">
			<section class="m-auto flex flex-col justify-center items-center text-center">
				<h1 class="text-4xl font-bold">Hi, I'm AJ.</h1>
				<p class="text-xl">I write code without the slop.</p>
				<ul class="flex gap-4" role="list">
					<li role="listitem">
						<a class="text-lg underline text-blue-400 hover:text-blue-500" href="/blog">Blog</a>
					</li>
					<li role="listitem">
						<a class="text-lg underline text-blue-400 hover:text-blue-500" href="/projects">Projects</a>
					</li>
					<li role="listitem">
						<a class="text-lg underline text-blue-400 hover:text-blue-500" href="/experience">Experience</a>
					</li>
					<li role="listitem">
						<a class="text-lg underline text-blue-400 hover:text-blue-500" href="/about">About</a>
					</li>
				</ul>
			</section>
		</main>
	</Grid>
</template>