<script>
    import ItemNav from "./ItemNav.svelte";
    let Datacard = [
        {
            text: "Total Alumnos",
            icon: "fa-regular fa-bell",
            number: 1247,
            porcentaje: -15,
        },
        {
            text: "Total Alumnos",
            icon: "fa-regular fa-users",
            number: 1247,
            porcentaje: 15,
        },
        {
            text: "Total Alumnos",
            icon: "fa-regular fa-users",
            number: 1247,
            porcentaje: 15,
        },
        {
            text: "Total Alumnos",
            icon: "fa-regular fa-users",
            number: 1247,
            porcentaje: 15,
        },
        {
            text: "Total Alumnos",
            icon: "fa-regular fa-users",
            number: 1247,
            porcentaje: 15,
        },
        {
            text: "Total Alumnos",
            icon: "fa-regular fa-users",
            number: 1247,
            porcentaje: 15,
        },
    ];
</script>

<div class="contNav">
    <h2>Navegación</h2>
    {#each Datacard as card}
        <ItemNav {...card} />
    {/each}
</div>

<style>
    .contNav{
        border-radius: 16px;
    }
</style>
