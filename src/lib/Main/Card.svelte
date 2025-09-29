<script>
    export let text;
    export let icon;
    export let number;
    export let porcentaje;
</script>

<div class="card">
    <div class="cont_text">
        <p>{text}</p>
        <i class={icon}></i>
    </div>
    <div class="cont_datos">
        <h3 class="number">{number}</h3>
        <span>
            <span class="porcentaje">{porcentaje}%</span> desde el mes pasado</span
        >
    </div>
</div>

<style>
    .porcentaje {
        color: blue;
    }
    .number {
        font-weight: bolder;
        font-size: 1.8em;
    }
    .card {
        box-shadow: -2px 0px 18px -1px rgba(0, 0, 0, 0.22);
        -webkit-box-shadow: -2px 0px 18px -1px rgba(0, 0, 0, 0.22);
        -moz-box-shadow: -2px 0px 18px -1px rgba(0, 0, 0, 0.2);
        padding: 20px;
        display: flex;
        border-radius: 12px;
        justify-content: space-around;
        align-items: flex-start;
        flex-direction: column;
        gap: 40px;
        width: 22%;
        min-height: 15vh;
        height: auto;
    }
    .card .cont_text {
        width: 100%;
        height: 20%;
        display: flex;
        justify-content: space-between;
        align-items: center;
    }
    .card .cont_text 
    i {
        height: 20px;
        width: 20px;

        font-size: 1em;
        color: rgb(78, 78, 78);
    }
    .card .cont_text p {
        font-family: Arial, Helvetica, sans-serif;
    }
    .card .cont_datos {
        width: 80%;
        height: auto;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: flex-start;
    }
</style>
