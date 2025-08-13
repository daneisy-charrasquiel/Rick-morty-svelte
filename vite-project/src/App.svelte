<script>
  import Cards from './lib/Cards.svelte';
  let valor= "";
  const listenInput = (event) => valor = event.target.value;
  let caracteres=[];
  let pagina=1;

  async function loadCharacters() {
    const response = await fetch('https://rickandmortyapi.com/api/character?page=' +pagina);
    const data = await response.json();
    console.log(data)
    caracteres=data.results;
  }
  loadCharacters()

  // filtrar en tiempo real
  $: if (valor.trim() !=="") {
    searchCharacters(valor);
  } else {
    loadCharacters();
  }
  // Cargar la siguiente página
  function siguiente(){
    pagina++;
    loadCharacters();
  }
  // Cargar la página anterior
  function anterior(){
    pagina--;
    loadCharacters();
  }
 async function searchCharacters(nombre) {
    try {
      const res = await fetch(`https://rickandmortyapi.com/api/character/?name=${nombre}`);
      if (!res.ok) {
        caracteres = []; // Si no hay resultados
        return;
      }
      const data = await res.json();
      caracteres = data.results;
    } catch (error) {
      caracteres = [];
    }
  }
</script>


<h1 class="title">Rick and Morty Svelte</h1>
<h3 class="title">Página: {pagina}</h3>

<main>
  <input type="text"placeholder="Buscar personaje..." bind:value={valor} on:input={listenInput} />
</main>


<div class="contenedor">
  <div class="botones">
    <button class="boton" on:click={anterior} disabled ={pagina===1}>Anterior</button>
    <button class="boton" on:click={siguiente}>Siguiente</button>
  </div>
  <div class="grid">
    {#each caracteres as caracter}
      <Cards {caracter} />
    {/each}
  </div>
</div>