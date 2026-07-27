<script setup>
import { ref, onMounted, onUnmounted, nextTick } from 'vue'

const isMobileMenuOpen = ref(false)
const isOfferDropdownOpen = ref(false)
const isMobileOfferOpen = ref(false)

const isSearchOpen = ref(false)
const searchQuery = ref('')
const searchInputRef = ref(null)

const isNavVisible = ref(true)
let lastScrollY = 0

const toggleMobileMenu = () => {
    isMobileMenuOpen.value = !isMobileMenuOpen.value
    if (!isMobileMenuOpen.value) {
        isMobileOfferOpen.value = false
    }
}

const toggleSearch = async () => {
    isSearchOpen.value = !isSearchOpen.value
    if (isSearchOpen.value) {
        await nextTick()
        if (searchInputRef.value) searchInputRef.value.focus()
    } else {
        searchQuery.value = ''
    }
}

const handleScroll = () => {
    const currentScrollY = window.scrollY
    if (currentScrollY <= 0) {
        isNavVisible.value = true
        return
    }
    if (currentScrollY > 80 && currentScrollY > lastScrollY) {
        isNavVisible.value = false
        isOfferDropdownOpen.value = false
        isSearchOpen.value = false
    } else {
        isNavVisible.value = true
    }
    lastScrollY = currentScrollY
}

onMounted(() => {
    window.addEventListener('scroll', handleScroll, { passive: true })
})

onUnmounted(() => {
    window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
    <section id="Navi">
        <header class="navi-header" :class="{ '-translate-y-full': !isNavVisible, 'translate-y-0': isNavVisible }">
            <div class="navi-container">

                <a href="#" class="navi-logo shrink-0">
                    <img src="/giarddesign_logo.svg" alt="Giard Design Logo" />
                </a>

                <div class="flex items-center h-full">

                    <nav class="navi-links">
                        <div class="relative group h-full flex items-center" @mouseenter="isOfferDropdownOpen = true"
                            @mouseleave="isOfferDropdownOpen = false">
                            <button class="navi-link">
                                <span class="navi-link-text">Oferta</span>
                                <svg class="w-4 h-4 transition-transform duration-300"
                                    :class="{ 'rotate-180': isOfferDropdownOpen }" fill="none" stroke="currentColor"
                                    viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"
                                        d="M19 9l-7 7-7-7" />
                                </svg>
                            </button>

                            <div class="navi-dropdown" :class="{
                                'opacity-100 translate-y-0 pointer-events-auto': isOfferDropdownOpen,
                                'opacity-0 translate-y-2 pointer-events-none': !isOfferDropdownOpen
                            }">
                                <a href="#OfertaBlock" class="navi-dropdown-item">Projekty ogrodów</a>
                                <a href="#OfertaBlock" class="navi-dropdown-item">Wizualizacja projektu 3D</a>
                                <a href="#OfertaBlock" class="navi-dropdown-item">Nasze realizacje</a>
                            </div>
                        </div>

                        <a href="#OfirmieBlock" class="navi-link"><span class="navi-link-text">O firmie</span></a>
                        <a href="#RealizacjeBlock" class="navi-link"><span class="navi-link-text">Realizacje</span></a>
                        <a href="#FooterBlock" class="navi-link"><span class="navi-link-text">Kontakt</span></a>
                    </nav>

                    <div class="flex items-center overflow-hidden transition-all duration-500 ease-out ml-4 lg:ml-6"
                        :class="isSearchOpen ? 'w-[160px] sm:w-[220px] xl:w-[280px] mr-2 opacity-100' : 'w-0 mr-0 opacity-0'">
                        <input ref="searchInputRef" v-model="searchQuery" type="text" placeholder="Czego szukasz?"
                            class="w-full bg-[#F8F6F5] border border-gray-200 text-sm py-2.5 px-4 rounded-full outline-none focus:outline-none focus:ring-0 focus:border-gray-300 transition-all shadow-inner text-brand-dark">
                    </div>

                    <button class="navi-search-btn shrink-0" @click="toggleSearch" aria-label="Wyszukaj">
                        <img src="/navi_search.svg" class="w-5 h-5 transition-transform duration-300"
                            :class="{ 'scale-110': isSearchOpen }">
                    </button>

                    <button class="navi-mobile-toggle ml-1 sm:ml-2 shrink-0" @click="toggleMobileMenu"
                        aria-label="Otwórz menu">
                        <img src="/navi_bonzai.svg" v-if="!isMobileMenuOpen"  alt="Menu"
                            class="w-7 h-7 object-contain transition-transform hover:scale-105" />
                        <img src="/navi_close.svg" v-else  alt="Zamknij"
                            class="w-7 h-7 object-contain transition-transform hover:rotate-90" />
                    </button>

                </div>
            </div>

            <transition name="fade">
                <div v-if="isMobileMenuOpen" class="navi-mobile-menu">

                    <div class="border-b border-black/5">
                        <button
                            class="w-full flex items-center justify-between text-xl font-medium text-brand-dark py-4 hover:text-brand-green transition-colors"
                            @click="isMobileOfferOpen = !isMobileOfferOpen">
                            <span>Oferta</span>
                            <svg class="w-5 h-5 transition-transform duration-300"
                                :class="{ 'rotate-180': isMobileOfferOpen }" fill="none" stroke="currentColor"
                                viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"
                                    d="M19 9l-7 7-7-7" />
                            </svg>
                        </button>

                        <div class="grid transition-[grid-template-rows] duration-300 ease-in-out"
                            :class="isMobileOfferOpen ? 'grid-rows-[1fr]' : 'grid-rows-[0fr]'">
                            <div class="overflow-hidden flex flex-col gap-3 pl-4">
                                <div class="py-2 flex flex-col gap-3">
                                    <a href="#OfertaBlock"
                                        class="text-lg text-brand-dark/80 hover:text-brand-green block py-1"
                                        @click="isMobileMenuOpen = false">Projekty ogrodów</a>
                                    <a href="#OfertaBlock"
                                        class="text-lg text-brand-dark/80 hover:text-brand-green block py-1"
                                        @click="isMobileMenuOpen = false">Wizualizacja projektu 3D</a>
                                    <a href="#OfertaBlock"
                                        class="text-lg text-brand-dark/80 hover:text-brand-green block py-1 pb-4"
                                        @click="isMobileMenuOpen = false">Nasze realizacje</a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <a href="#OirmieBlock" class="navi-mobile-link" @click="isMobileMenuOpen = false">O firmie</a>
                    <a href="#RealizacjeBlock" class="navi-mobile-link"
                        @click="isMobileMenuOpen = false">Realizacje</a>
                    <a href="#FooterBlock" class="navi-mobile-link" @click="isMobileMenuOpen = false">Kontakt</a>
                </div>
            </transition>
        </header>
    </section>
</template>