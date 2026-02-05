<script setup>
import { ref, onMounted } from 'vue'

const accepted = ref(false)
const yesScale = ref(1)
const message = ref("Billy, will you be my Valentine?")

// Position du bouton NON
const noX = ref(window.innerWidth / 2 + 100)
const noY = ref(window.innerHeight / 2)

const messages = [
"Are you sure?",
"Think again...",
"This button is not really an option.",
"Wrong choice.",
"Try again."
]

function moveNo(){

    const btnWidth = 110
    const btnHeight = 45
    const margin = 40

    const maxX = window.innerWidth - btnWidth - margin
    const maxY = window.innerHeight - btnHeight - margin

    const minX = margin
    const minY = margin

    noX.value = Math.random() * (maxX - minX) + minX
    noY.value = Math.random() * (maxY - minY) + minY

    yesScale.value += 0.04

    if(yesScale.value > 1.35){
        yesScale.value = 1.35
    }

    message.value =
        messages[Math.floor(Math.random()*messages.length)]
}

function accept(){
    accepted.value = true
}

//////////////////////////////////////////////////////
// COEURS VERTS
//////////////////////////////////////////////////////

onMounted(()=>{

    const container = document.querySelector(".hearts")

    setInterval(()=>{

        const heart = document.createElement("div")
        heart.innerHTML = "💚"

        heart.classList.add("heart")

        heart.style.left = Math.random() * 100 + "vw"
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

    <!-- CARD -->
    <div v-if="!accepted" class="card">

        <img
        src="https://media.giphy.com/media/26ufdipQqU2lhNA4g/giphy.gif"
        class="gif"
        />

        <h1 class="title">
            {{ message }}
        </h1>

        <button
        class="yes"
        :style="{ transform:`scale(${yesScale})`}"
        @click="accept"
        >
            Yes
        </button>

    </div>

    <!-- NON -->
    <button
        v-if="!accepted"
        class="no"
        :style="{
            left: noX + 'px',
            top: noY + 'px'
        }"
        @mouseenter="moveNo"
        @mousemove="moveNo"
    >
        No
    </button>

    <!-- SUCCESS -->
    <transition name="fade">

        <div v-if="accepted" class="success">

            <img
            src="https://media.giphy.com/media/MDJ9IbxxvDUQM/giphy.gif"
            class="successGif"
            />

            <h1>
                You had no choice anyway.
            </h1>

        </div>

    </transition>

</div>

</template>

<style>

.page{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#134e4a,#10b981);
    overflow:hidden;
    font-family:-apple-system,BlinkMacSystemFont,"Segoe UI";
}

/* CARD */

.card{
    width:350px;
    padding:32px;
    border-radius:28px;
    backdrop-filter:blur(18px);
    background:rgba(255,255,255,0.12);
    box-shadow:0 20px 40px rgba(0,0,0,0.25);
    text-align:center;
    z-index:2;
}

.gif{
    width:210px;
    border-radius:16px;
    margin-bottom:20px;
}

.title{
    font-size:22px;
    font-weight:600;
    color:white;
    margin-bottom:28px;
}

/* YES */

.yes{
    border:none;
    padding:12px 26px;
    border-radius:14px;
    font-size:18px;
    cursor:pointer;
    background:#34d399;
    color:#064e3b;
    transition:.25s;
}

/* NO */

.no{
    position:fixed;
    z-index:999;
    border:none;
    padding:10px 22px;
    border-radius:14px;
    font-size:16px;
    cursor:pointer;
    background:#052e2b;
    color:#a7f3d0;

    transition:
        left .18s linear,
        top .18s linear,
        transform .15s;
}

.no:hover{
    transform:scale(1.05);
}

/* SUCCESS */

.success{
    position:absolute;
    text-align:center;
    color:white;
     /* background:linear-gradient(135deg,#134e4a,#10b981); */
}

.successGif{
    width:250px;
    margin-bottom:20px;
}

/* HEARTS */

.hearts{
    position:absolute;
    width:100%;
    height:100%;
    pointer-events:none;
}

.heart{
    position:absolute;
    top:-10px;
    animation:fall linear forwards;
}

@keyframes fall{
    to{
        transform:translateY(110vh);
        opacity:0;
    }
}

/* TRANSITION */

.fade-enter-active{
    transition:.6s;
}

.fade-enter-from{
    opacity:0;
    transform:scale(.9);
}

</style>
