<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Git Hub</title>
   
<style>

.container{
    position: relative;
    width: 90%;
    height: 100vh;
    background-color: rgb(136, 216, 216);
    margin: 0 auto;
}
/* header */
header{
    position: absolute;
    display: block;
    width: 100%;
    height: 200px;
    background-color: blanchedalmond;
}

h1{
    /* margin-top: 20px; */
    padding: 10px;
    text-align: center;
    font-size: 50px;

}

.main-nav{
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.nav{
    margin-right: 600px;
}

.logo{
    width: 100px;
    height: 40px;
    background-color: blueviolet;
    text-align: center;
    
}

.logo img{
    color: white;
    font-size: 30px;
}

ul{
    display: flex;
    justify-content: center;
    align-items: center;
    list-style: none;
}
li{
    font-size: 28px;
    font-weight: 600;
    padding: 10px;
}
a{
    text-decoration: none;
}
.circle{
    position: relative;
    left: 100px;
    top: 500px;
    color: aliceblue;
    text-align: center;
    width: 100px;
    height: 100px;
    border: 2px solid #222;
    background-color: blue;
    border-radius: 100%;
    z-index: 10;
}

</style>

</head>
<body>
   <div class="container">
       <header>
        <h1>This is a test for Git Hub </h1>
        <div class="main-nav">

            <div class="logo">
                <img src="#" alt="logo">
            </div>
            <nav class="nav">
                <ul class="list-group">
                    <li class="list-item"><a href="#" class="list-link">Home</a></li>
                    <li class="list-item"><a href="#" class="list-link">Register</a></li>
                    <li class="list-item"><a href="#" class="list-link">Documents</a></li>
                    <li class="list-item"><a href="#" class="list-link">About</a></li>
                </ul>
            </nav>
        </div>
       </header>
       <main>
           <div class="box first-row">
               <div class="circle">
                   <p>hello</p>
               </div>
           </div>
           <div class="box second-row"></div>
           <div class="box third-row"></div>
           <div class="box forth-row"></div>
       </main>
       <footer>

       </footer>
   </div> 
</body>
</html>
