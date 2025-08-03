# experiment2sd
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Responsive Banking UI</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background-color: #f2f2f2; /* Light grey background */
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }

    .card {
      background-color: white;
      padding: 30px 40px;
      border-radius: 12px;
      box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
      text-align: center;
      width: 90%;
      max-width: 320px;
    }

    .balance {
      font-size: 32px;
      font-weight: bold;
      color: green;
      margin-bottom: 30px;
    }

    .btn {
      width: 100%;
      padding: 12px;
      margin-bottom: 15px;
      border: none;
      border-radius: 6px;
      font-size: 16px;
      color: white;
      cursor: pointer;
      transition: background-color 0.3s ease;
    }

    .deposit {
      background-color: #28a745;
    }

    .deposit:hover {
      background-color: #218838;
    }

    .withdraw {
      background-color: #dc3545;
    }

    .withdraw:hover {
      background-color: #c82333;
    }

    @media (max-width: 480px) {
      .card {
        padding: 25px 20px;
      }

      .balance {
        font-size: 28px;
      }
    }
  </style>
</head>
<body>
  <div class="card">
    <div class="balance">$0</div>
    <button class="btn deposit">Deposit</button>
    <button class="btn withdraw">Withdraw</button>
  </div>
</body>
</html>
