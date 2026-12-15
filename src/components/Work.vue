<script setup lang="ts">
import Segment from "@/components/Segment.vue";
import Link from "@/components/Link.vue";
import SegmentLead from "./SegmentLead.vue";
import { Skill } from "@/enums/skill";
import Skills from "./Skills.vue";
</script>

<template>
  <div class="work">
    <div class="container">
      <section class="columns">
        <div class="columns__column">
          <Segment
            title="Senior full-stack developer"
            content="Ksyos"
            subtitle="October 2022 - December 2026"
            href="https://www.ksyos.nl/"
            target="_blank"
          >
            <Skills
              :labels="[
                Skill.Typescript,
                Skill.PostgreSQL,
                Skill.React,
                Skill.Aws,
                Skill.Fhir,
                Skill.Docker,
                Skill.Terraform,
                Skill.CiCd,
                Skill.AiEngineering,
                Skill.UnitTesting,
                Skill.IntegrationTesting,
                Skill.E2ETesting,
                Skill.Scrum,
              ]"
            />
            <ul>
              <li>
                <SegmentLead>Authorization system</SegmentLead>
                Added a fine-grained authorization system across the medical
                platform for healthcare professionals and staff.
              </li>
              <li>
                <SegmentLead>Patient privacy</SegmentLead>
                Achieved
                <Link
                  href="https://www.nen.nl/nen-7513-2024-nl-329182"
                  target="_blank"
                  >NEN 7513</Link
                >
                patient privacy compliance by implementing scalable access
                logging across the medical platform, giving patients full
                visibility into data access.
              </li>
              <li>
                <SegmentLead>SAML SSO</SegmentLead> Set up multiple SAML SSO
                integrations to give healthcare professionals seamless access to
                partner platforms.
              </li>
              <li>
                <SegmentLead>Medical services</SegmentLead> Successfully
                developed and maintained medical services under tight deadlines.
              </li>
              <li>
                <SegmentLead>Testing</SegmentLead> Added a testing utility
                function to generate dummy users with specific permissions,
                simplifying unit and integration testing.
              </li>
              <li>
                <SegmentLead>Scrum Master</SegmentLead> Facilitated agile
                ceremonies, ensured adherence to Scrum practices, and helped the
                team continuously improve their processes.
              </li>
            </ul>
          </Segment>
          <Segment
            title="Senior full-stack developer / Software architect"
            content="SkillsTown (NCOI Group)"
            subtitle="March 2019 - September 2022"
            href="https://skillstown.com/"
            target="_blank"
          >
            <Skills
              :labels="[
                Skill.Php,
                Skill.Javascript,
                Skill.Typescript,
                Skill.CSharpDotNet,
                Skill.MySQL,
                Skill.MongoDB,
                Skill.Laravel,
                Skill.React,
                Skill.Vue,
                Skill.OpenIdConnect,
                Skill.Redis,
                Skill.Saml,
                Skill.OAuth,
                Skill.Aws,
                Skill.UnitTesting,
              ]"
            />
            <ul>
              <li>
                <SegmentLead>Interoperability</SegmentLead>
                Implemented
                <Link
                  href="https://en.wikipedia.org/wiki/Learning_Tools_Interoperability"
                  target="_blank"
                  >LTI 1.3</Link
                >
                to win the contract with
                <Link href="https://belastingdienst.nl/" target="_blank"
                  >Belastingdienst</Link
                >, the largest customer in the company's history.
              </li>
              <li>
                <SegmentLead>SAML SSO</SegmentLead>
                Automated the
                <Link
                  href="https://en.wikipedia.org/wiki/Security_Assertion_Markup_Language"
                  target="_blank"
                  >SAML SSO</Link
                >
                setup process, reducing implementation time from 8 hours to 10
                minutes.
              </li>
              <li>
                <SegmentLead>OpenID Connect SSO</SegmentLead>
                Added
                <Link
                  href="https://en.wikipedia.org/wiki/OpenID#OpenID_Connect_(OIDC)"
                  target="_blank"
                  >OpenID Connect</Link
                >
                capability to the platform to enable seamless single sign-on for
                users.
              </li>
              <li>
                <SegmentLead>Frontend</SegmentLead>
                Rewrote a popular yet unstable
                <Link href="https://svelte.dev/" target="_blank">Svelte</Link>
                application into a stable
                <Link href="https://reactjs.org/" target="_blank">React</Link>
                version.
              </li>
              <li>
                <SegmentLead>Security</SegmentLead>
                Located and fixed multiple
                <Link
                  href="https://en.wikipedia.org/wiki/Cross-site_scripting"
                  target="_blank"
                  >XSS vulnerabilities</Link
                >.
              </li>
              <li>
                <SegmentLead>Upgrade</SegmentLead> Upgraded the legacy platform
                from PHP 5 to PHP 7.
              </li>
              <li>
                <SegmentLead>LRS</SegmentLead>
                Implemented full
                <Link
                  href="https://en.wikipedia.org/wiki/Learning_Record_Store"
                  target="_blank"
                  >LRS</Link
                >
                capability across two existing educational platforms (PHP & C#
                .NET).
              </li>
              <li>
                <SegmentLead>WooCommerce</SegmentLead>
                Automated the ordering process between the learning platform and
                the
                <Link href="https://woocommerce.com/" target="_blank"
                  >WooCommerce</Link
                >
                webshop, increasing sales without manual intervention.
              </li>
            </ul>
          </Segment>
          <Segment
            title="Owner & full-stack developer"
            content="Monversa Web Development"
            subtitle="July 2013 - February 2019"
            href="https://web.archive.org/web/20180831062310/https://monversa.nl/"
            target="_blank"
          >
            <Skills
              :labels="[
                Skill.Php,
                Skill.Typescript,
                Skill.Javascript,
                Skill.MySQL,
                Skill.Laravel,
                Skill.WordPress,
                Skill.Moodle,
                Skill.UiUx,
                Skill.DigitalOcean,
              ]"
            />
            <ul>
              <li>
                <SegmentLead>CMS</SegmentLead> Designed and developed a custom
                Content Management System to simplify website management for
                non-technical clients.
              </li>
              <li>
                <SegmentLead>Servers</SegmentLead> Set up and maintained
                CentOS/Ubuntu, Apache/Nginx, PHP, and MySQL servers.
              </li>
              <li>
                <SegmentLead>WordPress</SegmentLead> Built multiple WordPress
                sites for small local businesses and non-profit organizations,
                including an award-winning website.
              </li>
              <li>
                <SegmentLead>Plugins</SegmentLead> Created several custom
                WordPress webshop plugins to simplify online store management.
              </li>
            </ul>
          </Segment>
          <Segment
            title="Full-stack developer"
            content="Innowijs"
            subtitle="June 2018 - December 2018"
            href="https://innowijs.nl/"
            target="_blank"
          >
            <Skills
              :labels="[
                Skill.Php,
                Skill.Javascript,
                Skill.MySQL,
                Skill.WordPress,
                Skill.Moodle,
                Skill.DigitalOcean,
              ]"
            />
            <ul>
              <li>
                <SegmentLead>Interactive tablet tour </SegmentLead> Developed an
                interactive tablet tour for children visiting a museum in The
                Hague.
              </li>
              <li>
                <SegmentLead>Online courses </SegmentLead>
                Added custom interactive features to
                <Link
                  href="https://articulate.com/360/storyline"
                  target="_blank"
                  >Articulate Storyline</Link
                >
                online courses to boost user engagement.
              </li>
              <li>
                <SegmentLead>Moodle</SegmentLead> Designed and developed a
                modern
                <Link href="https://moodle.org/" target="_blank">Moodle</Link>
                theme.
              </li>
              <li>
                <SegmentLead>Library plugin</SegmentLead> Created a custom
                online library WordPress plugin.
              </li>
              <li>
                <SegmentLead>Charity site</SegmentLead> Built a WordPress site
                for a local charity organization.
              </li>
            </ul>
          </Segment>
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped lang="scss">
.work {
  .container {
    padding: 1.5rem;
  }

  .columns__column {
    ul {
      font-size: 0.9375rem;
      margin: 0;

      li {
        margin-bottom: 0.25rem;

        &::marker {
          color: var(--blue-400);
        }
      }
    }

    p,
    ul {
      margin-bottom: 0.5rem;
    }
  }
}
</style>
