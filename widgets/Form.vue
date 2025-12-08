<template>
    <div class="form_wrap">
        <div class="flap">
            <div class="left">
                <div class="left_image">
                    <span>MENTMIND</span>
                </div>
            </div>
            <div class="right">
                <div class="right_image">
                    <span>MENTMIND</span>
                </div>
            </div>
        </div>
        <form @submit.prevent="onSubmit" class="form">
            <div class="image" :style="{backgroundImage: `url(${image})`}">
               
            </div>
            
            <transition>
                <div v-if="status === 'pending'" class="inputs">
                    <q-input v-model="formData.name" label="Ваше имя" color="white"/>
                    <q-select v-model="formData.method" label="Предпочтительный способ связи" :options="options" behavior="menu"/>
                    <q-input v-model="formData.callbackMethod" :label="userMethod?.label" :placeholder="userMethod?.placeholder" color="white"/>
                    <q-input v-model="formData.text" label="Ваш комметарий" type="textarea" color="white"/>
                    <div class="checkbox">
                        <q-checkbox v-model="formData.checkbox" id="checkbox"/>
                        <label for="checkbox">Я согласен с условиями использования</label>
                    </div>
                    <button :disabled="!isDisabled" class="btn">Связаться</button>
                </div>

                <div v-else-if="status === 'success'">
                    <h4 class="title">Ваша заявка уже у нас</h4>
                    <p>Скоро придём к Вам с ответом</p>
                    <div>
                        <button>Повторить ещё раз</button>
                    </div>
                </div>

                <div v-else>
                    <h4 class="title">Кажется, подводит интернет :(</h4>
                    <p>Повторите в ближайшее время</p>
                    <div>
                        <button>Повторить ещё раз</button>
                    </div>
                </div>
            </transition>
        </form>

        <div class="footer">
            <div class="footer-item">
                <a href="">
                    Политика конфиденциальности
                </a>

                <span>
                    Менторский онлайн-центр Ментмайнд © 2024-2025
                </span>
            </div>

            <div class="footer-item">
                <span>ИП Пасечник Константин Константинович</span>
                <span>ИНН 1231231231</span>
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
import gsap from 'gsap';
import { QSelect } from 'quasar';
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import image from '../public/assets/4.png';
import MentMind from '../public/assets/mentmind.png';
import { QInput } from 'quasar';
import { ref } from 'vue';
// Регистрируем плагин
gsap.registerPlugin(ScrollTrigger)

const formData = reactive({
    name: '',
    method: 'Email',
    text: '',
    checkbox: false,
    callbackMethod: ''
});

const options = [
    'Телефон',
    'VK',
    'Telegram',
    'Email'
];

const PLACEHOLDERS: Record<string, {label: string, placeholder: string}> = {
    'Телефон': {
        label: 'Ваш телефон',
        placeholder: '+7(xxx)xxx-xx-xx'
    },
    'VK': {
        label: 'Ваш ник',
        placeholder: '@exemaple'
    },
    'Telegram': {
        label: 'Ваш ник',
        placeholder: '@exemaple'
    },
    'Email': {
        label: 'Ваш емайл',
        placeholder: 'exemaple@mail.ru'
    }
}
const status = ref('pending')
const userMethod = computed(() => PLACEHOLDERS[formData.method]);
const isDisabled = computed(() => Object.values(formData).every(value => value));
async function onSubmit() {
    try {
        const {name, method, callbackMethod, text} = formData;
        const response = await fetch('http://localhost:5000/request', {
            method: "POST",
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({name, method, callbackMethod, text}),
        })

        const newRequest = await response.json();
    } catch(e) {
        console.log(e);
    }
}
onMounted( async () => {

    await nextTick();

    const section = document.querySelector('.form_wrap');

    const left = document.querySelector('.form_wrap .left')
    const right = document.querySelector('.form_wrap .right')

    const tl = gsap.timeline({
        scrollTrigger: {
            trigger: '.form_wrap',
            start: 'top top', // Начало анимации, когда верх секции достигает верха окна
            end: '+=3500', // Длительность скролла для анимации (настройте под свои нужды)
            scrub: 1, // Анимация привязана к скроллу
            pin: true, // Закрепляем секцию
            anticipatePin: 1, // Улучшает поведение закрепления
        }})
    
    tl.to(left, {
        x: '-100%'
    })
    .to(right, {
        x: '100%',
    }, '<')
})
</script>

<style lang="scss" scoped>
.form_wrap {
    position: relative;
    display: grid;
    grid-template-rows: 1fr 8rem;
    row-gap: 2rem;

    @media screen and (max-width: 768px) {
        grid-template-rows: 1fr max-content;
    }
}

.flap {
    position: absolute;
    top: 0;
    left: 0;
    display: grid;
    grid-template-columns: 1fr 1fr;
    width: 100%;
    height: 100%;
    background-color: #E2E8F0;
    color: #2D1B4A;
}

.left, .right {
    overflow: hidden;
    position: relative;
    background-color: #f9fafc;
    z-index: 10;
}

.left_image {
    position: absolute;
    top: 50%;
    left: 30%;
    transform: translateY(-50%);
}

.right_image {
    position: absolute;
    top: 50%;
    right: 70%;
    transform: translateY(-50%);
}

.left_image, .right_image {
    display: flex;
    align-items: center;
    width: 100%;
    height: 100%;
    font-size: 25rem;

    @media screen and (max-width: 1024px) {
        font-size: 16rem;
    }

    @media screen and (max-width: 500px) {
        font-size: 11rem;
    }
 
}
.form {
    position: relative;
    background: #2D1B4A;
    display: grid;
    grid-template-columns: 0.5fr 1fr;
    max-width: 85%;
    margin: 2rem auto;
    width: 100%;
    height: 90%;
    padding: 2rem;
    gap: 2rem;
    color: #fff;
    box-shadow: 1px 1px 40px #2D1B4A;
    border-radius: 2rem;
    @media screen and (max-width: 1024px) {
        grid-template-columns: 1fr;
    }
}

.image {
    background-size: contain;
    background-repeat: no-repeat;

    @media screen and (max-width: 1024px) {
        display: none;
    }
}

.btn {
  background-color: white;
  color: black;
  border-radius: 10em;
  font-size: 17px;
  font-weight: 600;
  padding: 1rem 2rem;
  cursor: pointer;
  transition: all 0.3s ease-in-out;
  border: 1px solid black;
  box-shadow: 0 0 0 0 black;
  height: max-content;
  align-self: anchor-center;
}

.btn:hover {
  transform: translateY(-4px) translateX(-2px);
  box-shadow: 2px 5px 0 0 black;
};

.btn:active {
  transform: translateY(2px) translateX(1px);
  box-shadow: 0 0 0 0 black;
};

.inputs {
    display: grid;
}

.footer {
    display: flex;
    align-items: center;
    justify-content: space-between;
    z-index: 1;
    max-width: 90%;
    width: 100%;
    margin: 0 auto;

    &-item {
        display: grid;
    }

    @media screen and (max-width: 768px) {
        flex-direction: column;
        align-items: start;
    }
}


.title {
    font-size: 8rem;
}

.description {
    font-size: 4rem;
}
</style>