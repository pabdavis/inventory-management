<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Budget Card -->
      <div class="card">
        <div class="card-header">
          <span class="card-title">{{ t('restocking.budgetLabel') }}</span>
          <span class="budget-display">{{ currencySymbol }}{{ budget.toLocaleString() }}</span>
        </div>
        <input
          type="range"
          v-model.number="budget"
          :min="minBudget"
          :max="maxBudget"
          :step="budgetStep"
          class="budget-slider"
        />
        <div class="budget-range-labels">
          <span>{{ currencySymbol }}{{ minBudget.toLocaleString() }}</span>
          <span>{{ currencySymbol }}{{ maxBudget.toLocaleString() }}</span>
        </div>
        <p class="budget-help">{{ t('restocking.budgetHelp') }}</p>
      </div>

      <!-- Stats Row -->
      <div class="stats-grid">
        <div class="stat-card info">
          <div class="stat-label">{{ t('restocking.itemsSelected', { count: recommendedItems.length }) }}</div>
          <div class="stat-value">{{ recommendedItems.length }}</div>
        </div>
        <div class="stat-card warning">
          <div class="stat-label">{{ t('restocking.totalCost') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ totalCost.toLocaleString() }}</div>
        </div>
        <div :class="['stat-card', remainingBudget < 0 ? 'danger' : 'success']">
          <div class="stat-label">{{ t('restocking.remainingBudget') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ remainingBudget.toLocaleString() }}</div>
        </div>
      </div>

      <!-- Recommendations Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendations') }}</h3>
          <button
            v-if="recommendedItems.length > 0"
            class="btn-primary"
            :disabled="placing"
            @click="placeOrder"
          >
            {{ placing ? t('restocking.placing') : t('restocking.placeOrder') }}
          </button>
        </div>

        <div v-if="orderSuccess" class="order-success">
          {{ t('restocking.orderPlaced') }}
        </div>
        <div v-if="orderError" class="order-error">
          {{ t('restocking.orderFailed') }}
        </div>

        <div v-if="allCandidates.length === 0" class="empty-state">
          {{ t('restocking.noForecastData') }}
        </div>
        <div v-else-if="recommendedItems.length === 0" class="empty-state">
          {{ t('restocking.noRecommendations') }}
        </div>
        <div v-else class="table-container">
          <table class="restocking-table">
            <thead>
              <tr>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.itemName') }}</th>
                <th>{{ t('restocking.table.warehouse') }}</th>
                <th>{{ t('restocking.table.onHand') }}</th>
                <th>{{ t('restocking.table.reorderPoint') }}</th>
                <th>{{ t('restocking.table.forecastedDemand') }}</th>
                <th>{{ t('restocking.table.quantityToOrder') }}</th>
                <th>{{ t('restocking.table.unitCost') }}</th>
                <th>{{ t('restocking.table.totalCost') }}</th>
                <th>{{ t('restocking.table.trend') }}</th>
                <th>{{ t('restocking.table.priority') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendedItems" :key="item.sku">
                <td><strong>{{ item.sku }}</strong></td>
                <td>{{ item.name }}</td>
                <td>{{ item.warehouse }}</td>
                <td>{{ item.quantity_on_hand }}</td>
                <td>{{ item.reorder_point }}</td>
                <td>{{ item.forecasted_demand }}</td>
                <td>{{ item.quantity_to_order }}</td>
                <td>{{ currencySymbol }}{{ item.unit_cost.toLocaleString() }}</td>
                <td>{{ currencySymbol }}{{ item.item_cost.toLocaleString() }}</td>
                <td>
                  <span :class="['badge', item.trend === 'increasing' ? 'warning' : item.trend === 'stable' ? 'info' : 'danger']">
                    {{ item.trend }}
                  </span>
                </td>
                <td>
                  <span v-if="item.below_reorder_point" class="badge danger">
                    {{ t('restocking.belowReorderPoint') }}
                  </span>
                  <span v-else-if="item.trend === 'increasing'" class="badge warning">
                    {{ t('restocking.increasingTrend') }}
                  </span>
                  <span v-else class="badge info">Stable</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useFilters } from '../composables/useFilters'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency } = useI18n()
    const { selectedLocation, selectedCategory, getCurrentFilters } = useFilters()

    const loading = ref(false)
    const error = ref(null)
    const forecasts = ref([])
    const inventoryItems = ref([])
    const budget = ref(100000)
    const placing = ref(false)
    const orderSuccess = ref(false)
    const orderError = ref(false)

    const minBudget = 10000
    const maxBudget = 500000
    const budgetStep = 5000

    const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')

    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        const [forecastData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory({ warehouse: getCurrentFilters().warehouse, category: getCurrentFilters().category })
        ])
        forecasts.value = forecastData
        inventoryItems.value = inventoryData
      } catch (err) {
        error.value = 'Failed to load restocking data'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    watch([selectedLocation, selectedCategory], () => {
      loadData()
    })

    onMounted(() => loadData())

    const inventoryBySku = computed(() => {
      const map = {}
      for (const item of inventoryItems.value) {
        map[item.sku] = item
      }
      return map
    })

    const allCandidates = computed(() => {
      return forecasts.value
        .map(forecast => {
          const inv = inventoryBySku.value[forecast.item_sku]
          if (!inv) return null
          const quantity_to_order = Math.max(0, forecast.forecasted_demand - inv.quantity_on_hand)
          const item_cost = Math.round(quantity_to_order * inv.unit_cost * 100) / 100
          return {
            sku: forecast.item_sku,
            name: forecast.item_name,
            warehouse: inv.warehouse,
            category: inv.category,
            quantity_on_hand: inv.quantity_on_hand,
            reorder_point: inv.reorder_point,
            unit_cost: inv.unit_cost,
            forecasted_demand: forecast.forecasted_demand,
            trend: forecast.trend,
            quantity_to_order,
            item_cost,
            below_reorder_point: inv.quantity_on_hand <= inv.reorder_point
          }
        })
        .filter(item => item !== null && item.quantity_to_order > 0)
    })

    const recommendedItems = computed(() => {
      const sorted = [...allCandidates.value].sort((a, b) => {
        if (a.below_reorder_point !== b.below_reorder_point)
          return a.below_reorder_point ? -1 : 1
        const aInc = a.trend === 'increasing' ? 1 : 0
        const bInc = b.trend === 'increasing' ? 1 : 0
        if (aInc !== bInc) return bInc - aInc
        return b.item_cost - a.item_cost
      })
      const selected = []
      let remaining = budget.value
      for (const item of sorted) {
        if (item.item_cost <= remaining) {
          selected.push(item)
          remaining -= item.item_cost
        }
      }
      return selected
    })

    const totalCost = computed(() => Math.round(recommendedItems.value.reduce((sum, item) => sum + item.item_cost, 0)))

    const remainingBudget = computed(() => budget.value - totalCost.value)

    const placeOrder = async () => {
      if (!recommendedItems.value.length) return
      try {
        placing.value = true
        orderSuccess.value = false
        orderError.value = false
        const first = recommendedItems.value[0]
        await api.placeRestockingOrder({
          items: recommendedItems.value.map(item => ({
            sku: item.sku,
            name: item.name,
            quantity: item.quantity_to_order,
            unit_price: item.unit_cost
          })),
          total_value: totalCost.value,
          warehouse: first.warehouse,
          category: first.category
        })
        orderSuccess.value = true
        setTimeout(() => { orderSuccess.value = false }, 5000)
      } catch (err) {
        orderError.value = true
        console.error('Failed to place restocking order:', err)
      } finally {
        placing.value = false
      }
    }

    return {
      t,
      loading,
      error,
      forecasts,
      inventoryItems,
      budget,
      placing,
      orderSuccess,
      orderError,
      minBudget,
      maxBudget,
      budgetStep,
      currencySymbol,
      inventoryBySku,
      allCandidates,
      recommendedItems,
      totalCost,
      remainingBudget,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

.budget-display {
  font-size: 1.75rem;
  font-weight: 700;
  color: #3b82f6;
  letter-spacing: -0.025em;
}

.budget-slider {
  width: 100%;
  margin: 0.75rem 0 0.5rem;
  accent-color: #3b82f6;
  cursor: pointer;
}

.budget-range-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.8rem;
  color: #64748b;
  margin-bottom: 0.5rem;
}

.budget-help {
  font-size: 0.875rem;
  color: #64748b;
  margin-top: 0.25rem;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}

.btn-primary {
  background: #3b82f6;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 0.5rem 1.25rem;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.btn-primary:hover:not(:disabled) {
  background: #2563eb;
}

.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.order-success {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.875rem 1rem;
  border-radius: 6px;
  margin-bottom: 1rem;
  font-size: 0.938rem;
  font-weight: 500;
}

.order-error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: 0.875rem 1rem;
  border-radius: 6px;
  margin-bottom: 1rem;
  font-size: 0.938rem;
  font-weight: 500;
}

.restocking-table {
  table-layout: auto;
  width: 100%;
}
</style>
