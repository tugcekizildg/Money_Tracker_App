<script setup>
const props = defineProps({
  transactions: {
    type: Array,
    required: true,
  },
});

const emit = defineEmits(['delete-transaction']);

const deleteTransaction = (id) => {
  emit('delete-transaction', id);
};
</script>
<template>
  <h3>History</h3>
  <ul id="list" class="list">
    <li
      v-for="transaction in transactions"
      :key="transaction.id"
      :class="transaction.amount < 0 ? 'minus' : 'plus'">
      {{ transaction.text }}
      <span>${{ transaction.amount }}</span>
      <button @click="deleteTransaction(transaction.id)" class="delete-btn">
        x
      </button>
    </li>
  </ul>
</template>
<style scoped>
h3 {
  border-bottom: 1px solid var(--color-white);
}

.minus,
.plus {
  border-radius: var(--radius-std);
}

.minus {
  color: var(--color-minus);
}

.plus {
  color: var(--color-plus);
}
</style>
