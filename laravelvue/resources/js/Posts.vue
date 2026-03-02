<template>
    <div class="max-w-4xl mx-auto mt-10  p-4">
        <h1 class="text-3xl font-bold  mb-6">Posts</h1>

        <form class="mb-6 bg-white p-4  shadow-md rounded-md" @submit.prevent="savePost">
            <div class="mb-4">
                <input type="text" v-model="form.title" placeholder="Title" class="w-full border border-gray-300 rounded-md p-2 focus:outline-none focus:ring-2 focus:ring-blue-500" />
            </div>
            <div class="mb-4">
                <textarea type="text" v-model="form.content" placeholder="Content" class="w-full border border-gray-300 rounded-md p-2 focus:outline-none focus:ring-2 focus:ring-blue-500"></textarea>
            </div>
            <button type="submit" class="bg-blue-500 text-white px-4 py-2 rounded-md hover:bg-blue-600 transition-colors duration-300">{{ editMode ? 'Update Post' : 'Create Post' }}</button>
        </form>

        <ul>
            <li><h2 class="text-2xl font-bold">Post Lists</h2></li>
            <li v-for="post in posts.data" :key="post.id" class="mb-4 border-s-olive-500 p-8 bg-white shadow-md rounded-md">
                <h2 class="text-xl font-semibold">{{ post.title }}</h2>
                <p>{{ post.content }}</p>
               <div class="mt-4">
                    <button class="bg-yellow-500 text-white px-4 py-2 rounded-md hover:bg-yellow-600 transition-colors duration-300" @click="editPost(post)">Edit</button>
                    <button class="bg-red-500 text-white px-4 py-2 mx-4 rounded-md hover:bg-red-600 transition-colors duration-300" @click="deletePost(post.id)">Delete</button>
               </div>
            </li>
        </ul>
        <!-- Pagination -->
        <div v-if="posts.links" class="flex justify-center p-2 m-4">
            <button v-for="(link, index) in posts.links" 
                :key="index"
                @click="fetchPosts(link.url)"
                :disabled="!link.url"
                class="px-3 py-1 border border-gray-300 rounded-md hover:bg-gray-100"
                :class="{
                    'bg-indigo-50 text-white hover:bg-indigo-50' : !link.active,
                    'bg-indigo-500 text-white hover:bg-indigo-600' : !link.active && link.url,
                    'bg-gray-300 text-gray-600 cursor-not-allowed' : !link.url,
                }"
                v-html="link.label"
                >
            </button>
        </div>
    </div>
</template>

<script>
import axios from 'axios';


    export default{
        data() {
            return {
                posts: [],
                form: {
                    title: '',
                    content: '',
                },
                editMode: false,
                editId: null,
            }
        },
        methods: {
            async fetchPosts(url = '/api/posts')
            {   
                try 
                {
                    const {data} = await axios.get(url);
                    this.posts = data;
                }
                catch(error) {
                    console.error('Error fetching posts:', error);
                }
            },
            async savePost () {
                if(this.editMode) {
                    await axios.put(`/api/posts/${this.editId}`, this.form);
                    this.editMode = false;
                    this.editId = null; 
                }else{
                    await axios.post('/api/posts', this.form);
                }
                this.fetchPosts();
                this.form.title = '';
                this.form.content = '';
            },
            async editPost(post) {
                    this.editMode = true;
                    this.form.title = post.title;
                    this.form.content = post.content;
                    this.editId = post.id;
            },
            async deletePost(id){
                await axios.delete(`/api/posts/${id}`);
                this.fetchPosts();
            }
        },
        mounted() {
            this.fetchPosts();
        }
    }

</script>