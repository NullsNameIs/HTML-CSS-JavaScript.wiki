
# HTML


*  br은 한줄 바꾸기
*  hr은 가로선, 한줄 바꾸기 
*  p는 단락

````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>html 수업</title>
</head>
<body>
    br은 한줄 바꾸기<br>
    hr은 가로선, 한줄 바꾸기<hr>
    p는 단락<p>
<p>
<b>HTML</b>(HyperText Markup Language)은 웹을 이루는 가장 기초적인 구성 요소로,<br>웹 콘텐츠의 의미와 구조를 정의할 때 사용합니다.<br> HTML 이외의 다른 기술은 일반적으로 웹 페이지의 모양/표현 (CSS), 또는 기능/동작 (JavaScript)을 설명하는 데 사용됩니다.
</p>
<p>
"Hypertext(하이퍼텍스트)"란 웹 페이지를 다른 페이지로 연결하는 링크를 말합니다. 링크는 웹의 근본적인 속성으로, 인터넷에 자료를 올리고 다른 사람이 만든 페이지로 링크함으로써 여러분도 월드 와이드 웹 세계의 능동적인 일원이 될 수 있습니다.
</p>

띄어   &nbsp;&nbsp;&nbsp;&nbsp;  쓰기<br>
이게 어디에 나올까? <br>
a > b <br>
a < b <hr>
a < b <br> a >b <hr>
a&lt;b a&gt;b
a less than b       a greater than b
<hr>

<font size="7" face="굴림" color="purple">ㅋㅅㅋ</font>

<h1>제목용(제일큰)</h1>
<h6>제목용 진짜?</h6>

<h2>강의순서</h2>
<ol type="I">
    <li>HTML</li>
    <li>CSS</li>
    <li>JS</li>
</ol>   
<hr>
<h2>점심메뉴</h2>
<ul style="list-style: square;">
<li>쌀국수</li>
<li>볶음밥</li>
<li>짜장면</li>
</ul>
<marquee behavior="alternate" bgcolor="yellow">ㅇ 3ㅇ/</marquee>direction=""></marquee>
</body>
</html>
````

# 경로

  *  상대경로(.html 기준) : 801호 어디? 옆강의장  <------>  절대경로() : 서울 종로 코어빌딩 8층 801호

  *   .. : 한단계 위 폴더
  *   . : 현재 폴더
  *   / : 거기에

````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <img src="https://search.pstatic.net/common/?src=http%3A%2F%2Fblogfiles.naver.net%2FMjAyMTA5MjJfMTcy%2FMDAxNjMyMjkyODY1NzA0.O-EH24LD6tV7-ibkB5Kazj8gGzbYEq8eVNH-8DPFIo4g.caBJQ5Ff33ZORbA1eM_tgrw5TS-25lVbIbARuE5rPIAg.JPEG.tjsghkfjq%2FIMG_5503.JPG&type=sc960_832" alt="">
    <img title="귀요미" alt="고양이" src="../주디.jpg" width="300px">
    <img src="" width="300px">

<!-- .mp4 -->
<video autoplay controls loop src="../Waves - 70796.mp4"></video>

<!-- 그림 외 나머지 embed로
비디오도 됨, pdf -->
<embed src="../Waves - 70796.mp4" type="">
</body>
</html>
````

# 이동 link 

    
* naver로 이동 = Http://www.naver.com/index.html 파일을 연것 (생략됐을뿐)
* HTTP(Hyper Text Transfer Protocol) 텍스트 기반의 통신 규약으로 인터넷에서 데이터 주고받을수있는 프로토콜, 파일 열기O
* 브라우저가 열수잇으면 열어줌 못열면다운로드
* a 태그 : GET방식 요청 

````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <a href="http://www.naver.com" target="_blank" title="네이버!!">네이버로</a>
<hr>
<a href="http://daum.net">다음으로</a><br>
<a href="../주디.jpg">그 사진</a><br>
<a href="HTML02.html">아까 작업한 2번파일</a>
<a href="json-simple-1.1.1.jar">JSON</a>
<hr>

<a href="#asd"> <h2> ㅋㅅㅋ로 이동</a> 
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
<a name="asd"> <h2> ㅋㅅㅋ </h2>     </a>

ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>ㅎㅎㅎ<br>
<a href="#top">맨위로</a>
</body>
</html>
````

# 값 입력

값을 입력은 할 수 있는데 활용을 못함. (입력만 가능, 쓰려면 Java, JS 필요)
  
````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <table border="1" style="width: 200px; height: 200px;">
    <tr>
        <td>음식</td>
        <td>장소</td>
    </tr>
    <tr>
        <td>치킨</td>
        <td>종로</td>
    </tr>
    <tr>
        <td>피자</td>
        <td>강남</td>
    </tr>
    <tr>
        <td>짜장</td>
        <td>혜화</td>
    </tr>
    </table>
    <table border="1" width="200" height="200">
        <tr>
            <td colspan="3">1</td>
        </tr>
        <tr>
            <td>4</td>
            <td rowspan="2">5</td>
            <td>6</td>
        </tr>
        <tr>
            <td>7</td>
            <td>9</td>
        </tr>
    </table>
    <table border="1" width="200" height="200">
        <tr>
            <td colspan="2">1</td>
            <td rowspan="2">3</td>
        </tr>
        <tr>
            <td rowspan="2">4</td>
            <td>5</td>
        </tr>
        <tr>
            <td colspan="2">8</td>
        </tr>
    </table>
    <input type="text"> 1번 <br>
    <input type="button" value="버튼!!">2번 <br>
    <button>버튼!</button> 3번 <br>
    <input type="checkbox"> 4번 <br>
    <input type="password"> 5번 <br>
    <input type="file"> 6번 <br>
    <input type="datetime-local"> 7번 <br>
    <input type="radio"> 8번 <br>
</body>
</html>
````
