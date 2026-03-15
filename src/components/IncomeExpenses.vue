<script setup>
const props = defineProps({
  incomeTransactions: {
    type: Number,
    required: true,
  },
  expenseTransactions: {
    type: Number,
    required: true,
  },
});
</script>
<template>
  <div class="inc-exp-container">
    <div class="income">
      <h4>Income</h4>
      <p id="money-plus">${{ incomeTransactions }}</p>
    </div>
    <div class="expense">
      <h4>Expense</h4>
      <p id="money-minus" class="money minus">${{ expenseTransactions }}</p>
    </div>
  </div>
</template>
<style scoped>
.income {
  color: var(--color-plus);
}

.expense {
  color: var(--color-minus);
}

h4 {
  text-decoration: underline;
  text-underline-offset: 6px;
}

p {
  margin: 0;
  margin-block-start: var(--spacing-5);
  font-size: 1.25rem;
  letter-spacing: 1px;
}
</style>
