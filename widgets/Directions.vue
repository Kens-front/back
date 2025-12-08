<template>
    <section class="directions" ref="section">
        <h3 class="title" ref="title">Чему учим?</h3>
        <div class="content" >
            <span class="directions_label">Frontend</span>

            <Frontend :items="contents" :text="frontTitle"/>
        </div>

        <div class="content" >
            <span class="directions_label">Backend</span>


            <Frontend :items="contentsBack" :text="backTitle"/>
        </div>

        <div class="content" >
            <span class="directions_label">Web-Architecure</span>
            <Frontend :items="contentsArch" :text="archTitle"/>
 
        </div>
    </section>
</template>

<script setup lang="ts">
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import { nextTick, onMounted, ref } from 'vue';
import Backend from '~/components/Directions/Backend.vue';
import Frontend from '~/components/Directions/Frontend.vue';
import { backTitle, frontTitle, archTitle } from '~/constnats/directionts';

 
// Регистрируем плагин
gsap.registerPlugin(ScrollTrigger)

const title = ref(null)

const contents = ref([
    {title: 'vue', image: 'Vue'},
    {title: 'react', image: 'React'},
    {title: 'ts', image: 'TS'},
    {title: 'js', image: 'JS'},
    {title: 'fsd', image: 'FSD'},
])

const contentsBack = ref([
    {title: 'Nest.Js', image: 'Vue'},
    {title: 'Express', image: 'React'},
    {title: 'SQL', image: 'TS'},
    {title: 'ORM', image: 'JS'},
])


const contentsArch = ref([
    {title: 'FSD', image: 'Vue'},
    {title: 'CQRS', image: 'React'},
    {title: 'GRAPHQl', image: 'TS'},
    {title: 'Event-Driven', image: 'JS'},
])
onMounted(async () => {
    await nextTick();
    const contents = document.querySelectorAll('.directions .content');
    const cards = document.querySelectorAll('.directions .card_inner')
    // Создаем таймлайн с ScrollTrigger
    const tl = gsap.timeline({
        scrollTrigger: {
            trigger: '.directions',
            start: 'top top', // Начало анимации, когда верх секции достигает верха окна
            end: '+=2000', // Длительность скролла для анимации (настройте под свои нужды)
            scrub: 1, // Анимация привязана к скроллу
            pin: true, // Закрепляем секцию
            anticipatePin: 1, // Улучшает поведение закрепления
        },
    });


    const isDesktop = window.screen.width >= 1024;
    // Анимация каждого блока content
    contents.forEach((content, index) => {
        tl.fromTo(
            content,
            {
                x: '100%', // Начальная позиция (справа, за пределами экрана)
                opacity: 0, // Начальная прозрачность
                ease: 'power1.inOut',
            },
            {
                x: index * (isDesktop? 80:0), // Конечная позиция (в центре)
                opacity: 1, // Полная видимость
                duration: 1, // Длительность анимации для каждого блока
                delay: index * 0.5, // Задержка для последовательного появления
                paddingRight: (index + 1) * (isDesktop? 120:0),
            },
            index * 0.5 // Смещение во времени для последовательной анимации
        ).to(content.querySelectorAll('.card-inner'), {rotateY: '180deg'}, '-=0.5');
    });

 
});
</script>

<style lang="scss" scoped>
.directions {
    position: relative;
    height: 100%;
    padding-left: 80px;

    @media screen and (max-width: 1024px) {
        padding-left: 0;
    }
 
}

.content {
    position: absolute;
    display: grid;
    grid-template-columns: 10% 1fr;
    height: 100%;
    width: 100%;
    background-color: #F9FAFC;
    border-left: 1px solid #E2E8F0;
    border-bottom: 1px solid #E2E8F0;
    box-shadow: 2px 1px 34px #2D1B4A;

    @media screen and (max-width: 1024px) {
        grid-template-columns: 1fr;
        grid-template-rows: max-content 1fr;
        row-gap: 1rem;
    }

    @media screen and (max-width: 767px) {
        width: 100%;
    }
}

.title {
    position: absolute;
    top: 50%;
    left: 50%;
    width: 100%;
    text-align: center;
    font-size: 24rem;
    font-weight: 700;
    text-transform: uppercase;
    transform: translate(-50%, -50%);
    color: #2D1B4A;

    @media screen and (max-width: 1024px) {
        font-size: 12rem;
    }
}
.directions_label {
    padding: 8rem 0;
    font-size: 4rem;
    writing-mode: sideways-lr;
    color: #2ED4B8;
    text-transform: uppercase;

    @media screen and (max-width: 1024px) {
        padding: 2rem 0 0 2rem;
        writing-mode: unset;
    }
}
</style>