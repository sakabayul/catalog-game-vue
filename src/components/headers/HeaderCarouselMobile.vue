<template>
  <div class="block text-center" m="t-4">
    <el-carousel trigger="click" height="100vh">
      <el-carousel-item v-for="item in carouselData" :key="item.id">
        <img :src="item.image" class="small justify-center" />
        <div class="content">
          <div class="author">{{ item.author }}</div>
          <div class="title">{{ item.title }}</div>
          <div class="topic">{{ item.topic }}</div>
          <div class="des">{{ item.description }}</div>
          <div class="buttons">
            <a :href="item.downloadLink">DOWNLOAD</a>
            <RouterLink to="/about">SEE MORE</RouterLink>
            <!-- <a :href="item.seeMoreLink">SEE MORE</a> -->
          </div>
        </div>
      </el-carousel-item>
    </el-carousel>
  </div>
</template>

<script>
import { ElCarousel, ElCarouselItem } from 'element-plus'

export default {
  components: {
    ElCarousel,
    ElCarouselItem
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
          description: `Valorant adalah permainan video POP taktis multipemain gratis yang dikembangkan dan
              diterbitkan oleh Riot Games, untuk Microsoft Windows. Pertama kali menggoda dengan
              nama kode Project A pada Oktober 2019, permainan memulai periode beta tertutup dengan
              akses terbatas pada 7 April 2020, diikuti dengan perilisan resmi pada 2 Juni 2020.
              Pengembangan permainan dimulai pada 2014.`,
          downloadLink: '',
          seeMoreLink: ''
        }
      ]
    }
  }
}
</script>

<style scoped>
.demonstration {
  color: var(--el-text-color-secondary);
}
.el-carousel__item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* Start Content */
.el-carousel__item .content {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  left: 60px;
  right: 60px;
  color: #fff;
}
.el-carousel__item .content .author {
  font-weight: bold;
  color: rgb(255, 40, 40);
  font-size: 20px;
  letter-spacing: 10px;
}
.el-carousel__item .content .title,
.el-carousel__item .content .topic {
  font-size: 5em;
  font-weight: bold;
  line-height: 1.3em;
}
.el-carousel__item .content .topic {
  color: #f1683a;
}
.el-carousel__item .content .buttons {
  display: grid;
  grid-template-columns: repeat(2, 130px);
  grid-template-rows: 40px;
  gap: 5px;
  margin-top: 20px;
}
.el-carousel__item .content .buttons a {
  display: grid;
  place-items: center;
  border: none;
  color: #000000;
  background-color: #dbdbdb;
  letter-spacing: 3px;
  font-family: Poppins;
  font-weight: 500;
  cursor: pointer;
  transition: ease 0.5s;
}
.el-carousel__item .content .buttons a:hover {
  background-color: #ffffff;
  transition: ease 0.5s;
}
.el-carousel__item .content .buttons a:nth-child(2) {
  background-color: transparent;
  border: 1px solid #fff;
  color: #eee;
}
.el-carousel__item .content .buttons a:nth-child(2):hover {
  color: #000000;
  background-color: #ffffff;
}
/* End Content */

.el-carousel__item:nth-child(2n) {
  background-color: #99a9bf;
}

.el-carousel__item:nth-child(2n + 1) {
  background-color: #d3dce6;
}
@media screen and (max-width: 768px) {
  .el-carousel__item .content {
    padding-right: 0;
  }
  .el-carousel__item .content .title {
    font-size: 50px;
  }
  .el-carousel__item .content .topic {
    font-size: 40px;
  }
}
</style>
