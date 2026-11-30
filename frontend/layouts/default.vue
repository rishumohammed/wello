<template>
  <div class="app-shell">
    <!-- Desktop Sidebar -->
    <aside class="app-sidebar">
      <div class="sidebar-logo">
        <NuxtLink to="/" class="sidebar-logo-link flex items-center text-decoration-none">
          <img src="~/assets/logo.png" alt="Wello" class="h-8 w-auto object-contain" />
        </NuxtLink>
      </div>

      <nav class="sidebar-nav">
        <NuxtLink
          v-for="item in visibleNavItems"
          :key="item.to"
          :to="item.to"
          class="nav-item"
          :class="{ active: isActive(item) }"
          :id="`nav-${item.id}`"
        >
          <component :is="item.icon" class="nav-icon" />
          <span class="nav-label">{{ item.label }}</span>
        </NuxtLink>
      </nav>
    </aside>

    <!-- Main area -->
    <div class="app-main">
      <!-- Sticky Support Impersonation Banner -->
      <div
        v-if="authStore.user?.isImpersonation"
        class="bg-amber-600 text-white px-4 py-2 text-xs flex items-center justify-between shadow-sm z-50 sticky top-0"
        id="support-impersonation-banner"
        style="background-color: #D97706; color: #FFFFFF;"
      >
        <div class="flex items-center gap-2">
          <span class="font-semibold">Support Impersonation Mode:</span>
          <span>You are viewing Wello as <strong>{{ authStore.user?.name }}</strong> ({{ authStore.user?.email }}). All actions are strictly <strong>Read-Only</strong>.</span>
        </div>
        <button
          type="button"
          @click="exitImpersonation"
          class="cursor-pointer"
          style="background: white; color: #78350F; border: none; border-radius: 4px; padding: 4px 10px; font-weight: 700;"
          id="exit-impersonation-btn"
        >
          Exit Impersonation →
        </button>
      </div>

      <!-- Topbar -->
      <header class="app-topbar">
        <div class="topbar-left">
          <NuxtLink to="/" class="topbar-mobile-logo text-decoration-none">
            <img src="~/assets/logo.png" alt="Wello" class="h-26 w-auto object-contain" />
          </NuxtLink>
        </div>
        <div class="topbar-right">
          <!-- SaaS 90-Day Trial Countdown & Pro Status Pill -->
          <TrialCountdownPill />

          <!-- Network / Offline status badge -->
          <OfflineBadge />

          <!-- In-App Notification Center Bell & Dropdown -->
          <NotificationCenter v-if="authStore.isAuthenticated" />

          <!-- Active timer pill -->
          <div
            v-if="store.activeTimer"
            class="quick-timer-pill running"
            @click="showTimerModal = true"
            id="topbar-timer-pill"
          >
            <span class="timer-running-indicator" :style="{ background: store.isTimerPaused ? '#F59E0B' : 'var(--color-success)' }"></span>
            <span class="fw-700">{{ store.timerDisplay() }}</span>
            <span class="text-tertiary">· {{ getTimerProject }}</span>
            <span v-if="store.isTimerPaused" class="badge badge-paused">Paused</span>
          </div>

          <!-- Auth state badge / action -->
          <div v-if="!authStore.isAuthenticated" class="flex items-center gap-1.5">
            <NuxtLink to="/login" class="btn btn-secondary btn-sm text-decoration-none text-xs h-34">Sign In</NuxtLink>
            <NuxtLink to="/register" class="btn btn-primary btn-sm text-decoration-none text-xs h-34">Register</NuxtLink>
          </div>
          <div v-else class="flex items-center gap-3 relative">
            <!-- Profile Dropdown Trigger -->
            <div ref="dropdownContainer" class="relative">
              <button
                type="button"
                @click.stop="showDropdown = !showDropdown"
                class="header-user-dropdown-btn"
                id="topbar-user-dropdown-trigger"
              >
                <div class="user-avatar-sm">
                  {{ displayAvatar }}
                </div>
                <div class="flex flex-col lh-tight text-left">
                  <span class="text-xs fw-600 text-primary">{{ displayName }}</span>
                  <span class="text-2xs text-tertiary fw-600">{{ displayEmail || 'Independent' }}</span>
                </div>
                <IconChevronDown :size="13" class="text-tertiary ml-0.5" />
              </button>

              <!-- Dropdown Menu Box -->
              <div
                v-if="showDropdown"
                class="profile-dropdown-menu animate-fade-in"
                @click.stop
              >
                <div class="p-3 border-b bg-off-white">
                  <div class="fw-700 text-xs text-primary">{{ displayName }}</div>
                  <div class="text-2xs text-tertiary mt-0.5 truncate">{{ displayEmail }}</div>
                </div>

                <div class="py-1.5">
                  <NuxtLink
                    v-if="authStore.isAdmin"
                    to="/admin"
                    @click="showDropdown = false"
                    class="dropdown-menu-item"
                  >
                    <IconShield :size="15" class="text-purple" />
                    <span class="fw-600 text-purple">Admin Console</span>
                  </NuxtLink>

                  <NuxtLink
                    to="/store"
                    @click="showDropdown = false"
                    class="dropdown-menu-item"
                    id="topbar-dropdown-store"
                  >
                    <IconPackage :size="15" class="text-purple" />
                    <span class="fw-600 text-purple">Wello Store</span>
                  </NuxtLink>

                  <NuxtLink
                    to="/settings"
                    @click="showDropdown = false"
                    class="dropdown-menu-item"
                    id="topbar-dropdown-settings"
                  >
                    <IconSettings :size="15" class="text-tertiary" />
                    <span>Settings & Profile</span>
                  </NuxtLink>

                  <NuxtLink
                    to="/help"
                    @click="showDropdown = false"
                    class="dropdown-menu-item"
                    id="topbar-dropdown-help"
                  >
                    <span class="text-sm">❓</span>
                    <span>Help & FAQ</span>
                  </NuxtLink>

                  <button
                    type="button"
                    @click="store.showFeedbackModal = true; showDropdown = false"
                    class="dropdown-menu-item text-left w-full"
                    id="topbar-dropdown-feedback"
                  >
                    <span class="text-sm">💬</span>
                    <span>Send Feedback</span>
                  </button>
                </div>

                <div class="border-t py-1.5 bg-danger-subtle">
                  <button
                    type="button"
                    @click="handleLogout"
                    class="dropdown-menu-item text-danger fw-600"
                    id="topbar-dropdown-signout"
                  >
                    <IconLogOut :size="15" class="text-danger" />
                    <span>Sign Out</span>
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </header>

      <!-- Page content -->
      <main class="app-content">
        <MigrationBanner />
        <slot />
      </main>
    </div>

    <!-- Mobile bottom nav with 1-tap center action -->
    <nav class="mobile-nav">
      <div class="mobile-nav-inner">
        <NuxtLink to="/" class="mobile-nav-item" :class="{ active: route.path === '/' }" id="mobile-nav-home">
          <IconHome />
          <span>Home</span>
        </NuxtLink>
        <NuxtLink to="/work" class="mobile-nav-item" :class="{ active: route.path.startsWith('/work') }" id="mobile-nav-work">
          <IconBriefcase />
          <span>Work</span>
        </NuxtLink>
        
        <!-- 1-Tap Center Quick Action Button -->
        <button
          type="button"
          class="mobile-nav-center-btn"
          @click="showQuickActionSheet = true"
          aria-label="Quick Actions"
          id="mobile-nav-quick-action"
        >
          <div class="center-btn-circle">
            <IconPlus :size="20" class="text-white" />
          </div>
          <span class="center-btn-label">Quick Add</span>
        </button>

        <NuxtLink to="/invoicing" class="mobile-nav-item" :class="{ active: route.path.startsWith('/invoicing') }" id="mobile-nav-invoicing">
          <IconReceipt />
          <span>Invoices</span>
        </NuxtLink>
        <NuxtLink to="/reports" class="mobile-nav-item" :class="{ active: route.path.startsWith('/reports') }" id="mobile-nav-reports">
          <IconFileText />
          <span>Reports</span>
        </NuxtLink>
      </div>
    </nav>

    <!-- Mobile 1-Tap Quick Action Sheet -->
    <MobileQuickActionSheet
      :isOpen="showQuickActionSheet"
      @close="showQuickActionSheet = false"
      @trigger="handleQuickActionTrigger"
    />

    <!-- Global Timer Modal -->
    <TimerModal
      v-if="showTimerModal"
      @close="showTimerModal = false"
    />

    <!-- Global Session Modal -->
    <SessionModal
      v-if="showSessionModal"
      @close="showSessionModal = false"
    />

    <!-- Global Payment Modal -->
    <PaymentModal
      v-if="showPaymentModal"
      @close="showPaymentModal = false"
    />

    <!-- Global Expense Modal -->
    <ExpenseModal
      v-if="showExpenseModal"
      @close="showExpenseModal = false"
    />

    <!-- Money Row Sync Conflict Resolution Modal -->
    <ConflictModal />

    <!-- Gated Addon 1-Click Activation Modal -->
    <AddonActivationModal />

    <!-- Global SaaS Subscription & Paywall Checkout Modal -->
    <SubscriptionPaywallModal />

    <!-- PWA Mobile Home Screen Install Banner -->
    <PwaInstallBanner />

    <!-- Cookie & Analytics Consent Banner -->
    <CookieConsentBanner />

    <!-- In-App User Feedback Modal -->
    <FeedbackModal
      v-if="store.showFeedbackModal"
      @close="store.showFeedbackModal = false"
    />

    <!-- 4-Step User Onboarding Wizard Modal -->
    <OnboardingWizardModal
      v-if="store.showOnboardingWizard"
      @close="store.showOnboardingWizard = false"
    />

    <!-- Global Toast Notifications -->
    <ToastContainer />
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useWelloStore } from '~/stores/wello'
import { useAuthStore } from '~/stores/auth'
import IconHome from '~/components/IconHome.vue'
import IconBriefcase from '~/components/IconBriefcase.vue'
import IconUser from '~/components/IconUser.vue'
import IconReceipt from '~/components/IconReceipt.vue'
import IconInsights from '~/components/IconInsights.vue'
import IconCalculator from '~/components/IconCalculator.vue'
import IconFileText from '~/components/IconFileText.vue'
import IconSettings from '~/components/IconSettings.vue'
import IconChevronDown from '~/components/IconChevronDown.vue'
import IconShield from '~/components/IconShield.vue'
import IconPackage from '~/components/IconPackage.vue'
import IconLogOut from '~/components/IconLogOut.vue'
import IconPlus from '~/components/IconPlus.vue'
import NotificationCenter from '~/components/NotificationCenter.vue'
import PwaInstallBanner from '~/components/PwaInstallBanner.vue'
import CookieConsentBanner from '~/components/CookieConsentBanner.vue'
import FeedbackModal from '~/components/FeedbackModal.vue'
import OnboardingWizardModal from '~/components/OnboardingWizardModal.vue'
import ConflictModal from '~/components/ConflictModal.vue'
import MobileQuickActionSheet from '~/components/MobileQuickActionSheet.vue'
import TimerModal from '~/components/TimerModal.vue'
import SessionModal from '~/components/SessionModal.vue'
import PaymentModal from '~/components/PaymentModal.vue'
import ExpenseModal from '~/components/ExpenseModal.vue'

