<template>
  <div class="landing-page">
    <!-- Top Navigation -->
    <header class="site-header">
      <div class="container header-inner">
        <NuxtLink to="/" class="brand-link" title="Wello">
          <img src="~/assets/logo.png" alt="Wello" class="brand-logo" />
        </NuxtLink>

        <nav class="nav-links" aria-label="Primary">
          <a href="#simulator" class="nav-link">Rate simulator</a>
          <a href="#features" class="nav-link">Features</a>
          <a href="#steps" class="nav-link">How it works</a>
          <a href="#pricing" class="nav-link">Pricing</a>
          <a href="#faq" class="nav-link">FAQ</a>
        </nav>

        <div class="header-actions">
          <NuxtLink to="/login" class="link-signin" id="landing-btn-signin">Sign in</NuxtLink>
          <NuxtLink to="/register" class="btn btn-primary btn-nav" id="landing-btn-register-top">
            Start 90-day trial
          </NuxtLink>
          <button
            type="button"
            class="mobile-menu-btn"
            :aria-expanded="mobileNavOpen"
            aria-label="Toggle navigation"
            @click="mobileNavOpen = !mobileNavOpen"
          >
            <IconMore v-if="!mobileNavOpen" :size="18" />
            <IconX v-else :size="18" />
          </button>
        </div>
      </div>

      <div v-if="mobileNavOpen" class="mobile-nav">
        <a href="#simulator" class="mobile-nav-link" @click="mobileNavOpen = false">Rate simulator</a>
        <a href="#features" class="mobile-nav-link" @click="mobileNavOpen = false">Features</a>
        <a href="#steps" class="mobile-nav-link" @click="mobileNavOpen = false">How it works</a>
        <a href="#pricing" class="mobile-nav-link" @click="mobileNavOpen = false">Pricing</a>
        <a href="#faq" class="mobile-nav-link" @click="mobileNavOpen = false">FAQ</a>
        <div class="mobile-nav-actions">
          <NuxtLink to="/login" class="btn btn-secondary" @click="mobileNavOpen = false">Sign in</NuxtLink>
          <NuxtLink to="/register" class="btn btn-primary" @click="mobileNavOpen = false">Start 90-day trial</NuxtLink>
        </div>
      </div>
    </header>

    <main>
      <!-- 1. Hero -->
      <section class="hero">
        <div class="container hero-grid">
          <div class="hero-copy">
            <p class="hero-kicker">90-day free trial, no card required</p>
            <h1 class="hero-title">Know what your time actually pays</h1>
            <p class="hero-subtitle">
              Track billable and unbilled hours, deduct software overhead, and see your real take-home hourly rate alongside global client invoicing.
            </p>
            <div class="hero-actions">
              <NuxtLink to="/register" class="btn btn-primary btn-hero" id="hero-btn-start-trial">
                Start 90-day free trial
              </NuxtLink>
              <a href="#simulator" class="btn btn-secondary btn-hero">
                Try rate simulator
              </a>
            </div>
          </div>

          <!-- Moment 1: Take-Home Rate Ledger Preview -->
          <div class="hero-visual" aria-label="Sample monthly rate ledger">
            <div class="ledger-card">
              <div class="ledger-header">
                <div>
                  <div class="ledger-title">October ledger</div>
                  <div class="ledger-meta">Client-work breakdown</div>
                </div>
                <span class="ledger-stamp">Target $75.00/hr</span>
              </div>

              <div class="ledger-rows">
                <div class="ledger-row">
                  <span class="ledger-row-label">Billed client revenue</span>
                  <span class="ledger-row-val">$7,500.00</span>
                </div>
                <div class="ledger-row">
                  <span class="ledger-row-label">Tools &amp; software overhead</span>
                  <span class="ledger-row-val muted">-$450.00</span>
                </div>
                <div class="ledger-row">
                  <span class="ledger-row-label">Direct client hours</span>
                  <span class="ledger-row-val">90.0 h</span>
                </div>
                <div class="ledger-row">
                  <span class="ledger-row-label">Unbilled revisions &amp; pitches</span>
                  <span class="ledger-row-val muted">25.0 h</span>
                </div>
              </div>

              <div class="ledger-summary">
                <div class="ledger-metric">
                  <span class="ledger-metric-label">Quoted rate</span>
                  <span class="ledger-metric-val muted">$83.33/hr</span>
                </div>
                <div class="ledger-metric">
                  <span class="ledger-metric-label">Client-work rate</span>
                  <span class="ledger-metric-val accent">$61.30/hr</span>
                </div>
              </div>

              <div class="ledger-footer">
                <span class="ledger-footer-label">Unbilled leakage</span>
                <span class="ledger-footer-val">-$1,533 vs quoted</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 2. Interactive Rate Simulator -->
      <section id="simulator" class="section section-alt">
        <div class="container">
          <div class="section-head">
            <p class="section-kicker">Rate simulator</p>
            <h2 class="section-title">See how unbilled hours dilute your rate</h2>
            <p class="section-subtitle">
              Adjust your monthly revenue, billable hours, unbilled revisions, and software costs to compare your quoted rate against your real return.
            </p>
          </div>

          <div class="sim-panel">
            <div class="sim-grid">
              <div class="sim-controls">
                <div class="control-group">
                  <div class="control-row">
                    <label for="sim-income">Monthly billed income</label>
                    <span class="control-val">${{ simRevenue.toLocaleString() }}</span>
                  </div>
                  <input
                    id="sim-income"
                    type="range"
                    min="1000"
                    max="20000"
                    step="250"
                    v-model.number="simRevenue"
                    class="range-input"
                  />
                  <div class="range-limits">
                    <span>$1,000</span>
                    <span>$10,000</span>
                    <span>$20,000</span>
                  </div>
                </div>

                <div class="control-group">
                  <div class="control-row">
                    <label for="sim-paid-hours">Direct client hours</label>
                    <span class="control-val">{{ simPaidHours }} h</span>
                  </div>
                  <input
                    id="sim-paid-hours"
                    type="range"
                    min="20"
                    max="180"
                    step="5"
                    v-model.number="simPaidHours"
                    class="range-input"
                  />
                  <div class="range-limits">
                    <span>20 h</span>
                    <span>100 h</span>
                    <span>180 h</span>
                  </div>
                </div>

                <div class="control-group">
                  <div class="control-row">
                    <label for="sim-unpaid-hours">Unbilled revisions &amp; pitches</label>
                    <span class="control-val">{{ simUnpaidHours }} h</span>
                  </div>
                  <input
                    id="sim-unpaid-hours"
                    type="range"
                    min="0"
                    max="60"
                    step="2"
                    v-model.number="simUnpaidHours"
                    class="range-input"
                  />
                  <div class="range-limits">
                    <span>0 h</span>
                    <span>30 h</span>
                    <span>60 h</span>
                  </div>
                </div>

                <div class="control-group">
                  <div class="control-row">
                    <label for="sim-overhead">Monthly software &amp; overhead</label>
                    <span class="control-val">${{ simOverhead.toLocaleString() }}</span>
                  </div>
                  <input
                    id="sim-overhead"
                    type="range"
                    min="0"
                    max="2000"
                    step="50"
                    v-model.number="simOverhead"
                    class="range-input"
                  />
                  <div class="range-limits">
                    <span>$0</span>
                    <span>$1,000</span>
                    <span>$2,000</span>
                  </div>
                </div>
              </div>

              <div class="sim-results">
                <div class="result-card result-primary">
                  <div class="result-top">
                    <span class="result-label">Client-work rate</span>
                    <span class="result-formula">Net income / client hours</span>
                  </div>
                  <div class="result-figure">${{ simClientRate }}<span class="result-unit">/hr</span></div>
                  <p class="result-caption">Net earnings for every hour spent on client work, including revisions.</p>
                </div>

                <div class="result-card">
                  <div class="result-top">
                    <span class="result-label">All-in rate</span>
                    <span class="result-formula">Net income / all worked hours</span>
                  </div>
                  <div class="result-figure">${{ simAllInRate }}<span class="result-unit">/hr</span></div>
                  <p class="result-caption">Effective hourly return including 15 monthly admin and planning hours.</p>
                </div>

                <div class="leakage-row">
                  <div>
                    <div class="leakage-label">Unbilled time leakage</div>
                    <div class="leakage-desc">{{ simLeakagePercent }}% of client hours went unbilled</div>
                  </div>
                  <div class="leakage-value">-${{ simLeakageValue }}/mo</div>
                </div>
              </div>
            </div>

            <div class="sim-footer">
              <span class="sim-footer-note">Wello calculates both rates automatically from your timers, expenses, and invoices.</span>
              <NuxtLink to="/register" class="btn btn-primary btn-sm">Start tracking</NuxtLink>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Features -->
      <section id="features" class="section">
        <div class="container">
          <div class="section-head">
            <p class="section-kicker">Core capabilities</p>
            <h2 class="section-title">Built for solo work and billing</h2>
            <p class="section-subtitle">
              Keep time tracking, overhead accounting, and client invoicing in one place without spreadsheet reconciliation.
            </p>
          </div>

          <div class="features-grid">
            <article class="feature-card">
              <div class="feature-icon">
                <IconCalculator :size="18" />
              </div>
              <h3 class="feature-title">Dual hourly rate tracking</h3>
              <p class="feature-desc">
                Compare your client-work rate against your all-in rate after taxes, tool subscriptions, and non-billable hours.
              </p>
              <span class="feature-meta">Client-work &amp; all-in</span>
            </article>

            <article class="feature-card">
              <div class="feature-icon">
                <IconClock :size="18" />
              </div>
              <h3 class="feature-title">Unbilled leakage audits</h3>
              <p class="feature-desc">
                Spot scope creep, unpaid discovery calls, and excessive revisions before they pull down your monthly margin.
              </p>
              <span class="feature-meta">Scope creep alerts</span>
            </article>

            <article class="feature-card">
              <div class="feature-icon">
                <IconReceipt :size="18" />
              </div>
              <h3 class="feature-title">Multi-currency invoicing</h3>
              <p class="feature-desc">
                Issue invoices across 150+ ISO currencies with daily exchange rates, custom tax rules, and recurring retainers.
              </p>
              <span class="feature-meta">150+ ISO currencies</span>
            </article>

            <article class="feature-card">
              <div class="feature-icon">
                <IconShield :size="18" />
              </div>
              <h3 class="feature-title">Private offline-first ledger</h3>
              <p class="feature-desc">
                No third-party ad trackers. Server-verified timers, offline IndexedDB sync, and exportable audit history.
              </p>
              <span class="feature-meta">Offline sync &amp; export</span>
            </article>
          </div>
        </div>
      </section>

      <!-- 4. How it works -->
      <section id="steps" class="section section-alt">
        <div class="container">
          <div class="section-head">
            <p class="section-kicker">Workflow</p>
            <h2 class="section-title">Three steps from timer to quote</h2>
            <p class="section-subtitle">
              Log your hours, connect your real costs, and use historical yield to price future projects.
            </p>
          </div>

          <div class="steps-grid">
            <div class="step-card">
              <div class="step-num">01</div>
              <h3 class="step-title">Track work sessions</h3>
              <p class="step-desc">
                Start a live timer or log quick entries from desktop or mobile with forgotten-timer protection.
              </p>
            </div>

            <div class="step-card">
              <div class="step-num">02</div>
              <h3 class="step-title">Connect revenue and overhead</h3>
              <p class="step-desc">
                Pair settled invoices, tax rates, and software expenses to compute your true hourly return.
              </p>
            </div>

            <div class="step-card">
              <div class="step-num">03</div>
              <h3 class="step-title">Quote with real numbers</h3>
              <p class="step-desc">
                Use your actual historical rate to price fixed-fee proposals and retainers with a clear margin.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Pricing -->
      <section id="pricing" class="section">
        <div class="container">
          <div class="section-head">
            <p class="section-kicker">Pricing</p>
            <h2 class="section-title">One plan, no tiers</h2>
            <p class="section-subtitle">
              Every account starts with 90 days of full access. No credit card is required to begin.
            </p>
          </div>

          <div class="pricing-panel">
            <div class="pricing-grid">
              <!-- Left: Plan, itemized checkout ledger, guarantee -->
              <div class="pricing-summary-col">
                <div class="pricing-head">
                  <div>
                    <div class="plan-name">Wello Pro</div>
                    <p class="plan-desc">Full access for solo freelancers and consultants.</p>
                  </div>
                  <div class="plan-price">
                    <span class="price-val">$1</span>
                    <span class="price-freq">/ month base</span>
                  </div>
                </div>

                <div class="pricing-breakdown">
                  <div class="breakdown-row">
                    <span>Base membership</span>
                    <span class="mono">$1.00</span>
                  </div>
                  <div class="breakdown-row">
                    <span>Statutory tax (18% GST / VAT)</span>
                    <span class="mono">+$0.18</span>
                  </div>
                  <div class="breakdown-row">
                    <span>Payment processing (2%)</span>
                    <span class="mono">+$0.03</span>
                  </div>
                  <div class="breakdown-row breakdown-total">
                    <span>Estimated total</span>
                    <span class="mono">~$1.21 / mo</span>
                  </div>
                </div>

                <div class="pricing-guarantee">
                  <div class="guarantee-title">Soft-lock data guarantee</div>
                  <p class="guarantee-desc">
                    If you choose not to subscribe after 90 days, your historical sessions, invoices, and reports remain readable and exportable.
                  </p>
                </div>
              </div>

              <!-- Right: Included capabilities & CTA -->
              <div class="pricing-details-col">
                <div class="pricing-details-title">Included in every account</div>
                <ul class="pricing-list">
                  <li class="pricing-item">
                    <IconCheck :size="16" class="check-icon" />
                    <span>Unlimited projects, clients, and work sessions</span>
                  </li>
                  <li class="pricing-item">
                    <IconCheck :size="16" class="check-icon" />
                    <span>Client-work rate and all-in rate intelligence</span>
                  </li>
                  <li class="pricing-item">
                    <IconCheck :size="16" class="check-icon" />
                    <span>Unbilled friction and revenue leakage tracking</span>
                  </li>
                  <li class="pricing-item">
                    <IconCheck :size="16" class="check-icon" />
                    <span>Multi-currency invoicing across 150+ ISO currencies</span>
                  </li>
                  <li class="pricing-item">
                    <IconCheck :size="16" class="check-icon" />
                    <span>Offline-first PWA sync with IndexedDB outbox</span>
                  </li>
                  <li class="pricing-item">
                    <IconCheck :size="16" class="check-icon" />
                    <span>Full CSV and ledger history exports anytime</span>
                  </li>
                </ul>

                <div class="pricing-cta-wrap">
                  <NuxtLink to="/register" class="btn btn-primary btn-pricing" id="pricing-btn-start-trial">
                    Start 90-day free trial
                  </NuxtLink>
                  <p class="pricing-note">90 days free, no upfront card, cancel anytime.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 6. FAQ -->
      <section id="faq" class="section section-alt">
        <div class="container">
          <div class="section-head">
            <p class="section-kicker">FAQ</p>
            <h2 class="section-title">Common questions</h2>
            <p class="section-subtitle">
              Details on the 90-day trial, currency support, and rate calculations.
            </p>
          </div>

          <div class="faq-list">
            <div
              v-for="(item, idx) in faqItems"
              :key="idx"
              class="faq-item"
              :class="{ open: openFaqIndex === idx }"
            >
              <button
                type="button"
                class="faq-trigger"
                :aria-expanded="openFaqIndex === idx"
                @click="toggleFaq(idx)"
              >
                <span class="faq-question">{{ item.q }}</span>
                <span class="faq-toggle" aria-hidden="true">{{ openFaqIndex === idx ? '−' : '+' }}</span>
              </button>
              <div v-if="openFaqIndex === idx" class="faq-answer">
                {{ item.a }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 7. Final CTA -->
      <section class="section">
        <div class="container">
          <div class="cta-band">
            <div class="cta-copy">
              <h2 class="cta-title">Start tracking your real hourly rate</h2>
              <p class="cta-sub">
                Create an account in two minutes and get 90 days of unrestricted access.
              </p>
            </div>
            <div class="cta-actions">
              <NuxtLink to="/register" class="btn btn-primary btn-hero" id="final-btn-start-trial">
                Start 90-day free trial
              </NuxtLink>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- 8. Footer -->
    <footer class="site-footer">
      <div class="container">
        <div class="footer-top">
          <div class="footer-brand">
            <NuxtLink to="/" class="brand-link" title="Wello">
              <img src="~/assets/logo.png" alt="Wello" class="brand-logo brand-logo-footer" />
            </NuxtLink>
            <p class="footer-desc">
              Work-value tracking and global invoicing for freelancers and independent consultants.
            </p>
            <p class="footer-meta">150+ ISO currencies · IANA timezones · Zero ad trackers</p>
          </div>

          <div class="footer-cols">
            <div class="footer-col">
              <div class="footer-col-title">Work intelligence</div>
              <a href="#features" class="footer-link">Dual hourly rates</a>
              <a href="#simulator" class="footer-link">Rate simulator</a>
              <a href="#features" class="footer-link">Leakage audits</a>
              <NuxtLink to="/work" class="footer-link">Session timers</NuxtLink>
              <NuxtLink to="/calculator" class="footer-link">Pricing calculator</NuxtLink>
            </div>

            <div class="footer-col">
              <div class="footer-col-title">Billing</div>
              <NuxtLink to="/invoicing" class="footer-link">Multi-currency invoicing</NuxtLink>
              <NuxtLink to="/invoicing" class="footer-link">Recurring retainers</NuxtLink>
              <NuxtLink to="/reports" class="footer-link">Yield reports</NuxtLink>
              <NuxtLink to="/store" class="footer-link">Add-ons</NuxtLink>
            </div>

            <div class="footer-col">
              <div class="footer-col-title">Company</div>
              <a href="#pricing" class="footer-link">Pricing ($1/mo)</a>
              <NuxtLink to="/help" class="footer-link">Help &amp; docs</NuxtLink>
              <NuxtLink to="/privacy" class="footer-link">Privacy policy</NuxtLink>
              <NuxtLink to="/terms" class="footer-link">Terms of service</NuxtLink>
              <NuxtLink to="/settings" class="footer-link">Settings</NuxtLink>
            </div>
          </div>
        </div>

        <div class="footer-bottom">
          <span>&copy; {{ new Date().getFullYear() }} Wello Inc. All rights reserved.</span>
          <a href="#" class="footer-top-link">Back to top ↑</a>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import IconCalculator from '~/components/IconCalculator.vue'
import IconClock from '~/components/IconClock.vue'
import IconReceipt from '~/components/IconReceipt.vue'
import IconShield from '~/components/IconShield.vue'
import IconCheck from '~/components/IconCheck.vue'
import IconMore from '~/components/IconMore.vue'
import IconX from '~/components/IconX.vue'

const mobileNavOpen = ref(false)

// Live Simulator State
const simRevenue = ref(7500)
const simPaidHours = ref(90)
const simUnpaidHours = ref(25)
const simOverhead = ref(450)

const simClientRate = computed(() => {
  const net = simRevenue.value - simOverhead.value
  const totalClientHours = simPaidHours.value + simUnpaidHours.value
  if (totalClientHours <= 0) return '0.00'
  return (net / totalClientHours).toFixed(2)
})

const simAllInRate = computed(() => {
  const net = simRevenue.value - simOverhead.value
  const totalHours = simPaidHours.value + simUnpaidHours.value + 15
  if (totalHours <= 0) return '0.00'
  return (net / totalHours).toFixed(2)
})

const simLeakageValue = computed(() => {
  const unbilled = simUnpaidHours.value
  const rate = Number(simClientRate.value) || 0
  return Math.round(unbilled * rate).toLocaleString()
})

const simLeakagePercent = computed(() => {
  const total = simPaidHours.value + simUnpaidHours.value
  if (total <= 0) return 0
  return Math.round((simUnpaidHours.value / total) * 100)
})

// FAQ Accordion State
const openFaqIndex = ref(0)
function toggleFaq(idx) {
  openFaqIndex.value = openFaqIndex.value === idx ? -1 : idx
}

const faqItems = [
  {
    q: 'How does the 90-day free trial work?',
    a: 'Every new account receives 90 days of full access to Wello Pro upon registration. You can track work sessions, generate invoices, calculate rate yields, and sync offline with no usage caps.',
  },
  {
    q: 'Do I need a credit card to sign up?',
    a: 'No. Registration requires no payment details upfront. You only decide whether to subscribe when your 90-day trial ends.',
  },
  {
    q: 'What happens when my 90-day trial ends?',
    a: 'Wello uses soft-lock data safety. Your historical sessions, clients, invoices, and reports remain accessible and exportable anytime; creating new timers or invoices prompts you to subscribe.',
  },
  {
    q: 'Does Wello support my country, currency, and timezone?',
    a: 'Yes. Wello supports 150+ ISO 4217 currencies, daily triangular exchange rates, and IANA timezone boundaries without hardcoded regional assumptions.',
  },
  {
    q: 'How does the $1/month pricing, taxes, and payment gateway charges work?',
    a: 'Wello Pro is $1.00 USD (or ₹89.00 INR) per month base. Statutory taxes (such as 18% GST or digital VAT) and gateway fees (~2%) are itemized at checkout, totaling about $1.21 per month.',
  },
  {
    q: 'How are the two hourly rate metrics calculated?',
    a: 'Client-work rate divides net income by paid and unbilled client hours. All-in rate divides net income by total worked time including administrative and non-billable hours.',
  },
]
</script>

<style scoped>
/* Design tokens: Light off-white ramp + solid deep purple accent (#5B21B6) */
.landing-page {
  --bg-page: #FAFAFC;
  --bg-alt: #F4F4F6;
  --bg-card: #FFFFFF;
  --bg-raised: #F4F4F6;
  --text-main: #111827;
  --text-sec: #4B5563;
  --text-muted: #6B7280;
  --hairline: rgba(17, 24, 39, 0.08);
  --hairline-strong: rgba(17, 24, 39, 0.16);
  --accent: #5B21B6;
  --accent-hover: #4C1D95;
  --accent-tint: #F5F3FF;
  --mono: ui-monospace, 'IBM Plex Mono', 'JetBrains Mono', SFMono-Regular, Menlo, monospace;
  --ease: cubic-bezier(0.2, 0.8, 0.2, 1);

  min-height: 100vh;
  background-color: var(--bg-page);
  color: var(--text-main);
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  font-size: 15px;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}

.container {
  max-width: 1160px;
  margin: 0 auto;
  padding: 0 24px;
}

/* Buttons */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 500;
  text-decoration: none;
  cursor: pointer;
  border: 1px solid transparent;
  transition: background-color 150ms var(--ease), border-color 150ms var(--ease), color 150ms var(--ease), transform 120ms var(--ease);
}

