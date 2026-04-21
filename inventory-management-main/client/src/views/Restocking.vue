<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Set a budget and get demand-driven restock recommendations</p>
    </div>

    <div v-if="loading" class="loading">Loading demand forecasts...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Budget Control Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Restocking Budget</h3>
        </div>
        <div class="budget-section">
          <input
            type="range"
            min="0"
            max="10000"
            step="100"
            v-model.number="budget"
            class="budget-slider"
          />
          <div class="budget-labels">
            <span>$0</span>
            <span class="budget-value">${{ budget.toLocaleString() }}</span>
            <span>$10,000</span>
          </div>
          <div class="budget-summary">
            <div class="budget-stat">
              <span class="stat-label">ITEMS RECOMMENDED</span>
              <span class="stat-value">{{ recommendedItems.length }}</span>
            </div>
            <div class="budget-stat">
              <span class="stat-label">ESTIMATED TOTAL</span>
              <span class="stat-value">${{ estimatedTotal.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</span>
            </div>
            <div class="budget-stat">
              <span class="stat-label">REMAINING BUDGET</span>
              <span class="stat-value" :class="{ 'over-budget': remainingBudget < 0 }">
                ${{ Math.abs(remainingBudget).toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}
              </span>
            </div>
          </div>
        </div>
      </div>

      <!-- Recommendations Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items ({{ recommendedItems.length }})</h3>
          <button
            class="btn-primary"
            :disabled="recommendedItems.length === 0 || submitting"
            @click="placeOrder"
          >
            {{ submitting ? 'Placing Order...' : 'Place Order' }}
          </button>
        </div>

        <div v-if="budget === 0" class="empty-state">
          Set a budget above to see restocking recommendations.
        </div>

        <div v-else-if="recommendedItems.length === 0" class="empty-state">
          No items fit within your current budget. Try increasing the budget.
        </div>

        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Trend</th>
                <th>Current Demand</th>
                <th>Forecasted Demand</th>
                <th>Restock Qty</th>
                <th>Unit Cost</th>
                <th>Estimated Cost</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendedItems" :key="item.id">
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td><span :class="['badge', item.trend]">{{ item.trend }}</span></td>
                <td>{{ item.current_demand }}</td>
                <td><strong>{{ item.forecasted_demand }}</strong></td>
                <td><strong>{{ item.restock_qty }}</strong></td>
                <td>${{ item.unit_cost.toFixed(2) }}</td>
                <td><strong>${{ item.estimated_cost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Success Banner -->
      <div v-if="orderSuccess" class="success-banner">
        ✓ Restocking order submitted successfully! View it in the <router-link to="/orders">Orders tab</router-link> under "Submitted Restocking Orders".
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(true)
    const error = ref(null)
    const allForecasts = ref([])
    const budget = ref(0)
    const submitting = ref(false)
    const orderSuccess = ref(false)

    const loadForecasts = async () => {
      try {
        loading.value = true
        error.value = null
        allForecasts.value = await api.getDemandForecasts()
      } catch (err) {
        error.value = 'Failed to load demand forecasts: ' + err.message
        console.error('Load error:', err)
      } finally {
        loading.value = false
      }
    }

    // Recommendation logic: items with trend=increasing or stable, sorted cheapest-first
    const recommendedItems = computed(() => {
      if (budget.value === 0) return []

      const candidates = allForecasts.value
        .filter(f => f.trend === 'increasing' || f.trend === 'stable')
        .map(f => ({
          ...f,
          restock_qty: Math.max(0, f.forecasted_demand - f.current_demand),
          estimated_cost: Math.max(0, f.forecasted_demand - f.current_demand) * f.unit_cost
        }))
        .filter(f => f.restock_qty > 0 && f.estimated_cost > 0)
        .sort((a, b) => a.estimated_cost - b.estimated_cost) // cheapest-first greedy fill

      const result = []
      let remaining = budget.value
      for (const item of candidates) {
        if (item.estimated_cost <= remaining) {
          result.push(item)
          remaining -= item.estimated_cost
        }
      }
      return result
    })

    const estimatedTotal = computed(() =>
      recommendedItems.value.reduce((sum, item) => sum + item.estimated_cost, 0)
    )

    const remainingBudget = computed(() => budget.value - estimatedTotal.value)

    const placeOrder = async () => {
      if (recommendedItems.value.length === 0) return
      try {
        submitting.value = true
        orderSuccess.value = false
        const payload = {
          budget: budget.value,
          items: recommendedItems.value.map(item => ({
            item_sku: item.item_sku,
            item_name: item.item_name,
            quantity: item.restock_qty,
            unit_cost: item.unit_cost,
            estimated_cost: item.estimated_cost
          }))
        }
        await api.createRestockOrder(payload)
        orderSuccess.value = true
        // Reset for next order
        budget.value = 0
      } catch (err) {
        error.value = 'Failed to submit order: ' + err.message
        console.error('Submit error:', err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadForecasts)

    return {
      loading,
      error,
      budget,
      submitting,
      orderSuccess,
      recommendedItems,
      estimatedTotal,
      remainingBudget,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-section {
  padding: 1rem 0;
}

.budget-slider {
  width: 100%;
  height: 6px;
  accent-color: var(--accent);
  cursor: pointer;
  margin-bottom: 0.5rem;
  border-radius: 3px;
}

.budget-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.875rem;
  color: var(--text-muted);
  margin-bottom: 1.5rem;
}

.budget-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--text-primary);
  text-align: center;
}

.budget-summary {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  background: var(--bg-app);
  border-radius: 8px;
  padding: 1rem;
}

.budget-stat {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.stat-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.stat-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--text-primary);
}

.over-budget {
  color: var(--danger);
}

.btn-primary {
  background: var(--accent);
  color: white;
  border: none;
  padding: 0.625rem 1.5rem;
  border-radius: 6px;
  font-weight: 600;
  font-size: 0.875rem;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-primary:hover:not(:disabled) {
  background: #2563eb;
}

.btn-primary:disabled {
  background: var(--border-strong);
  color: var(--text-muted);
  cursor: not-allowed;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: var(--text-muted);
  font-size: 0.938rem;
}

.success-banner {
  background: var(--success-bg);
  border: 1px solid rgba(16, 185, 129, 0.3);
  color: var(--success);
  padding: 1rem 1.25rem;
  border-radius: 8px;
  font-weight: 500;
  margin-top: 1rem;
}

.success-banner a {
  color: var(--success);
  text-decoration: underline;
  font-weight: 600;
}

.success-banner a:hover {
  opacity: 0.8;
}

@media (max-width: 768px) {
  .budget-summary {
    grid-template-columns: 1fr;
  }

  .budget-labels {
    font-size: 0.75rem;
  }

  .budget-value {
    font-size: 1.25rem;
  }
}
</style>
