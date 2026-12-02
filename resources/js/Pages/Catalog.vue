 <script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue'

import { Head, usePage} from '@inertiajs/vue3'

const page = usePage();

const hour = new Date().getHours();

let greeting = '';

if (hour < 12) {
    greeting = 'Good morning'
} else if (hour < 18) {
    greeting = 'Good afternoon'
} else {
    greeting = 'Good evening'
}

</script>

<template>
     <Head title="Catalog" />
 <AuthenticatedLayout>
        <template #header>
            <h2
                class="text-xl font-semibold leading-tight text-gray-800"
            >
                Something
            </h2>
        </template>

        <div class="py-12">
            <div class="mx-auto max-w-7xl sm:px-6 lg:px-8">
                <div
                    class="overflow-hidden bg-white shadow-sm sm:rounded-lg"
                >
                    <div class="p-6 text-gray-900">
                       <h1>{{greeting}}, {{ page.props.auth.user.name }}!</h1>
                       <p>Email: {{ page.props.auth.user.email }}</p>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
