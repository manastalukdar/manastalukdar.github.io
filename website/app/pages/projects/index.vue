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
          <!--eslint-disable-next-line vue/no-v-html-->
          <div class="pl-2 pb-2 markdown-content" v-html="projects" />
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
import fm from 'front-matter'
import mdit from 'markdown-it'
import projectsMd from './projects.md?raw'
import breadcrumbs from '../../components/breadcrumbs'
import { useNavigationStore } from '@/stores/Navigation'
import { useGlobalDataStore } from '@/stores/GlobalData'
import getTargetBlankLinkRender from '~/utils/markdownRenderHelpers.ts'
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
const md = new mdit({ html: true, linkify: true, typographer: true })
getTargetBlankLinkRender(md)
// ponytail: static import so the list is in prerendered HTML (SEO), unlike computedAsync pages
const projects = md.render(fm(projectsMd).body)
</script>
