<template>
  <v-container>
    <breadcrumbs :breadcrumbs="breadcrumbsData" />
    <p />
    <v-row>
      <v-col cols="12">
        <v-card color="cardColor" class="pa-8" raised elevation="8" style="height: 100%">
          <v-row class="text-h6 px-3 py-3 page-header justify-center">
            <h1>{{ projectsText }}</h1>
          </v-row>
          <p />
          <p class="pl-2 pb-4">{{ intro }}</p>
          <v-row>
            <v-col v-for="project in projects" :key="project.name" cols="12" md="6">
              <v-card class="fill-height d-flex flex-column" variant="outlined">
                <a :href="project.url" target="_blank" rel="noopener">
                  <img class="project-preview" :src="project.preview" :alt="project.name + ' preview'" width="1280" height="640" loading="lazy">
                </a>
                <v-card-title class="d-flex align-center">
                  <img class="project-logo mr-3" :src="project.logo" alt="" width="32" height="32" loading="lazy">
                  <a :href="project.url" target="_blank" rel="noopener">{{ project.name }}</a>
                </v-card-title>
                <v-card-text class="flex-grow-1">
                  <p class="pb-2">{{ project.summary }}</p>
                  <ul class="pl-4">
                    <li v-for="feature in project.features" :key="feature">{{ feature }}</li>
                  </ul>
                </v-card-text>
                <v-card-actions class="flex-wrap">
                  <v-btn v-for="link in project.links" :key="link.text" :href="link.href" target="_blank" rel="noopener" variant="text">
                    <TreeShakenIcon :icon="link.icon" class="mr-1" />
                    {{ link.text }}
                  </v-btn>
                </v-card-actions>
              </v-card>
            </v-col>
          </v-row>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
import breadcrumbs from '../../components/breadcrumbs'
import { useNavigationStore } from '@/stores/Navigation'
import { useGlobalDataStore } from '@/stores/GlobalData'
import TreeShakenIcon from '@/components/TreeShakenIcon.vue'
const navigationStore = useNavigationStore()
const globalDataStore = useGlobalDataStore()
const baseUrl = useRuntimeConfig().public.baseUrl
const { projectsText, projectsPath } = navigationStore.projects
const title = projectsText + ' || ' + globalDataStore.appOwner
const description = 'Products built by ' + globalDataStore.appOwner + '.'
const url = baseUrl + projectsPath
const breadcrumbsData = [
  { title: 'Home', disabled: false, href: '/', exact: true },
  { title: projectsText, disabled: false, href: projectsPath, exact: true },
]
const breadcrumbsStructuredData = {
  '@context': 'http://schema.org',
  '@type': 'BreadcrumbList',
  itemListElement: breadcrumbsData.map((item, index) => ({
    '@type': 'ListItem',
    position: index + 1,
    item: { '@id': baseUrl + item.href, name: item.title },
  })),
}
useHead({
  title: title,
  meta: [
    { hid: 'description', name: 'description', content: description },
    { hid: 'apple-mobile-web-app-title', name: 'apple-mobile-web-app-title', content: title },
    { hid: 'og-title', name: 'og:title', property: 'og:title', content: title },
    { hid: 'og-url', name: 'og:url', property: 'og:url', content: url },
    { hid: 'og-description', name: 'og:description', property: 'og:description', content: description },
  ],
  link: [{ rel: 'canonical', href: url }],
  __dangerouslyDisableSanitizers: ['script'],
  script: [{ innerHTML: JSON.stringify(breadcrumbsStructuredData), type: 'application/ld+json' }],
})
// Images and logos load from each product's own site (not copied here)
const intro = 'Some personal projects I am currently focussing on, when I can.'
const links = (url) => [
  { text: 'Website', href: url, icon: 'mdi-open-in-new' },
  { text: 'Docs', href: url + 'docs/', icon: 'mdi-book-open-variant' },
  { text: 'Getting started', href: url + 'docs/user/getting-started/', icon: 'mdi-rocket-launch' },
]
const projects = [
  {
    name: 'VajraDB',
    url: 'https://vajradb.github.io/',
    logo: 'https://vajradb.github.io/assets/logo-small.svg',
    preview: 'https://vajradb.github.io/assets/social-preview.png',
    summary: 'AI-ready industrial data infrastructure on an open-format historian foundation. Free to run, with your data in open formats.',
    features: [
      'Error-bounded or lossless storage per tag, in open Parquet or Vortex files',
      'MQTT (Unified Namespace, Sparkplug B), OPC UA and Modbus connectors',
      'SQL over Arrow Flight SQL, plus an HTTP query API',
      'MCP endpoint so AI agents can find tags and run queries',
    ],
    links: links('https://vajradb.github.io/'),
  },
  {
    name: 'Trailboss',
    url: 'https://trailboss-ai.github.io/',
    logo: 'https://trailboss-ai.github.io/assets/mark.svg',
    preview: 'https://trailboss-ai.github.io/assets/social-preview.png',
    summary: 'Drive your coding-agent herd: watch, recover, run. For Claude Code, Codex, Gemini CLI, Copilot CLI, opencode and pi.',
    features: [
      'Live view of which agents are running where, and which need you',
      'Tasks in their own git worktree, merged when you accept them',
      'Resume sessions after a reboot, and checkpoints to go back to',
      'Cost and plan usage at API-equivalent prices',
    ],
    links: links('https://trailboss-ai.github.io/'),
  },
]
</script>

<style scoped>
.project-preview {
  display: block;
  width: 100%;
  height: auto;
}
</style>