.btn:active {
  transform: scale(0.985);
}

.btn:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

.btn-primary {
  background: linear-gradient(135deg, #F0820D 0%, #ED2B74 52%, #7232E8 100%);
  color: #FFFFFF;
  text-shadow: 0 1px 1px rgba(17, 24, 39, 0.16);
  border-color: rgba(17, 24, 39, 0.12);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.24), 0 1px 2px rgba(17, 24, 39, 0.12);
  transition: filter 150ms var(--ease), box-shadow 150ms var(--ease), transform 120ms var(--ease);
}

.btn-primary:hover {
  filter: brightness(1.05);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.28), 0 2px 6px rgba(17, 24, 39, 0.16);
}

.btn-primary:active {
  filter: brightness(0.97);
  box-shadow: inset 0 1px 2px rgba(17, 24, 39, 0.2);
}

.btn-secondary {
  background-color: var(--bg-card);
  color: var(--text-main);
  border-color: var(--hairline-strong);
}

.btn-secondary:hover {
  background-color: var(--bg-raised);
}

.btn-nav {
  height: 36px;
  padding: 0 16px;
}

.btn-hero {
  height: 44px;
  padding: 0 20px;
}

.btn-sm {
  height: 36px;
  padding: 0 16px;
}

/* Header */
.site-header {
  position: sticky;
  top: 0;
  z-index: 40;
  background-color: rgba(250, 250, 252, 0.92);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--hairline);
}

