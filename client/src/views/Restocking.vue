<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Budget Slider Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.budgetLabel') }}</h3>
        </div>
        <div class="budget-control">
          <input
            type="range"
            min="0"
            max="50000"
            step="500"
            v-model.number="budget"
            class="budget-slider"
          >
          <div class="budget-display">
            <span class="budget-value">{{ formatCurrency(budget, currentCurrency) }}</span>
          </div>
        </div>
      </div>

      <!-- Stats Grid -->
      <div class="stats-grid">
        <div class="stat-card info">
          <div class="stat-label">{{ t('restocking.itemsSelected') }}</div>
          <div class="stat-value">{{ recommendations.length }}</div>
        </div>
        <div class="stat-card success">
          <div class="stat-label">{{ t('restocking.totalSpend') }}</div>
          <div class="stat-value">{{ formatCurrency(totalSpend, currentCurrency) }}</div>
        </div>
        <div class="stat-card warning">
          <div class="stat-label">{{ t('restocking.remainingBudget') }}</div>
          <div class="stat-value">{{ formatCurrency(remainingBudget, currentCurrency) }}</div>
        </div>
      </div>

      <!-- Recommendations Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendedTitle') }}</h3>
          <button
            class="btn btn-primary"
            @click="placeOrder"
            :disabled="recommendations.length === 0 || placingOrder"
          >
            {{ placingOrder ? t('restocking.placingOrder') : t('restocking.placeOrder') }}
          </button>
        </div>

        <!-- Success Message -->
        <div v-if="orderConfirmation" class="success-banner">
          <strong>{{ t('restocking.orderSuccess') }}</strong><br>
          {{ t('orders.orderNumber') }}: {{ orderConfirmation.order_number }}<br>
          {{ t('restocking.leadTime') }}: {{ orderConfirmation.lead_time_days }} {{ t('restocking.days') }}
        </div>

        <!-- Error Message -->
        <div v-if="submitError" class="error-banner">
          {{ submitError }}
        </div>

        <!-- Empty State -->
        <div v-if="recommendations.length === 0" class="empty-state">
          {{ t('restocking.noRecommendations') }}
        </div>

        <!-- Recommendations Table -->
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.itemName') }}</th>
                <th>{{ t('restocking.table.trend') }}</th>
                <th>{{ t('restocking.table.unitCost') }}</th>
                <th>{{ t('restocking.table.recommendedQty') }}</th>
                <th>{{ t('restocking.table.subtotal') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.item_sku">
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span :class="['badge', item.trend]">
                    {{ item.trend }}
                  </span>
                </td>
                <td>{{ currencySymbol }}{{ item.unit_cost.toFixed(2) }}</td>
                <td class="qty-center">{{ item.recommended_qty }}</td>
                <td><strong>{{ currencySymbol }}{{ item.subtotal.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'
import { formatCurrency } from '../utils/currency'

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency } = useI18n()
    const loading = ref(true)
    const error = ref(null)
    const forecasts = ref([])

    const budget = ref(10000)
    const placingOrder = ref(false)
    const orderConfirmation = ref(null)
    const submitError = ref(null)

    const currencySymbol = computed(() => {
      return currentCurrency.value === 'JPY' ? '¥' : '$'
    })

    const loadForecasts = async () => {
      try {
        loading.value = true
        forecasts.value = await api.getDemandForecasts()
      } catch (err) {
        error.value = 'Failed to load demand forecasts: ' + err.message
      } finally {
        loading.value = false
      }
    }

    // Recommendation algorithm: prioritize increasing trend, largest gap first
    const trendPriority = { increasing: 0, stable: 1, decreasing: 2 }

    const recommendations = computed(() => {
      let remaining = budget.value
      const results = []

      // Prepare candidates: only items with positive gap
      const candidates = forecasts.value
        .map(f => ({ ...f, gap: f.forecasted_demand - f.current_demand }))
        .filter(f => f.gap > 0)
        .sort((a, b) => {
          if (trendPriority[a.trend] !== trendPriority[b.trend]) {
            return trendPriority[a.trend] - trendPriority[b.trend]
          }
          return b.gap - a.gap
        })

      // Greedily allocate budget
      for (const item of candidates) {
        if (remaining < item.unit_cost) continue
        const affordableQty = Math.floor(remaining / item.unit_cost)
        const qty = Math.min(item.gap, affordableQty)
        if (qty <= 0) continue

        const subtotal = qty * item.unit_cost
        remaining -= subtotal

        results.push({
          item_sku: item.item_sku,
          item_name: item.item_name,
          trend: item.trend,
          unit_cost: item.unit_cost,
          recommended_qty: qty,
          subtotal
        })
      }

      return results
    })

    const totalSpend = computed(() =>
      recommendations.value.reduce((sum, r) => sum + r.subtotal, 0)
    )

    const remainingBudget = computed(() => budget.value - totalSpend.value)

    const placeOrder = async () => {
      placingOrder.value = true
      orderConfirmation.value = null
      submitError.value = null
      try {
        const payload = {
          items: recommendations.value.map(r => ({
            item_sku: r.item_sku,
            quantity: r.recommended_qty
          })),
          budget: budget.value
        }
        orderConfirmation.value = await api.createRestockingOrder(payload)
      } catch (err) {
        submitError.value = 'Failed to place order: ' + err.message
      } finally {
        placingOrder.value = false
      }
    }

    onMounted(loadForecasts)

    return {
      t, currentCurrency, formatCurrency,
      loading, error,
      budget, recommendations, totalSpend, remainingBudget,
      placingOrder, orderConfirmation, submitError,
      placeOrder,
      currencySymbol
    }
  }
}
</script>

<style scoped>
.restocking {
  width: 100%;
}

.budget-control {
  padding: 20px;
  display: flex;
  align-items: center;
  gap: 20px;
}

.budget-slider {
  flex: 1;
  height: 8px;
  border-radius: 5px;
  background: #e2e8f0;
  outline: none;
  -webkit-appearance: none;
  appearance: none;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #3b82f6;
  cursor: pointer;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #3b82f6;
  cursor: pointer;
  border: none;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.budget-display {
  min-width: 150px;
  text-align: right;
}

.budget-value {
  font-size: 1.5em;
  font-weight: 600;
  color: #3b82f6;
}

.success-banner {
  background: #f0fdf4;
  border-left: 4px solid #16a34a;
  padding: 12px;
  margin-bottom: 20px;
  border-radius: 4px;
  color: #166534;
  font-size: 0.9em;
}

.error-banner {
  background: #fef2f2;
  border-left: 4px solid #ef4444;
  padding: 12px;
  margin-bottom: 20px;
  border-radius: 4px;
  color: #991b1b;
  font-size: 0.9em;
}

.empty-state {
  padding: 40px 20px;
  text-align: center;
  color: #64748b;
  font-size: 1.1em;
}

.qty-center {
  text-align: center;
}

.btn {
  padding: 8px 16px;
  border-radius: 4px;
  border: none;
  cursor: pointer;
  font-size: 0.95em;
  font-weight: 500;
  transition: all 0.2s;
}

.btn-primary {
  background: #3b82f6;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background: #2563eb;
  box-shadow: 0 4px 6px rgba(59, 130, 246, 0.3);
}

.btn-primary:disabled {
  background: #cbd5e1;
  cursor: not-allowed;
  opacity: 0.6;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>
