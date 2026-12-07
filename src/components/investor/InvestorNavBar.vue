<template>
  <q-header
    class="investor-header"
    :elevated="!isDonatePage"
    reveal
    :reveal-offset="80"
  >
    <div class="header-glow" aria-hidden="true" />

    <q-toolbar class="toolbar-inner q-px-md q-py-sm">
      <div class="toolbar-start row items-center">
      <router-link to="/" class="brand-link row items-center no-wrap">
        <img
          class="brand-icon"
          :src="brandIconUrl"
          width="36"
          height="36"
          alt=""
          decoding="async"
        />
        <span class="brand-text text-weight-bold">{{ SITE.projectName }}</span>
      </router-link>

      <q-btn
        flat round icon="menu" class="mobile-menu-btn"
        aria-label="Open navigation menu"
      >
        <q-menu anchor="bottom right" self="top right" class="ai-features-menu">
          <q-list class="ai-features-list" aria-label="Site navigation">
            <q-item v-for="item in [...nav, ...tailNav]" :key="item.to"
              v-close-popup clickable :to="item.to" class="ai-feature-item"
              :class="{ 'ai-feature-item--active': isActive(item.to) }">
              <q-item-section>{{ item.label }}</q-item-section>
            </q-item>
            <q-separator dark class="q-my-sm" />
            <q-item-label header class="text-grey-4">Details</q-item-label>
            <q-item v-for="item in detailsNav" :key="item.to"
              v-close-popup clickable :to="item.to" class="ai-feature-item"
              :class="{ 'ai-feature-item--active': isActive(item.to) }">
              <q-item-section>{{ item.label }}</q-item-section>
            </q-item>
            <q-item-label header class="text-grey-4">AI Features</q-item-label>
            <q-item v-for="item in aiFeatures" :key="item.to"
              v-close-popup clickable :to="item.to" class="ai-feature-item"
              :class="{ 'ai-feature-item--active': isFeatureActive(item) }">
              <q-item-section>{{ item.label }}</q-item-section>
            </q-item>
          </q-list>
        </q-menu>
      </q-btn>

      <nav class="nav-pills row items-center no-wrap q-gutter-xs">
        <q-btn
          v-for="item in nav"
          :key="item.to"
          flat
          dense
          no-caps
          rounded
          class="nav-btn"
          :class="{ 'nav-btn--active': isActive(item.to) }"
          :to="item.to"
        >
          {{ item.label }}
        </q-btn>

        <q-btn-dropdown
          flat
          dense
          no-caps
          rounded
          auto-close
          dropdown-icon="expand_more"
          class="nav-btn ai-features-btn"
          :class="{ 'nav-btn--active': isDetailsActive }"
          content-class="ai-features-menu"
        >
          <template #label>
            Details
          </template>

          <q-list dense class="ai-features-list">
            <q-item v-for="item in detailsNav" :key="item.to" clickable :to="item.to"
              class="ai-feature-item" :class="{ 'ai-feature-item--active': isActive(item.to) }">
              <q-item-section>{{ item.label }}</q-item-section>
            </q-item>
            <q-separator dark class="q-my-sm" />
            <q-item-label header class="text-grey-4">AI Features</q-item-label>
            <q-item
              v-for="item in aiFeatures"
              :key="item.label"
              clickable
              :to="item.to"
              class="ai-feature-item"
              :class="{ 'ai-feature-item--active': isFeatureActive(item) }"
            >
              <q-item-section>
                <q-item-label>{{ item.label }}</q-item-label>
              </q-item-section>
            </q-item>
          </q-list>
        </q-btn-dropdown>

        <q-btn
          v-for="item in tailNav"
          :key="item.to"
          flat
          dense
          no-caps
          rounded
          class="nav-btn"
          :class="{ 'nav-btn--active': isActive(item.to) }"
          :to="item.to"
        >
          {{ item.label }}
        </q-btn>
      </nav>
      </div>
    </q-toolbar>
  </q-header>
</template>

<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import brandIconUrl from 'src/assets/app-icon.svg'
import { SITE } from 'src/constants/site'

const route = useRoute()
const isDonatePage = computed(() => route.name === 'investor-donate')

const nav = [
  { to: '/project-description', label: 'Project Description' }
]

const tailNav = [
  { to: '/careers', label: 'Careers', icon: 'work' },
  { to: '/future', label: 'Invest in us', icon: 'savings' }
]

const detailsNav = [
  { to: '/education', label: 'Education' },
  { to: '/community', label: 'Community' }
]

const aiFeatures = [
  {
    to: '/ai-groups',
    label: 'AI grouping',
    icon: 'hub'
  },
  {
    to: '/explain-fragment',
    matches: ['/explain-fragment', '/save-ai-note'],
    label: 'Tree of AI explanation',
    icon: 'psychology_alt'
  },
  {
    to: '/research-mentor',
    label: 'AI research mentor',
    icon: 'school'
  }
]

