<template>
    <div class="form_wrap">
        <div class="flap">
            <div class="left">
                <div class="left_image">
                    <span>MENT</span>
                </div>
            </div>
            <div class="right">
                <div class="right_image">
                    <span>MIND</span>
                </div>
            </div>
        </div>
        <form @submit.prevent="onSubmit" class="form">
            <div class="image" :style="{backgroundImage: `url(${image})`}">
               
            </div>
            
            <transition>
                <div v-if="status === 'pending'" class="inputs">
                    <h3>Свяжемся с вами в течение рабочего дня</h3>
                    <q-input v-model="formData.name" label="Ваше имя" color="white"/>
                    <q-select v-model="formData.method" label="Предпочтительный способ связи" :options="options" behavior="menu"/>
                    <q-input v-model="formData.callbackMethod" :label="userMethod?.label" :placeholder="userMethod?.placeholder" color="white"/>
                    <q-input v-model="formData.text" label="Ваш комметарий" type="textarea" color="white"/>
                    <div class="checkbox">
                        <q-item tag="label" v-ripple>
                            <q-checkbox v-model="formData.checkbox" checked-icon="task_alt"
                            unchecked-icon="highlight_off"/>
                            <q-item-section>
                                <q-item-label>Я принимаю условия и даю согласие на обработку данных</q-item-label>
                            </q-item-section>
                        </q-item>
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

            <div class="footer">
            <div class="trust-line">🔒 Работаем официально и бережно относимся к вашим данным</div>
            <div class="footer-divider"></div>
            <div class="legal-line">
                ИП Пасечник Константин Константинович · ИНН 1231231231 ·
                <a href="#">Политика конфиденциальности</a>
            </div>
        </div>
        </form>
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
import { metrikaApi } from '~/features/api';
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

        status.value = 'success'
    } catch(e) {
        status.value = 'error'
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


    const observer = new IntersectionObserver(onSetMetrik, {
        threshold: 0.8
    })


    if (section) {
            observer.observe(section)
    }


    function onSetMetrik(entries: IntersectionObserverEntry []) {
        if (entries[0]?.isIntersecting) {
            const sessionId = localStorage.getItem('sessionId')
            const dto = {
                event: 'formView',
                id: sessionId
            }
        
            metrikaApi.create(dto).then(() => {
                observer.unobserve(section!)
            }) 
        }
    }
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
    justify-content: end;
}

.right_image {
    
}

.left_image, .right_image {
    display: flex;
    align-items: center;
    width: 100%;
    height: 100%;
    font-size: 25rem;
    background: url('../public/assets/noise.png');

    @media screen and (max-width: 1024px) {
        font-size: 16rem;
    }

    @media screen and (max-width: 500px) {
        font-size: 11rem;
    }

    & span {
        animation: float 4s ease-in-out infinite;
    }
 
}
.form {
    position: relative;
    background: linear-gradient(
        31deg, #3b255fa8, #241437);
    display: grid;
    grid-template-columns: 0.5fr 1fr;
    max-width: 85%;
    margin: 2rem auto;
    width: 100%;
    height: 100%;
    padding: 2rem;
    gap: 2rem;
    color: #fff;
    box-shadow: 1px 1px 40px #2D1B4A;
    border-radius: 2rem;
    box-shadow:
    inset 0 1px 0 rgba(255,255,255,0.08),
    0 30px 80px rgba(0,0,0,0.45);
    @media screen and (max-width: 1024px) {
        grid-template-columns: 1fr;
    }

    @media screen and (max-width: 768px) {
        padding: 4rem;
        max-width: 95%;
    }

    &:after {
        position: absolute;
        z-index: 2;
        right: 0;
        width: 100%;
        height: 100%;
        content: '';
        display: block;
        background: url('../public/assets/sky.png') no-repeat center/cover;
        mix-blend-mode: multiply;
    }

    &:hover {

        .image {
            transform: perspective(1200px) rotateY(20deg);
        }
    }
}

.image {
    background-size: contain;
    background-repeat: no-repeat;
    transform: perspective(1200px) rotateY(0deg);
    transition: .8s ease-in-out;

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
    position: relative;
    z-index: 5;
}

.footer {
    grid-column: 2 span;
    text-align: right;
    display: flex;
    flex-direction: column;
    justify-content: end;
}


.title {
    font-size: 8rem;
}

.description {
    font-size: 4rem;
}

h3 {
  font-size: 18px;
  font-weight: 400;
  opacity: 0.85;
  margin-bottom: 24px;
  line-height: 100%;

  @media screen and (max-width: 768px) {
    text-align: center;
  }
}

.trust-line {
  font-size: 13px;
  opacity: 0.85;
  margin-top: 16px;
}

.footer-divider {
  margin: 12px 0;
  height: 1px;
  background: linear-gradient(
    to right,
    transparent,
    rgba(255,255,255,0.25),
    transparent
  );
}

.legal-line {
  font-size: 11px;
  opacity: 0.5;
  line-height: 1.4;
}

.legal-line a {
  text-decoration: underline;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}
</style>