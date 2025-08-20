<script setup lang="ts">
import AppLayout from '@/layouts/AppLayout.vue';
import { type BreadcrumbItem } from '@/types';
import { Head, Link, useForm } from '@inertiajs/vue3';



const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Users Edit',
        href: '/users',
    },
];

const props = defineProps({
    user: {
        type: Object,
        required: true
    },
    roles: Array,
    userRoles: Array
});


const form = useForm({
    "name": props.user.name,
    "email": props.user.email,
    "password": '',
    "roles": props.userRoles || []
});

</script>

<template>
    <Head title="Users Edit" />

    <AppLayout :breadcrumbs="breadcrumbs">

        <div class="overflow-x-auto p-3 ">

            <Link 
                :href="route('users.index')"
                class="cursor-pointer px-3 py-2 text-xs font-medium text-white bg-blue-700 rounded-lg hover:bg-blue-800 focus:ring-4 focus:outline-none focus:ring-blue-300 dark:bg-blue-600 dark:hover:bg-blue-700 dark:focus:ring-blue-800">
            Back
            </Link>

            <form @submit.prevent="form.put(route('users.update', user.id))" class="space-y-6 mt-4 max-w-md mx-auto">
            
                <div class="grid gap-2">
                    <label for="name" class="text-sm leading-none font-medium select-none peer-disabled:cursor-not-allowed peer-disabled:opacity-50">
                        Name:
                    </label>
                    <input
                        id="name"
                        name="name"
                        v-model="form.name"
                        class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 text-base shadow-sm transition focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
                        placeholder="Enter Name"
                    />
                    <p v-if="form.errors.name" class="text-red-500 text-sm mt-1">{{ form.errors.name }}</p>
                </div>

                <div class="grid gap-2">
                    <label for="email" class="text-sm leading-none font-medium select-none peer-disabled:cursor-not-allowed peer-disabled:opacity-50">
                        Email:
                    </label>
                    <input
                        id="email"
                        name="email"
                        type="email"
                        v-model="form.email"
                        class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 text-base shadow-sm transition focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
                        placeholder="Enter Email"
                    />
                    <p v-if="form.errors.email" class="text-red-500 text-sm mt-1">{{ form.errors.email }}</p>
                </div>

                <div class="grid gap-2">
                    <label for="password" class="text-sm leading-none font-medium select-none peer-disabled:cursor-not-allowed peer-disabled:opacity-50">
                        Password:
                    </label>
                    <input
                        id="password"
                        name="password"
                        type="password"
                        v-model="form.password"
                        class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 text-base shadow-sm transition focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
                        placeholder="Enter Password"
                    />
                    <p v-if="form.errors.password" class="text-red-500 text-sm mt-1">{{ form.errors.password }}</p>
                </div>

                 <div class="grid gap-2">
                    <label for="email" class="text-sm leading-none font-medium select-none peer-disabled:cursor-not-allowed peer-disabled:opacity-50">
                        Roles:
                    </label>
                    <!--checkbox-->
                    <label 
                        v-for="role in roles" 
                        :key="role.id"
                        class="flex items-center space-x-2">
                        <input
                            :value="role"
                            v-model="form.roles"
                            type="checkbox"
                            class="form-checkbox h-5 w-5 text-blue-600 rounded focus:ring-2 focus:ring-blue-500"
                        />
                        <span class="text-gray-900 dark:text-gray-100 capitalize">{{role}}</span>
                    </label>
                    <p v-if="form.errors.roles" class="text-red-500 text-sm mt-1">{{ form.errors.roles }}</p>

                </div>
            
                <button
                    type="submit"
                    class="bg-green-600 hover:bg-green-700 text-white font-medium py-2 px-4 rounded-md transition"
                >
                    Submit
                </button>
            
            </form>

        </div>

    </AppLayout>
</template>
