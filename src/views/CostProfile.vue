<script setup>
import { ref, reactive } from 'vue';
import { validateCostProfile } from '@/Validators/Validator';
import LoaderComponent from '@/components/icons/LoaderComponent.vue';

const cost = reactive({
  product_id: null,
  return_rate: null,
  payment_gateway_fee: null,
  packaging_cost: null,
  shipping_cost: null,
  miscellanious: null,
})

const errors = reactive({
  product_id: '',
  return_rate: '',
  payment_gateway_fee: '',
  packaging_cost: '',
  shipping_cost: '',
  miscellanious: '',
})
const isLoading = ref(false)

async function saveCost(){
  isLoading.value = true
  await new Promise(resolve => setTimeout(resolve, 3000))
  isLoading.value = false
}
async function calculateCost(){
  isLoading.value = true
  await new Promise(resolve => setTimeout(resolve, 3000))
  isLoading.value = false
}
</script>

<template>
    <div class="container">
      <LoaderComponent v-if="isLoading"/>
      <div class="page-header">
        <h1>Hidden Cost Profile</h1>
        <a href="/products" class="btn btn-outline">Back to Products</a>
      </div>

      <div id="alert"></div>

      <div class="card">
        <p style="margin-bottom: 1.2rem; color: #666; font-size: 0.9rem">
          These are the real costs that silently eat into your margin. All
          fields are optional — leave at 0 if not applicable.
        </p>

        <div class="form-row">
          <div class="form-group">
            <div class="field-header">
              <label>Return Rate %</label>
              <span v-if="errors.return_rate" class="error">{{ errors.return_rate }}</span>
            </div>
            <input
              v-model.number="cost.return_rate"
              @input="errors.return_rate = (cost.return_rate >= 0) ? '' : 'Return Rate must be greater than 0'"
              placeholder="e.g. 5"
              step="0.01"
              min="0"
              max="100"
            />
          </div>
          <div class="form-group">
            <div class="field-header">
              <label>Payment Gateway Fee %</label>
              <span v-if="errors.payment_gateway_fee" class="error">{{ errors.payment_gateway_fee }}</span>
            </div>
            <input
              v-model.number="cost.payment_gateway_fee"
              @input="errors.payment_gateway_fee = (cost.payment_gateway_fee >= 0) ? '' : 'Gateway must be greater than 0'"
              placeholder="e.g. 2.5"
              step="0.01"
              min="0"
              max="100"
            />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <div class="field-header">
              <label>Packaging Cost (per unit)</label>
              <span v-if="errors.packaging_cost" class="error">{{ errors.packaging_cost }}</span>
            </div>
            <input
              v-model.number="cost.packaging_cost"
              @input="errors.packaging_cost = (cost.packaging_cost >= 0) ? '' : 'Packaging must be greater than 0'"
              placeholder="e.g. 150"
              step="0.01"
              min="0"
            />
          </div>
          <div class="form-group">
            <div class="field-header">
              <label>Shipping Cost (per unit)</label>
              <span v-if="errors.shipping_cost" class="error">{{ errors.shipping_cost }}</span>
            </div>
            <input
              v-model.number="cost.shipping_cost"
              @input="errors.shipping_cost = (cost.shipping_cost >= 0) ? '' : 'Shipping must be greater than 0'"
              placeholder="e.g. 200"
              step="0.01"
              min="0"
            />
          </div>
        </div>

        <div class="form-group">
          <div class="field-header">
              <label>Miscellaneous Cost (per unit)</label>
              <span v-if="errors.miscellanious" class="error">{{ errors.miscellanious }}</span>
            </div>
          <input
            v-model.number="cost.miscellanious"
            @input="errors.miscellanious = (cost.miscellanious >= 0) ? '' : 'Miscellanious must be greater than 0'"
            placeholder="e.g. 50"
            step="0.01"
            min="0"
          />
        </div>

        <div class="actions">
          <button @click="saveCost()" class="btn btn-primary">
            Save Cost Profile
          </button>
          <button @click="calculateCost()" class="btn btn-success" id="calcBtn">
            Save & Calculate
          </button>
        </div>
      </div>
    </div>
</template>