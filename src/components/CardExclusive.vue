<script setup></script>

<template>
  <div class="card-group">
    <!-- Card 1 -->
    <div class="card-border card-border-1">
      <div class="card-bg card-bg-1">
        <div class="container-logo">
          <div class="logo logo-1"></div>
          <div class="logo-inside">
            <div class="first first-1"></div>
            <div class="second second-1"></div>
          </div>
        </div>
        <div id="blur-area"></div>
        <div class="marquee">
          <div class="marquee__inner" aria-hidden="true">
            <span class="viper">viper viper viper viper</span>
          </div>
        </div>
        <div class="image">
          <img src="/assets/image/exclusive/Viper.png" alt="Viper" />
        </div>
      </div>
      <div class="mist-container">
        <div class="mist mist-1"></div>
      </div>
      <strong id="text-ext">Viper</strong>
      <strong id="text-border">Viper</strong>
    </div>

    <!-- Card 2 -->
    <div class="card-border card-border-2">
      <div class="card-bg card-bg-2">
        <div class="container-logo">
          <div class="logo logo-2"></div>
          <div class="logo-inside">
            <div class="first first-2"></div>
            <div class="second second-2"></div>
          </div>
        </div>
        <div id="blur-area"></div>
        <div class="marquee">
          <div class="marquee__inner" aria-hidden="true">
            <span class="viper">Jett Jett Jett Jett</span>
          </div>
        </div>
        <div class="image">
          <img src="/assets/image/exclusive/Jett.png" alt="Jett" />
        </div>
      </div>
      <div class="mist-container">
        <div class="mist mist-2"></div>
      </div>
      <strong id="text-ext">Jett</strong>
      <strong id="text-border">Jett</strong>
    </div>

    <!-- Card 3 -->
    <div class="card-border card-border-3">
      <div class="card-bg card-bg-3">
        <div class="container-logo">
          <div class="logo logo-3"></div>
          <div class="logo-inside">
            <div class="first first-3"></div>
            <div class="second second-3"></div>
          </div>
        </div>
        <div id="blur-area"></div>
        <div class="marquee">
          <div class="marquee__inner" aria-hidden="true">
            <span class="viper">phoenix phoenix phoenix phoenix</span>
          </div>
        </div>
        <div class="image">
          <img src="/assets/image/exclusive/Phoenix.png" alt="Phoenix" />
        </div>
      </div>
      <div class="mist-container">
        <div class="mist mist-3"></div>
      </div>
      <strong id="text-ext">Phoenix</strong>
      <strong id="text-border">Phoenix</strong>
    </div>

    <!-- Card 4 -->
    <div class="card-border card-border-4">
      <div class="card-bg card-bg-4">
        <div class="container-logo">
          <div class="logo logo-4"></div>
          <div class="logo-inside">
            <div class="first first-4"></div>
            <div class="second second-4"></div>
          </div>
        </div>
        <div id="blur-area"></div>
        <div class="marquee">
          <div class="marquee__inner" aria-hidden="true">
            <span class="viper">sage sage sage sage</span>
          </div>
        </div>
        <div class="image">
          <img src="/assets/image/exclusive/Sage.png" alt="Sage" />
        </div>
      </div>
      <div class="mist-container">
        <div class="mist mist-4"></div>
      </div>
      <strong id="text-ext">Sage</strong>
      <strong id="text-border">Sage</strong>
    </div>
  </div>
</template>

