<script setup>
</script>
<template>
    <section id="InstagramBlock" class="instagram-section" 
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
        <div class="instagram-container">
            <div class="instagram-banner">

                <div class="instagram-left">
                    <h2 class="instagram-title">
                        Zostańmy w kontakcie!<br />
                        Znajdziesz nas na <span class="instagram-title-italic">Instagramie.</span>
                    </h2>
                </div>

                <div class="instagram-right">
                    <p class="instagram-subtitle">
                        Śledź nasze<br />
                        najnowsze realizacje!
                    </p>

                    <a href="https://instagram.com" target="_blank" rel="noopener noreferrer"
                        class="instagram-btn group">
                        <div
                            class="absolute inset-0 w-full h-full rounded-full opacity-0 transition-opacity duration-300 group-hover:opacity-100 instagram-gradient">
                        </div>

                        <span
                            class="relative z-10 transition-opacity duration-300 group-hover:opacity-0 text-brand-green">
                            Instagram
                        </span>

                        <img src="/instagram_logo.svg" alt="Instagram Logo"
                            class="absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 z-10 w-6 h-6 object-contain opacity-0 transition-opacity duration-300 group-hover:opacity-100" />
                    </a>
                </div>

            </div>
        </div>
    </section>
</template>