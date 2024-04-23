<template>
  <footer>
    <div class="logo">
      <RouterLink to="/">
        <img src="/assets/image/Logo.png" alt="" />
      </RouterLink>
    </div>
    <div class="item-copyright">
      <div class="item">
        <div class="sub-item quick-links">
          <h3>Quick Links</h3>
          <RouterLink to="/">Sportsbook</RouterLink>
          <RouterLink to="/">Live Sports</RouterLink>
          <RouterLink to="/">E Sports</RouterLink>
          <RouterLink to="/">Gameplay</RouterLink>
        </div>
        <div class="sub-item terms">
          <h3>Terms</h3>
          <RouterLink to="/">Terms & Conditions</RouterLink>
          <RouterLink to="/">Battle Rules</RouterLink>
          <RouterLink to="/">Privacy Policy</RouterLink>
          <RouterLink to="/">Responsible Gaming</RouterLink>
          <RouterLink to="/">Feimess & RNG Tosting Methods</RouterLink>
        </div>
        <div class="sub-item ranking-board">
          <h3>Rangking Board</h3>
          <RouterLink to="/">Top Players</RouterLink>
          <RouterLink to="/">Top Guilds</RouterLink>
          <RouterLink to="/">Top Weapons</RouterLink>
          <RouterLink to="/">Top Teams</RouterLink>
        </div>
        <div class="sub-item follow">
          <h3>Follow Us</h3>
          <div class="icon">
            <RouterLink to="/">
              <span class="material-symbols-outlined"> nest_thermostat_gen_3 </span>
            </RouterLink>
            <RouterLink to="/">
              <span class="material-symbols-outlined"> nest_thermostat_gen_3 </span>
            </RouterLink>
            <RouterLink to="/">
              <span class="material-symbols-outlined"> nest_thermostat_gen_3 </span>
            </RouterLink>
          </div>
          <RouterLink to="/">Support@valorantgame.com</RouterLink>
        </div>
      </div>
      <hr />
      <div class="copyright">
        <p>Copyright © Catalog Game 2024.</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
footer {
  display: flex;
  width: 100%;
  margin-top: 50px;
  background-color: #1e2535;
}
.logo {
  display: flex;
  /* justify-content: center; */
  align-items: center;
  width: 250px;
  min-width: 250px;
  height: 60px;
  margin-bottom: 15px;
  clip-path: polygon(100% 0, 100% 0px, 180px 100%, 0 100%, 0 0);
  background-color: #041020;

  a {
    img {
      width: 150px;
      margin-left: 25px;
    }
  }
}
.item-copyright {
  width: 100%;
  font-size: 0.8rem;

  hr {
    border: 1px solid rgba(255, 255, 255, 0.26);
  }
  .item {
    display: flex;
    justify-content: space-evenly;
    flex-wrap: wrap;
    gap: 30px;
    width: 100%;
    padding: 20px;

    .sub-item {
      display: flex;
      flex: 0 1 210px;
      flex-direction: column;
      align-items: start;

      h3 {
        margin-bottom: 5px;
      }
      a {
        color: rgb(187, 187, 187);

        &:hover {
          color: #ff4655;
        }
      }
    }
    .icon {
      display: flex;
      gap: 10px;
    }
  }
  .copyright {
    padding: 10px 20px;
    color: rgb(187, 187, 187);
  }
}

@media (max-width: 768px) {
  footer {
    flex-direction: column;
  }
}
@media (max-width: 500px) {
  footer {
    .item-copyright {
      .item {
        justify-content: center;
      }
    }
  }
}
</style>
