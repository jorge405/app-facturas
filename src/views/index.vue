<script>
import layout from '@/assets/layouts/layout.vue';
import card from '@/components/card.vue';
import inputs from '@/components/inputs.vue';
import Inputs from '@/components/inputs.vue';
import table from '@/components/table.vue';
export default{
    components:{
        layout,
        card,
        Inputs,
        Table:table
    },
    data(){
        return{
            headers:['Servicio','Periodo','Monto','Estado','Accion'],
            items:[{
      "id": "cli-001",
      "customerId": "C12345",
      "servicio": "Electricidad",
      "periodo": "2025-09",
      "monto": 125.50,
      "estado": "pendiente"
    },
    {
      "id": "cli-002",
      "customerId": "C12345",
      "servicio": "Agua",
      "periodo": "2025-09",
      "monto": 30.75,
      "estado": "pagado"
    },
    {
      "id": "cli-003",
      "customerId": "C98765",
      "servicio": "Gas",
      "periodo": "2025-08",
      "monto": 45.00,
      "estado": "pendiente"
    },
    {
      "id": "cli-004",
      "customerId": "C98765",
      "servicio": "Gas",
      "periodo": "2025-08",
      "monto": 45.00,
      "estado": "pendiente"
    },
    {
      "id": "cli-005",
      "customerId": "C98765",
      "servicio": "Gas",
      "periodo": "2025-08",
      "monto": 45.00,
      "estado": "pendiente"
    },
    {
      "id": "cli-006",
      "customerId": "C98765",
      "servicio": "Gas",
      "periodo": "2025-08",
      "monto": 45.00,
      "estado": "pendiente"
    },
    {
      "id": "cli-007",
      "customerId": "C98765",
      "servicio": "Gas",
      "periodo": "2025-08",
      "monto": 45.00,
      "estado": "pendiente"
    },
    {
      "id": "cli-008",
      "customerId": "C98765",
      "servicio": "Gas",
      "periodo": "2025-08",
      "monto": 45.00,
      "estado": "pendiente"
    }]
        }
    }
}

</script>

