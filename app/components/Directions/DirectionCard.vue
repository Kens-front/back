<template>
    <div class="card">
        <div class="card-inner">
            <div class="card-front">
                Передняя сторона
            </div>
            <div class="card-back">
                <span>{{ title }}</span>
                <div class="image" :style="backgroundImage"> </div>
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
import Vue from '../../../public/assets/vue.png'
import React from '../../../public/assets/react.png'
import TS from '../../../public/assets/ts.png'
import JS from '../../../public/assets/js.png'
import FSD from '../../../public/assets/fsd.svg'
import gsap from 'gsap'
interface IProps {
    title: string
    image: string
}

const {title, image} = defineProps<IProps>();
const IMAGES: Record<string, string> = {
    Vue,
    React,
    TS,
    JS,
    FSD
};
const backgroundImage = computed(() => ({backgroundImage: `url(${ IMAGES[image]})`}))
</script>
<style lang="scss" scoped>
    .card {
        height: 100%;
        perspective: 1000px; /* Создаёт 3D-перспективу */
    }

    .card-inner {
        position: relative;
        width: 100%;
        height: 100%;
        text-align: center;
        transition: transform 0.6s; /* Плавный поворот */
        transform-style: preserve-3d; /* Сохранение 3D-пространства */
    }

    .card:hover .card-inner {
        transform: rotateY(180deg); /* Поворот по оси X на 180 градусов при наведении */
    }

    .card-front, .card-back {
        position: absolute;
        width: 100%;
        height: 100%;
        backface-visibility: hidden; /* Скрывает обратную сторону */
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 20px;
        font-weight: bold;
    }

    .card-front {
        color: white;
        background-color: #fde1c9;
    }

    .card-back {
        display: grid;
        grid-template-columns: 1fr;
        grid-template-rows: max-content 1fr;
        color: white;
        transform: rotateY(180deg); /* Обратная сторона изначально повернута по X */
        
    }

    .image {
        height: 100%;
        background-size: contain;
        background-repeat: no-repeat;
    }
</style>

