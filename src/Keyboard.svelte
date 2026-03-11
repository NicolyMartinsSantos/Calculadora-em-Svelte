<script>

export let somar;
export let subtrair;
export let multiplicar;
export let dividir;

</script>

<div class="botoes">

<button on:click={somar}>+</button>
<button on:click={subtrair}>-</button>
<button on:click={multiplicar}>*</button>
<button on:click={dividir}>/</button>

</div>

<style>

.botoes{
display:flex;
justify-content:center;
gap:5px;
margin-top:10px;
}

button{
padding:8px 12px;
font-size:16px;
}

</style>