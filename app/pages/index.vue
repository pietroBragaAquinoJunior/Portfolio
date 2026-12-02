<script setup lang="ts">
import { gsap } from "gsap";


onBeforeMount(() => {
    document.body.classList.add("overflow-hidden")
})

onMounted(async () => {

    const tl = gsap.timeline();

    tl.fromTo("#box", {
        left: "50%",
        top: 0,
        backgroundPositionX: 0,
        backgroundPositionY: 0
    }, {
        top: "50%",
        duration: 1.5,
        backgroundPositionX: "100%",
        backgroundPositionY: "100%",
        ease: "circ.inOut"
    })
    tl.to("#box", {
        left: "75%",
        duration: 1.5,
        backgroundPositionX: "0%",
        backgroundPositionY: "100%",
        ease: "elastic.inOut"
    })
    tl.to("#box", {
        top: "25%",
        left: "50%",
        duration: 1.5,
        backgroundPositionX: "100%",
        backgroundPositionY: "0%",
        ease: "bounce.out"
    })
    tl.to("#box", {
        top: "50%",
        left: "25%",
        duration: 1.5,
        backgroundPositionX: "0%",
        backgroundPositionY: "0%",
        ease: "expo.inOut"
    })
    tl.to("#box", {
        top: "75%",
        left: "50%",
        duration: 1.5,
        backgroundPositionX: "100%",
        backgroundPositionY: "100%",
        ease: "power1.out"
    })
    tl.to("#box", {
        top: "50%",
        left: "50%",
        duration: 1.5,
        backgroundPositionX: "100%",
        backgroundPositionY: "0%",
        ease: "power2.inOut"
    })
    // tl.to("#box", {
    //     top: "0%",
    //     left: "0%",
    //     height: "100%",
    //     width: "100%",
    //     duration: 1.5,
    //     backgroundPositionX: "100%",
    //     backgroundPositionY: "0%",
    //     ease: "power2.inOut",
    //     backgroundSize: "cover",
    //     borderRadius: "0%"
    // })
    // await delay(10500);
    await delay(9000)
    document.body.classList.remove("overflow-hidden")
})

const aumentarDiminuirBola = () => {
    const tl = gsap.timeline();
    tl.to("#box", {
        height: "150px",
        width: "150px",
        boxShadow: "0 0 63px 40px rgba(247, 255, 72, 0.8)",
        rotateZ: "180deg",
        duration: 1.5
    })
    tl.to("#box", {
        height: "100px",
        width: "100px",
        duration: 1.5,
        rotateZ: "0deg",
        boxShadow: "0 0 0 0 rgba(247, 255, 72, 0.8)"
    })
}
</script>

<template>
    <div class="bg-[#ebebeb] h-screen">
        <div id="box" class="bg-[url(/images/colors.jpg)] rounded-full h-[100px] w-[100px] absolute left-[50%] cursor-pointer" @click="aumentarDiminuirBola">

        </div>
    </div>
</template>