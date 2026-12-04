<script setup>
import { getGames } from '../api/games';
</script>
<script>
    export default{
        name:"GamesManagment",
        data(){
            return{
                games:[],
                newGame:{
                    title:"",
                    category:"",
                    image:"",
                    isAvailable:false,
                }
            }
        },
        methods:{
            async loadGames(){
             this.games=await getGames()
            }
        },
        mounted(){
            this.loadGames()
        }
    }
</script>
<template>
<table>
    <thead>
        <tr>
            <th>Id</th>
            <th>Title</th>
            <th>category</th>
            <th>Image</th>
            <th>IsAvailable</th>
        </tr>
    </thead>
    <tbody>
        <tr v-for="game in games" :key="game.id">
            <td>{{ game.id }}</td>
            <td>{{ game.title }}</td>
            <td>{{ game.category }}</td>
            <td><img :src="game.image" alt=""></td>
            <td>{{ game.isAvailable ? "Elérhető" : "Nem elérhető" }}</td>
        </tr>
    </tbody>
</table>

</template>