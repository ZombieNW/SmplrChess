<script>
    export let variant = "primary";
    export let disabled = false;
</script>

<button class="w-full m-2 py-4 px-6 outline-2 rounded-2xl outline-purple-600 hover:bg-purple-700 {variant}" {disabled}>
    <slot />
</button>