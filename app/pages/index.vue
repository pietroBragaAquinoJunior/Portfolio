<script setup lang="ts">
import { gsap } from "gsap";


onBeforeMount(() => {
    document.body.classList.add("overflow-hidden")
    window.scrollTo(0,0)
})

onMounted(async () => {

    const tl = gsap.timeline();

    tl.fromTo("#circle", {
        position: "absolute",
        height: "100px",
        width: "100px",
        left: "calc(50% - 50px)",
        top: 0,
        background: "url(/images/colors.jpg)",
        backgroundPositionX: 0,
        backgroundPositionY: 0,
        borderRadius: "100%"
    }, {
        top: "calc(50% - 50px)",
        duration: 1.5,
        backgroundPositionX: "100%",
        backgroundPositionY: "100%",
        ease: "circ.inOut"
    })
    tl.to("#circle", {
        left: "calc(75% - 50px)",
        duration: 1.5,
        backgroundPositionX: "0%",
        backgroundPositionY: "100%",
        ease: "elastic.inOut"
    })
    tl.to("#circle", {
        top: "calc(25% - 50px)",
        left: "calc(50% - 50px)",
        duration: 1.5,
        backgroundPositionX: "100%",
        backgroundPositionY: "0%",
        ease: "bounce.out"
    })
    tl.to("#circle", {
        top: "calc(50% - 50px)",
        left: "calc(25% - 50px)",
        duration: 1.5,
        backgroundPositionX: "0%",
        backgroundPositionY: "0%",
        ease: "expo.inOut"
    })
    tl.to("#circle", {
        top: "calc(75% - 50px)",
        left: "calc(50% - 50px)",
        duration: 1.5,
        backgroundPositionX: "100%",
        backgroundPositionY: "100%",
        ease: "power1.out"
    })
    tl.to("#circle", {
        top: "calc(50% - 50px)",
        left: "calc(50% - 50px)",
        duration: 1.5,
        backgroundPositionX: "100%",
        backgroundPositionY: "0%",
        ease: "power2.inOut"
    })
    tl.to("#circle", {
        top: "0%",
        left: "0%",
        height: "100%",
        width: "100%",
        duration: 1.5,
        backgroundPositionX: "100%",
        backgroundPositionY: "0%",
        ease: "power2.inOut",
        backgroundSize: "cover",
        borderRadius: "0%",
        display: "flex",
        justifyContent: "center",
        alignItems: "center"
    })
    await delay(10500);
    document.body.classList.remove("overflow-hidden")
      tl.to("#circle-card", {
        opacity: 1
    })
})


</script>

<template>
    <div class="bg-[#ebebeb] h-screen">
        <div id="circle">
            <div id="circle-card" class="opacity-[0]">
                TESTE
            </div>
        </div>
    </div>
</template>