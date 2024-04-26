<template>
  <aside>
    <div class="logo">
      <RouterLink to="/">
        <img src="/assets/image/Logo.png" alt="" />
      </RouterLink>
    </div>
    <div class="menu">
      <div class="icon-group">
        <div class="icon">
          <RouterLink to="/about">
            <div tabindex="0" class="signInButton">
              <span class="material-symbols-outlined signInButtonText"> favorite </span>
            </div>
            <span>FORUM</span>
          </RouterLink>
        </div>

        <div class="icon">
          <RouterLink to="/about">
            <div tabindex="0" class="signInButton">
              <span class="material-symbols-outlined signInButtonText"> star </span>
            </div>
            <span>ESPORTS</span>
          </RouterLink>
        </div>

        <div class="icon">
          <RouterLink to="/about">
            <div tabindex="0" class="signInButton">
              <span class="material-symbols-outlined signInButtonText"> favorite </span>
            </div>
            <span>PROMOTIONS</span>
          </RouterLink>
        </div>

        <div class="icon">
          <RouterLink to="/about">
            <div tabindex="0" class="signInButton">
              <span class="material-symbols-outlined signInButtonText"> star </span>
            </div>
            <span>BLOG</span>
          </RouterLink>
        </div>

        <div class="icon">
          <RouterLink to="/about">
            <div tabindex="0" class="signInButton">
              <span class="material-symbols-outlined signInButtonText"> favorite </span>
            </div>
            <span>TOP PLAYERS</span>
          </RouterLink>
        </div>

        <div class="icon">
          <RouterLink to="/about">
            <div tabindex="0" class="signInButton">
              <span class="material-symbols-outlined signInButtonText"> star </span>
            </div>
            <span>GAME GUIDE</span>
          </RouterLink>
        </div>

        <div class="icon">
          <RouterLink to="/about">
            <div tabindex="0" class="signInButton">
              <span class="material-symbols-outlined signInButtonText"> favorite </span>
            </div>
            <span>SPORTSBOOK</span>
          </RouterLink>
        </div>
      </div>
    </div>
    <div class="second-menu">
      <div class="icon-group">
        <div class="icon">
          <RouterLink to="/about">
            <div tabindex="0" class="signInButton">
              <span class="material-symbols-outlined signInButtonText"> star </span>
            </div>
            <span>SPONSOR</span>
          </RouterLink>
        </div>

        <div class="icon">
          <RouterLink to="/about">
            <div tabindex="0" class="signInButton">
              <span class="material-symbols-outlined signInButtonText"> star </span>
            </div>
            <span>HELP CENTER</span>
          </RouterLink>
        </div>
      </div>
    </div>
  </aside>
</template>

<script lang="ts" setup></script>

<style scoped>
.logo {
  display: flex;
  /* justify-content: center; */
  align-items: center;
  width: 220px;
  height: 60px;
  margin-bottom: 15px;
  clip-path: polygon(100% 0, 100% 40px, 200px 100%, 0 100%, 0 0);
  background-color: #1e2535;

  a {
    img {
      width: 150px;
      margin-left: 25px;
    }
  }
}
.menu {
  display: flex;
  flex-direction: column;
  width: 220px;
  margin-bottom: 15px;
  clip-path: polygon(200px 0, 100% 20px, 100% 100%, 0 100%, 0 0);
  background-color: #1e2535;

  .icon-group {
    display: flex;
    flex-direction: column;
    margin: 25px;
    gap: 10px;
  }
}
.second-menu {
  width: 220px;
  height: auto;
  padding: 25px;
  clip-path: polygon(100% 0, 100% 115px, 200px 100%, 0 100%, 0 0);
  background-color: #1e2535;

  .icon-group {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
}
</style>

<!-- Icon Button -->
<style scoped>
/* Note that you only needs to edit the config to customize the button! */
.icon a {
  display: flex;
  align-items: center;
  gap: 15px;
  font-size: 1rem;
  font-weight: bold;
  color: #eee;

  &:hover {
    color: #ff4655;
  }
}
.signInButton {
  /* Config start */
  --signIn_width: 2rem;
  --signIn_height: 2.5rem;
  --signIn_bottomLeftTriangleSideLength: 1rem;
  --signIn_topRightTriangleSideLength: 0.9rem;
  /* Config end */
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  border: 1px solid #eee;
  width: 40px;
  height: 40px;
  background-color: #ffffff00;
  overflow: hidden;
}

.signInButton::before {
  position: absolute;
  content: '';
  bottom: 0;
  left: 0;
  width: 0;
  height: 0;
  border-width: 0 var(--signIn_bottomLeftTriangleSideLength)
    var(--signIn_bottomLeftTriangleSideLength) 0;
  border-style: solid;
  border-color: transparent transparent #eee transparent;
  transition-timing-function: ease-in-out;
  transition-duration: 0.2s;
}

.signInButton::after {
  position: absolute;
  content: '';
  top: 0;
  right: 0;
  width: calc(var(--signIn_topRightTriangleSideLength) * 1.4142135623730950488016887242097);
  height: calc(var(--signIn_topRightTriangleSideLength) * 1.4142135623730950488016887242097);
  outline: 1px solid white;
  transform: translate(50%, -50%) rotate(45deg);
  transition-timing-function: ease-in-out;
  transition-duration: 0.2s;
}

.signInButton:hover {
  cursor: pointer;
}

.icon:hover .signInButton::before {
  --signIn_bottomLeftTriangleSideLength: calc(
    var(--signIn_width) + var(--signIn_height) - var(--signIn_topRightTriangleSideLength) +
      (var(--signIn_topRightTriangleSideLength) * 0.3)
  );
}

.signInButton:focus-visible::before {
  --signIn_bottomLeftTriangleSideLength: calc(
    var(--signIn_width) + var(--signIn_height) - var(--signIn_topRightTriangleSideLength) +
      (var(--signIn_topRightTriangleSideLength) * 0.3)
  );
}

.signInButton:hover::after {
  transform: translate(
      calc(50% + var(--signIn_topRightTriangleSideLength) * 0.1),
      calc((50% + var(--signIn_topRightTriangleSideLength) * 0.1) * -1)
    )
    rotate(45deg);
}

.signInButton:focus-visible::after {
  transform: translate(
      calc(50% + var(--signIn_topRightTriangleSideLength) * 0.1),
      calc((50% + var(--signIn_topRightTriangleSideLength) * 0.1) * -1)
    )
    rotate(45deg);
}

.icon:hover .signInButton > .signInButtonText {
  color: black;
}

.icon:focus-visible .signInButton > .signInButtonText {
  color: black;
}

.signInButtonText {
  margin: auto 0;
  color: #eee;
  font-size: 1.3rem;
  line-height: 1.25rem;
  font-weight: 700;
  text-align: center;
  z-index: 1;
  transition-timing-function: ease-in-out;
  transition-duration: 0.2s;
}
</style>
