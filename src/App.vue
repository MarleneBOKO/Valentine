<script setup>
import { ref, onMounted } from 'vue'

const accepted = ref(false)
const yesScale = ref(1)
const message = ref("Billy, will you be my Valentine?")
const isMoved = ref(false) 

const noX = ref(0)
const noY = ref(0)

const messages = [
  "Are you sure?",
  "Think again...",
  "This button is not really an option.",
  "Wrong choice.",
  "Try again."
]

function moveNo(){
  const card = document.querySelector(".card")
  const btn = document.querySelector(".no")
  if (!card || !btn) return

  const cardRect = card.getBoundingClientRect()
  const btnWidth = btn.offsetWidth
  const btnHeight = btn.offsetHeight

  if (!isMoved.value) {
    isMoved.value = true
  }

  // Calcul pour rester strictement dans la card
  noX.value = Math.random() * (cardRect.width - btnWidth - 40) + 20
  noY.value = Math.random() * (cardRect.height - btnHeight - 40) + 20

  yesScale.value += 0.1
  if(yesScale.value > 2) yesScale.value = 2

  message.value = messages[Math.floor(Math.random() * messages.length)]
}

function accept(){
  accepted.value = true
}

onMounted(()=>{
  const container = document.querySelector(".hearts")
  setInterval(()=>{
    const heart = document.createElement("div")
    heart.innerHTML = "💚"
    heart.classList.add("heart")
    heart.style.left = Math.random()*100 + "vw"
    heart.style.fontSize = (Math.random()*18+8)+"px"
    heart.style.animationDuration = (Math.random()*3+4)+"s"
    container.appendChild(heart)
    setTimeout(()=>heart.remove(),7000)
  },400)
})
</script>

<template>
<div class="page">
  <div class="hearts"></div>

  <div v-if="!accepted" class="card">
    <img src="https://media.giphy.com/media/l0MYB8Ory7Hqefo9a/giphy.gif" class="gif"/>
    
    <h1 class="title">{{ message }}</h1>

    <div class="btn-container">
      <div class="yes-wrapper">
        <button class="yes" :style="{ transform:`scale(${yesScale})` }" @click="accept">
          Yes
        </button>
      </div>

      <button
        class="no"
        :class="{ 'absolute': isMoved }"
        :style="isMoved ? { left: noX + 'px', top: noY + 'px' } : {}"
        @mouseenter="moveNo"
        @click="moveNo"
      >
        No
      </button>
    </div>
  </div>

  <transition name="fade">
    <div v-if="accepted" class="success">
      <img src="https://media.giphy.com/media/MDJ9IbxxvDUQM/giphy.gif" class="successGif"/>
      <h1>You had no choice anyway. ❤️</h1>
    </div>
  </transition>
</div>
</template>

<style>
/* 1. RESET COMPLET POUR EVITER LE DECALAGE */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html, body {
  width: 100%;
  height: 100%;
  overflow: hidden; /* Empêche tout scroll bizarre */
  background-color: #134e4a;
}

/* 2. LA PAGE (Conteneur Principal) */
.page {
  height: 100vh;
  width: 100vw;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #134e4a 0%, #10b981 100%);
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  position: relative;
  overflow: hidden;
}

/* 3. LA CARTE (Bien centrée) */
.card {
  width: 90%;
  max-width: 500px;
  min-height: 450px;
  padding: 40px;
  border-radius: 32px;
  backdrop-filter: blur(20px);
  background: rgba(255, 255, 255, 0.1);
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.3);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  position: relative;
  z-index: 2;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.btn-container {
  display: flex;
  gap: 20px;
  align-items: center;
  justify-content: center;
  width: 100%;
  min-height: 120px;
}

.yes-wrapper {
  flex: 1;
  display: flex;
  justify-content: center;
}

.gif {
  width: 220px;
  border-radius: 20px;
  margin-bottom: 25px;
}

.title {
  font-size: 26px;
  font-weight: 700;
  color: white;
  margin-bottom: 25px;
  text-shadow: 0 2px 10px rgba(0,0,0,0.2);
}

.yes {
  border: none;
  padding: 15px 35px;
  border-radius: 18px;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
  background: #34d399;
  color: #064e3b;
  box-shadow: 0 4px 15px rgba(52, 211, 153, 0.4);
  transition: transform 0.2s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.no {
  border: none;
  padding: 15px 35px;
  border-radius: 18px;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
  background: #052e2b;
  color: #a7f3d0;
  position: relative;
  z-index: 10;
  white-space: nowrap;
}

.no.absolute {
  position: absolute;
  transition: left 0.15s ease-out, top 0.15s ease-out;
}

/* 4. SUCCESS SCREEN */
.success {
  position: fixed;
  inset: 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background: #064e3b;
  color: white;
  z-index: 100;
}

.successGif {
  width: 300px;
  border-radius: 24px;
  margin-bottom: 30px;
}

/* 5. HEARTS ANIMATION */
.hearts {
  position: absolute;
  inset: 0;
  z-index: 1;
  pointer-events: none;
}

.heart {
  position: absolute;
  top: -20px;
  animation: fall linear forwards;
}

@keyframes fall {
  to {
    transform: translateY(110vh) rotate(360deg);
    opacity: 0;
  }
}

.fade-enter-active { transition: all 0.6s ease; }
.fade-enter-from { opacity: 0; transform: scale(0.8); }
</style>