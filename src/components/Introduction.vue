<script setup lang="ts">
import Segment from "@/components/Segment.vue";
import Link from "./Link.vue";
</script>

<template>
  <div class="introduction">
    <Segment title="Introduction" icon="user">
      <p>
        Senior full-stack developer from the Netherlands with over 25 years of
        experience building web applications. Specialized in building scalable
        and maintainable applications mainly using TypeScript, PHP, and SQL.
        Professional work experience digitalizing the medical and educational
        sectors. Delivered products and solutions for
        <Link href="https://belastingdienst.nl/" target="_blank"
          >Belastingdienst</Link
        >, <Link href="https://www.ns.nl/" target="_blank">NS</Link>,
        <Link href="https://www.zorgdomein.nl/" target="_blank">ZorgDomein</Link
        >,
        <Link href="https://www.brabant.nl/" target="_blank"
          >Provincie Noord-Brabant</Link
        >
        and various other organizations and municipalities.
      </p>
    </Segment>
  </div>
</template>

<style scoped lang="scss">
strong {
  font-weight: 575;
}
</style>