const isDetailsActive = computed(() => detailsNav.some((item) => isActive(item.to)) || aiFeatures.some((item) => isFeatureActive(item)))

function isFeatureActive (item) {
  return (item.matches || [item.to]).some((path) => isActive(path))
}

function isActive (path) {
  return route.path === path || route.path === `${path}/`
}
</script>

<style scoped>
.investor-header {
  position: relative;
  overflow-x: clip;
  background: linear-gradient(
    120deg,
    rgba(26, 44, 51, 0.98) 0%,
    rgba(19, 48, 49, 0.97) 42%,
    rgba(15, 36, 42, 0.98) 100%
  );
  backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(11, 195, 171, 0.22);
}
.header-glow {
  position: absolute;
  inset: 0;
  pointer-events: none;
  background: radial-gradient(
    120% 80% at 12% 0%,
    rgba(11, 195, 171, 0.22) 0%,
    rgba(3, 117, 204, 0.12) 35%,
    transparent 58%
  );
  animation: header-shimmer 8s ease-in-out infinite alternate;
}
@keyframes header-shimmer {
  from {
    opacity: 0.55;
    transform: translateX(0);
  }
  to {
    opacity: 1;
    transform: translateX(12px);
  }
}
.toolbar-inner {
  position: relative;
  z-index: 1;
  max-width: min(1200px, 100%);
  margin: 0 auto;
  width: 100%;
  justify-content: flex-start;
  overflow-x: clip;
}
.toolbar-start {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  min-width: 0;
  max-width: 100%;
  flex: 1 1 auto;
  gap: 0.75rem 1rem;
}
.mobile-menu-btn {
  display: none;
  flex-shrink: 0;
  color: var(--site-text-body);
}

.nav-pills {
  margin-left: 0;
  min-width: 0;
  flex: 1 1 auto;
}
.brand-link {
  text-decoration: none;
  color: inherit;
  gap: 10px;
  flex-shrink: 0;
}
.brand-icon {
  display: block;
  flex-shrink: 0;
  width: 36px;
  height: 36px;
  border-radius: 10px;
  object-fit: contain;
  box-shadow: 0 0 18px rgba(11, 195, 171, 0.35);
}
.brand-text {
  font-size: 1.35rem;
  letter-spacing: 0.04em;
  background: linear-gradient(90deg, #ffffff 0%, #d8faf4 40%, #7dd3fc 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}
.nav-btn {
  color: rgba(255, 255, 255, 0.9);
  font-weight: 600;
  padding: 6px 14px;
  transition:
    color 0.2s ease,
    background 0.2s ease,
    box-shadow 0.2s ease;
}
.nav-btn:hover {
  color: #fff;
  background: rgba(11, 195, 171, 0.12);
}
.nav-btn--active {
  color: #133031 !important;
  background: linear-gradient(135deg, #ccfbf1 0%, #5eead4 100%) !important;
  box-shadow: 0 8px 28px rgba(3, 117, 204, 0.28);
}
:global(.ai-features-menu) {
  border: 1px solid rgba(94, 234, 212, 0.24);
  border-radius: 8px;
  background:
    linear-gradient(145deg, rgba(15, 55, 56, 0.98), rgba(10, 24, 28, 0.98)),
    #0a181c;
  box-shadow: 0 18px 48px rgba(3, 117, 204, 0.22);
}

:global(.ai-features-list) {
  min-width: 250px;
  padding: 6px;
}

:global(.ai-feature-item) {
  border-radius: 6px;
  color: rgba(255, 255, 255, 0.92);
}

:global(.ai-feature-item:hover),
:global(.ai-feature-item--active) {
  background: rgba(11, 195, 171, 0.14);
}

@media (min-width: 1024px) {
  .toolbar-start {
    flex-wrap: nowrap;
    gap: 2rem;
    justify-content: space-between;
  }

  .nav-pills {
    flex: 0 1 auto;
    flex-shrink: 1;
  }
}

@media (max-width: 1023px) {
  .toolbar-start {
    flex-wrap: nowrap;
    justify-content: space-between;
    gap: 0.5rem;
  }

  .mobile-menu-btn {
    display: inline-flex;
    margin-left: auto;
    min-width: 44px;
    min-height: 44px;
  }

  .nav-pills {
    display: none;
  }

  .brand-link {
    min-width: 0;
    flex-shrink: 1;
  }

  .brand-text {
    white-space: nowrap;
  }
}

@media (max-width: 599px) {
  .nav-btn {
    font-size: 16px;
    padding: 4px 8px;
  }
  .brand-text {
    font-size: clamp(0.9rem, 4vw, 1.1rem);
    letter-spacing: 0.01em;
  }
}
</style>
