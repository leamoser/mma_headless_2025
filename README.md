# Headless CMS 2025 Snippets

![Static Badge](https://img.shields.io/badge/Angepasst_am-14.11.2025-ffca3a)
![Static Badge](https://img.shields.io/badge/Fach-Major_Media_Applications-489fb5)

> Bausteine zum kopieren für das Modul "Headless CMS"

### 1
```js
devServer: {
    https: {
      key: './localhost-key.pem',
      cert: './localhost.pem',
    },
  },
```

### 2
```bash
npm install tailwindcss @tailwindcss/vite
```

### 3
```js
import tailwindcss from "@tailwindcss/vite";
export default defineNuxtConfig({
  compatibilityDate: "2025-07-15",
  devtools: { enabled: true },
  vite: {
    plugins: [
      tailwindcss(),
    ],
  },
});
```

### 4 
```js
modules: [
    [
        '@storyblok/nuxt',
        {
            accessToken: process.env.STORYBLOK_KEY,
            apiOptions: {
                region: 'eu',
            },
        }
    ]
]
runtimeConfig: {
    public: {
        storyblok_version: process.env.STORYBLOK_VERSION
    }
}
```

### 5
```vue
<script setup>
	const config = useRuntimeConfig()
	const { story } = await useAsyncStoryblok('home', {
		lazy: false,
		deep: true,
	  api: {
	    version: config.public.storyblok_version,
	  },
	});
</script>

<template>
  <mark>index.vue</mark>
</template>

// dann ersetzen | S9
<div class="p-4 border border-black">
	<mark>index.vue</mark>
	<StoryblokComponent v-if="story" :blok="story.content" />
</div>
```

### 6
```js
const { story } = await useAsyncStoryblok('home', {
  lazy: false,
  deep: true,
  api: {
    version: config.public.storyblok_version,
    resolve_relations: 'overviewTestimonials.testimonials'
  },
  bridge: {
    resolveRelations: ['overviewTestimonials.testimonials'],
    forceReload: true,
  }
});
```

### 7
```js
const config = useRuntimeConfig()
const route = useRoute();

const { slug } = route.params;
const extendables = ['overviewTestimonials.testimonials'];

const { story } = await useAsyncStoryblok(slug && slug.length > 0 ? slug.join('/') : 'home', {
    lazy: false,
    deep: true,
    api: {
        version: config.public.storyblok_version,
        resolve_relations: extendables.toString()
    },
    bridge: {
        resolveRelations: extendables,
        forceReload: true,
    }
});
```
