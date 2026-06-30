<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Do you love me?</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    background:linear-gradient(135deg,#ffd6e7,#ffffff);
    overflow:hidden;
}

.container{
    text-align:center;
}

h1{
    margin-bottom:40px;
    font-size:40px;
    color:#ff4081;
}

button{
    border:none;
    cursor:pointer;
    border-radius:12px;
    transition:0.3s;
    margin:10px;
}

#yes{
    background:#ff4d88;
    color:white;
    padding:15px 40px;
    font-size:24px;
}

#no{
    background:#777;
    color:white;
    padding:15px 40px;
    font-size:24px;
}

#message{
    display:none;
    font-size:55px;
    color:#ff0066;
    animation:pop .8s ease;
}

@keyframes pop{
    0%{
        transform:scale(0);
        opacity:0;
    }
    100%{
        transform:scale(1);
        opacity:1;
    }
}

.heart{
    position:absolute;
    font-size:25px;
    animation:float 4s linear forwards;
}

@keyframes float{
    from{
        transform:translateY(0);
        opacity:1;
    }
    to{
        transform:translateY(-700px);
        opacity:0;
    }
}
</style>
</head>

<body>

<div class="container">

<div id="question">
<h1>Do you love me? 🤍</h1>

<button id="yes">Yes</button>
<button id="no">No</button>
</div>

<div id="message">
Love you 🤍
</div>

</div>

<script>

const yes=document.getElementById("yes");
const no=document.getElementById("no");
const question=document.getElementById("question");
const message=document.getElementById("message");

let yesSize=24;
let noSize=24;

no.onclick=function(){

    yesSize+=8;
    noSize-=3;

    yes.style.fontSize=yesSize+"px";
    yes.style.padding=(15+yesSize/2)+"px "+(40+yesSize)+"px";

    if(noSize<8){
        no.style.display="none";
    }else{
        no.style.fontSize=noSize+"px";
        no.style.transform="scale(0.8)";
    }

}

yes.onclick=function(){

question.style.display="none";
message.style.display="block";

setInterval(createHeart,200);

}

function createHeart(){

const heart=document.createElement("div");

heart.className="heart";
heart.innerHTML="🤍";

heart.style.left=Math.random()*100+"vw";

heart.style.top="100vh";

heart.style.fontSize=(20+Math.random()*30)+"px";

document.body.appendChild(heart);

setTimeout(()=>{
heart.remove();
},4000);

}

</script>

</body>
</html>
