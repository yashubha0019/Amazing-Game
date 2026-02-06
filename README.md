<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Rock Paper Scissors</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', sans-serif;
    }

    body {
      height: 100vh;
      background: linear-gradient(135deg, #1d2671, #c33764);
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .game-container {
      background: #fff;
      padding: 30px;
      border-radius: 15px;
      width: 320px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.3);
    }

    h1 {
      margin-bottom: 20px;
    }

    .score {
      display: flex;
      justify-content: space-between;
      font-size: 18px;
      margin-bottom: 20px;
    }

    .choices {
      display: flex;
      justify-content: space-around;
      margin-bottom: 20px;
    }

    .choice {
      font-size: 40px;
      padding: 15px;
      border-radius: 50%;
      border: none;
      background: #f1f1f1;
      cursor: pointer;
      transition: 0.3s;
    }

    .choice:hover {
      background: #1d2671;
      color: #fff;
      transform: scale(1.1);
    }

    #result {
      font-size: 18px;
      font-weight: bold;
      color: #333;
    }
  </style>
</head>

<body>

  <div class="game-container">
    <h1>✊ ✋ ✌ Rock Paper Scissors</h1>

    <div class="score">
      <div>You: <span id="userScore">0</span></div>
      <div>Computer: <span id="compScore">0</span></div>
    </div>

    <div class="choices">
      <button class="choice" data-choice="rock">✊</button>
      <button class="choice" data-choice="paper">✋</button>
      <button class="choice" data-choice="scissors">✌</button>
    </div>

    <p id="result">Make your move!</p>
  </div>

  <script>
    const choices = document.querySelectorAll(".choice");
    const result = document.getElementById("result");
    const userScoreEl = document.getElementById("userScore");
    const compScoreEl = document.getElementById("compScore");

    let userScore = 0;
    let compScore = 0;

    choices.forEach(choice => {
      choice.addEventListener("click", () => {
        const userChoice = choice.dataset.choice;
        const compChoice = getComputerChoice();
        playGame(userChoice, compChoice);
      });
    });

    function getComputerChoice() {
      const options = ["rock", "paper", "scissors"];
      return options[Math.floor(Math.random() * 3)];
    }

    function playGame(user, computer) {
      if (user === computer) {
        result.textContent = `🤝 It's a Draw! You both chose ${user}`;
        return;
      }

      if (
        (user === "rock" && computer === "scissors") ||
        (user === "paper" && computer === "rock") ||
        (user === "scissors" && computer === "paper")
      ) {
        userScore++;
        userScoreEl.textContent = userScore;
        result.textContent = `🎉 You Win! ${user} beats ${computer}`;
      } else {
        compScore++;
        compScoreEl.textContent = compScore;
        result.textContent = `😢 You Lose! ${computer} beats ${user}`;
      }
    }
  </script>

</body>
</html>
