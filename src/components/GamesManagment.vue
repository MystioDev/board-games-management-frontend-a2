<script setup>
import { createGames, deleteGames, getGames } from "../api/games";
</script>
<script>
export default {
  name: "GamesManagment",
  data() {
    return {
      games: [],
      newGame: {
        title: "",
        category: "",
        image: "",
        isAvailable: false,
      },
    };
  },
  methods: {
    async loadGames() {
      this.games = await getGames();
    },
    async addGames() {
      await createGames(this.newGame);
      this.loadGames();
    },
    async destroyGames(id) {
      await deleteGames(id);
      this.loadGames();
    },
  },
  mounted() {
    this.loadGames();
  },
};
</script>
<template>
  <section class="max-w-4xl mx-auto mt-8">
    <header class="flex gap-2">
      <aside>
        <div
          class="bg-amber-600 text-white p-2 rounded-2xl shadow shadow-amber-600"
        >
          <svg
            xmlns="http://www.w3.org/2000/svg"
            class="w-6 h-6"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
            stroke-width="2"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"
            />
          </svg>
        </div>
      </aside>
      <aside>
        <h1 class="text-2xl font-bold">Társasjáték Klub</h1>
        <p class="text-gray-500">
          Kölcsönözhető és játszható társasjátékok nyilvántartása
        </p>
      </aside>
    </header>
    <div
      class="flex flex-col mt-10 border-2 border-gray-200 rounded-2xl p-6 bg-white"
    >
      <div class="">
        <h3 class="font-bold">Új társasjáték felvétele</h3>
        <p>Add meg az új játék adatait a klub gyűjteményéhez.</p>
      </div>

      <form class="flex flex-col" @submit.prevent="addGames">
        <div class="flex">
          <div class="flex flex-col w-full">
            <label for="title">Title:</label>
            <input class="w-full" v-model="newGame.title" required type="text" name="title" />
          </div>
          <div class="flex flex-col w-full">
            <label for="category">Category:</label>
            <input
              v-model="newGame.category"
              class="w-full"
              required
              type="text"
              name="category"
            />
          </div>

          <div class="flex flex-col w-full">
            <label for="image">Image:</label>
            <input class="w-full" v-model="newGame.image" required type="text" name="image" />
          </div>
        </div>

        <div class="flex justify-between w-full">
          <div>
            <label for="isAvailable">Elérhető-e?</label>
            <input
              v-model="newGame.isAvailable"
              type="checkbox"
              name="isAvailable"
            />
          </div>

          <button type="submit">+Játék hozzáadása</button>
        </div>
      </form>
    </div>

    <table>
      <thead>
        <tr>
          <th>Id</th>
          <th>Title</th>
          <th>category</th>
          <th>Image</th>
          <th>IsAvailable</th>
          <th>Műveletek</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="game in games" :key="game.id">
          <td>{{ game.id }}</td>
          <td>{{ game.title }}</td>
          <td>{{ game.category }}</td>
          <td><img :src="game.image" alt="" class="h-100" /></td>
          <td>{{ game.isAvailable ? "Elérhető" : "Nem elérhető" }}</td>
          <td><button @click="destroyGames(game.id)">Destroy</button></td>
        </tr>
      </tbody>
    </table>
  </section>
</template>
