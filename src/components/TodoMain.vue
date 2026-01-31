<template>
    <section class="main">
    <ul class="todo-list">
      <li v-for="(item,index) in list" :key="item.id" class="todo">
        <div class="view">
          <span class="index">{{index+1}}.</span>
          <label>{{item.name}}</label>
          <button @click="handleDel(item.id)" class="destroy">*</button>
        </div>
      </li>
    </ul>
  </section>
</template>

<script>
export default {
    props:{
        list:Array
    },
    methods:{
       handleDel(Did){
        this.$emit('del',Did)
       }
    }
}
</script>

<style>

</style>