.header-inner {
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.brand-link {
  display: inline-flex;
  align-items: center;
  text-decoration: none;
}

.brand-logo {
  height: 28px;
  width: auto;
  display: block;
}

.brand-logo-footer {
  filter: brightness(0) invert(1);
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 24px;
}

.nav-link {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-sec);
  text-decoration: none;
  transition: color 150ms var(--ease);
}

.nav-link:hover {
  color: var(--text-main);
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 16px;
}

.link-signin {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-sec);
  text-decoration: none;
  padding: 8px 4px;
  transition: color 150ms var(--ease);
}

.link-signin:hover {
  color: var(--text-main);
}

.mobile-menu-btn {
  display: none;
  width: 36px;
  height: 36px;
  align-items: center;
  justify-content: center;
  border: 1px solid var(--hairline-strong);
  border-radius: 8px;
  background: var(--bg-card);
  color: var(--text-main);
  cursor: pointer;
}

.mobile-nav {
  display: none;
  padding: 16px 24px 24px;
  border-top: 1px solid var(--hairline);
  background: var(--bg-page);
}

/* Hero */
.hero {
  padding: 80px 0 96px;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.05fr 0.95fr;
  gap: 48px;
  align-items: center;
}

.hero-kicker {
  margin: 0 0 16px;
  font-family: var(--mono);
  font-size: 12px;
  color: var(--accent);
}

