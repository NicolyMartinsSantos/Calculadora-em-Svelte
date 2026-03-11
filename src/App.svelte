<script>

import Display from "./Display.svelte";
import Keyboard from "./Keyboard.svelte";

let num1 = 0;
let num2 = 0;
let resultado = "";

function somar(){
  resultado = Number(num1) + Number(num2);
}

function subtrair(){
  resultado = Number(num1) - Number(num2);
}

function multiplicar(){
  resultado = Number(num1) * Number(num2);
}

function dividir(){
  resultado = Number(num1) / Number(num2);
}

</script>

<div class="calculadora">

<h2>Calculadora</h2>

<input type="number" bind:value={num1} placeholder="Número 1">

<input type="number" bind:value={num2} placeholder="Número 2">

<Display {resultado} />

<Keyboard
  {somar}
  {subtrair}
  {multiplicar}
  {dividir}
/>

</div>

<style>

.calculadora{
width:200px;
margin:auto;
background:#1e1e1e;
padding:15px;
border-radius:10px;
color:white;
text-align:center;
}

input{
width:90%;
margin:5px;
padding:5px;
}

</style>