const store = useWelloStore()
const authStore = useAuthStore()
const route = useRoute()
const router = useRouter()

const showTimerModal = ref(false)
const showSessionModal = ref(false)
const showPaymentModal = ref(false)
const showExpenseModal = ref(false)
const showQuickActionSheet = ref(false)
const showDropdown = ref(false)
const dropdownContainer = ref(null)

function handleQuickActionTrigger(action) {
  if (action === 'timer') {
    showTimerModal.value = true
  } else if (action === 'session') {
    showSessionModal.value = true
  } else if (action === 'payment') {
    showPaymentModal.value = true
  } else if (action === 'expense') {
    showExpenseModal.value = true
  } else if (action === 'invoice') {
    router.push('/invoicing')
  }
}

function handleClickOutside(event) {
  if (dropdownContainer.value && !dropdownContainer.value.contains(event.target)) {
    showDropdown.value = false
  }
}

function handleVisibilityChange() {
  if (typeof document !== 'undefined' && document.visibilityState === 'visible') {
    store.fetchActiveTimer()
  }
}

onMounted(() => {
  if (typeof window !== 'undefined') {
    window.addEventListener('click', handleClickOutside)
    document.addEventListener('visibilitychange', handleVisibilityChange)
    store.loadInitialData()
  }
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('click', handleClickOutside)
    document.removeEventListener('visibilitychange', handleVisibilityChange)
  }
})

