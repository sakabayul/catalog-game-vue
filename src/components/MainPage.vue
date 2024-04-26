<script setup>
import NavigationMobile from './navigations/NavigationMobile.vue'
import BannerAds from './BannerAds.vue'
import CardExclusive from './cards/CardExclusive.vue'
import CardCategorie from './cards/CardCategory.vue'
import CardStandar from './cards/CardStandar.vue'
// import MainList from '@/components/MainList.vue'
</script>

<template>
  <el-backtop
    :right="100"
    :bottom="100"
    style="color: #041020; background-color: #ff4655; z-index: 1000"
  />
  <div class="mobile nav-mobile">
    <NavigationMobile />
  </div>
  <div class="container">
    <div class="container-grid">
      <!-- Navigation Button -->
      <nav>
        <div class="left">
          <div class="button-borders">
            <button class="primary-button">TOP UP</button>
          </div>
          <div class="button-borders">
            <button class="primary-button">SHOP</button>
          </div>
          <div class="button-borders mobile">
            <button class="primary-button">SIGN IN</button>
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

      <!-- Main Header -->
      <div class="benner">
        <BannerAds />
      </div>
    </div>

    <!-- Main Content Container -->
    <main>
      <!-- Main Cards Exclusive -->
      <section>
        <!-- Section Main Character -->
        <h2>MAIN CHARACTER</h2>
        <CardExclusive />

        <hr />
        <!-- Section New Character -->
        <h2>NEW CHARACTER</h2>
        <CardStandar :carouselData="newCharacterData" />

        <hr />
        <!-- Section Category -->
        <h2>CATEGORY</h2>
        <CardCategorie />

        <hr />
        <!-- Section Popular Character -->
        <h2>POPULAR CHARACTER</h2>
        <CardStandar :carouselData="popularCharacterData" />
        <BannerAds />

        <!-- <hr /> -->
        <!-- Section New Character -->
        <!-- <h2>NEW CHARACTER</h2> -->
        <!-- <MainList /> -->
      </section>
    </main>
  </div>
</template>

<script>
export default {
  components: {
    CardStandar // Daftarkan component
  },
  data() {
    return {
      carouselData: [
        {
          id: 1,
          image: 'assets/image/carousel/img1.jpg',
          author: 'RIOT GAMES',
          title: 'VALORANT',
          topic: 'Free to Play',
          use: 42310,
          description: `Valorant adalah permainan video POP taktis multipemain gratis yang dikembangkan dan
          diterbitkan oleh Riot Games, untuk Microsoft Windows. Pertama kali menggoda dengan
          nama kode Project A pada Oktober 2019, permainan memulai periode beta tertutup dengan
          akses terbatas pada 7 April 2020, diikuti dengan perilisan resmi pada 2 Juni 2020.
          Pengembangan permainan dimulai pada 2014.`,
          downloadLink: '',
          seeMoreLink: ''
        },
        {
          id: 2,
          image: 'assets/image/carousel/img2.jpg',
          author: 'RIOT GAMES',
          title: 'VALORANT',
          topic: 'Free to Play',
          use: 40123,
          description: `Valorant adalah permainan video POP taktis multipemain gratis yang dikembangkan dan
          diterbitkan oleh Riot Games, untuk Microsoft Windows. Pertama kali menggoda dengan
          nama kode Project A pada Oktober 2019, permainan memulai periode beta tertutup dengan
          akses terbatas pada 7 April 2020, diikuti dengan perilisan resmi pada 2 Juni 2020.
          Pengembangan permainan dimulai pada 2014.`,
          downloadLink: '',
          seeMoreLink: ''
        },
        {
          id: 3,
          image: 'assets/image/carousel/img3.jpg',
          author: 'RIOT GAMES',
          title: 'VALORANT',
          topic: 'Free to Play',
          use: 39432,
          description: `Valorant adalah permainan video POP taktis multipemain gratis yang dikembangkan dan
          diterbitkan oleh Riot Games, untuk Microsoft Windows. Pertama kali menggoda dengan
          nama kode Project A pada Oktober 2019, permainan memulai periode beta tertutup dengan
          akses terbatas pada 7 April 2020, diikuti dengan perilisan resmi pada 2 Juni 2020.
          Pengembangan permainan dimulai pada 2014.`,
          downloadLink: '',
          seeMoreLink: ''
        },
        {
          id: 4,
          image: 'assets/image/carousel/img4.jpg',
          author: 'RIOT GAMES',
          title: 'VALORANT',
          topic: 'Free to Play',
          use: 44759,
          description: `Valorant adalah permainan video POP taktis multipemain gratis yang dikembangkan dan
          diterbitkan oleh Riot Games, untuk Microsoft Windows. Pertama kali menggoda dengan
          nama kode Project A pada Oktober 2019, permainan memulai periode beta tertutup dengan
          akses terbatas pada 7 April 2020, diikuti dengan perilisan resmi pada 2 Juni 2020.
          Pengembangan permainan dimulai pada 2014.`,
          downloadLink: '',
          seeMoreLink: ''
        },
        {
          id: 5,
          image: 'assets/image/carousel/img5.jpg',
          author: 'RIOT GAMES',
          title: 'VALORANT',
          topic: 'Free to Play',
          use: 42410,
          description: `Valorant adalah permainan video POP taktis multipemain gratis yang dikembangkan dan
          diterbitkan oleh Riot Games, untuk Microsoft Windows. Pertama kali menggoda dengan
          kode Project A pada Oktober 2019, permainan memulai periode beta tertutup dengan
          akses terbatas pada 7 April 2020, diikuti dengan perilisan resmi pada 2 Juni 2020.
          Pengembangan permainan dimulai pada 2014.`,
          downloadLink: '',
          seeMoreLink: ''
        }
      ]
    }
  },
  computed: {
    newCharacterData() {
      const sortedData = [...this.carouselData] // Buat salinan
      sortedData.sort((a, b) => b.id - a.id)
      return sortedData
    },
    popularCharacterData() {
      const sortedData = [...this.carouselData] // Buat salinan
      sortedData.sort((a, b) => b.use - a.use)
      return sortedData
    }
  }
}
</script>

<!-- Style Custome -->
<style scoped>
.mobile {
  display: none;
}
.container {
  display: flex;
  flex-direction: column;
  gap: 15px;
}
/* Navigation Button */
nav {
  grid-area: navbar;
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

.banner {
  grid-area: banner;
}

/* Main Content */
main {
  display: flex;
  flex-direction: column;
  gap: 30px;
  width: 100%;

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
  .container-grid {
    display: grid;
    grid-template-areas:
      'banner'
      'navbar';
  }
  nav {
    flex-wrap: wrap;

    .left {
      width: 100%;
      justify-content: center;
    }
    .right {
      display: none;
    }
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
  width: calc(100% + 0.7em);
  height: 50%;
  left: -0.4em;
  top: -0.3em;
  border: 1px solid #eee;
  border-bottom: 0px;
  opacity: 0.5;
}

.button-borders:after {
  content: '';
  position: absolute;
  width: calc(100% + 0.7em);
  height: 50%;
  left: -0.4em;
  bottom: -0.3em;
  border: 1px solid #eee;
  border-top: 0px;
  opacity: 0.5;
  z-index: 0;
}

.shape {
  fill: #0e1822;
}
</style>
