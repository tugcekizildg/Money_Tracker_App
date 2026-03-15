<script setup>
import { ref } from 'vue';
import { useToast } from 'vue-toastification';

const text = ref('');
const amount = ref('');

const emit = defineEmits(['add-transaction']);

const toast = useToast();
const onSubmit = () => {
  if (!text.value || !amount.value) {
    toast.error('Both text and amount must be filled');
  }

  const transactionData = {
    text: text.value,
    amount: parseFloat(amount.value),
  };

  emit('add-transaction', transactionData);
  text.value = '';
  amount.value = '';
};
</script>
<template>
  <h3>Add new transaction</h3>
  <form id="form" @submit.prevent="onSubmit">
    <div class="form-control">
      <label for="text">Text</label>
      <input v-model="text" type="text" id="text" placeholder="Enter text..." />
    </div>
    <div class="form-control">
      <label for="amount"
        >Amount
        <span class="details">(negative - expense, positive - income)</span>
      </label>
      <input
        v-model="amount"
        type="text"
        id="amount"
        placeholder="Enter amount..." />
    </div>
    <button class="btn">
      Add transaction
      <i><i class="fa-solid fa-angle-right right-arrow"></i></i>
    </button>
  </form>
</template>
<style scoped>
h3 {
  color: var(--color-btn);
  border-bottom: 1px solid var(--color-btn);
}
</style>
