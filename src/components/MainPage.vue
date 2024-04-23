<script setup>
import CardExclusive from './cards/CardExclusive.vue'
import CardCategorie from './cards/CardCategory.vue'
import CardStandar from './cards/CardStandar.vue'
// import MainList from '@/components/MainList.vue'
</script>

<template>
  <div class="container">
    <!-- Navigation Button -->
    <nav class="desktop">
      <div class="left">
        <div class="button-borders">
          <button class="primary-button">TOP UP</button>
        </div>
        <div class="button-borders">
          <button class="primary-button">ESPORT</button>
        </div>
      </div>
      <div class="right">
        <div class="button-borders">
          <button class="primary-button">SIGN IN</button>
        </div>
        <div class="button-borders">
          <button class="primary-button">SIGN UP</button>
        </div>
      </div>
    </nav>

    <!-- Main Content Container -->
    <main>
      <!-- Main Header -->
      <header>
        <h4>SIGN UP <span>GET</span> REWARD</h4>
        <h1>UP TO <span>20.000</span></h1>
        <button class="btn">SING UP NOW</button>
      </header>

      <!-- Main Cards Exclusive -->
      <section>
        <!-- Section Main Character -->
        <h2>MAIN CHARACTER</h2>
        <CardExclusive />

        <hr />
        <!-- Section Category -->
        <h2>CATEGORY</h2>
        <CardCategorie />

        <hr />
        <!-- Section Popular Character -->
        <h2>POPULAR CHARACTER</h2>
        <CardStandar />

        <hr />
        <!-- Section New Character -->
        <h2>NEW CHARACTER</h2>
        <CardStandar />

        <!-- <hr /> -->
        <!-- Section New Character -->
        <!-- <h2>NEW CHARACTER</h2> -->
        <!-- <MainList /> -->
      </section>
    </main>
  </div>
</template>

<!-- Style Custome -->
<style scoped>
.container {
  display: flex;
  flex-direction: column;
  gap: 15px;
}
/* Navigation Button */
nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
  height: 60px;

  .left {
    display: flex;
    gap: 20px;
  }
  .right {
    display: flex;
    gap: 20px;
  }
}

/* Main Content */
main {
  display: flex;
  flex-direction: column;
  gap: 30px;
  width: 100%;

  header {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    gap: 20px;
    width: 100%;
    height: 300px;
    padding: 40px;
    background-color: #ff4655;

    span {
      color: #0e1822;
    }

    h4 {
      font-size: 1.2rem;
    }
    h1 {
      font-size: 3.5rem;
    }
  }

  section {
    display: flex;
    flex-direction: column;
    gap: 15px;

    hr {
      border: 1px rgba(255, 255, 255, 0.26) solid;
    }
  }
}

/* Responsive Website */
@media (max-width: 768px) {
  .desktop {
    display: none;
  }
  .mobile {
    display: block;
  }
}
</style>

<!-- Style All Button -->
<style scoped>
/* Button 1 */
.primary-button {
  font-family: 'Ropa Sans', sans-serif;
  /* font-family: 'Valorant', sans-serif; */
  color: white;
  cursor: pointer;
  font-size: 13px;
  font-weight: bold;
  letter-spacing: 0.05rem;
  border: 1px solid #aaaaaa;
  padding: 0.6rem 1.3rem;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 531.28 200'%3E%3Cdefs%3E%3Cstyle%3E .shape %7B fill: %23FF4655 /* fill: %230E1822; */ %7D %3C/style%3E%3C/defs%3E%3Cg id='Layer_2' data-name='Layer 2'%3E%3Cg id='Layer_1-2' data-name='Layer 1'%3E%3Cpolygon class='shape' points='415.81 200 0 200 115.47 0 531.28 0 415.81 200' /%3E%3C/g%3E%3C/g%3E%3C/svg%3E%0A");
  background-color: #1e2535;
  background-size: 200%;
  background-position: 200%;
  background-repeat: no-repeat;
  transition: 0.3s ease-in-out;
  transition-property: background-position, border, color;
  position: relative;
  z-index: 1;
}

.primary-button:hover {
  border: 1px solid #ff4655;
  color: white;
  background-position: 40%;
}

.primary-button:before {
  content: '';
  position: absolute;
  background-color: #0e1822;
  width: 0.2rem;
  height: 0.2rem;
  top: -1px;
  left: -1px;
  transition: background-color 0.15s ease-in-out;
}

.primary-button:hover:before {
  background-color: white;
}

.primary-button:hover:after {
  background-color: white;
}

.primary-button:after {
  content: '';
  position: absolute;
  background-color: #ff4655;
  width: 0.3rem;
  height: 0.3rem;
  bottom: -1px;
  right: -1px;
  transition: background-color 0.15s ease-in-out;
}

.button-borders {
  position: relative;
  width: fit-content;
  height: fit-content;
}

.button-borders:before {
  content: '';
  position: absolute;
  width: calc(100% + 0.5em);
  height: 50%;
  left: -0.3em;
  top: -0.3em;
  border: 1px solid #0e1822;
  border-bottom: 0px;
  /* opacity: 0.3; */
}

.button-borders:after {
  content: '';
  position: absolute;
  width: calc(100% + 0.5em);
  height: 50%;
  left: -0.3em;
  bottom: -0.3em;
  border: 1px solid #0e1822;
  border-top: 0px;
  /* opacity: 0.3; */
  z-index: 0;
}

.shape {
  fill: #0e1822;
}

/* Button 2 */
/*bg*/
/*txt*/
/*success*/
.btn {
  cursor: pointer;
  padding: 0.8em 1.8em;
  border: 2px solid #0e1822;
  position: relative;
  overflow: hidden;
  background-color: transparent;
  text-align: center;
  display: flex;
  justify-content: center;
  align-items: center;
  text-transform: uppercase;
  font-size: 16px;
  -webkit-transition: 0.3s;
  transition: 0.3s;
  z-index: 1;
  font-family: inherit;
  color: #0e1822;
}

.btn::before {
  content: '';
  width: 0;
  height: 300%;
  position: absolute;
  top: 50%;
  left: 50%;
  -webkit-transform: translate(-50%, -50%) rotate(45deg);
  -ms-transform: translate(-50%, -50%) rotate(45deg);
  transform: translate(-50%, -50%) rotate(45deg);
  background: #0e1822;
  -webkit-transition: 0.5s ease;
  transition: 0.5s ease;
  display: block;
  z-index: -1;
}

.btn:hover::before {
  width: 105%;
}

.btn:hover {
  color: #ffffff;
}
</style>