<style scoped>
/* Style Custome Cards Start */
.card-group {
  width: 100%;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(245px, 1fr));
  gap: 1rem;
  /* padding: 0 10px; */
}
.card-border {
  z-index: 0;
  position: relative;
  padding: 0.3rem;
  /* max-width: 450px; */
  height: 200px;
  box-sizing: border-box;
  background: transparent;
  backdrop-filter: blur(40px);
  /* border-radius: 0px 2rem; */
  /* clip-path: polygon(89% 0, 100% 14%, 100% 100%, 12% 100%, 0 85%, 0 0); */
  background-origin: border-box;
  background-clip: content-box, border-box;
  box-shadow: 0 0 2rem #ffffff00;
  transition: box-shadow 0.5s ease-in-out;
  overflow: hidden;
}
.card-bg {
  position: relative;
  box-sizing: border-box;
  width: 100%;
  height: 100%;
  overflow: hidden;
  border-radius: 0px 0.8rem;

  .image {
    /* position: relative; */
    float: right;
    img {
      width: 500px;
      /* object-fit: cover;
      background-position: center; */
    }
  }
}
strong {
  display: flex;
  height: 100%;
  width: 100%;
  text-transform: uppercase;
  font-family: 'Open Sans Pro', sans-serif;
  font-size: 1.6rem;
  font-weight: 900;
  align-items: center;
  letter-spacing: 0.5rem;
}
#text-border {
  position: absolute;
  top: 9.6rem;
  left: 0.6rem;
  width: 100%;
  height: fit-content;
  color: transparent;
  -webkit-text-stroke-width: 1px;
  -webkit-text-stroke-color: rgb(255, 255, 255);
  background: linear-gradient(90deg, transparent 100%, #ffffff 65%);
  background-size: cover;
  background-clip: text;
  -webkit-background-clip: text;
}
#text-ext {
  z-index: -1;
  display: flex;
  position: absolute;
  inset: 0.5%;
  -webkit-text-stroke-width: 1px;
  -webkit-text-stroke-color: #ffffff;
  background: linear-gradient(
    346.8deg,
    rgb(255, 255, 255) 30%,
    #ffffff 30%,
    #ffffff 30%,
    rgb(255, 255, 255) 32%,
    rgb(255, 255, 255) 32%,
    rgb(255, 255, 255) 35%
  );
  background-size: cover;
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  padding: 9rem 0 0 0.5rem;
}
.marquee {
  top: 0;
  z-index: -5;
  width: 100%;
  height: 100%;
  position: absolute;
  overflow: hidden;
  --offset: 2rem;
  --move-initial: calc(-20% + var(--offset));
  --move-final: calc(-85% + var(--offset));
  border-radius: 0px 1rem;
  filter: opacity(0.3);
}
.marquee__inner {
  width: fit-content;
  display: flex;
  position: relative;
  /* transform: translate3d(var(--move-initial), 0, 0); */
  /* animation: slide 60s linear infinite; */
  border-radius: 0px 1rem;
}
/* .marquee__inner {
  animation-play-state: running;
} */
#blur-area {
  display: block;
  position: absolute;
  z-index: -1;
  inset: 0;
  /* border: 1px solid rgb(12, 255, 65); */
  border-radius: 0 1rem;
  backdrop-filter: blur(3px);
  background: linear-gradient(90deg, transparent 0%, #00000044 100%);
}
.viper {
  display: flex;
  text-transform: uppercase;
  font-family: 'Open Sans Pro', sans-serif;
  font-size: 8rem;
  font-weight: 900;
  align-items: center;
  line-height: 0.9em;
  color: transparent;
  -webkit-text-stroke-width: 2px;
  -webkit-text-stroke-color: rgb(255, 255, 255);
}
.container-logo {
  display: flex;
  position: absolute;
  width: 3.5rem;
  height: 3.5em;
  top: 1rem;
  left: 1rem;
  align-items: center;
  justify-content: center;
  clip-path: polygon(25% 0%, 75% 0%, 100% 50%, 75% 100%, 25% 100%, 0% 50%);
}
.logo {
  position: absolute;
  width: 200%;
  height: 200%;
  animation: spin 5s linear infinite;
}
.logo-inside {
  display: flex;
  width: 85%;
  height: 85%;
  align-items: center;
  justify-content: center;
  clip-path: polygon(25% 0%, 75% 0%, 100% 50%, 75% 100%, 25% 100%, 0% 50%);
  background-color: #212121;
}
.first,
.second {
  position: absolute;
  width: 30px;
  height: 30px;
}
.first {
  clip-path: polygon(0 10%, 70% 90%, 35% 90%, 0 50%);
}
.second {
  clip-path: polygon(100% 10%, 100% 50%, 88% 65%, 55% 65%);
}
.mist-container {
  position: absolute;
  width: 450px;
  height: 150px;
  overflow: hidden;
  filter: blur(1rem);
  top: 60%;
  left: 0;
}
.mist {
  width: 100%;
  height: 100%;
  animation: mist 10s infinite both;
}
svg {
  position: absolute;
  top: 0%;
  width: 18rem;
  height: 100%;
  z-index: -2;
}
/* Style Custome Cards End */

