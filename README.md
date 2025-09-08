# practical2.1
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Live Character Counter</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
    }
    .container {
      border: 2px solid #ccc;
      padding: 15px;
      margin-bottom: 20px;
    }
    h2 {
      margin: 0 0 10px;
    }
    textarea {
      width: 100%;
      height: 80px;
      font-size: 16px;
      padding: 10px;
      box-sizing: border-box;
    }
    p {
      font-weight: bold;
      margin-top: 10px;
    }
  </style>
</head>
<body>

  <div class="container">
    <h2>Live Character Counter</h2>
    <textarea id="text1" placeholder="Start typing..."></textarea>
    <p>Characters: <span id="count1">0</span></p>
  </div>

  <div class="container">
    <h2>Live Character Counter</h2>
    <textarea id="text2">Hello from ByteXL</textarea>
    <p>Characters: <span id="count2">17</span></p>
  </div>

  <script>
    function updateCount(textareaId, counterId) {
      const textarea = document.getElementById(textareaId);
      const counter = document.getElementById(counterId);

      textarea.addEventListener("input", () => {
        counter.textContent = textarea.value.length;
      });
    }

    // Attach counters to both textareas
    updateCount("text1", "count1");
    updateCount("text2", "count2");
  </script>

</body>
</html>
<img width="745" height="608" alt="Screenshot 2025-09-08 154935" src="https://github.com/user-attachments/assets/0e5d3100-b53b-440b-9698-8495ecbcf6a8" />
