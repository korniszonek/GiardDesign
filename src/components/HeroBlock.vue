<script setup>
import { Swiper, SwiperSlide } from 'swiper/vue';
import { Navigation, EffectFade, Autoplay } from 'swiper/modules';
import 'swiper/css';
import 'swiper/css/navigation';
import 'swiper/css/effect-fade';

const modules = [Navigation, EffectFade, Autoplay];
</script>

<template>
    <section id="HeroBlock" class="hero-section"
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
        <swiper :modules="modules" effect="fade" :fadeEffect="{ crossFade: true }" :speed="1600"
            :navigation="{ prevEl: '.hero-prev', nextEl: '.hero-next' }" :loop="true"
            :autoplay="{ delay: 10000, disableOnInteraction: false }" class="w-full h-full relative">
            <swiper-slide>
                <div class="hero-container">
                    <div class="hero-content">
                        <h1 class="hero-title">
                            Nowoczesna<br />
                            aranżacja<br />
                            Twojego ogrodu
                        </h1>
                        <p class="hero-description">
                            Marka GiardDesign to wieloletnie doświadczenie i wysoka estetyka realizacji. Oferujemy
                            kompleksowy zakres usług z indywidualnym podejściem do każdego projektu.
                        </p>
                        <div class="hero-actions">
                            <a href="#FooterBlock"
                                class="hero-btn hero-btn-primary group relative flex justify-center items-center">
                                <span class="transition-opacity duration-300 opacity-100 group-hover:opacity-0">
                                    Skontaktuj się z nami
                                </span>

                                <img src="/hero_phone.svg" class="absolute w-5 h-5 transition-opacity duration-300 opacity-0 group-hover:opacity-100" />
                            </a>

                            <a href="#RealizacjeBlock" class="hero-btn hero-btn-secondary group overflow-hidden">
                                <span>Zobacz nasze realizacje</span>
                                <img src="/hero_arrow.svg" alt="Strzałka" class="w-4 h-4 arrow-animated" />
                            </a>
                        </div>
                    </div>

                    <div class="hero-visual">
                        <img src="/hero_garden.jpg" alt="Nowoczesna aranżacja ogrodu" class="hero-slide-image" />
                    </div>
                </div>
            </swiper-slide>

            <swiper-slide>
                <div class="hero-container">
                    <div class="hero-content">
                        <h1 class="hero-title">
                            Stworzymy<br />
                            Twoją własną<br />
                            przestrzeń
                        </h1>
                        <p class="hero-description">
                            Każdy projekt traktujemy indywidualnie i profesjonalnie. Nie ma miejsca na kompromisy.
                            Twoje marzenie o pięknym ogrodzie jest również naszym - wspólnie je zrealizujemy.
                        </p>
                        <div class="hero-actions">
                            <a href="#FooterBlock"
                                class="hero-btn hero-btn-primary group relative flex justify-center items-center">
                                <span class="transition-opacity duration-300 opacity-100 group-hover:opacity-0">
                                    Skontaktuj się z nami
                                </span>

                                <img src="/hero_phone.svg" alt="Telefon"
                                    class="absolute w-5 h-5 transition-opacity duration-300 opacity-0 group-hover:opacity-100" />
                            </a>

                            <a href="#RealizacjeBlock" class="hero-btn hero-btn-secondary group overflow-hidden">
                                <span>Zobacz nasze realizacje</span>
                                <img src="/hero_arrow.svg" alt="Strzałka" class="w-4 h-4 arrow-animated" />
                            </a>
                        </div>
                    </div>
                    <div class="hero-visual">
                        <img src="/hero_garden.jpg" class="hero-slide-image" />
                    </div>
                </div>
            </swiper-slide>

            <div class="hero-slider-nav">
                <button class="hero-nav-btn hero-prev" aria-label="Poprzedni slajd">
                    <img src="/hero_left_arrow.svg">
                </button>
                <button class="hero-nav-btn hero-next" aria-label="Następny slajd">
                    <img src="/hero_right_arrow.svg">
                </button>
            </div>
        </swiper>
    </section>
</template>