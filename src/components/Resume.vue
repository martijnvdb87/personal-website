<script setup lang="ts">
import { ref, onMounted, onUnmounted, Ref } from "vue";
import Profile from "@/components/Profile.vue";
import Work from "@/components/Work.vue";
import Certificates from "@/components/Certificates.vue";
import Info from "@/components/Info.vue";
import QrCode from "@/components/QrCode.vue";
import Introduction from "@/components/Introduction.vue";
import Projects from "./Projects.vue";

const resume: Ref<HTMLElement | undefined> = ref();
const resumeDocument: Ref<HTMLElement | undefined> = ref();

onMounted((): void => {
  updateResumeContentScale();

  window.addEventListener("resize", updateResumeContentScale);
});

onUnmounted((): void => {
  window.removeEventListener("resize", updateResumeContentScale);
});

let updateResumeContentScaleTimeout: number = 0;

const updateResumeContentScale = (): void => {
  if (updateResumeContentScaleTimeout) {
    window.cancelAnimationFrame(updateResumeContentScaleTimeout);
  }

  updateResumeContentScaleTimeout = window.requestAnimationFrame(() => {
    if (
      !(
        resume.value instanceof HTMLElement &&
        resumeDocument.value instanceof HTMLElement
      )
    ) {
      return;
    }

    const resumeWidth = getComputedStyle(resume.value).getPropertyValue(
      "--resume-full-width",
    );

    const divTemplate = document.createElement("div");
    divTemplate.style.width = resumeWidth;
    document.body.append(divTemplate);

    const originalWidth = divTemplate.offsetWidth;
    divTemplate.remove();

    resume.value.style.setProperty(
      "--resume-content-scale",
      `${resumeDocument.value.offsetWidth / originalWidth}`,
    );
  });
};
</script>

<template>
  <div ref="resume" class="resume">
    <div ref="resumeDocument" class="resume__document">
      <div class="resume__document-content">
        <div class="resume__document-content-padding">
          <Profile />
          <QrCode />
          <Info />
          <Introduction />
          <hr />
          <h3>Work experience</h3>
          <Work />
          <hr />
          <h3>Certificates</h3>
          <Certificates />
        </div>
      </div>
    </div>
  </div>
</template>

<style lang="scss">
.resume {
  --resume-full-width: 315mm;
  --resume-aspect-ratio: 210 / 297;
  --resume-content-scale: 1;
  padding: 1rem 1rem 6rem 1rem;

  @media only screen and (min-width: 52rem) {
    padding: 2rem 2rem 6rem 2rem;
  }

  @media only screen and (min-width: 80rem) {
    padding: 3rem 3rem 6rem 3rem;
  }

  .resume__document {
    width: var(--resume-full-width);
    max-width: 100%;
    aspect-ratio: var(--resume-aspect-ratio);
    margin: auto;
    margin-bottom: -10rem;
    background-color: #ffffff;
    box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.05);
    overflow: hidden;
  }

  .resume__document-content {
    position: relative;
    width: var(--resume-full-width);
    aspect-ratio: var(--resume-aspect-ratio);
    transform: scale(var(--resume-content-scale));
    transform-origin: 0 0;
    overflow: hidden;
  }

  .resume__document-content-padding {
    padding: 3.25rem 3.75rem;
  }

  h3 {
    font-weight: 300;
    margin-bottom: 0.75rem;
    font-size: 1.25rem;
    line-height: 1.2;
  }

  hr {
    border: none;
    border-bottom: 0.0625rem solid var(--gray-200);
    margin-top: 0;
    margin-top: -0.5rem;
    margin-bottom: 1.25rem;
  }

  .segment {
    margin-bottom: 1.5rem;

    .segment__header {
      margin-bottom: 0.25rem;
    }

    ul {
      column-count: 2;
      gap: 0 3rem;
      padding-left: 1.5rem;

      li {
        margin-bottom: auto;
      }
    }
  }

  .link {
    color: var(--gray-700);
    font-weight: 400;
    text-underline-offset: 0.0625rem;
    text-decoration-thickness: 0.0625rem;

    svg {
      display: none;
    }
  }

  .profile {
    padding: 0;
    height: auto;
    margin-bottom: 1.5rem;

    .download-resume {
      display: none;
    }
  }

  .qr-code {
    position: absolute;
    top: 4rem;
    right: 4rem;

    .link {
      color: var(--gray-400);

      &:hover {
        color: var(--blue-500);
      }
    }
  }

  .introduction {
    margin-bottom: 0rem;

    .segment__header {
      display: none;
    }

    p {
      font-size: 0.9375rem;
      margin-bottom: 0rem;
    }
  }

  .info {
    column-count: 2;
    gap: 0rem;
    margin-bottom: 1rem;

    .segment {
      display: flex;
      gap: 0.5rem;
      margin-bottom: 0.125rem;
      align-items: baseline;
    }

    .segment__icon {
      display: none;
    }
  }

  .work,
  .certificates {
    .container {
      padding: 0;
      max-width: none;
    }

    .segment__icon {
      display: none;
    }
  }

  .work {
    .segment__header {
      margin-bottom: 0.375rem;
      align-items: baseline;

      .segment__subtitle {
        flex: auto;
      }
    }
  }

  .certificates {
    ul {
      display: none;
    }
    .columns__column {
      display: grid;
      grid-template-columns: 1fr 1fr;
    }

    .segment {
      margin-bottom: 0.75rem;
    }
  }

  .skills {
    padding-top: 0px;
  }
}
</style>
