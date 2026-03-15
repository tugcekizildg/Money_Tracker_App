<script setup>
import { ref, computed, onMounted } from 'vue';
import { useToast } from 'vue-toastification';
import Header from '@/components/Header.vue';
import Balance from '@/components/Balance.vue';
import IncomeExpenses from '@/components/IncomeExpenses.vue';
import TransactionList from '@/components/TransactionList.vue';
import AddTransaction from '@/components/AddTransaction.vue';

const toast = useToast();

const transactions = ref([]);

//Retrieving transactions from local storage
onMounted(() => {
  const savedTransactions = JSON.parse(localStorage.getItem('transactions'));

  if (savedTransactions) {
    transactions.value = savedTransactions;
  }
});

//Total Money Calculation
const totalMoney = computed(() => {
  return transactions.value.reduce((acc, transaction) => {
    return acc + transaction.amount;
  }, 0);
});

//Income Transactions Calculation
const incomeTransactions = computed(() => {
  return transactions.value
    .filter((transaction) => transaction.amount > 0)
    .reduce((acc, transaction) => acc + transaction.amount, 0);
});

//Expense Transactions Calculation
const expenseTransactions = computed(() => {
  return transactions.value
    .filter((transaction) => transaction.amount < 0)
    .reduce((acc, transaction) => acc + transaction.amount, 0);
});

//Adding transaction
const handleTransactionSubmit = (transactionData) => {
  transactions.value.push({
    id: generateUniqueId(),
    text: capitalizeWords(transactionData.text),
    amount: transactionData.amount,
  });

  saveTransactionsToLocalStorage();

  toast.success('Transaction added successfully');
};

//Generating Unique Id Helper
const generateUniqueId = () => {
  return Math.floor(Math.random() * 1000000000);
};

//Deleting transaction
const handleTransactionDelete = (id) => {
  transactions.value = transactions.value.filter(
    (transaction) => transaction.id !== id,
  );

  saveTransactionsToLocalStorage();

  toast.success('Transaction deleted successfully');
};

//Saving to local storage
const saveTransactionsToLocalStorage = () => {
  localStorage.setItem('transactions', JSON.stringify(transactions.value));
};

//Capitalizing first letter
const capitalizeWords = (str) => {
  return str.replace(/\b\w/g, (char) => char.toUpperCase());
};
</script>

<template>
  <Header />
  <div class="container">
    <Balance :totalMoney />
    <IncomeExpenses :incomeTransactions :expenseTransactions />
    <TransactionList
      :transactions
      @delete-transaction="handleTransactionDelete" />
    <AddTransaction @add-transaction="handleTransactionSubmit" />
  </div>
</template>

<style scoped></style>