const displayName = computed(() => {
  if (authStore.user?.name) return authStore.user.name
  return store.user?.name || 'Alex Morgan'
})

const displayEmail = computed(() => {
  return authStore.user?.email || ''
})

const displayAvatar = computed(() => {
  if (authStore.user?.name) {
    const parts = authStore.user.name.trim().split(' ')
    if (parts.length >= 2) return (parts[0][0] + parts[1][0]).toUpperCase()
    return parts[0].slice(0, 2).toUpperCase()
  }
  return store.user?.avatarInitials || 'AM'
})

function handleLogout() {
  authStore.logout()
  router.push('/login')
}

async function exitImpersonation() {
  try {
    await $fetch('/api/auth/impersonate/exit', { method: 'POST' })
  } catch (err) {}
  authStore.logout()
  if (typeof window !== 'undefined') {
    window.location.href = '/admin/users'
  } else {
    navigateTo('/admin/users')
  }
}

// Nav items for User Account Workspace
const navItems = [
  { id: 'home',       to: '/',          label: 'Home',         icon: IconHome },
  { id: 'work',       to: '/work',      label: 'Work Hub',     icon: IconBriefcase },
  { id: 'clients',    to: '/clients',   label: 'Clients',      icon: IconUser },
  { id: 'invoicing',  to: '/invoicing', label: 'Invoices',     icon: IconReceipt },
  { id: 'insights',   to: '/insights',  label: 'Insights',     icon: IconInsights },
  { id: 'calculator', to: '/calculator',label: 'Pricing Calc', icon: IconCalculator },
  { id: 'reports',    to: '/reports',   label: 'Reports',      icon: IconFileText },
  { id: 'settings',   to: '/settings',  label: 'Settings',     icon: IconSettings },
]