.hero-title {
  margin: 0 0 20px;
  font-size: 56px;
  line-height: 1.04;
  letter-spacing: -0.03em;
  font-weight: 500;
  color: var(--text-main);
}

.hero-subtitle {
  margin: 0 0 32px;
  max-width: 34rem;
  font-size: 18px;
  line-height: 1.55;
  font-weight: 400;
  color: var(--text-sec);
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

/* Hero Visual: Rate Ledger */
.ledger-card {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 8px 24px rgba(17, 24, 39, 0.05);
  font-variant-numeric: tabular-nums;
}

.ledger-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
  padding-bottom: 16px;
  border-bottom: 1px solid var(--hairline);
}

.ledger-title {
  font-size: 15px;
  font-weight: 500;
  color: var(--text-main);
}

.ledger-meta {
  font-size: 13px;
  color: var(--text-muted);
  margin-top: 4px;
}

.ledger-stamp {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--text-sec);
  background: var(--bg-raised);
  border: 1px solid var(--hairline);
  border-radius: 6px;
  padding: 4px 8px;
}

.ledger-rows {
  padding: 16px 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
  border-bottom: 1px solid var(--hairline);
}

.ledger-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  font-size: 14px;
}

.ledger-row-label {
  color: var(--text-sec);
}

.ledger-row-val {
  font-family: var(--mono);
  color: var(--text-main);
}

