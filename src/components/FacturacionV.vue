<template>
    <div class="facturacion">
        <h1>Facturación</h1>
        <label for="subtotal">Subtotal: </label>
        <input type="number" id="subtotal" v-model="subtotal"/>
        <p>IVA ({{iva}}%): {{totalIva.toFixed(2)}}</p>
        <p>Total: {{total.toFixed(2)}}</p>
    </div>
</template>

<script lang="ts" setup>
import { computed, Ref, ref } from 'vue';

    const iva = 19
    let subtotal:Ref<number> = ref(0)
    const totalIva = computed(() => subtotal.value * (iva / 100))
    const total = computed(() => subtotal.value + totalIva.value)

</script>

<style scoped>
.facturacion {
    max-width: 400px;
    margin: 0 auto;
    padding: 20px;
    border: 1px solid #ccc;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    font-family: Arial, sans-serif;
}
.facturacion h1 {
    text-align: center;
    margin-bottom: 20px;
}
.facturacion label {
    display: block;
    margin-bottom: 8px;
    font-weight: bold;
}
.facturacion input {
    width: 100%;
    padding: 8px;
    margin-bottom: 20px;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 16px;
}
.facturacion p {
    font-size: 18px;
    margin: 8px 0;
}
.facturacion p:first-of-type {
    font-weight: bold;
}
.facturacion p:last-of-type {
    font-size: 20px;
    font-weight: bold;
    color: #2c3e50;
}


</style>