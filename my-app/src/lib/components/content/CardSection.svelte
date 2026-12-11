<script>
    import {getCategories} from '$lib/getCategories';

    await getCategories() {

    }
</script>

<div class="grid grid-cols-3 grid-rows-2">
    <div id="card-1" class="row-start-1 col-start-1">
        <p>card 1</p>
    </div>
    <div id="card-2" class="row-start-1 col-start-2">
        <p>card 2</p>
    </div>
    <div id="card-3" class="row-start-1 col-start-3">
        <p>card 3</p>
    </div>
    <div id="card-4" class="row-start-2 col-start-1">
        <p>card 4</p>
    </div>
    <div id="card-5" class="row-start-2 col-start-2">
        <p>card 5</p>
    </div>
    <div id="card-6" class="row-start-2 col-start-3">
        <p>card 6</p>
    </div>
</div>