<!-- <template>
  <div>
    <h1>{{ title }}</h1>
    <p>Count: {{ count }}</p>

    <button @click="increase">+</button>
    <button @click="decrease">-</button>
    //template is what the user sees, the ui 
  </div>
</template>

<script>
export default {
  data() {
    return {
      title: "Vue 2 Beginner App",
      count: 0
      // data() is the app's memory
      // temporily stores the changes, depending on what data is being inserted
      // when user clicks on + btn , count changes from 0 -- 1
      // Vue watches count and notices the change, then renders the template
    }
  },
  methods: {
    increase() {
      this.count++
    },
    decrease() {
      this.count--
      // method is how the user interacts
      // this defines the behaviour of the element
    }
  }
}
</script> -->

<template>
  <div>
    <h1>{{ title }}</h1>

    <input v-model="name" placeholder="Enter your name">
    <button @click="name = ''">Clear</button>


    <p>Hello, {{ name }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      title: "Vue 2 v-model Example",
      name: ""
    }
  }
}
</script>
