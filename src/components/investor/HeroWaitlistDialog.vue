<template>
  <q-dialog
    :model-value="modelValue"
    class="hero-signup-dlg"
    no-refocus
    @update:model-value="$emit('update:modelValue', $event)"
    @before-hide="restorePageScroll()"
    @hide="restorePageScroll()"
  >
    <q-card flat bordered class="hero-signup-card column no-wrap">
      <q-card-section class="hs-dialog-header row items-start no-wrap q-pa-lg">
        <div class="col">
          <div class="hs-title text-h6 text-weight-bold">Join waitlist</div>
          <div class="hs-subtitle text-caption">
            {{ SITE.waitlist.intro }}
          </div>
        </div>
        <q-btn
          flat
          round
          dense
          icon="close"
          class="hs-close"
          aria-label="Close"
          v-close-popup
        />
      </q-card-section>

      <q-separator class="hs-sep" />

      <q-card-section class="hs-form-body q-px-lg q-pb-md column q-gutter-y-sm">
        <button
          type="button"
          class="hs-copy-field"
          :class="{ 'hs-copy-field--copied': copiedField === 'email' }"
          aria-label="Copy our email address"
          @click="copyField('email', SITE.contactEmail, 'Email')"
        >
          <span class="hs-copy-field__meta">
            <span class="hs-copy-field__label">Our email · click to copy</span>
            <span class="hs-copy-field__value">{{ SITE.contactEmail }}</span>
          </span>
          <q-icon
            :name="copiedField === 'email' ? 'check' : 'content_copy'"
            size="18px"
            class="hs-copy-field__icon"
          />
        </button>

        <button
          type="button"
          class="hs-copy-field"
          :class="{ 'hs-copy-field--copied': copiedField === 'subject' }"
          aria-label="Copy the email title"
          @click="copyField('subject', SITE.waitlist.subject, 'Email title')"
        >
          <span class="hs-copy-field__meta">
            <span class="hs-copy-field__label">Email title · click to copy</span>
            <span class="hs-copy-field__value">{{ SITE.waitlist.subject }}</span>
          </span>
          <q-icon
            :name="copiedField === 'subject' ? 'check' : 'content_copy'"
            size="18px"
            class="hs-copy-field__icon"
          />
        </button>

        <button
          type="button"
          class="hs-copy-field hs-copy-field--template"
          :class="{ 'hs-copy-field--copied': copiedField === 'template' }"
          aria-label="Copy the email template"
          @click="copyField('template', SITE.waitlist.template, 'Template')"
        >
          <span class="hs-copy-field__meta">
            <span class="hs-copy-field__label">Message template · click to copy</span>
            <span class="hs-copy-field__value hs-copy-field__value--pre">{{ SITE.waitlist.template }}</span>
          </span>
          <q-icon
            :name="copiedField === 'template' ? 'check' : 'content_copy'"
            size="18px"
            class="hs-copy-field__icon"
          />
        </button>
      </q-card-section>

      <q-card-actions align="right" class="q-px-lg q-pb-lg q-pt-sm">
        <q-btn flat no-caps rounded label="Cancel" class="hs-btn-cancel" v-close-popup />
        <q-btn
          unelevated
          no-caps
          rounded
          class="hs-btn-submit"
          label="I've joined"
          icon="how_to_reg"
          @click="confirmJoined"
        />
      </q-card-actions>
    </q-card>
  </q-dialog>
</template>

<script setup>
import { ref } from 'vue'
import { copyToClipboard, useQuasar } from 'quasar'
import { restorePageScroll } from 'src/composables/useDialogScrollRestore'
import { SITE } from 'src/constants/site'

defineProps({
  modelValue: { type: Boolean, required: true }
})

const emit = defineEmits(['update:modelValue'])

const $q = useQuasar()
const copiedField = ref('')
let copiedResetTimer = 0

async function copyField (field, value, label) {
  try {
    await copyToClipboard(value)
    copiedField.value = field
    window.clearTimeout(copiedResetTimer)
    copiedResetTimer = window.setTimeout(() => {
      copiedField.value = ''
    }, 1800)
    $q.notify({
      type: 'positive',
      message: `${label} copied`,
      position: 'top',
      timeout: 1800
    })
  } catch (error) {
    console.error(error)
    $q.notify({
      type: 'negative',
      message: `Could not copy ${label.toLowerCase()}.`,
      position: 'top'
    })
  }
}

function confirmJoined () {
  if (typeof window.gtag === 'function') {
    window.gtag('event', 'generate_lead')
  }
  emit('update:modelValue', false)
  $q.notify({
    type: 'positive',
    message: 'Thank you — we will add you as soon as we receive your email.',
    position: 'top'
  })
}
</script>

<style scoped>
@import './hero-signup-dialog.css';
</style>
