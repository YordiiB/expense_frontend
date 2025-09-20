<template>
  <div class="p-6 max-w-6xl mx-auto flex flex-col md:flex-row gap-6">
    <!-- Add Expense Form -->
    <div class="md:w-1/2 bg-white shadow rounded-lg p-6">
      <h2 class="text-2xl font-bold mb-4 text-gray-800">Add Expense</h2>
      <div class="space-y-4">
        <div>
          <label class="block text-sm font-medium mb-1">Expense Date</label>
          <input type="date" v-model="form.expense_date" class="input w-full" />
        </div>

        <div>
          <label class="block text-sm font-medium mb-1">Category</label>
          <select v-model="form.category" class="input w-full">
            <option disabled value="">Select Category</option>
            <option
              v-for="cat in categories"
              :key="cat.name"
              :value="cat.category_name"
            >
              {{ cat.category_name }}
            </option>
          </select>
        </div>

        <div>
          <label class="block text-sm font-medium mb-1">Amount</label>
          <input type="number" v-model="form.amount" class="input w-full" placeholder="0.00" />
        </div>

        <div>
          <label class="block text-sm font-medium mb-1">Description</label>
          <textarea v-model="form.description" class="input w-full" placeholder="Optional"></textarea>
        </div>

        <div>
          <label class="block text-sm font-medium mb-1">Payment Method</label>
          <select v-model="form.payment_method" class="input w-full">
            <option>Cash</option>
            <option>Card</option>
            <option>Bank Transfer</option>
          </select>
        </div>

        <div class="flex justify-end mt-4">
          <Button appearance="primary" @click="submitExpense">Save</Button>
        </div>
      </div>
    </div>

    <!-- Expense Cards -->
    <div class="md:w-1/2 flex flex-col gap-4">
      <h2 class="text-2xl font-bold mb-4 text-gray-800">Expenses</h2>

      <div v-if="expenses.data.length === 0" class="text-gray-500">
        No expenses yet.
      </div>

      <div v-for="expense in expenses.data" :key="expense.name" class="bg-white shadow rounded-lg p-4 hover:shadow-lg transition">
        <div class="flex justify-between items-center mb-2">
          <span class="font-semibold text-gray-700">{{ expense.expense_date }}</span>
          <span class="font-semibold text-blue-600">{{ expense.amount }}</span>
        </div>
        <div class="flex justify-between items-center text-sm text-gray-600 mb-1">
          <span>Category: {{ expense.category }}</span>
          <span>Payment: {{ expense.payment_method }}</span>
        </div>
        <div class="text-gray-700 text-sm">
          {{ expense.description || "-" }}
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue"
import { Button, useList } from "frappe-ui"

const form = ref({
  expense_date: "",
  category: "",
  amount: "",
  description: "",
  payment_method: "Cash"
})

const categories = ref([])

const expenses = useList({
  doctype: "Expense",
  fields: ["name", "expense_date", "category", "amount", "description", "payment_method"],
  order_by: "expense_date desc"
})

// Fetch categories
const fetchCategories = async () => {
  try {
    const res = await frappe.call("frappe.client.get_list", {
      doctype: "Expense Category",
      fields: ["name", "category_name", "description"],
      order_by: "category_name asc"
    })
    categories.value = res.message || []
    if (categories.value.length > 0 && !form.value.category) {
      form.value.category = categories.value[0].category_name
    }
  } catch (e) {
    console.error("Failed to fetch categories:", e)
  }
}

// Submit new expense
const submitExpense = async () => {
  try {
    if (!form.value.category || !form.value.expense_date || !form.value.amount) {
      frappe.msgprint("Please fill all required fields.")
      return
    }

    await expenses.insert({ ...form.value })

    // Reset form, 
    form.value = {
      expense_date: "",
      category: categories.value[0]?.category_name || "",
      amount: "",
      description: "",
      payment_method: "Cash"
    }
  } catch (e) {
    console.error("Failed to add expense:", e)
    frappe.msgprint({ title: "Error", message: e.message || e })
  }
}

onMounted(() => fetchCategories())
</script>

<style>
.input {
  @apply w-full border rounded px-3 py-2;
}
</style>
