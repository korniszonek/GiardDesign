<script setup>
const offers = [
    {
        id: 'projekty',
        title: 'Projekty',
        description: 'Zaprojektujemy Twój ogród w nowoczesnym stylu i z najlepszym wykorzystaniem istniejącej przestrzeni.',
        linkText: 'Dowiedz się więcej',
        linkUrl: '#',
        iconUrl: '/pen-icon.svg'
    },
    {
        id: 'wizualizacje',
        title: 'Wizualizacje',
        description: 'Przedstawimy Ci projekty koncepcyjne w postaci wirtualnego spaceru animowanego w technologii 3D.',
        linkText: 'Dowiedz się więcej',
        linkUrl: '#',
        iconUrl: '/eye-icon.svg'
    },
    {
        id: 'realizacje',
        title: 'Realizacje',
        description: 'Zrealizujemy Twoje marzenie przy użyciu najnowszych rozwiązań i zaawansowanych technologii.',
        linkText: 'Zobacz nasze realizacje',
        linkUrl: '#RealizacjeBlock',
        iconUrl: '/star-icon.svg'
    }
]
</script>

<template>
    <section id="OfertaBlock" class="oferta-section"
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
        <div class="oferta-container">

            <div class="oferta-header">
                <span class="oferta-subtitle">Oferta</span>
                <h2 class="oferta-title">
                    Działamy <span class="oferta-title-italic">kompleksowo</span>
                </h2>
                <p class="oferta-description">
                    Oferujemy kompletną obsługę inwestycji terenów zielonych. Projektujemy nowoczesne ogrody <br/>
                    przydomowe oraz rezydencjonalne. Stworzymy dla Ciebie projekt, zwizualizujemy go i wcielimy <br />
                    w życie, a na każdym etapie posłużymy radą i wieloletnim doświadczeniem.
                </p>
            </div>

            <div class="oferta-cards">
                <a v-for="item in offers" :key="item.id" :href="item.linkUrl" class="oferta-card group">

                    <div class="oferta-card-content">
                        <div class="oferta-card-icon">
                            <img :src="item.iconUrl" :alt="item.title" class="w-10 h-10 object-contain" />
                        </div>

                        <h3 class="oferta-card-title">{{ item.title }}</h3>
                        <p class="oferta-card-desc">{{ item.description }}</p>

                        <div class="oferta-card-link">
                            <span>{{ item.linkText }}</span>
                            <img src="/oferta_vector.svg" class="oferta-card-arrow" alt="Strzałka">
                        </div>
                    </div>

                </a>
            </div>

        </div>
    </section>
</template>