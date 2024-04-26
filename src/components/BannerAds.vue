<template>
  <header>
    <img src="/assets/image/Header.jpg" alt="Valorant" />
    <div class="content">
      <h4>SIGN UP <span>GET</span> REWARD</h4>
      <h1>UP TO <span>20.000</span></h1>
      <button class="btn">SING UP NOW</button>
    </div>
  </header>
</template>

<!-- Style Costume -->
<style scoped>
header {
  font-family: 'VALORANT', sans-serif;
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: start;
  gap: 20px;
  width: 100%;
  height: 250px;
  margin-top: 15px;
  overflow: hidden;
  background-color: #ff8800;

  img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center 10%;
  }
  .content {
    position: absolute;
    padding: 40px;

    span {
      color: #ff4655;
    }

    h4 {
      font-size: 1.2rem;
    }
    h1 {
      font-size: 3.5rem;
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
  header {
    margin-top: 0px;
  }
}
</style>

<!-- Style Button -->
<style scoped>
/*bg*/
/*txt*/
/*success*/
.btn {
  cursor: pointer;
  padding: 0.8em 1.8em;
  border: 2px solid #0e182200;
  position: relative;
  overflow: hidden;
  background-color: #ff8800;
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
  transition: 0.3s ease;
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
