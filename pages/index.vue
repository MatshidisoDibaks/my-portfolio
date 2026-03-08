<!--Matshidiso Dibakoane u25227506-->

<template>
    <div class="content">
        <div>
            <h1> My Portfolio </h1>
        </div>

        <div class="profile">
            <div class="photo">
                <img src="/images/me.jpeg" width="250px">
            </div>

            <div class="bio">
                <h2> Matshidiso Dibakoane</h2>
                <ul>
                    <li>University of Pretoria</li>
                    <li>Second year Bachelor of Information Science specialising in Multimedia</li>
                    <li>Art Enthusiast</li>
                    <li>Recognised for leadership, creativity and academic excellence</li>
                    <li>Former Community Service Committee member and Currently RAG committee member</li>
                    <li>Enjoys volunteering and strong believer of giving back to the community</li>
                </ul>
            </div>
        </div>
    <ArtInspo />
    </div>
</template>

<style scoped>
.content{
    text-align: center;
    max-width: 900px;
    margin: 0 auto;
    padding: 20px;
}

.profile-flex {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 40px;
    margin-top: 30px;
}

.photo{
    width: 250px;
    border-radius: 15px;
    border: 5px solid #ffd1dc;
    margin: 0 auto;
}
.bio{
    text-align: center;
}
.bio h2{
    margin-top: 0;
    color: #d87093;
}

ul{
    list-style-position: inside;
    padding: 0;
}

li{
    margin: 10px 0;
}
</style>