.ledger-row-val.muted {
  color: var(--text-muted);
}

.ledger-summary {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  padding: 20px 0;
  border-bottom: 1px solid var(--hairline);
}

.ledger-metric {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.ledger-metric-label {
  font-size: 12px;
  color: var(--text-muted);
}

.ledger-metric-val {
  font-family: var(--mono);
  font-size: 28px;
  line-height: 1.1;
  font-weight: 500;
  color: var(--text-main);
}

.ledger-metric-val.muted {
  color: var(--text-sec);
}

.ledger-metric-val.accent {
  color: var(--accent);
}

.ledger-footer {
  padding-top: 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 13px;
}

.ledger-footer-label {
  color: var(--text-muted);
}

.ledger-footer-val {
  font-family: var(--mono);
  color: #B91C1C;
}

/* Sections */
.section {
  padding: 96px 0;
}

.section-alt {
  background-color: var(--bg-alt);
  border-top: 1px solid var(--hairline);
  border-bottom: 1px solid var(--hairline);
}

.section-head {
  max-width: 38rem;
  margin-bottom: 48px;
}

.section-kicker {
  margin: 0 0 8px;
  font-family: var(--mono);
  font-size: 12px;
  color: var(--accent);
}

.section-title {
  margin: 0 0 12px;
  font-size: 32px;
  line-height: 1.15;
  letter-spacing: -0.02em;
  font-weight: 500;
  color: var(--text-main);
}

.section-subtitle {
  margin: 0;
  font-size: 16px;
  line-height: 1.55;
  color: var(--text-sec);
}

/* Simulator */
.sim-panel {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.04);
  font-variant-numeric: tabular-nums;
}

