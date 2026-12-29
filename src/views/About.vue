<template>
  <div class="about py-20 flex flex-col items-center text-center">
    <the-navigation></the-navigation>

    <button
      @click="showModal = true"
      class="mt-6 bg-slate-400 text-white px-6 py-2 rounded-lg hover:bg-slate-700 transition"
    >
      View Photos
    </button>

    <!-- Photos Modal -->
    <transition name="fade">
      <div
        v-if="showModal"
        class="fixed inset-0 flex items-center justify-center bg-black/70 backdrop-blur-sm z-[999]"
      >
        <div
          class="relative bg-white/10 backdrop-blur-lg rounded-2xl shadow-2xl w-11/12 md:w-3/4 lg:w-2/3 max-h-[90vh] overflow-y-auto p-6 border border-white/20"
        >
          <!-- Close button -->
          <button
            @click="showModal = false"
            class="absolute top-3 right-3 text-white text-3xl font-bold hover:text-red-400 transition"
          >
            ✕
          </button>

          <!-- Grid of photos -->
          <div
            class="placeholder grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-4 justify-items-center p-4"
          >
            <div
              v-for="photo in photos"
              :key="photo.id"
              class="placeholder-glow bg-white/20 rounded-xl overflow-hidden transform hover:scale-105 transition duration-300 shadow-md cursor-pointer"
              @click="enlargePhoto(photo)"
            >
              <img
                :src="photo.src"
                :alt="photo.alt"
                class="w-full h-48 object-cover"
              />
              <p class="text-white text-sm mt-2 mb-2">{{ photo.alt }}</p>
            </div>
          </div>
        </div>
      </div>
    </transition>

    <!-- Enlarged photo overlay -->
    <transition name="fade">
      <div
        v-if="enlargedPhoto"
        class="fixed inset-0 bg-black/80 flex items-center justify-center z-[1000]"
        @click="closeEnlargedPhoto"
      >
        <transition name="scale">
          <img
            v-if="enlargedPhoto"
            :src="enlargedPhoto.src"
            :alt="enlargedPhoto.alt"
            class="max-w-[90vw] max-h-[85vh] rounded-xl shadow-2xl border border-white/20 object-contain"
          />
        </transition>
      </div>
    </transition>

    <!-- Main profile section -->
    <div
      class="flex flex-col md:flex-row justify-center items-center gap-0 mt-16 rounded-[100px] overflow-hidden shadow-2xl bg-black/60 backdrop-blur-lg"
    >
      <!-- Image -->
      <div class="w-[400px] h-[500px]">
        <img
          src="/images/phographer.jpeg"
          alt="profile"
          class="w-full h-full object-cover"
        />
      </div>

      <!-- Text -->
      <div
        class="flex flex-col justify-center items-center text-white w-[400px] h-[500px] px-8 py-6 bg-black/60"
      >
        <h1 class="text-center w3-jumbo font-display font-cursive mb-4">I am Fabi</h1>
        <p class="text-gray-200 leading-relaxed text-center">
          I’m a motivated and adaptable professional with a background in
          customer service, hospitality, and business management. Over the past
          5 years, I’ve focused on advancing my skills in web development and
          programming. A passionate photographer since age 17, I enjoy combining
          my technical and creative talents by incorporating professional
          imagery into websites to enhance their visual impact and user
          experience.
          </p>
      </div>
    </div>
  </div>
</template>
<script>
import { ref } from "vue";
import Photos from "@/views/Photos.vue";
export default {
  name: "About",
  data() {
    return {
      Photos,
      showModal: false,
      enlargedPhoto: null,
      photos: [
        { id: 1, src: "/images/Toronto.jpeg", alt: "Toronto" },
        { id: 2, src: "/images/cardinal.jpeg", alt: "Cardinal" },
        { id: 3, src: "/images/wasp.jpeg", alt: "Wasp" },
        { id: 4, src: "/images/Woodpecker.jpeg", alt: "Woodpecker" },
        { id: 5, src: "/images/sunset.jpeg", alt: "Sunset" },
        { id: 6, src: "/images/autum.jpeg", alt: "Autumn" },
        { id: 7, src: "/images/shapeOfTrees.jpeg", alt: "Pink Sky" },
        { id: 8, src: "/images/fullMoon.jpeg", alt: "Full Moon" },
        { id: 9, src: "/images/eagle.jpeg", alt: "Sharp-Shinned Hawk" },
        { id: 10, src: "/images/dryLeaves.jpg", alt: "Dry Leaves" },
        { id: 11, src: "/images/cntower.jpeg", alt: "CN Tower" },
        { id: 12, src: "/images/Cemetery.jpeg", alt: "Cemetery" },
        { id: 13, src: "/images/chickadee.jpeg", alt: "Chickadee"},
        { id: 14, src: "/images/Toronto.jpeg", alt: "City Cycling"}
      ],
    }
  },
  methods: {
    enlargePhoto(photo) {
      this.enlargedPhoto = photo;
    },
    closeEnlargedPhoto() {
      this.enlargedPhoto = null;
    },
  }
};
</script>
<style>
.myself {
  width: 400px;
  height: 500px;
  object-fit: cover;
  border-radius: 100px 0 0 100px;
}
.about {
  padding: 20px auto !important;
}
.container {
  border-radius: 0 100px 100px 0;
  align-items: center;
  height: 500px;
  padding-top: 20px;
  line-height: 1.6;
}
@media screen and (max-width: 700px) {
  .container {
    border-radius: 0 0 100px 100px;
  }
  .myself {
    padding: 10px auto;
    width: 400px;
    height: 500;
    border-radius: 100px 100px 0 0;
    object-fit: cover;
    z-index: -2;
  }
}
</style>