/* Atur Style Color setiap gambar */
/* Card 1 */
.card-border-1 {
  background-image: radial-gradient(#2121218a, #212121cc),
    linear-gradient(35deg, #124926 62%, #57ff94 100%);
}
.card-bg-1 {
  background: linear-gradient(
    346.8deg,
    #124926 30%,
    #165c30 30%,
    rgba(255, 70, 84, 0) 30%,
    rgba(255, 70, 84, 0) 32%,
    #124926 32%,
    #124926 35%,
    transparent 35%
  );
}
.logo-1 {
  background: conic-gradient(
    #228647 0%,
    #fff 10%,
    #7bffac 25%,
    #0d381c 50%,
    #1ccc5d 70%,
    #69b384 90%
  );
}
.first-1,
.second-1 {
  background-color: #57ff95;
}
.mist-1 {
  background: radial-gradient(circle, rgba(131, 255, 158, 0.63) 10%, rgba(255, 255, 255, 0) 50%);
}

/* Card 2 */
.card-border-2 {
  background-image: radial-gradient(#2121218a, #212121cc),
    linear-gradient(35deg, #2d3b3b 62%, #cee5e6 100%);
}
.card-bg-2 {
  background: linear-gradient(
    346.8deg,
    #394444 30%,
    #445250 30%,
    rgba(255, 70, 84, 0) 30%,
    rgba(255, 70, 84, 0) 32%,
    #394747 32%,
    #3c4242 35%,
    transparent 35%
  );
}
.logo-2 {
  background: conic-gradient(
    #5d7879 0%,
    #fff 10%,
    #dbecec 25%,
    #2f3b3b 50%,
    rgb(169, 202, 202) 70%,
    #8fadad 90%
  );
}
.first-2,
.second-2 {
  background-color: #d3e6e6;
}
.mist-2 {
  background: radial-gradient(circle, rgba(206, 221, 221, 0.63) 10%, rgba(255, 255, 255, 0) 50%);
}

/* Card 3 */
.card-border-3 {
  background-image: radial-gradient(#2121218a, #212121cc),
    linear-gradient(35deg, #492612 62%, #ff9557 100%);
}
.card-bg-3 {
  background: linear-gradient(
    346.8deg,
    #492312 30%,
    #5c2a16 30%,
    rgba(255, 70, 84, 0) 30%,
    rgba(255, 70, 84, 0) 32%,
    #492612 32%,
    #492312 35%,
    transparent 35%
  );
}
.logo-3 {
  background: conic-gradient(
    #864222 0%,
    #fff 10%,
    #ffa57b 25%,
    #381b0d 50%,
    rgb(204, 84, 28) 70%,
    #b37e69 90%
  );
}
.first-3,
.second-3 {
  background-color: #ff8757;
}
.mist-3 {
  background: radial-gradient(circle, rgba(255, 166, 131, 0.63) 10%, rgba(255, 255, 255, 0) 50%);
}

/* Card 4 */
.card-border-4 {
  background-image: radial-gradient(#2121218a, #212121cc),
    linear-gradient(35deg, #124749 62%, #57f9ff 100%);
}
.card-bg-4 {
  background: linear-gradient(
    346.8deg,
    #124946 30%,
    #165c56 30%,
    rgba(255, 70, 84, 0) 30%,
    rgba(255, 70, 84, 0) 32%,
    #124946 32%,
    #124946 35%,
    transparent 35%
  );
}
.logo-4 {
  background: conic-gradient(
    #228386 0%,
    #fff 10%,
    #7bfbff 25%,
    #0d3836 50%,
    rgb(28, 204, 204) 70%,
    #69b3b3 90%
  );
}
.first-4,
.second-4 {
  background-color: #57ffff;
}
.mist-4 {
  background: radial-gradient(circle, rgba(131, 255, 255, 0.63) 10%, rgba(255, 255, 255, 0) 50%);
}

/* Atur Style setiap Hover */
.card-border-1:hover {
  box-shadow: 1px 1px 3rem #57ff95;
}
.card-border-2:hover {
  box-shadow: 1px 1px 3rem #e9dbd7;
}
.card-border-3:hover {
  box-shadow: 1px 1px 3rem #ff7e57;
}
.card-border-4:hover {
  box-shadow: 1px 1px 3rem #57ffff;
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }

  to {
    transform: rotate(360deg);
  }
}

@keyframes mist {
  0% {
    transform: translateX(-50%) translateY(0%) scaleY(0.7) rotate(0deg);
    opacity: 0.3;
  }

  50% {
    transform: translateX(0%) translateY(50%) scaleY(-10.3) rotate(20deg);
    opacity: 0.5;
  }

  100% {
    transform: translateX(-50%) translateY(0%) scaleY(0.7) rotate(-20deg);
    opacity: 0.3;
  }
}

/* @keyframes pulse_3011 {
  0% {
    box-shadow: 0 0 1rem #57ff9500;
  }

  25% {
    box-shadow: 0 0 2rem #57ff95;
  }
  75% {
    box-shadow: 0 0 2rem #57ff95;
  }

  100% {
    box-shadow: 0 0 1rem #57ff9500;
  }
} */

@keyframes slide {
  0% {
    transform: translate3d(var(--move-initial), 0, 0);
  }

  100% {
    transform: translate3d(var(--move-final), 0, 0);
  }
}
</style>
