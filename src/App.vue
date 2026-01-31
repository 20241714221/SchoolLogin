<template>
  <section id='app'>
    <TodoHead @add='handleAdd' ></TodoHead>
    <TodoMain :list="list" @del='handleDel'></TodoMain>
    <TodoFooter></TodoFooter>
  </section>
</template>

<script>
import TodoFooter from './components/TodoFooter.vue'
import TodoHead from './components/TodoHead.vue'
import TodoMain from './components/TodoMain.vue'
export default {
  data(){
    return{
      list:[
        {id:1,name:'打篮球'},
        {id:2,name:'看电影'},
        {id:3,name:'逛街'},

      ]
    }
  },
  methods:{
    handleAdd(todoName){
      this.list.unshift({
        id :+new  Date(),
        name:todoName
      })      
    },
    handleDel(Did){
      this.list=this.list.filter(item=>item.id!==Did)
    }
  },
  components:{
    TodoFooter,
    TodoHead,
    TodoMain
  }
}
</script>

<style>

</style>