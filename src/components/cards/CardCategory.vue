<script setup></script>

<template>
  <div class="container">
    <!-- Cards Category -->
    <div class="cards-group">
      <!-- Card 1 -->
      <div class="card">
        <div class="card-content">
          <div class="text">
            <div class="title">
              <h2>COOP</h2>
            </div>
            <p class="description">
              Lorem ipsum dolor sit amet consectetur adipisicing elit. Suscipit a maxime ad culpa
              ratione ducimus
            </p>
            <div class="button-borders button-borders1">
              <button class="primary-button changecolor1">MORE INFO</button>
            </div>
          </div>
          <div class="image">
            <img src="/assets/image/exclusive/Jett.png" alt="" />
          </div>
        </div>
        <div class="button-borders button-borders2">
          <button class="primary-button changecolor2">GO TO GAMEPLAY</button>
        </div>
      </div>

      <!-- Card 2 -->
      <div class="card">
        <div class="card-content">
          <div class="text">
            <div class="title">
              <h2>PVP</h2>
            </div>
            <p class="description">
              Lorem ipsum dolor sit amet consectetur adipisicing elit. Suscipit a maxime ad culpa
              ratione ducimus
            </p>
            <div class="button-borders button-borders1">
              <button class="primary-button changecolor1">MORE INFO</button>
            </div>
          </div>
          <div class="image">
            <img src="/assets/image/exclusive/Phoenix.png" alt="" />
          </div>
        </div>
        <div class="button-borders button-borders2">
          <button class="primary-button changecolor2">GO TO GAMEPLAY</button>
        </div>
      </div>
    </div>
  </div>
</template>

<!-- Style Custome -->
<style scoped>
.cards-group {
  width: 100%;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 1rem;
}
.card {
  display: flex;
  flex-direction: column;
  gap: 10px;

  .card-content {
    display: flex;
    justify-content: space-between;
    overflow: hidden;
    border: 1px solid #aaaaaa;
    background-color: #1e2535;

    .text {
      display: flex;
      flex-direction: column;
      justify-content: center;
      gap: 10px;
      width: 100%;

      .title {
        font-family: 'Valorant', sans-serif;
        width: 130px;
        padding: 0 20px;
        margin-top: 20px;
        color: white;
        clip-path: polygon(100% 0, 100% 0, 100px 100%, 0 100%, 0 0);
        background-color: #ff4655;

        h2 {
          font-size: 1.5rem;
          padding-top: 5px;
        }
      }
      .description {
        margin: 0 20px;
      }
    }
    .image {
      width: 60%;
      height: 170px;

      img {
        width: 100%;
        min-height: 220px;
        object-fit: cover;
      }
    }
    .button-borders {
      margin: 0 20px;
      margin-bottom: 20px;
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

<!-- Style Button -->
<style scoped>
/* Button 1 */
.changecolor1 {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 531.28 200'%3E%3Cdefs%3E%3Cstyle%3E .shape %7B fill: %23FF4655 /* fill: %230E1822; */ %7D %3C/style%3E%3C/defs%3E%3Cg id='Layer_2' data-name='Layer 2'%3E%3Cg id='Layer_1-2' data-name='Layer 1'%3E%3Cpolygon class='shape' points='415.81 200 0 200 115.47 0 531.28 0 415.81 200' /%3E%3C/g%3E%3C/g%3E%3C/svg%3E%0A");
  transition: 0.3s ease-in-out;
  background-color: #041020;
}
.changecolor1:hover {
  color: #eee;
}
.changecolor2 {
  display: flex;
  width: 100%;
  text-align: center;
  transition: 0.7s ease-in-out;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 531.28 200'%3E%3Cdefs%3E%3Cstyle%3E .shape %7B fill: %23ff8800 /* fill: %230E1822; */ %7D %3C/style%3E%3C/defs%3E%3Cg id='Layer_2' data-name='Layer 2'%3E%3Cg id='Layer_1-2' data-name='Layer 1'%3E%3Cpolygon class='shape' points='415.81 200 0 200 115.47 0 531.28 0 415.81 200' /%3E%3C/g%3E%3C/g%3E%3C/svg%3E%0A");
  background-color: #1e2535;
}
.changecolor2:hover {
  color: #041020;
}

.primary-button {
  /* font-family: 'Ropa Sans', sans-serif; */
  font-family: 'Valorant', sans-serif;
  color: rgb(221, 221, 221);
  cursor: pointer;
  font-size: 13px;
  font-weight: bold;
  letter-spacing: 0.05rem;
  border: 1px solid #aaaaaa;
  padding: 0.6rem 1.3rem;
  background-size: 200%;
  background-position: 200%;
  background-repeat: no-repeat;
  transition-property: background-position, border, color;
  position: relative;
  z-index: 1;
}
.primary-button:hover {
  border: 1px solid #ff465625;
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
  width: calc(100% + 0.7em);
  height: 50%;
  left: -0.4em;
  top: -0.3em;
  opacity: 0.5;
}

.button-borders:after {
  content: '';
  position: absolute;
  width: calc(100% + 0.7em);
  height: 50%;
  left: -0.4em;
  bottom: -0.3em;
  opacity: 0.5;
  z-index: 0;
}
.button-borders1:before {
  border: 1px solid #eee;
  border-bottom: 0px;
}
.button-borders1:after {
  border: 1px solid #eee;
  border-top: 0px;
}
.button-borders2 {
  width: 100%;
  background-color: red;
  border: none;
}
.shape {
  fill: #0e1822;
}
</style>
