<script lang="ts">
    import Nested from "../components/Nested.svelte";

    // let numbers = [1, 2, 3, 4];
    let numbers = $state([1, 2, 3, 4]);
    let total = $derived(numbers.reduce((t, n) => t + n, 0));
    let name = "Svelte";
    let src = "/tutorial/image.git";
    let string = `this string contains some <strong>HTML!!!</strong>`;
    let count = $state(0);
    // let count = 0;
    //
    function addNumber() {
        // numbers[numbers.length] = numbers.length + 1;
        numbers.push(numbers.length + 1);
        // console.log($state.snapshot(numbers));
    }

    $inspect(numbers).with(console.trace);

    function increment() {
        count += 1;
    }
</script>

<p>{numbers.join(" + ")} = {total}</p>

<button onclick={addNumber}> Add a number </button>

<button onclick={increment}>
    Clicked {count}
    {count === 1 ? "time" : "times"}
</button>

<h1>Hello {name}!!</h1>
<img {src} alt="Hello" />

<p>This is a paragraph.</p>

<Nested />

<p>{string}</p>
<p>{@html string}</p>

<style>
    p {
        color: goldenrod;
        font-family: "Comic Sans MS", cursive;
        font-size: 2em;
    }
</style>
