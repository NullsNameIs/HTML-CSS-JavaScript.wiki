
 # CSS(Cascading Style Sheet)

*  html의 Dom 객체에 디자인을 입힐 수 있는 언어

1. 기본형 // 태그명 : 그거 다 
       #id : id가 그거인 객체
       #   .class : class가 그거인 객체

2. 상태형 // 기본형: 상태 

3. 조합형



````
    선택자{
        속성명 : 값,
        속성명 : 값,
        ..
    }
````
````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<style>
    h2 {
        color: aquamarine;
    }
    h3 {
        color: chartreuse;
        font-size: 30pt;
    }
    h1 {
        color: coral;
    }
    .keke{
        color: violet;


    }
    #hehe{
        color: blue;

    }
    #spanblue{
        background-color: brown;

    }
    #spanblue{
        color: red;
    }
    
    #spanhim{
        font-size: 50pt;
        color: red;
    }

    p:hover{
        color: royalblue;
    }

    p{
        transition:font-size 1s ease-in ;
    }
    
    p:active{

        font-size: 40pt;
    }
    h1 h5{
        font-size: 30pt;
    }
 
 </style>
<body>
    <h2>HTML : 뼈대</h2>
    <h2>CSS : 디자인</h2>
    <h3>Java<span id="spanblue">Script</span> : 이벤트</h3>

    <h1 class="keke">CSS도 금방 끝나요</h1>
    <h1 class="keke">곧 점심이니까</h1>
    <h1 id="hehe"><span id="spanhim">힘</span>내세요.</h1>
    <h1>근데 <h5>어렵진 않죠?</h5> 
    </h1>
    <hr>
<p>곧 점심이네요 ㅎㅎ</p>
</body>
</html>
````
