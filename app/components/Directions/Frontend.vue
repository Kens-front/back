<template>
    <div class="direction_items">
        <p class="title">{{ text }}</p>
        <div v-for="card in items" :key="card.title" class="direction__card">  
            <span>{{ card.title }}</span>
            <div class="image" :style="getBackgroundImage(card.image)"> </div>
        </div>
    </div>
</template>

<script setup lang="ts">
import DirectionCard from './DirectionCard.vue'
import Vue from '../../../public/assets/vue.png'
import React from '../../../public/assets/react.png'
import TS from '../../../public/assets/ts.png'
import JS from '../../../public/assets/js.png'
import FSD from '../../../public/assets/fsd.svg'
interface IProps {
    items: {title: string, image: string}[]
    text: string
}
defineProps<IProps>();
 
const IMAGES: Record<string, string> = {
    React,
    Vue,
    TS,
    JS,
    FSD,
};

const contents = ref([
    {title: 'vue', image: 'Vue'},
    {title: 'react', image: 'React'},
    {title: 'ts', image: 'TS'},
    {title: 'js', image: 'JS'},
    {title: 'fsd', image: 'FSD'},
])
 
 function getBackgroundImage(image: string) {
    return {
        backgroundImage: `url(${IMAGES[image]})`
    }
 }
</script>

<style lang="scss" scoped>
.direction_items {
    display: grid;
    align-items: center;
    max-width: 60%;
    margin-left: auto;
    width: 100%;
    padding-top: 2rem;

    & .title {
        font-size: 2.2rem;

        @media screen and (max-width: 1024px) {
            font-size: 3.2rem;
        }
    }

    & span {
        display: inline-flex;
        align-items: center;
        height: max-content;
        color: #2D1B4A;
        font-size: 3rem;
        font-weight: 700;

        &:before {
            content: '';
            display: block;

            width: 1rem;
            height: 1rem;
            margin-right: 1rem;
            background-color: #ffb261;
            border-radius: 50%;
        }
    
    }

    @media screen and (max-width: 1024px) {
        padding: 0 1rem;
        max-width: 100%;
    }
}

.image {
    width: 100%;
    background-size: contain;
    background-repeat: no-repeat;
    background-position: center;
}

.item {
    width: 100%;
    display: grid;
    grid-template-columns: 1fr;
    grid-auto-rows: max-content;
    text-align: center;
    align-items: center;
    justify-content: center;
 
}

.title {
    color: #2D1B4A;
}

.direction__card {
    display: grid;
    grid-template-columns: max-content 40rem;
    justify-content: space-between;
    height: 100%;
    padding: 1rem 0;
    border-top: 1px solid #E2E8F0;
    border-bottom: 1px solid #E2E8F0;

}
</style>