<template>
  <div class="api-example">
    <h1>Random Joke Generator</h1>
    <button @click="getJoke">Get a Joke</button>
    <p v-if="joke">{{ joke }}</p>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "ApiExample",
  data() {
    return {
      joke: "",
    };
  },
  methods: {
    async getJoke() {
      try {
        const response = await axios.get("https://official-joke-api.appspot.com/random_joke");
        this.joke = `${response.data.setup} - ${response.data.punchline}`;
      } catch (error) {
        console.error("Error fetching joke:", error);
      }
    },
  },
};
</script>

<style scoped>
.api-example {
  text-align: center;
  margin-top: 50px;
}
button {
  background-color: #42b983;
  color: white;
  padding: 10px 15px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}
</style>
