<script setup>
import AppLink from '../components/AppLink.vue'
import Icon from '../components/Icon.vue'
import WaveDivider from '../components/WaveDivider.vue'
import SectionLabel from '../components/SectionLabel.vue'
import SupplyChain from '../components/SupplyChain.vue'
import BrochureGateway from '../components/BrochureGateway.vue'
import QuotationBand from '../components/QuotationBand.vue'
import { products, certifications, principles, processSteps, catalogNote, CONTACT } from '../data/content.js'

const heroBg = new URL('../assets/images/hero-bg.webp', import.meta.url).href
const sealLabel = (cert) => cert.split(' ')[0]
</script>

<template>
  <section class="hero">
    <div class="hero__bg" :style="{ backgroundImage: `url(${heroBg})` }" />
    <div class="container hero__inner hero__inner--single">
      <div>
        <div class="eyebrow">Essential ingredients worldwide</div>
        <h1>Agar agar supplier and exporter, <em>sourced at origin in Asia</em></h1>
        <p class="hero__lead">HVP Ventures is an Indian trading company. We source food grade, bacteriological and technical agar agar (E406) from Asia and supply bulk orders to food manufacturers, laboratories and industrial buyers worldwide.</p>
        <div class="hero__actions">
          <AppLink to="contact" class="button button--light">Request a quotation<Icon name="arrow" /></AppLink>
          <AppLink to="products" class="button button--outline-light">View products</AppLink>
        </div>
      </div>
    </div>
    <WaveDivider />
  </section>

  <section class="section">
    <div class="container">
      <div class="section-head section-head--center">
        <SectionLabel>Our products</SectionLabel>
        <h2>Product catalogue</h2>
        <p>{{ catalogNote }}</p>
      </div>
      <div class="grid grid--4">
        <AppLink v-for="product in products" :key="product.title" :to="product.page" class="card">
          <div :class="['product-card__visual', 'product-card__visual--photo', product.tone]" :style="{ backgroundImage: `url(${product.image})` }"><Icon :name="product.icon" /><span>{{ product.tag }}</span></div>
          <div class="card__body">
            <h3>{{ product.title }}</h3>
            <p>{{ product.description }}</p>
            <h4 class="card__sub">Grades &amp; Blends</h4>
            <div class="chips"><span v-for="c in product.chips" :key="c" class="chip">{{ c }}</span></div>
            <span class="card__link">{{ product.link }}<Icon name="arrow" /></span>
          </div>
        </AppLink>
      </div>
    </div>
  </section>

  <section class="section section--tint" style="padding: clamp(40px, 5vw, 64px) 0">
    <div class="container split">
      <div>
        <SectionLabel>Why HVP Ventures</SectionLabel>
        <h2>Young house. Older discipline.</h2>
        <p class="lead" style="margin-top: 14px">HVP Ventures is an India-based hydrocolloids trading company. We are a young trading house, and we buy like a careful one: the specification comes first, samples come before commitment, and every lot arrives with its paperwork.</p>
        <ul class="check-list">
          <li v-for="[, title] in principles" :key="title"><Icon name="check" />{{ title }}</li>
        </ul>
      </div>
      <div class="grid grid--1">
        <article v-for="[icon, title, copy] in principles" :key="title" class="feature feature--inline">
          <span class="icon-badge"><Icon :name="icon" /></span>
          <div><h3>{{ title }}</h3><p>{{ copy }}</p></div>
        </article>
      </div>
    </div>
  </section>

  <section class="section section--aqua">
    <div class="container split">
      <div class="origin-panel">
        <h3>Bulk hydrocolloids on FOB and CIF terms</h3>
        <p>Products are sold as per the specifications.</p>
        <dl>
          <div><dt>Products</dt><dd>Agar, carrageenan, raw seaweed</dd></div>
          <div><dt>Sourcing</dt><dd>Established Asian supply markets</dd></div>
          <div><dt>Documents</dt><dd>COA with every lot</dd></div>
          <div><dt>Trade terms</dt><dd>FOB or CIF</dd></div>
          <div><dt>Buyers</dt><dd>Worldwide</dd></div>
        </dl>
      </div>
      <div>
        <SectionLabel>At origin</SectionLabel>
        <h2>Asian agar, carrageenan and raw seaweed sourced at origin</h2>
        <p style="margin-top: 14px">Our hydrocolloids are sourced across established Asian supply markets. We work with experienced manufacturers in Asia and supply buyers all over the world.</p>
        <p>Each lot is supplied with a certificate of analysis that states its specifications and details like gel strength, moisture and ash. Products are sold on FOB or CIF terms as per the specifications, so please <AppLink to="contact">request a quotation</AppLink> for current terms.</p>
      </div>
    </div>
  </section>

  <SupplyChain />

  <section class="section section--tint" style="padding: clamp(32px, 4vw, 48px) 0">
    <div class="container">
      <div class="section-head section-head--center" style="margin-bottom: 24px">
        <SectionLabel>Quality and documentation</SectionLabel>
        <h2>Certificates supplied with your order</h2>
      </div>
      <div class="certs">
        <div v-for="c in certifications" :key="c" class="cert">
          <span class="cert__seal"><strong>{{ sealLabel(c) }}</strong></span>
          <div><strong>{{ c }}</strong><small>Certificate on request</small></div>
        </div>
      </div>
      <p class="note" style="text-align: center; margin-top: 18px">Halal and kosher status is confirmed per product by a current certificate.</p>
    </div>
  </section>

  <section class="section">
    <div class="container">
      <div class="section-head section-head--center">
        <SectionLabel>How ordering works</SectionLabel>
        <h2>From brief to shipment</h2>
      </div>
      <ol class="steps">
        <li v-for="[number, title, copy] in processSteps" :key="number" class="step">
          <div class="step__num">{{ number }}</div>
          <h3>{{ title }}</h3>
          <p>{{ copy }}</p>
        </li>
      </ol>
    </div>
  </section>

  <BrochureGateway />

  <QuotationBand title="Begin with a specification." action-label="Request a quotation">
    We will place samples in your lab, with no obligation. Founder Harshvardhan Pandey · WhatsApp <AppLink :to="CONTACT.whatsappUrl">{{ CONTACT.whatsapp }}</AppLink> · <AppLink :to="`mailto:${CONTACT.email}`">{{ CONTACT.email }}</AppLink>
  </QuotationBand>
</template>