.sim-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 32px;
  align-items: start;
}

.sim-controls {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.control-row {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
}

.control-row label {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-main);
}

.control-val {
  font-family: var(--mono);
  font-size: 14px;
  font-weight: 500;
  color: var(--accent);
}

.range-input {
  width: 100%;
  accent-color: var(--accent);
  cursor: pointer;
}

.range-limits {
  display: flex;
  justify-content: space-between;
  font-family: var(--mono);
  font-size: 12px;
  color: var(--text-muted);
}

.sim-results {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.result-card {
  background: var(--bg-page);
  border: 1px solid var(--hairline);
  border-radius: 12px;
  padding: 20px;
}

.result-primary {
  background: var(--accent-tint);
  border-color: rgba(91, 33, 182, 0.18);
}

.result-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 8px;
}

.result-label {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-main);
}

.result-formula {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--text-muted);
}

.result-figure {
  font-family: var(--mono);
  font-size: 32px;
  line-height: 1.1;
  font-weight: 500;
  color: var(--text-main);
  margin-bottom: 8px;
}

.result-primary .result-figure {
  color: var(--accent);
}

.result-unit {
  font-size: 16px;
  color: var(--text-sec);
  margin-left: 4px;
}

.result-caption {
  margin: 0;
  font-size: 13px;
  color: var(--text-sec);
}

