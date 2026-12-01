<template>
  <!-- If we want to focus input/select field programatically then we have to add tabIndex=-1 -->
  <div @keydown="updateInputSearch">
    <div
      role="select"
      tabindex="-1"
      class="selected-product-field"
      @click="toggleDropdown"
      @keydown="navigateOption"
      ref="selectEl"
    >
      <div class="selected-product">
        {{ selectedOption }}
      </div>
      <ChevronDown />
    </div>
    <div class="dropdown-container" v-if="showDropdown" v-click-outside ref="dropdownEl">
      <div v-if="showSearchField" class="input-container" role="input" ref="inputContainerEl">
        <input
          type="text"
          v-model="userSearch"
          name="search"
          ref="inputEl"
          autocomplete="off"
          @keydown="navigateOption"
          @input="debounceSearch"
        />
        <SearchIcon class="input-search" />
      </div>
      <ul class="all-options" ref="allOptionsEl" tabindex="-1">
        <li
          v-for="(product, index) in allProducts"
          :key="product.id"
          ref="optionRef"
          role="option"
          class="option"
          :class="{ 'option-bg': hoverOption === index || product.title === selectedOption }"
          @click="selectOption(index)"
        >
          {{ product.title }}
        </li>
        <li v-if="isLoading" class="loadMore">Loading...</li>
        <li v-if="!isLoading && !allProducts.length" class="no-result-found">No results found</li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { nextTick, ref, useTemplateRef } from 'vue'
import ChevronDown from 'vue-material-design-icons/ChevronDown.vue'
import SearchIcon from 'vue-material-design-icons/Magnify.vue'

const limit = 20
const THRESHOLD = 200
const MIN_SEARCH_LENGTH = 3

const selectedOption = ref('')
const userSearch = ref('')
const skip = ref(0)
const allProducts = ref([])
const showDropdown = ref(false)
const isLoading = ref(false)
const totalProducts = ref(0)
const hoverOption = ref(-1)

defineProps({
  showSearchField: {
    type: Boolean,
    default: false,
  },
})

const allOptionsEl = useTemplateRef('allOptionsEl')
const inputEl = useTemplateRef('inputEl')
const optionRef = useTemplateRef('optionRef')
const inputContainerEl = useTemplateRef('inputContainerEl')
const selectEl = useTemplateRef('selectEl')
const dropdownEl = useTemplateRef('dropdownEl')

const closeDropdown = (userClickEl) => {
  console.log(userClickEl.target)
  if (
    !dropdownEl.value.contains(userClickEl.target) &&
    !selectEl.value?.contains(userClickEl.target)
  ) {
    showDropdown.value = false
  }
}

const vClickOutside = {
  mounted() {
    window.addEventListener('click', closeDropdown)
  },
  beforeUnmount() {
    window.removeEventListener('click', closeDropdown)
    allOptionsEl.value?.removeEventListener('scroll', scrollToFetchNextProducts)
  },
}

let timer = null

const debounceSearch = () => {
  console.log('debounce search')
  clearTimeout(timer)
  timer = setTimeout(() => {
    allProducts.value = []
    hoverOption.value = -1
    skip.value = 0
    fetchProducts()
  }, 1000)
}

const fetchProducts = async () => {
  const isReachEnd = totalProducts.value / limit < skip.value
  if (isReachEnd) return
  isLoading.value = true
  const { products, total } = await (
    await fetch(
      `https://dummyjson.com/products/search?q=${userSearch.value}&limit=${limit}&skip=${skip.value * limit}`,
    )
  ).json()
  allProducts.value = [...allProducts.value, ...products]
  totalProducts.value = total
  skip.value++
  isLoading.value = false
}

const toggleDropdown = () => {
  showDropdown.value = !showDropdown.value
  if (showDropdown.value) {
    selectEl.value.focus()
  }
  nextTick(() => {
    applyScrollEventListener()
  })
}

const selectOption = (index) => {
  if (typeof index === 'number') {
    hoverOption.value = index
  }
  selectedOption.value = allProducts.value[hoverOption.value].title
  showDropdown.value = false
}

const updateInputSearch = (event) => {
  if (
    showDropdown.value &&
    ((event.keyCode >= 97 && event.keyCode <= 123) || (event.keyCode >= 65 && event.keyCode <= 91))
  ) {
    inputEl.value.focus()
  }
}

fetchProducts()

const moveToNextOption = () => {
  if (hoverOption.value === allProducts.value.length) return
  hoverOption.value++
  showOptionIntoView()
}
const moveToPrevOption = () => {
  if (hoverOption.value === 0) return
  hoverOption.value--
  showOptionIntoView()
}

const showOptionIntoView = () => {
  optionRef.value[hoverOption.value]?.scrollIntoView({
    behavior: 'smooth',
    block: 'nearest',
  })
}

const navigateOption = (event) => {
  if (event.key === 'ArrowDown') {
    moveToNextOption()
  } else if (event.key === 'ArrowUp') {
    moveToPrevOption()
  } else if (event.key === 'Enter') {
    selectOption()
  }
}

const scrollToFetchNextProducts = ({ target }) => {
  if (
    target.clientHeight + target.scrollTop + THRESHOLD >= target.scrollHeight &&
    !isLoading.value
  ) {
    fetchProducts()
  }
}

const applyScrollEventListener = () => {
  allOptionsEl.value?.addEventListener('scroll', scrollToFetchNextProducts)
}
</script>

<style scoped>
.selected-product-field {
  padding: 5px 10px;
  border-radius: 5px;
  width: 200px;
  border: 1px solid grey;
  cursor: pointer;
  display: flex;
  margin-bottom: 5px;
}
.selected-product-field .selected-product {
  width: 90%;
}
.selected-product-field span {
  color: gray;
}
.dropdown-container {
  box-sizing: border-box;
  width: 300px;
  border: 1px solid gray;
  padding: 10px;
  border-radius: 5px;
}
.selected-product-field:focus {
  border: 2px solid black;
}
.input-container {
  position: relative;
  height: 30px;
}
input {
  width: stretch;
  border-radius: 5px;
  height: stretch;
  border-style: solid;
}
.input-container span {
  color: gray;
}
.input-search {
  position: absolute;
  right: 0;
}
.all-options {
  border-radius: 4px;
  margin-top: 2px;
  max-height: 300px;
  overflow-y: auto;
  padding: 0;
}
.option {
  cursor: pointer;
  height: 40px;
  display: flex;
  align-items: center;
  padding: 0px 5px;
}
.loadMore {
  justify-content: center;
}
.option-bg {
  background: rgb(244, 237, 237);
}
li {
  display: flex;
  justify-content: space-between;
  border-radius: 5px;
}
li:hover {
  background: rgb(244, 237, 237);
}
.no-result-found {
  justify-content: center;
  padding: 10px 0px 0px;
}
</style>
