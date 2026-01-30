<template>
  <div class="app">
   
    <div class="sidebar">
      <h2 class="logo">GLORY ACADEMY</h2>
      <ul>
        <li class="active">Chess Game</li>
        <li>Friends</li>
        <li>Profile</li>
      </ul>
    </div>

    
    <div class="main">
      <h1>Play Chess</h1>

     
      <div class="board">
        <div
          v-for="(square, index) in 64"
          :key="index"
          :class="[
            'square',
            (Math.floor(index / 8) + index) % 2 === 0
              ? 'light'
              : 'dark'
          ]"
        ></div>
      </div>

   
      <div class="timer">05 : 42</div>
    </div>
  </div>
</template>

<script>
export default {
  name: "App",
};
</script>

<style>

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}


.app {
  display: flex;
  height: 100vh;
  background-color: #0f172a;
  color: white;
  font-family: Arial, sans-serif;
}


.sidebar {
  width: 220px;
  background-color: #020617;
  padding: 20px;
}

.logo {
  color: #3b82f6;
  margin-bottom: 30px;
  font-size: 18px;
}

.sidebar ul {
  list-style: none;
}

.sidebar li {
  padding: 10px;
  cursor: pointer;
}

.sidebar li.active {
  background-color: #1e293b;
  border-radius: 6px;
}


.main {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 30px;
}


.board {
  display: grid;
  grid-template-columns: repeat(8, 60px);
  grid-template-rows: repeat(8, 60px);
  margin-top: 5px;
  border: 6px solid #7c4a1d;
}

.square {
  width: 60px;
  height: 60px;
}

.light {
  background-color: #f5f5dc;
}

.dark {
  background-color: #8b5a2b;
}


.timer {
  margin-top: 5px;
  background-color: #1e293b;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: bold;
}
</style>
