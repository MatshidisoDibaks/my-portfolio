<template>
    <div class="content">
        <nav>
            <a href="/">Homepage</a>
            <a href="/projects"> Projects</a>
            <a href="/contact">Contact-Me</a>
        </nav>
        <div>
            <h1> My Portfolio </h1>
        </div>

        <div class="photo">
            <img src="/images/me.jpeg" width="20%" height="40%">
        </div>

        <h2> Matshidiso Dibakoane</h2>

        <div class="bio">
            <ul>
                <li>University of Pretoria</li>
                <li>Second year Bachelor of Information Science specialising in Multimedia</li>
                <li>Art Enthusiast</li>
                <li>Recognised for leadership, creativity and academic excellence</li>
                <li>Former Community Service Committee member and Currently RAG committee member</li>
                <li>Enjoys volunteering and strong believer of giving back to the community</li>
            </ul>
        </div>
        <ArtInspo />
    </div>
</template>

<style scoped>
.content{
    text-align: center;
}

ul{
    text-align: center;
    list-style-position: inside;
    padding: 0;
}

li{
    margin: 10px 0;
}
</style>