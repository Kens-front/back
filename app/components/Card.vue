<template>
    <div class="card" :style="{backgroundImage: `url(${background})`}">
        <div class="content">
            <h4 class="title">{{ title }}</h4>
            <p class="description">{{ description }}</p>
        </div>
    </div>
</template>

<script setup lang="ts">
import image1 from '../../public/assets/1.png';
import image2 from '../../public/assets/2.png';
import image3 from '../../public/assets/3.png';
import image4 from '../../public/assets/4.png';

interface IProps {
    title: string
    description: string
    image: string
}
const {title, description, image} = defineProps<IProps>()

const IMAGES: Record<string, string> = {
    image1,
    image2,
    image3,
    image4
};

const background = computed(() => IMAGES[image])
</script>

<style lang="scss" scoped>

  
.card {
    position: absolute;
    left: 50%;
    display: grid;
    align-items: end;
    padding: 2rem;
    text-transform: uppercase;
    text-align: center;
    width: 40rem;
    height: 100%;
    background: #fff;
    background-size: cover;
    border-radius: 1.6rem;
    text-align: left;
    transform: translateX(-50%);
}

.content {
    display: grid;
    row-gap: 1rem;
    background: #fff;
    padding: 1rem;
    border-radius: 1rem;
}

.description {
    font-size: 1.6rem;
}

.title {
    font-size: 2rem;
}

.wrap {
    position: relative;
    display: grid;
    grid-template-rows: 30rem 1fr;
    height: 100%;
    background-color: #fff;
}

</style>