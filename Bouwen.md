Ik ben begonnen met het installeren van `svelte` en `prismic (slicemachine)`. Dit heb ik al samengevat in analyseren. 

Ik heb niet gewerkt met slices, ik heb gewerkt met fields. deze kon ik gewoon toevoegen in de `page.svelte`. 

Hieronder heb ik een voorbeeld van een code. 

```svelte

<div class="intro"> 
 <h1>{ data.title }</h1>
 <img src="{data.image.url}" width="50" alt="{data.image.alt}"> 

</div>

```svelte 

Dit is mijn intro. Hierin haal ik de data op die ik heb ingevoerd in `prismic`. Ik heb bijvoorbeeld in prismic de titel ook titel genoemd. hierdoor hoefde in alleen nog maar data.titel toe te voegen in mijn code en haalde hij op wat ik had ingevoerd in `prismic`