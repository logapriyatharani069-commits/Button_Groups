# Button_Groups
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Button Group</title>

<style>
  body {
    font-family: Arial;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background: #f4f4f4;
  }

  .btn-group {
    display: flex;
    border-radius: 30px;
    overflow: hidden;
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  }

  .btn-group button {
    padding: 12px 25px;
    border: none;
    background: #3498db;
    color: white;
    cursor: pointer;
    transition: 0.3s;
  }

  .btn-group button:hover {
    background: #2980b9;
  }

  .btn-group button:not(:last-child) {
    border-right: 1px solid #fff;
  }
</style>
</head>

<body>

<div class="btn-group">
  <button>Home</button>
  <button>About</button>
  <button>Services</button>
  <button>Contact</button>
</div>

</body>
</html>
 output
     https://logapriyatharani069-commits.github.io/Button_Groups/
