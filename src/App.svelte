<script>
    import Header from "./lib/Header/Header.svelte";
    import TextPrincipal from "./lib/Main/TextPrincipal.svelte";
    import ContCard from "./lib/Main/ContCard.svelte";
</script>

<Header></Header>

<main>
    <TextPrincipal></TextPrincipal>
    <ContCard></ContCard>
</main>

<style>
    main{
        padding: 60px 60px;
        height: 100%;
        min-height: 92vh;
        width: 100%;
    }
</style>
