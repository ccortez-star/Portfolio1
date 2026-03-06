<template>
  <section>
<h1> Projects</h1>
<p> A few things I've built while learning </p>
<!-- 
  - <url>: unordered list = bulleted list 
  - <ol>: Ordered list= Numbered list 
  - <li>: List item. 
-->
 <ul>
  <li>page </li>
    <li>app </li>
      <li>color </li>
      <li>
        v-for="project in Projects"
      :key="project.id"

        <div>{{ Project.name }}</div>
        <div> {{ projeject.desc }}</div>
        <span> {{ project.tag }}</span>
              <!-- Span is an iline element-->

            </li>

 </ul>

  </section>
 </template>

  <script>
  let Projects=[
    { id:3,
      name:"lorem",
    desc:"desc",
  tag:"Vue 3"  
 },
    { id:2, 
      name:"lorem",
    desc:"desc",
  tag:"Vue 3"  
 },
    { id:3,
      name:"lorem",
    desc:"desc",
  tag:"Vue 3"  
 },
  ]


</script>

<style>
.project.list {

  list-style: none;
  display: flex;
  flex-direction: cloumn;
  gap: 1rem;
  max-width
}
</style>