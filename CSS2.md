
# HTML 파일

````
<!DOCTYPE html>
<html lang=" en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="css.css">
    <style>
        a{
            font-size: 40pt;
        }
    </style>
</head>
<body>
    <a href="https://www.naver.com" style="font-size: 20pt;">네이버로</a>
    <p>
        <a href="http://www.daum.net" class="a2">다음으로</a>
    </p>
    <a href="http://yahoo.com">야후</a>
    <hr>
    <input type="text"> <br>
    <input>
</body>
</html>
````

# CSS 파일
````
a {
    font-size: 60pt;
}

a:link{
  color: red;
}

a:visited{
  color: gold;
}

a,
p {
    background-color: green;
}

p .a2 {
    font-weight: 900;
}

input {
    width: 200px;
    height: 50px;
    border-color: hotpink;
    border-width: 10px;
    border-radius: 10px;
    font-size: 30pt;
}

input:focus{
  background-color: khaki;
  outline-color: lightcyan;
  width: 230px;
  height: 60px;
}
````