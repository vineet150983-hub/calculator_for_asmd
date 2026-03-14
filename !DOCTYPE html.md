<!DOCTYPE html>
<html>
<head>
<title>Colorful Calculator</title>

<style>
body{
    font-family: Arial;
    text-align: center;
}

.calculator{
    width: 220px;
    margin: auto;
}

input{
    width: 200px;
    height: 40px;
    margin-bottom: 10px;
    font-size: 20px;
    text-align: right;
}

button{
    width: 45px;
    height: 45px;
    font-size: 18px;
    margin: 3px;
    border: none;
    color: white;
}

/* Different colors for buttons */

.btn1{background-color:red;}
.btn2{background-color:blue;}
.btn3{background-color:green;}
.btn4{background-color:orange;}
.btn5{background-color:purple;}
.btn6{background-color:teal;}
.btn7{background-color:brown;}
.btn8{background-color:deeppink;}
.btn9{background-color:darkcyan;}
.btn0{background-color:black;}

.add{background-color:darkgreen;}
.sub{background-color:darkred;}
.mul{background-color:darkblue;}
.div{background-color:darkorange;}

.equal{background-color:purple;}
.clear{background-color:gray;}
</style>

<script>
function insert(num){
    document.getElementById("result").value += num;
}

function clearScreen(){
    document.getElementById("result").value = "";
}

function calculate(){
    var x = document.getElementById("result").value;
    var y = eval(x);
    document.getElementById("result").value = y;
}
</script>

</head>

<body>

<h2>Colorful Calculator</h2>

<div class="calculator">
<input type="text" id="result">

<br>

<button class="btn7" onclick="insert('7')">7</button>
<button class="btn8" onclick="insert('8')">8</button>
<button class="btn9" onclick="insert('9')">9</button>
<button class="div" onclick="insert('/')">/</button>

<br>

<button class="btn4" onclick="insert('4')">4</button>
<button class="btn5" onclick="insert('5')">5</button>
<button class="btn6" onclick="insert('6')">6</button>
<button class="mul" onclick="insert('*')">*</button>

<br>

<button class="btn1" onclick="insert('1')">1</button>
<button class="btn2" onclick="insert('2')">2</button>
<button class="btn3" onclick="insert('3')">3</button>
<button class="sub" onclick="insert('-')">-</button>

<br>

<button class="btn0" onclick="insert('0')">0</button>
<button class="clear" onclick="clearScreen()">C</button>
<button class="equal" onclick="calculate()">=</button>
<button class="add" onclick="insert('+')">+</button>

</div>

</body>
</html>