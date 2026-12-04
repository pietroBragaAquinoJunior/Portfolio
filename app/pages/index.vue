<script setup lang="ts">
import { gsap } from "gsap";


onBeforeMount(() => {

})

onMounted(async () => {
    gsap.to('.box', {
        y: 100,
        stagger: 0.1 // 0.1 seconds between when each ".box" element starts animating
    });
})


</script>

<template>
    <div class="bg-[#67d7f9] h-screen flex justify-center items-center">
        <div class="flex justify-center items-center gap-20">
            <div class="box bg-red-200 w-20 h-20">
                
            </div>
            <div class="box bg-red-200 w-20 h-20">

            </div>
            <div class="box bg-red-200 w-20 h-20">

            </div>
        </div>
        <div class="box bg-green-200 w-20 h-20">

        </div>

    </div>
</template>