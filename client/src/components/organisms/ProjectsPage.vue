<script setup lang="ts">
import Grid from '../molecules/Grid.vue';
import Tag from '../atoms/Tag.vue';

const projects = [
	{
		name: "gitlo.app",
		description: "lorem ipsum dolor sit amet consectetur adipisicing elit.",
		link: "",
		repository: "",
		tags: ["Vue 3", "Nuxt 3", "Tailwind CSS", "TypeScript"],
	},
	{
		name: "temp.chat",
		description: "A personal blog platform with Markdown support.",
		link: "https://github.com/example/beta-blog",
		repository: "https://github.com/example/beta-blog",
		tags: ["Astro", "Markdown", "Blog"],
	},
];</script>

<template>
	<Grid>
		<main class="w-full h-full flex flex-col">
			<section class="m-auto flex flex-col justify-center items-center gap-4 text-center">
				<h1 class="text-4xl font-bold">lorem ipsum</h1>
				<ul class="flex flex-col gap-4">
					<li v-for="project in projects" :key="project.name">
						<article class="flex flex-col items-start p-4 border rounded-md">
							<h2 class="text-2xl font-semibold">
								<a
									v-if="project.link"
									:href="project.link"
									class="underline text-blue-400 hover:text-blue-500"
								>
									{{ project.name }}
								</a>
								<span v-else>{{ project.name }}</span>
							</h2>
							<p class="text-lg">{{ project.description }}</p>
							<ul class="flex gap-2 justify-center mt-2">
								<li v-for="tag in project.tags" :key="tag">
									<Tag :name="tag" />
								</li>
							</ul>
						</article>
					</li>
				</ul>
			</section>
		</main>
	</Grid>

</template>