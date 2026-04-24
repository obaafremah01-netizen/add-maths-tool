# add-maths-tool
SHS add maths tool created with html
<!DOCTYPE html>
<html>
<head>
  <title>SHS Add Maths: Differentiation Tool</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body { font-family: Arial; max-width: 600px; margin: 30px auto; padding: 20px; }
    h1 { color: #2c3e50; }
    input, button { padding: 12px; margin: 8px 4px; font-size: 16px; border: 1px solid #ccc; border-radius: 4px; }
    button { background: #3498db; color: white; border: none; cursor: pointer; }
    button:hover { background: #2980b9; }
    #result { margin-top: 20px; font-size: 18px; font-weight: bold; color: #27ae60; }
    .example { color: #7f8c8d; font-size: 14px; }
  </style>
</head>
<body>
  <h1>Differentiation Calculator</h1>
  <p>Power Rule: d/dx(ax^n) = n·a·x^(n-1)</p>
  <p class="example">Example: d/dx(3x^4) = 12x^3</p>
  
  <input id="a" type="number" placeholder="a value" value="3"> x^
  <input id="n" type="number" placeholder="n power" value="4">
  <button onclick="differentiate()">Find dy/dx</button>
  
  <div id="result"></div>

  <script>
    function differentiate() {
      let a = parseFloat(document.getElementById('a').value);
      let n = parseFloat(document.getElementById('n').value);
      
      if (isNaN(a) || isNaN(n)) {
        document.getElementById('result').innerText = "Please enter numbers for a and n";
        return;
      }
      
      let newA = a * n;
      let newN = n - 1;
      
      let result = `dy/dx = ${newA}x^${newN}`;
      if(newN == 0) result = `dy/dx = ${newA}`;
      if(newN == 1) result = `dy/dx = ${newA}x`;
      if(newA == 0) result = `dy/dx = 0`;
      
      document.getElementById('result').innerText = result;
    }
  </script>
</body>
</html>
