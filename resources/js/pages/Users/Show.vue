<script setup lang="ts">
import AppLayout from '@/layouts/AppLayout.vue';
import { type BreadcrumbItem } from '@/types';
import { Head, Link, useForm } from '@inertiajs/vue3';



const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Users Show',
        href: '/users',
    },
];

const props = defineProps({
    user: {
        type: Object,
        required: true
    }
});

</script>

<template>
    <Head title="Users Show" />

    <AppLayout :breadcrumbs="breadcrumbs">

        <div class="overflow-x-auto p-3 ">

            <Link 
                :href="route('users.index')"
                class="cursor-pointer px-3 py-2 text-xs font-medium text-white bg-blue-700 rounded-lg hover:bg-blue-800 focus:ring-4 focus:outline-none focus:ring-blue-300 dark:bg-blue-600 dark:hover:bg-blue-700 dark:focus:ring-blue-800">
            Back
            </Link>

            <div class="mt-3">
                <p><strong>Name: </strong>{{ user.name }}</p>
                <p><strong>Email: </strong>{{ user.email }}</p>
            </div>

        </div>

    </AppLayout>
</template>