<template>
<layout>
    <div class=" grid grid-cols-2 mt-10 mx-20 place-content-between">
        <div class=" flex flex-row space-x-4 ">
            <div class=" flex flex-col space-y-2 ">
                <label for="" class=" text-sm font-Outfit  text-sky-900"> Nro cuenta</label>
                <inputs type="text" placeholder="Ej-RJ24522" class="w-sm "></inputs>
            </div> 
            <div class=" flex flex-col mt-7 ">
                <button class=" py-2 px-20  bg-purple-700 rounded-xl text-green-100" aria-label="Buscar">Buscar</button>            
            </div>
        </div>
        <!--<div class=" flex flex-col  items-end ">
            <img src="@/assets/yastaFacturasOf.png" alt="logo" class="w-20 h-20 rounded-full">
            <p class=" flex text-sm font-Outfit text-sky-900  mt-5 mb-5  items-center ">Paga tus Servicios Ahora!</p>
        </div>-->
    </div>

    <div class=" grid grid-rows-1 mx-20 mt-3">
        <div class=" flex flex-row  gap-5 mt-5 w-7xl rounded-xl bg-white shadow-md shadow-gray-400">
            <!--<table class=" w-full rounded-lg">
                <thead class="text-md text-sky-900  border-b-2 border-purple-400 bg-purple-700 shadow-md shadow-purple-400">
                    <tr>
                        <th class=" p-5 text-md text-left font-medium font-Outfit text-sky-50">Servicio</th>
                        <th class=" p-5 text-left font-medium font-Outfit text-sky-50">Periodo</th>
                        <th class=" p-5 text-left font-medium font-Outfit text-sky-50">Monto</th>
                        <th class=" p-5 text-left font-medium font-Outfit text-sky-50">Estado</th>
                        <th class="p-5 text-left font-medium font-Outfit text-sky-50">Accion</th>
                    </tr>
                </thead>
                <tbody>
                        <tr class=" border-b-2 border-gray-200">
                            <td class=" p-5 font-Outfit text-sky-900">Agua</td>
                            <td class=" p-5 font-Outfit text-sky-900">25/10/2024</td>
                            <td class=" p-5 font-Outfit text-sky-900">$30.00</td>
                            <td class="p-3">
                                <p class="text-sm inline-flex px-3 py-1 font-Outfit text-orange-100 bg-orange-400 rounded-xl">Pendiente</p>
                            </td>
                            <td class="p-3">
                                <button class=" inline-flex items-center gap-2 px-3 py-1 bg-sky-200 text-sky-900 rounded-xl hover:bg-sky-300 transition cursor-pointer" aria-label="Pagar Agua">
                                    <span class="text-sm font-Outfit">Pagar</span>
                                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><g fill="none" fill-rule="evenodd"><path d="m12.594 23.258l-.012.002l-.071.035l-.02.004l-.014-.004l-.071-.036q-.016-.004-.024.006l-.004.01l-.017.428l.005.02l.01.013l.104.074l.015.004l.012-.004l.104-.074l.012-.016l.004-.017l-.017-.427q-.004-.016-.016-.018m.264-.113l-.014.002l-.184.093l-.01.01l-.003.011l.018.43l.005.012l.008.008l.201.092q.019.005.029-.008l.004-.014l-.034-.614q-.005-.019-.02-.022m-.715.002a.02.02 0 0 0-.027.006l-.006.014l-.034.614q.001.018.017.024l.015-.002l.201-.093l.01-.008l.003-.011l.018-.43l-.003-.012l-.01-.01z"/><path fill="#0f5b81" d="M5 4a3 3 0 0 0-3 3v1h20V7a3 3 0 0 0-3-3zm17 6H2v7a3 3 0 0 0 3 3h14a3 3 0 0 0 3-3zM8 15a1 1 0 0 1 1-1h4.414l-.121-.121a1 1 0 0 1 1.414-1.415l1.828 1.829a1 1 0 0 1 0 1.414l-1.828 1.828a1 1 0 1 1-1.414-1.414l.121-.121H9a1 1 0 0 1-1-1"/></g></svg>           
                                </button>           
                            </td>
                        </tr>
                        <tr class="border-b-2 border-gray-200">
                            <td class=" p-5 font-Outfit text-sky-900">Agua</td>
                            <td class=" p-5 font-Outfit text-sky-900">25/10/2024</td>
                            <td class=" p-5 font-Outfit text-sky-900">$30.00</td>
                            <td class="p-3">
                                <p class="text-sm inline-flex px-3 py-1 font-Outfit text-orange-100 bg-orange-400 rounded-xl">Pendiente</p>
                            </td>
                            <td class="p-3">
                                <button class=" inline-flex items-center gap-2 px-3 py-1 bg-sky-200 text-sky-900 rounded-xl hover:bg-sky-300 transition cursor-pointer" aria-label="Pagar Agua">
                                    <span class="text-sm font-Outfit">Pagar</span>
                                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><g fill="none" fill-rule="evenodd"><path d="m12.594 23.258l-.012.002l-.071.035l-.02.004l-.014-.004l-.071-.036q-.016-.004-.024.006l-.004.01l-.017.428l.005.02l.01.013l.104.074l.015.004l.012-.004l.104-.074l.012-.016l.004-.017l-.017-.427q-.004-.016-.016-.018m.264-.113l-.014.002l-.184.093l-.01.01l-.003.011l.018.43l.005.012l.008.008l.201.092q.019.005.029-.008l.004-.014l-.034-.614q-.005-.019-.02-.022m-.715.002a.02.02 0 0 0-.027.006l-.006.014l-.034.614q.001.018.017.024l.015-.002l.201-.093l.01-.008l.003-.011l.018-.43l-.003-.012l-.01-.01z"/><path fill="#0f5b81" d="M5 4a3 3 0 0 0-3 3v1h20V7a3 3 0 0 0-3-3zm17 6H2v7a3 3 0 0 0 3 3h14a3 3 0 0 0 3-3zM8 15a1 1 0 0 1 1-1h4.414l-.121-.121a1 1 0 0 1 1.414-1.415l1.828 1.829a1 1 0 0 1 0 1.414l-1.828 1.828a1 1 0 1 1-1.414-1.414l.121-.121H9a1 1 0 0 1-1-1"/></g></svg>           
                                </button>           
                            </td>
                        </tr>
                        <tr class="border-b-2 border-gray-200">
                            <td class=" p-5 font-Outfit text-sky-900">Agua</td>
                            <td class=" p-5 font-Outfit text-sky-900">25/10/2024</td>
                            <td class=" p-5 font-Outfit text-sky-900">$30.00</td>
                            <td class="p-3">
                                <p class="text-sm inline-flex px-3 py-1 font-Outfit text-orange-100 bg-orange-400 rounded-xl">Pendiente</p>
                            </td>
                            <td class="p-3">
                                <button class=" inline-flex items-center gap-2 px-3 py-1 bg-sky-200 text-sky-900 rounded-xl hover:bg-sky-300 transition cursor-pointer" aria-label="Pagar Agua">
                                    <span class="text-sm font-Outfit">Pagar</span>
                                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><g fill="none" fill-rule="evenodd"><path d="m12.594 23.258l-.012.002l-.071.035l-.02.004l-.014-.004l-.071-.036q-.016-.004-.024.006l-.004.01l-.017.428l.005.02l.01.013l.104.074l.015.004l.012-.004l.104-.074l.012-.016l.004-.017l-.017-.427q-.004-.016-.016-.018m.264-.113l-.014.002l-.184.093l-.01.01l-.003.011l.018.43l.005.012l.008.008l.201.092q.019.005.029-.008l.004-.014l-.034-.614q-.005-.019-.02-.022m-.715.002a.02.02 0 0 0-.027.006l-.006.014l-.034.614q.001.018.017.024l.015-.002l.201-.093l.01-.008l.003-.011l.018-.43l-.003-.012l-.01-.01z"/><path fill="#0f5b81" d="M5 4a3 3 0 0 0-3 3v1h20V7a3 3 0 0 0-3-3zm17 6H2v7a3 3 0 0 0 3 3h14a3 3 0 0 0 3-3zM8 15a1 1 0 0 1 1-1h4.414l-.121-.121a1 1 0 0 1 1.414-1.415l1.828 1.829a1 1 0 0 1 0 1.414l-1.828 1.828a1 1 0 1 1-1.414-1.414l.121-.121H9a1 1 0 0 1-1-1"/></g></svg>           
                                </button>           
                            </td>
                        </tr>
                        <tr class=" border-b-2 border-gray-200">
                            <td class=" p-5 font-Outfit text-sky-900">Agua</td>
                            <td class=" p-5 font-Outfit text-sky-900">25/10/2024</td>
                            <td class=" p-5 font-Outfit text-sky-900">$30.00</td>
                            <td class="p-3">
                                <p class="text-sm inline-flex px-3 py-1 font-Outfit text-orange-100 bg-orange-400 rounded-xl">Pendiente</p>
                            </td>
                            <td class="p-3">
                                <button class=" inline-flex items-center gap-2 px-3 py-1 bg-sky-200 text-sky-900 rounded-xl hover:bg-sky-300 transition cursor-pointer" aria-label="Pagar Agua">
                                    <span class="text-sm font-Outfit">Pagar</span>
                                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><g fill="none" fill-rule="evenodd"><path d="m12.594 23.258l-.012.002l-.071.035l-.02.004l-.014-.004l-.071-.036q-.016-.004-.024.006l-.004.01l-.017.428l.005.02l.01.013l.104.074l.015.004l.012-.004l.104-.074l.012-.016l.004-.017l-.017-.427q-.004-.016-.016-.018m.264-.113l-.014.002l-.184.093l-.01.01l-.003.011l.018.43l.005.012l.008.008l.201.092q.019.005.029-.008l.004-.014l-.034-.614q-.005-.019-.02-.022m-.715.002a.02.02 0 0 0-.027.006l-.006.014l-.034.614q.001.018.017.024l.015-.002l.201-.093l.01-.008l.003-.011l.018-.43l-.003-.012l-.01-.01z"/><path fill="#0f5b81" d="M5 4a3 3 0 0 0-3 3v1h20V7a3 3 0 0 0-3-3zm17 6H2v7a3 3 0 0 0 3 3h14a3 3 0 0 0 3-3zM8 15a1 1 0 0 1 1-1h4.414l-.121-.121a1 1 0 0 1 1.414-1.415l1.828 1.829a1 1 0 0 1 0 1.414l-1.828 1.828a1 1 0 1 1-1.414-1.414l.121-.121H9a1 1 0 0 1-1-1"/></g></svg>           
                                </button>           
                            </td>
                        </tr>
                    </tbody>
            </table>-->
            <Table :headers="headers" :items="items" :width="'w-7xl'" />    
        </div>
    </div>
    

    <!--<div class=" flex flex-col mt-10 mx-auto z-50 items-center">
        <img src="@/assets/yastaFacturasOf.png" alt="logo" class="w-40 h-40 rounded-full mx-auto">

        

        <label for="" class=" text-sm font-Outfit m-2 text-sky-900"> Nro cuenta</label>
        <inputs type="text" placeholder="Ej-RJ24522" class="w-sm "></inputs>

        
        
        <div class=" flex flex-row mt-10 justify-center items-center gap-5 mx-auto">
            
            <card class=" shadow-xl shadow-dark z-50 w-1/3 cursor-pointer">
                <router-link :to="{name:'Agua'}">
                <div class=" flex flex-col gap-2  p-2">
                    <span class=" rounded-full bg-sky-200 p-2 w-10 mx-auto "><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><g fill="#0f5b81"><path fill-rule="evenodd" d="M2 2v20h2v-9h2a1 1 0 0 0 1 1h6a1 1 0 0 0 1-1h1a1 1 0 0 1 1 1v2h6v-3a6 6 0 0 0-6-6h-2a1 1 0 0 0-1-1h-2V4h2a1 1 0 1 0 0-2H7a1 1 0 0 0 0 2h2v2H7a1 1 0 0 0-1 1H4V2zm10 6H8v4h4z" clip-rule="evenodd"/><path d="m19 16.537l.73.78l.001.001l.002.002l.005.005l.013.014a4 4 0 0 1 .178.208c.11.133.257.324.406.55c.268.407.665 1.11.665 1.873c0 1.093-.867 2.03-2 2.03s-2-.937-2-2.03c0-.763.397-1.466.665-1.873a7 7 0 0 1 .584-.758l.014-.014l.004-.005l.002-.002z"/></g></svg></span>
                    <h3 class=" text-sm font-Outfit mx-auto items-center justify-center p-2">Agua</h3>
                    
                </div>
                </router-link>
            </card>
            <card class=" shadow-xl shadow-dark z-50 w-1/3 cursor-pointer">
                <div class=" flex flex-col gap-2  p-2">
                    <span class=" rounded-full bg-sky-200 p-2 w-10 mx-auto "><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><path fill="#0f5b81" fill-rule="evenodd" d="M7.05 4.05A7 7 0 0 1 19 9c0 2.407-1.197 3.874-2.186 5.084l-.04.048C15.77 15.362 15 16.34 15 18a1 1 0 0 1-1 1h-4a1 1 0 0 1-1-1c0-1.612-.77-2.613-1.78-3.875l-.045-.056C6.193 12.842 5 11.352 5 9a7 7 0 0 1 2.05-4.95M9 21a1 1 0 0 1 1-1h4a1 1 0 1 1 0 2h-4a1 1 0 0 1-1-1m1.586-13.414A2 2 0 0 1 12 7a1 1 0 1 0 0-2a4 4 0 0 0-4 4a1 1 0 0 0 2 0a2 2 0 0 1 .586-1.414" clip-rule="evenodd"/></svg></span>
                    <h3 class=" text-sm font-Outfit mx-auto items-center justify-center p-2">Luz</h3>
                </div>
            </card>
            <card class=" shadow-xl shadow-dark z-50 w-1/3 cursor-pointer">
                <div class=" flex flex-col gap-2  p-2">
                    <span class=" rounded-full bg-sky-200 p-2 w-10 mx-auto "><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><path fill="#0f5b81" d="M8 22q-1.65 0-2.825-1.175T4 18V8q0-1.65 1.175-2.825T8 4h1V3q0-.425.288-.712T10 2t.713.288T11 3v1h2V3q0-.425.288-.712T14 2t.713.288T15 3v1h1q1.65 0 2.825 1.175T20 8v10q0 1.65-1.175 2.825T16 22zm0-2h8q.825 0 1.413-.587T18 18V8q0-.825-.587-1.412T16 6H8q-.825 0-1.412.588T6 8v10q0 .825.588 1.413T8 20m1-10h6q.425 0 .713-.288T16 9t-.288-.712T15 8H9q-.425 0-.712.288T8 9t.288.713T9 10m3 8q1.05 0 1.775-.712t.725-1.738q0-.425-.1-.725t-.375-.7l-1.45-1.7q-.225-.275-.575-.275t-.575.275l-1.45 1.725q-.275.4-.375.688t-.1.712q0 1.025.725 1.738T12 18M6 6v14z"/></svg></span>
                    <h3 class=" text-sm font-Outfit mx-auto items-center justify-center p-2">Gas</h3>
                </div>
            </card>
            
        </div>
    </div>-->
</layout>


</template>
