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
    box-shadow:
    0 10px 30px rgba(0,0,0,0.18);
    transform: translateX(-50%);
}

.content {
    display: grid;
    row-gap: 1rem;
    background: #fff;
    padding: 2rem;
    border-radius: 1rem;
    backdrop-filter: blur(10px);
  background: rgba(255,255,255,0.85);
  border-radius: 16px;
  box-shadow:
    inset 0 1px 0 rgba(255,255,255,0.6);
}

.description {
    font-size: 1.6rem;
}

.title {
    font-size: 2rem;
    font-weight: 700;
}

.wrap {
    position: relative;
    display: grid;
    grid-template-rows: 30rem 1fr;
    height: 100%;
    background-color: #fff;
}

</style>