const mobileNavItems = [
  { id: 'home',       to: '/',          label: 'Home',         icon: IconHome },
  { id: 'work',       to: '/work',      label: 'Work Hub',     icon: IconBriefcase },
  { id: 'invoicing',  to: '/invoicing', label: 'Invoices',     icon: IconReceipt },
  { id: 'calculator', to: '/calculator',label: 'Pricing',      icon: IconCalculator },
  { id: 'reports',    to: '/reports',   label: 'Reports',      icon: IconFileText },
]

const visibleNavItems = computed(() => navItems)
const visibleMobileNavItems = computed(() => mobileNavItems)

const pageNames = {
  '/': 'Home',
  '/work': 'Work Hub',
  '/clients': 'Clients Directory',
  '/invoicing': 'Invoices',
  '/insights': 'Insights',
  '/calculator': 'Pricing Calculator',
  '/reports': 'Executive Reports',
  '/settings': 'Settings',
}

const currentPageTitle = computed(() => {
  const matched = route?.matched || []
  for (const m of matched) {
    const path = m.path
    if (pageNames[path]) return pageNames[path]
  }
  return pageNames[route?.path] || 'Wello'
})

function isActive(item) {
  if (!route?.path) return false
  if (item.to === '/') return route.path === '/'
  return route.path.startsWith(item.to)
}

const getTimerProject = computed(() => {
  if (!store.activeTimer) return ''
  const proj = store.getProject(store.activeTimer.projectId)
  return proj?.name || 'Project'
})
</script>
