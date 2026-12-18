<script setup>
import DocLayout from "@/components/DocLayout.vue";
import html from "@/content/aipolicy.html?raw";
</script>

<template>
  <DocLayout
    title="AI Policy"
    lead="This document describes how the Jule project treats AI-assisted contributions.
	It applies to everything submitted to the project, including pull requests, issues, discussions, code reviews,
	documentation, and any other form of contribution."
    :html="html"
  />
</template>
