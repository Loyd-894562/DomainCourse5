<script setup>
import { Link } from '@inertiajs/vue3'
import DropdownLink from './DropdownLink.vue';
</script>

<template>
    <aside class="w-64 min-h-screen bg-blue-900 text-white p-4">
        <h2 class="text-xl font-bold mb-6">My Application</h2>

        <div>
            <Link class="block px-4 py-2 rounded hover:bg-blue-500" 
            href="/dashboard" >
                Dashboard
         </Link>

         <Link class="block px-4 py-2 rounded hover:bg-blue-500" 
            href="/catalog" >
                Catalog
         </Link>

         <Link class="block px-4 py-2 rounded hover:bg-blue-500" 
            href="/students" >
                Students
         </Link>

           <Link class="block px-4 py-2 rounded hover:bg-blue-500" 
            href="/profile" >
                Profile
         </Link>

         <DropdownLink
         :href="route('logout')"
         method="post">
            Logout
         </DropdownLink>
    </div>
        
    </aside>

</template>