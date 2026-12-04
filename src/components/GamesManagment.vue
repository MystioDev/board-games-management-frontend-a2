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
  <section class="justify-center">
    <h1>Társasjáték Klub</h1>
    <p>Kölcsönözhető és játszható társasjátékok nyilvántartása</p>
    <div>
      <h3>Új társasjáték felvétele</h3>
      <p>Add meg az új játék adatait a klub gyűjteményéhez.</p>
      <form @submit.prevent="addGames">
        <label for="title">Title:</label>
        <input v-model="newGame.title" required type="text" name="title" />
        <label for="category">Category:</label>
        <input
          v-model="newGame.category"
          required
          type="text"
          name="category"
        />
        <label for="image">Image:</label>
        <input v-model="newGame.image" required type="text" name="image" />
        <hr />
        <label for="isAvailable">Elérhető-e?</label>
        <input
          v-model="newGame.isAvailable"
          type="checkbox"
          name="isAvailable"
        />

        <button type="submit">+Játék hozzáadása</button>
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
