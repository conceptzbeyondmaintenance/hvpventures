<script setup>
import PageHero from '../components/PageHero.vue'
import SectionLabel from '../components/SectionLabel.vue'
import BrochureGateway from '../components/BrochureGateway.vue'
import QuotationBand from '../components/QuotationBand.vue'
import { ABOUT_IMAGE, aboutFeatures } from '../data/content.js'
</script>

<template>
  <PageHero label="About HVP Ventures" lead="HVP Ventures is an India-based hydrocolloids trading company. We are a young trading house, and we buy like a careful one: the specification comes first, samples come before commitment, and every lot arrives with its paperwork.">
    Young house. Older discipline.
  </PageHero>

  <section class="section" style="padding: clamp(44px, 6vw, 68px) 0">
    <div class="container grid grid--2">
      <article v-for="([label, title, copy], i) in aboutFeatures" :key="label" class="feature">
        <span class="feature__num">0{{ i + 1 }} | {{ label }}</span>
        <h3 style="margin-top: 12px">{{ title }}</h3>
        <p>{{ copy }}</p>
      </article>
    </div>
  </section>

  <section class="section section--tint" style="padding: clamp(44px, 6vw, 68px) 0">
    <div class="container split">
      <img class="photo" :src="ABOUT_IMAGE" alt="Seaweed farmer carrying the harvest at sunset" width="1200" height="800" loading="lazy" decoding="async" />
      <div>
        <SectionLabel>At origin</SectionLabel>
        <h2>Asian agar, carrageenan and raw seaweed sourced at origin.</h2>
        <p style="margin-top: 14px">Our hydrocolloids are sourced across established Asian supply markets. We work with experienced manufacturers in Asia and supply buyers all over the world.</p>
        <p>Each lot is supplied with a certificate of analysis that states its specifications and details like gel strength, moisture and ash. Products are sold on FOB or CIF terms as per the specifications.</p>
      </div>
    </div>
  </section>

  <BrochureGateway />

  <QuotationBand title="Begin with a specification." action-label="Request a quotation">
    We will place samples in your lab, with no obligation.
  </QuotationBand>
</template>
