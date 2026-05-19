<script>
import HeaderSectionVue from './components/HeaderSection.vue'
import BodySectionVue from './components/BodySection.vue'
import FooterSectionVue from './components/FooterSection.vue'
export default {
  name: 'App',
  data() {
    return { product: 'shoes' }
  },
  methods: {
    buy() {
      console.log('Iam buying a product.')
    },
    addToCart() {
      console.log('Add to cart.')
    },
  },
  components: {
    HeaderSectionVue,
    BodySectionVue,
    FooterSectionVue
  },
}
</script>

<template>
  <div>
     <HeaderSectionVue/>
     <BodySectionVue/>
     <FooterSectionVue/>
  </div>
</template>

<style></style>
