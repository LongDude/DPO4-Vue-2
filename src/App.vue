<script setup lang="ts">
import { ref, reactive, defineComponent } from 'vue'
import ResumeData from './ts/resumeData'
import Form from './components/Form.vue'
import Resume from './components/Resume.vue'

const resumeData = reactive<ResumeData>(new ResumeData())
</script>

<template>
  <div class="wrapper bg"></div>
  <main class="center-wrapper">
    <Form :resume-data="resumeData"></Form>
    <Resume :resume-data="resumeData"></Resume>
  </main>
</template>

<style scoped>
body {
  overflow-y: scroll;
}

.wrapper {
  position: fixed;
  width: 100%;
  height: 100%;
  z-index: 0;
}

.bg {
  position: fixed;
  display: block;
  width: 100vw;
  height: 100vh;
  z-index: 0;
  background-image: url('img/bg.jpeg');
  background-repeat: no-repeat;
  background-size: cover;
  filter: sepia() blur(10px) hue-rotate(150deg);
}

.center-wrapper {
  position: absolute;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  width: 100vw;
  z-index: 0;
  padding: 100px;
}

main > * {
  box-sizing: content-box;
  background-color: white;
  padding: 10px;
  border-radius: 15px;
  border-color: rgb(46, 143, 233);
  border-width: 2px;
  border-style: solid;
  -webkit-box-shadow: 16px 13px 38px -6px rgba(112, 183, 215, 1);
  -moz-box-shadow: 16px 13px 38px -6px rgba(112, 183, 215, 1);
  box-shadow: 16px 13px 38px -6px rgba(112, 183, 215, 1);
}
</style>
