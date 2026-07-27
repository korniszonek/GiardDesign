<template>
    <footer id="FooterBlock" class="footer-section"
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
        <div class="footer-container">

            <div class="footer-top">
                <div class="footer-logo">
                    <img src="/giarddesign_white_logo.svg" alt="Giard Design">
                </div>

                <div class="footer-cta">
                    <span class="footer-cta-text">Daj znać, co możemy dla Ciebie zrobić!</span>

                    <a href="#FooterBlock" class="footer-btn group">

                        <span class="relative z-10 transition-opacity duration-300 group-hover:opacity-0">
                            Skontaktuj się z nami
                        </span>

                        <img src="/hero_phone.svg" alt="Telefon"
                            class="absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 z-10 w-5 h-5 sm:w-6 sm:h-6 object-contain opacity-0 transition-opacity duration-300 group-hover:opacity-100" />

                    </a>
                </div>
            </div>

            <hr class="footer-divider" />

            <div class="footer-middle">
                <nav class="footer-links">
                    <a href="#FooterBlock">Kontakt</a>
                    <a href="https://instagram.com" target="_blank" rel="noopener">Instagram</a>
                    <a href="https://facebook.com" target="_blank" rel="noopener">Facebook</a>
                    <a href="https://linkedin.com" target="_blank" rel="noopener">LinkedIn</a>
                </nav>

                <div class="footer-contact">
                    <a href="tel:000000000">000-000-000</a>
                    <a href="mailto:giarddesign@kontakt.pl">giarddesign@kontakt.pl</a>
                </div>
            </div>

            <div class="footer-bottom">
                <span class="footer-copyright">Prawa zastrzeżone © 2022</span>

                <div class="footer-credits">
                    <span>made by</span>
                    <span class="font-bold text-[#1E40AF] tracking-tight ml-1 text-sm sm:text-base">
                        <img src="/adrespect_logo.svg" alt="adRespect"
                            class="h-5 sm:h-6 w-auto object-contain inline-block ml-1" />
                    </span>
                </div>
            </div>

        </div>
    </footer>
</template>