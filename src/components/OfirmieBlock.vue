<script setup>
</script>

<template>
    <section id="OfirmieBlock" class="about-section"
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
        <div class="about-image-wrapper">
            <img src="/ofirmie_garden.jpg" alt="O firmie garden" class="w-full h-full object-cover" />
        </div>

        <div class="about-container">
            <div class="about-grid">
                <div class="hidden lg:block"></div>

                <div class="about-content-wrapper">
                    <div class="about-content">
                        <span class="about-subtitle">O firmie</span>

                        <h2 class="about-title">
                            Tworzymy <br />
                            <span class="about-title-italic">z pasją</span>
                        </h2>

                        <p class="about-description">
                            Każdy projekt to nowe wyzwanie. Dlatego nasz zespół tworzą wykwalifikowani projektanci oraz
                            architekci, których zadaniem jest rozpoznanie i realizacja potrzeb każdego Klienta. Nasza
                            specjalizacja to przestrzenie nowoczesne, które charakteryzuje minimalizm, geometria i
                            elegancka
                            prostota. Tworzymy ogrody małoobsługowe, dostosowane do współczesnego trybu życia.
                        </p>

                        <a href="#" class="about-btn group">
                            <span>Poznaj nas bliżej</span>
                            <svg class="about-btn-arrow" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"
                                    d="M17 8l4 4m0 0l-4 4m4-4H3" />
                            </svg>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>