<script lang="ts">
  import { onMount } from 'svelte';
  import Munch from '$lib/img/munch.png';

  let caricamentoFinito = $state(false);

  let nomeInput = $state('');

  let utente = $state({
    nome: '',
    livello: 1
  });

  let punteggio = $derived(utente.livello);

  onMount(() => {
    const datiSalvati = localStorage.getItem('mini-sessione');
    if (datiSalvati) {
      utente = JSON.parse(datiSalvati);
    }
    caricamentoFinito = true;
  });

  $effect(() => {
    if (caricamentoFinito && utente.nome !== '') {
      localStorage.setItem('mini-sessione', JSON.stringify(utente));
    }
  });

  function iniziaAvventura() {
    if (nomeInput.trim() !== '') {
      utente.nome = nomeInput; 
    }
  }

  function logout() {
    utente.nome = '';
    utente.livello = 1;
    localStorage.removeItem('mini-sessione');
  }

  function reset() {
    utente.livello = 1;
  }
</script>

<svelte:head>
  <title>{utente.nome ? `Avventura di ${utente.nome}` : 'Login'}</title>
</svelte:head>

<div class="page-container">
    <div class="page-content">
        {#if !caricamentoFinito}
        <div class="caricamento">Caricamento in corso...</div>

        {:else}

            {#if utente.nome === ''}
            
        <img src="{Munch}" alt="munch">
            <div class="title">Muccikini Battle Helper</div>
            
            <div class="name-form">
                <input 
                type="text"
                class="name" 
                bind:value={nomeInput} 
                placeholder="Inserisci il tuo Nome" 
                onkeydown={(e) => e.key === 'Enter' && iniziaAvventura()} 
            />
            <button onclick={iniziaAvventura}>Inizia</button>
        </div>

        {:else}
            <h2>Bonus +{punteggio}</h2>

            <h1>{utente.nome}</h1>
            
            <div class="controlli">
                <button onclick={() => { if (utente.livello != 1) {utente.livello--}}}>-</button>
                <p>Livello {utente.livello}</p>
                <button onclick={() => { if (utente.livello != 10) {utente.livello++}}}>+</button>
            </div>

            <br>
            <button class="reset" onclick={reset}>Azzera</button>
            <button class="logout" onclick={logout}>Esci e cancella dati</button>
            
            {/if}
        {/if}
    </div>
</div>

<style>
    .page-container {
        width: 100%;
        height: 100%;

        box-sizing: border-box;

        color: #491813;

        background-color: #491813;
        padding: 1.5vw;
    }

    .page-content {
        background-color: #fbce97;
        width: 100%;
        height: 100%;

        
        box-sizing: border-box;

        display: flex;
        flex-direction: column;
        align-items: center;
        text-align: center;
        justify-content: center;
        gap: 5vh;
        font-family: 'Quasimodo';
    }

    img {
        max-height: 50%;
    }

    .title {
        font-size: clamp(1.5rem, 5vw, 3rem);
    }

    .name-form {
        border-bottom: #491813 solid 3px;
        display: flex;
        flex-direction: row;
        max-width: 90%;
    }

    .name-form button {
        background-color: transparent;
        border: none;
        font-family: 'Quasimodo';
    }

    .name {
        font-size: clamp(1rem, 5vw, 2rem);
        border: none;
        background-color: #fbce97;
        width: 100%;
        color: #491813;
        
        font-family: 'Quasimodo';
    }

    .controlli {
        display: flex;
        flex-direction: row;
        gap: 3rem;
        font-size: 50px;
    }

    .controlli button {
        border-radius: 20px;
        border: none;
        width: 50px;
        aspect-ratio: 1;
        background-color: transparent;
        
        font-size: 50px;
    }
    .controlli button:hover {
        cursor: pointer;
    }

    .reset {
        border: none;   
        border-radius: 20px;
        background-color: rgb(0, 0, 0, .2);
        padding: 15px 30px 15px 30px;
    }

    .logout {
        border: none;   
        border-radius: 20px;
        background-color: rgb(0, 0, 0, .2);
        padding: 15px 30px 15px 30px;
    }

    button {
        color: #491813;
        font-family: 'Quasimodo';
        font-size: clamp(20px, 3vw, 30px);   
    }
</style>