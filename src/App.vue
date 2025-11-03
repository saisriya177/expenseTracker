<script setup>
import Header from './components/Header.vue';
import TotalBalance from './components/TotalBalance.vue';
import IncomeExpenses from './components/IncomeExpenses.vue';
import Transaction from "./components/Transaction.vue"
import AddTransaction from "./components/AddTransaction.vue"
import { ref,computed, onMounted } from 'vue';
import { useToast } from 'vue-toastification'
const toast = useToast()


const transactions = ref([])

//total balance
const total = computed(
  ()=>{
    return transactions.value.reduce((acc,transactions)=>{
       return acc+transactions.amount;
    },0)
  }
)

//get income
const income =  computed(
  ()=>{
    return transactions.value
    .filter((transactions)=>transactions.amount>0)
    .reduce((acc,transactions)=>{
       return acc+transactions.amount;
    },0).toFixed(2)
  }
)
//get expenses
const expenses =  computed(
  ()=>{
    return transactions.value
   .filter((transactions)=>transactions.amount<0)
    .reduce((acc,transactions)=>{
       return acc+transactions.amount;
    },0).toFixed(2)
  }
)

const generateId = ()=>{
  return Math.floor(Math.random()*1000000)
}
const handleSubmit = (transactionData)=>{
   transactions.value.push({
    id:generateId(),
    text:transactionData.text,
    amount:transactionData.amount
   });
   saveToLocalStorage();
   toast.success('Transaction added')
   //console.log(generateId())
}

const handleDeleted=(transactionId)=>{
    transactions.value = transactions.value.filter((transaction)=>(
      transaction.id !== transactionId
    ));
    saveToLocalStorage();
  toast.success('Transaction deleted')
}

onMounted(()=>{
  const savedTranscations = JSON.parse(localStorage.getItem('transactions'));

  if(savedTranscations){
    transactions.value=savedTranscations
  }
})

const saveToLocalStorage = ()=>{
  localStorage.setItem('transactions',JSON.stringify(transactions.value))
}




</script>

<template>
  <Header />
 <div class="container">
    <TotalBalance :total="total"/>
    <IncomeExpenses :income="+income" :expenses="+expenses"/>
    <Transaction  
    :transactions = "transactions"
    @transactionDeleted="handleDeleted"
    />
    <AddTransaction 
    @transactionSubmitted="handleSubmit"
    />
 </div>
</template>