.leakage-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 16px 20px;
  border: 1px solid var(--hairline);
  border-radius: 12px;
  background: var(--bg-card);
}

.leakage-label {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-main);
}

.leakage-desc {
  font-size: 13px;
  color: var(--text-muted);
  margin-top: 2px;
}

.leakage-value {
  font-family: var(--mono);
  font-size: 18px;
  font-weight: 500;
  color: #B91C1C;
  white-space: nowrap;
}

.sim-footer {
  margin-top: 24px;
  padding-top: 20px;
  border-top: 1px solid var(--hairline);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
}

.sim-footer-note {
  font-size: 14px;
  color: var(--text-sec);
}

/* Features */
.features-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

.feature-card {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-radius: 14px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.feature-icon {
  width: 36px;
  height: 36px;
  border-radius: 8px;
  background: var(--bg-raised);
  border: 1px solid var(--hairline);
  color: var(--text-sec);
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.feature-title {
  margin: 0;
  font-size: 18px;
  font-weight: 500;
  color: var(--text-main);
}

.feature-desc {
  margin: 0;
  font-size: 14px;
  line-height: 1.55;
  color: var(--text-sec);
}

.feature-meta {
  margin-top: auto;
  padding-top: 8px;
  font-family: var(--mono);
  font-size: 12px;
  color: var(--text-muted);
}

/* Steps */
.steps-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.step-card {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-radius: 14px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.step-num {
  font-family: var(--mono);
  font-size: 13px;
  font-weight: 500;
  color: var(--accent);
}

.step-title {
  margin: 0;
  font-size: 18px;
  font-weight: 500;
  color: var(--text-main);
}

.step-desc {
  margin: 0;
  font-size: 14px;
  line-height: 1.55;
  color: var(--text-sec);
}

/* Pricing */
.pricing-panel {
  background: var(--bg-card);
  border: 1px solid var(--hairline-strong);
  border-radius: 16px;
  padding: 28px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.04);
  font-variant-numeric: tabular-nums;
}

.pricing-grid {
  display: grid;
  grid-template-columns: 1fr 1.15fr;
  gap: 32px;
  align-items: start;
}

.pricing-summary-col {
  padding-right: 32px;
  border-right: 1px solid var(--hairline);
}

.pricing-details-col {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.pricing-details-title {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-main);
}

.pricing-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 20px;
  padding-bottom: 20px;
  border-bottom: 1px solid var(--hairline);
}

.plan-name {
  font-size: 20px;
  font-weight: 500;
  color: var(--text-main);
}

.plan-desc {
  margin: 4px 0 0;
  font-size: 14px;
  color: var(--text-sec);
}

.plan-price {
  text-align: right;
  white-space: nowrap;
}

.price-val {
  font-family: var(--mono);
  font-size: 32px;
  line-height: 1;
  font-weight: 500;
  color: var(--text-main);
}

.price-freq {
  display: block;
  font-size: 12px;
  color: var(--text-muted);
  margin-top: 4px;
}

.pricing-breakdown {
  padding: 20px 0 24px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.breakdown-row {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  color: var(--text-sec);
}

.breakdown-total {
  padding-top: 8px;
  margin-top: 4px;
  border-top: 1px solid var(--hairline);
  font-weight: 500;
  color: var(--text-main);
}

.mono {
  font-family: var(--mono);
}

.pricing-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.pricing-item {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
  color: var(--text-sec);
}

.check-icon {
  color: var(--accent);
  flex-shrink: 0;
}

.pricing-guarantee {
  padding: 16px;
  border-radius: 10px;
  background: var(--bg-page);
  border: 1px solid var(--hairline);
}

.guarantee-title {
  font-size: 13px;
  font-weight: 500;
  color: var(--text-main);
  margin-bottom: 4px;
}

.guarantee-desc {
  margin: 0;
  font-size: 13px;
  line-height: 1.5;
  color: var(--text-sec);
}

.btn-pricing {
  width: 100%;
  height: 44px;
}

.pricing-note {
  margin: 12px 0 0;
  text-align: center;
  font-size: 13px;
  color: var(--text-muted);
}

/* FAQ */
.faq-list {
  max-width: 760px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.faq-item {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-radius: 12px;
}

.faq-trigger {
  width: 100%;
  background: none;
  border: 0;
  padding: 16px 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  text-align: left;
  cursor: pointer;
  color: var(--text-main);
}

.faq-question {
  font-size: 15px;
  font-weight: 500;
}

.faq-toggle {
  font-family: var(--mono);
  font-size: 16px;
  color: var(--text-muted);
  flex-shrink: 0;
}

.faq-answer {
  padding: 0 20px 16px;
  font-size: 14px;
  line-height: 1.6;
  color: var(--text-sec);
}

/* Final CTA */
.cta-band {
  background: var(--bg-alt);
  border: 1px solid var(--hairline);
  border-radius: 16px;
  padding: 40px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  flex-wrap: wrap;
}

.cta-title {
  margin: 0 0 8px;
  font-size: 28px;
  line-height: 1.15;
  letter-spacing: -0.02em;
  font-weight: 500;
  color: var(--text-main);
}

.cta-sub {
  margin: 0;
  font-size: 15px;
  color: var(--text-sec);
}

/* Footer */
.site-footer {
  background: #111827;
  color: #E5E7EB;
  padding: 64px 0 32px;
  border-top: 1px solid var(--hairline);
}

.footer-top {
  display: grid;
  grid-template-columns: 1.2fr 2fr;
  gap: 48px;
  padding-bottom: 40px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.footer-desc {
  margin: 16px 0 12px;
  max-width: 22rem;
  font-size: 14px;
  line-height: 1.55;
  color: #9CA3AF;
}

.footer-meta {
  margin: 0;
  font-family: var(--mono);
  font-size: 12px;
  color: #9CA3AF;
}

.footer-cols {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.footer-col {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.footer-col-title {
  font-size: 13px;
  font-weight: 500;
  color: #FFFFFF;
  margin-bottom: 4px;
}

.footer-link {
  font-size: 14px;
  color: #9CA3AF;
  text-decoration: none;
  transition: color 150ms var(--ease);
}

.footer-link:hover {
  color: #FFFFFF;
}

.footer-bottom {
  padding-top: 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
  font-size: 13px;
  color: #9CA3AF;
}

.footer-top-link {
  color: #D1D5DB;
  text-decoration: none;
}

.footer-top-link:hover {
  color: #FFFFFF;
}

/* Responsive */
@media (max-width: 960px) {
  .hero-grid,
  .sim-grid,
  .pricing-grid,
  .footer-top {
    grid-template-columns: 1fr;
  }

  .pricing-summary-col {
    padding-right: 0;
    padding-bottom: 24px;
    border-right: 0;
    border-bottom: 1px solid var(--hairline);
  }

  .steps-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 720px) {
  .nav-links,
  .link-signin,
  .btn-nav {
    display: none;
  }

  .mobile-menu-btn,
  .mobile-nav {
    display: flex;
  }

  .mobile-nav {
    flex-direction: column;
    gap: 8px;
  }

  .mobile-nav-link {
    padding: 8px 0;
    font-size: 15px;
    color: var(--text-main);
    text-decoration: none;
  }

  .mobile-nav-actions {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
    padding-top: 12px;
  }

  .mobile-nav-actions .btn {
    height: 40px;
  }

  .hero {
    padding: 48px 0 64px;
  }

  .hero-title {
    font-size: 36px;
  }

  .section {
    padding: 64px 0;
  }

  .features-grid,
  .footer-cols {
    grid-template-columns: 1fr;
  }

  .cta-band {
    padding: 24px;
  }
}
</style>
