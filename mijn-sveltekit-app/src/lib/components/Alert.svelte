<script>
    export let children;
</script>

<div class="alert">
    <slot>{children}</slot>
</div>

<style>
    .alert {
        padding: 12px;
        border: 1px solid #ccc;
        border-radius: 4px;
        background-color: #f8f9fa;
    }
</style>
