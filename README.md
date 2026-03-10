# semana4-aula3
#html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Mini Minecraft</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<h1>Mini minecraft</h1>
<p>1 = grama | 2 = terra | 3 = pedra | clique = quebrar</p>

<div id="mundo"></div>

<script src="script.js"></script>

</body>
</html>

#css
:root{

    --grama: #4CAF50;
    --terra: #8B5A2B;
    --pedra: #777;
    --vazio: #87CEEB;
    
    }
    
    body{
    background:#222;
    color:white;
    font-family:Arial;
    text-align:center;
    }
    
    #mundo{
    display:grid;
    grid-template-columns: repeat(20,30px);
    justify-content:center;
    margin-top:20px;
    }
    
    .bloco{
    width:30px;
    height:30px;
    border:1px solid rgba(0,0,0,0.1);
    }
    
    .grama{background:var(--grama);}
    .terra{background:var(--terra);}
    .pedra{background:var(--pedra);}
    .vazio{background:var(--vazio);}

#javascript
const mundo = document.getElementById("mundo")

let blocoSelecionado = "grama"

document.addEventListener("keydown", (e)=>{

if(e.key === "1") blocoSelecionado = "grama"
if(e.key === "2") blocoSelecionado = "terra"
if(e.key === "3") blocoSelecionado = "pedra"

})

for(let i=0;i<300;i++){

const bloco = document.createElement("div")

if(i < 120){
bloco.className = "bloco vazio"
}
else if(i < 200){
bloco.className = "bloco grama"
}
else if(i < 260){
bloco.className = "bloco terra"
}
else{
bloco.className = "bloco pedra"
}

bloco.addEventListener("click", ()=>{

if(bloco.classList.contains("vazio")){
bloco.className = "bloco " + blocoSelecionado
}else{
bloco.className = "bloco vazio"
}

})

mundo.appendChild(bloco)

}

#python

import math
import time
import os

# cores ANSI
rosa = "\033[95m"
roxo = "\033[35m"
reset = "\033[0m"

border = "I LOVE YOU I LOVE YOU "
center = "IGOR EU TE AMO"

t = 0

def clear():
    os.system("cls" if os.name == "nt" else "clear")

size = 12

while True:
    clear()

    points = []
    for i in range(120):
        a = i / 120 * 2 * math.pi

        x = 16 * math.sin(a)**3
        y = (13 * math.cos(a)
            - 5 * math.cos(2*a)
            - 2 * math.cos(3*a)
            - math.cos(4*a))

        xr = x * math.cos(t) - y * math.sin(t)
        yr = x * math.sin(t) + y * math.cos(t)

        points.append((int(xr/2), int(yr/2)))

    for y in range(size, -size, -1):
        line = ""
        for x in range(-size*2, size*2):

            char = " "

            for i,p in enumerate(points):
                if p[0] == x and p[1] == y:
                    char = rosa + border[i % len(border)] + reset
                    break

            if y == 0:
                start = -len(center)//2
                if start <= x < start + len(center):
                    char = roxo + center[x-start] + reset

            line += char

        print(line)

    t += 0.15
    time.sleep(0.07)



