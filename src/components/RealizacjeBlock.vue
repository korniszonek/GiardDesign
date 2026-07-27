<script setup>
import { ref } from 'vue'
import VueEasyLightbox from 'vue-easy-lightbox'

const images = [
    '/rel1.jpg', '/rel6.jpg', '/rel7.jpg',
    '/rel2.jpg', '/rel4.jpg', '/rel9.jpg',
    '/rel3.jpg', '/rel5.jpg', '/rel8.jpg'
]

const isExpanded = ref(false)
const visibleRef = ref(false)
const indexRef = ref(0)

const openLightbox = (index) => {
    indexRef.value = index
    visibleRef.value = true
}

const onHide = () => {
    visibleRef.value = false

    if (indexRef.value > 4 && !isExpanded.value) {
        isExpanded.value = true
    }
}

const collapseGallery = () => {
    isExpanded.value = false
    document.getElementById('RealizacjeBlock').scrollIntoView({ behavior: 'smooth', block: 'start' })
}
</script>

<template>
    <section id="RealizacjeBlock" class="projects-section"
        v-motion :initial="{ opacity: 0, y: 40 }" :visibleOnce="{
            opacity: 1,
            y: 0,
            transition: {
                duration: 1000,
                type: 'spring',
                stiffness: 50,
                damping: 20
            }
        }"
    >

        <div class="projects-header-container">
            <div class="projects-header">
                <span class="projects-subtitle">Realizacje</span>
                <h2 class="projects-title">Nasze <span class="projects-title-italic">projekty</span></h2>
            </div>
        </div>

        <div class="relative w-full">
            <div class="projects-wrapper" :class="isExpanded ? 'max-h-[5000px]' : 'max-h-[1400px] overflow-hidden'">
                <div class="projects-masonry">
                    <div v-for="(img, index) in images" :key="index" class="projects-item group"
                        @click="openLightbox(index)">
                        <div class="bg-gray-300 w-full h-full min-h-[250px]">
                            <img :src="img" alt="Projekt ogrodu" class="w-full h-auto object-cover block" />
                        </div>
                    </div>
                </div>
            </div>

            <transition name="fade">
                <div v-if="!isExpanded" class="projects-gradient-mask">
                    <button @click="isExpanded = true" class="projects-expand-btn group relative">
                        <span class="relative z-10 flex items-center gap-2">
                            Rozwiń
                            <img src="/realizacje_arrow.svg"
                                class="transition-transform duration-300 ease-out group-hover:translate-y-1.5">
                        </span>
                        <!-- Waterdrop -->
                        <span class="absolute inset-0 rounded-full border border-brand-dark opacity-40 animate-ping-slow group-hover:hidden"></span>
                    </button>
                </div>
            </transition>

            <transition name="fade">
                <div v-if="isExpanded" class="w-full flex justify-center mt-12 mb-4">
                    <button @click="collapseGallery" class="projects-expand-btn group">
                        Zwiń
                        <img src="/realizacje_arrow.svg"
                            class="rotate-180 transition-transform duration-300 ease-out group-hover:-translate-y-1.5">
                    </button>
                </div>
            </transition>
        </div>

        <Teleport to="body">
            <vue-easy-lightbox :visible="visibleRef" :imgs="images" :index="indexRef" @hide="onHide" />
        </Teleport>
    </section>
</template>