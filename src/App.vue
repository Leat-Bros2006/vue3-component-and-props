<script setup>
import CourseCard from './CourseCard.vue';
import Footer from './Footer.vue';
import Header from './Header.vue';


const courses = [
    {
        image: "/p1.png",
        title: "Vue.js",
        description: "Learn Vue Components & Props",
        price: 30
    },
    {
        image: "/p2.png",
        title: "React.js",
        description: "Master React Hooks & Components",
        price: 50
    },
    {
        image: "/p3.png",
        title: "Laravel",
        description: "Build Full Stack Web Applications",
        price: 80
    },
    {
        image: "/p4.png",
        title: "Python",
        description: "Python Programming from Scratch",
        price: 45
    },
    {
        image: "/p5.png",
        title: "JavaScript",
        description: "Modern JavaScript ES6+ Course",
        price: 35
    },
    {
        image: "/p6.png",
        title: "PHP",
        description: "PHP & MySQL for Beginners",
        price: 40
    }
]

</script>
<template>
    <Header />
    <main class="bg-gray-100 py-30 px-20">
        <h2 class="text-3xl font-bold text-center mb-8">
            Programming Courses
        </h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5">
            <CourseCard v-for="course in courses" :key="course.title" :image="course.image" :title="course.title"
                :description="course.description" :price="course.price" />
        </div>
    </main>
    <Footer />
</template>