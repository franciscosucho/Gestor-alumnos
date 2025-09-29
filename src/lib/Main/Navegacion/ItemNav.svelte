<script>
    export let text;
    export let icon;
</script>

<div class="itemnav">
    <h4>{text}</h4>
    <i class={icon}></i>
</div>

<style>
    .itemnav {
        width: 90%;
        height: auto;
        padding: 10px;
        display: flex;
        justify-content: flex-start;
        align-items: center;
        gap: 10px;
        border-radius: 20px;
    }
    .itemnav h4,i{
        font-size: 1.4em;
        color: rgb(10, 10, 10);
        font-weight: bolder;
    }
</style>
