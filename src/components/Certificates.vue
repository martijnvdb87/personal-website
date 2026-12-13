<script setup lang="ts">
import Segment from "@/components/Segment.vue";
</script>

<template>
  <div class="certificates">
    <div class="container">
      <section class="columns">
        <div class="columns__column">
          <Segment
            title="Ultimate AWS Certified Solutions Architect Associate"
            subtitle="Udemy (2026)"
          />
          <Segment
            title="Programming in C# (MOC20483)"
            subtitle="Microsoft Certificate (2021)"
          >
            <ul>
              <li>C# Fundamentals</li>
              <li>C# Object Programming</li>
              <li>C# .NET Developer</li>
            </ul>
          </Segment>
          <Segment
            title="Symfony API Platform with React Full Stack Masterclass"
            subtitle="Udemy (2020)"
          />
          <Segment
            title="Node.js, Express, MongoDB & More: The Complete Bootcamp"
            subtitle="Udemy (2020)"
          />
          <Segment title="Vue - The Complete Guide" subtitle="Udemy (2019)" />
          <Segment title="React - The Complete Guide" subtitle="Udemy (2019)" />
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped lang="scss">
.certificates {
  .container {
    padding: 1.5rem;
  }

  .columns__column {
    ul {
      font-size: 0.9375rem;
      margin: 0;

      li {
        margin-bottom: 0.25rem;

        strong {
          color: var(--blue-400);
          font-weight: 500;
        }

        &::marker {
          color: var(--blue-400);
        }
      }
    }

    p,
    ul {
      margin-bottom: 2rem;
    }
  }
}
</style>
