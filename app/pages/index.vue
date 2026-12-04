<script setup lang="ts">
import { gsap } from "gsap";


onBeforeMount(() => {

})

onMounted(async () => {
    gsap.fromTo('.box', {
        y: 100,
        rotateZ: 0
    }, {
        rotateZ: 10,
        y: -100,
        stagger: {
            each: 0.2,
            grid: "auto",
            repeat: -1,
            yoyo: true,
        },
        duration: 1.5
    });
})


</script>

<template>
    <div class="bg-[#67d7f9] h-screen flex justify-center items-center">
        <div class="flex justify-center items-center gap-20">
            <div class="box">
                <Icon name="devicon:springboot" class="text-white mb-[-5.5px]" size="75px" />
            </div>
            <div class="box">
                <Icon name="devicon:nuxt" class="text-white mb-[-5.5px]" size="75px" />
            </div>
            <div class="box">
                <Icon name="thesvg-color:vue" class="text-white mb-[-5.5px]" size="75px" />
            </div>
            <div class="box">
                <Icon name="devicon:java" class="text-white mb-[-5.5px]" size="75px" />
            </div>
            <div class="box">
                <Icon name="thesvg-color:gitlab" class="text-white mb-[-5.5px]" size="75px" />
            </div>
            <div class="box">
                <Icon name="devicon:tailwindcss" class="text-white mb-[-5.5px]" size="75px" />
            </div>
              <div class="box">
                <Icon name="devicon:postgresql" class="text-white mb-[-5.5px]" size="75px" />
            </div>
        </div>
        <div class="bg-green-200 w-20 h-20 ml-40">

        </div>

    </div>
</template>