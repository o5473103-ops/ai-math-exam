# ai-math-exam

<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Evaluation N°1</title>

<style>
* {
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #eef2f7;
  margin: 0;
  color: #203047;
}

header {
  background: #17324d;
  color: white;
  text-align: center;
  padding: 25px 10px;
}

header h1 {
  margin: 0;
  font-size: 30px;
}

main {
  max-width: 850px;
  margin: 20px auto;
  padding: 12px;
}

.info, .section, .question {
  background: white;
  padding: 17px;
  margin-bottom: 15px;
  border-radius: 12px;
  border: 1px solid #d5dfeb;
}

.info input {
  width: 100%;
  padding: 9px;
  margin: 7px 0;
  border: none;
  border-bottom: 1px solid #aaa;
}

h2 {
  color: #245b86;
}

.question p {
  font-weight: bold;
}

.options {
  display: grid;
  gap: 9px;
}

.option {
  background: #f1f5f9;
  padding: 11px;
  border-radius: 8px;
  cursor: pointer;
}

.option input {
  margin-right: 8px;
}

button {
  border: none;
  padding: 13px 20px;
  border-radius: 9px;
  font-size: 16px;
  cursor: pointer;
  margin: 5px;
}

.correct {
  background: #245b86;
  color: white;
}

.reset {
  background: #dce5ef;
}

#result {
  display: none;
  background: white;
  padding: 20px;
  border-radius: 12px;
  margin-top: 15px;
  text-align: center;
}

.feedback {
  margin-top: 10px;
  font-weight: bold;
}

.good { color: green; }
.bad { color: red; }

</style>
</head>

<body>

<header>
  <h1>EVALUATION N°1</h1>
  <p>Mathématiques - Semestre 1</p>
  <p>Questionnaire à choix multiples (QCM)</p>
</header>

<main>

<div class="info">
  <label>Nom et prénom :</label>
  <input type="text" placeholder="Votre nom">

  <label>Classe :</label>
  <input type="text" placeholder="Votre classe">

  <label>Date :</label>
  <input type="date">
</div>

<section class="section">
<h2>Exercice 1 : Calcul numérique (6 points)</h2>

<div class="question" data-answer="b">
<p>1. Calculer A = √64 - √0,49 + √(-4)²</p>
<div class="options">
<label class="option"><input type="radio" name="q1" value="a"> 9,3</label>
<label class="option"><input type="radio" name="q1" value="b"> 11,3</label>
<label class="option"><input type="radio" name="q1" value="c"> 12,7</label>
<label class="option"><input type="radio" name="q1" value="d"> 15,3</label>
</div>
</div>

<div class="question" data-answer="c">
<p>2. Résoudre : 3x - 7 = 11</p>
<div class="options">
<label class="option"><input type="radio" name="q2" value="a"> x = 4</label>
<label class="option"><input type="radio" name="q2" value="b"> x = 5</label>
<label class="option"><input type="radio" name="q2" value="c"> x = 6</label>
<label class="option"><input type="radio" name="q2" value="d"> x = 7</label>
</div>
</div>

<div class="question" data-answer="a">
<p>3. Résoudre : x² - 25 = 0</p>
<div class="options">
<label class="option"><input type="radio" name="q3" value="a"> x = -5 ou x = 5</label>
<label class="option"><input type="radio" name="q3" value="b"> x = 5</label>
<label class="option"><input type="radio" name="q3" value="c"> x = -25 ou 25</label>
<label class="option"><input type="radio" name="q3" value="d"> Aucune solution</label>
</div>
</div>

<div class="question" data-answer="d">
<p>4. Simplifier : 3√12 - 2√27 + √75</p>
<div class="options">
<label class="option"><input type="radio" name="q4" value="a"> 2√3</label>
<label class="option"><input type="radio" name="q4" value="b"> 3√3</label>
<label class="option"><input type="radio" name="q4" value="c"> 4√3</label>
<label class="option"><input type="radio" name="q4" value="d"> 5√3</label>
</div>
</div>

<div class="question" data-answer="b">
<p>5. Rendre rationnel : 8 / √5</p>
<div class="options">
<label class="option"><input type="radio" name="q5" value="a"> 8/5</label>
<label class="option"><input type="radio" name="q5" value="b"> 8√5/5</label>
<label class="option"><input type="radio" name="q5" value="c"> 8√5</label>
<label class="option"><input type="radio" name="q5" value="d"> √5/8</label>
</div>
</div>

<div class="question" data-answer="c">
<p>6. Si a = 3 + √2 et b = 3 - √2, calculer a+b et ab.</p>
<div class="options">
<label class="option"><input type="radio" name="q6" value="a"> 6 et 6</label>
<label class="option"><input type="radio" name="q6" value="b"> 3 et 7</label>
<label class="option"><input type="radio" name="q6" value="c"> 6 et 7</label>
<label class="option"><input type="radio" name="q6" value="d"> 6 et 9</label>
</div>
</div>
</section>

<section class="section">
<h2>Exercice 2 : Calcul littéral et puissances (7 points)</h2>

<div class="question" data-answer="b">
<p>7. Développer : (x + 3)(x - 4)</p>
<div class="options">
<label class="option"><input type="radio" name="q7" value="a"> x² + x - 12</label>
<label class="option"><input type="radio" name="q7" value="b"> x² - x - 12</label>
<label class="option"><input type="radio" name="q7" value="c"> x² + 7x - 12</label>
<label class="option"><input type="radio" name="q7" value="d"> x² - 7x + 12</label>
</div>
</div>

<div class="question" data-answer="a">
<p>8. Développer : (2x - 5)²</p>
<div class="options">
<label class="option"><input type="radio" name="q8" value="a"> 4x² - 20x + 25</label>
<label class="option"><input type="radio" name="q8" value="b"> 4x² - 25</label>
<label class="option"><input type="radio" name="q8" value="c"> 2x² - 20x + 25</label>
<label class="option"><input type="radio" name="q8" value="d"> 4x² + 20x + 25</label>
</div>
</div>

<div class="question" data-answer="c">
<p>9. Factoriser : 5(x - 2) + 3(x - 2)</p>
<div class="options">
<label class="option"><input type="radio" name="q9" value="a"> 8(x + 2)</label>
<label class="option"><input type="radio" name="q9" value="b"> 15(x - 2)</label>
<label class="option"><input type="radio" name="q9" value="c"> 8(x - 2)</label>
<label class="option"><input type="radio" name="q9" value="d"> 8x - 2</label>
</div>
</div>

<div class="question" data-answer="d">
<p>10. Factoriser : 9x² - 16</p>
<div class="options">
<label class="option"><input type="radio" name="q10" value="a"> (9x - 4)(x + 4)</label>
<label class="option"><input type="radio" name="q10" value="b"> (3x - 4)²</label>
<label class="option"><input type="radio" name="q10" value="c"> (3x + 4)²</label>
<label class="option"><input type="radio" name="q10" value="d"> (3x - 4)(3x + 4)</label>
</div>
</div>

<div class="question" data-answer="a">
<p>11. Calculer : 2⁴ × 2³</p>
<div class="options">
<label class="option"><input type="radio" name="q11" value="a"> 2⁷</label>
<label class="option"><input type="radio" name="q11" value="b"> 2¹²</label>
<label class="option"><input type="radio" name="q11" value="c"> 2¹</label>
<label class="option"><input type="radio" name="q11" value="d"> 4⁷</label>
</div>
</div>

<div class="question" data-answer="c">
<p>12. Donner l'écriture scientifique de (0,004 × 10⁶) / (2 × 10⁻²)</p>
<div class="options">
<label class="option"><input type="radio" name="q12" value="a"> 2 × 10²</label>
<label class="option"><input type="radio" name="q12" value="b"> 2 × 10³</label>
<label class="option"><input type="radio" name="q12" value="c"> 2 × 10⁵</label>
<label class="option"><input type="radio" name="q12" value="d"> 2 × 10⁶</label>
</div>
</div>

<div class="question" data-answer="b">
<p>13. Si a+b=8 et ab=12, calculer a²+b².</p>
<div class="options">
<label class="option"><input type="radio" name="q13" value="a"> 32</label>
<label class="option"><input type="radio" name="q13" value="b"> 40</label>
<label class="option"><input type="radio" name="q13" value="c"> 52</label>
<label class="option"><input type="radio" name="q13" value="d"> 64</label>
</div>
</div>
</section>

<section class="section">
<h2>Exercice 3 : Théorème de Thalès (7 points)</h2>

<div class="question" data-answer="c">
<p>14. Dans un triangle ABC, MN // BC. AB=12, AC=15 et AM=4. Calculer AN.</p>
<div class="options">
<label class="option"><input type="radio" name="q14" value="a"> 4</label>
<label class="option"><input type="radio" name="q14" value="b"> 4,5</label>
<label class="option"><input type="radio" name="q14" value="c"> 5</label>
<label class="option"><input type="radio" name="q14" value="d"> 6</label>
</div>
</div>

<div class="question" data-answer="a">
<p>15. AE=6, AB=10, AF=9 et AC=15. Quelle conclusion ?</p>
<div class="options">
<label class="option"><input type="radio" name="q15" value="a"> (EF) // (BC)</label>
<label class="option"><input type="radio" name="q15" value="b"> (EF) perpendiculaire à (BC)</label>
<label class="option"><input type="radio" name="q15" value="c"> E = B</label>
<label class="option"><input type="radio" name="q15" value="d"> Aucune conclusion</label>
</div>
</div>

<div class="question" data-answer="d">
<p>16. Si AE/AB = 6/10 et AG/AC = 8/15, peut-on affirmer que EG // BC ?</p>
<div class="options">
<label class="option"><input type="radio" name="q16" value="a"> Oui, toujours</label>
<label class="option"><input type="radio" name="q16" value="b"> Oui, car AG=8</label>
<label class="option"><input type="radio" name="q16" value="c"> Oui, car AC=15</label>
<label class="option"><input type="radio" name="q16" value="d"> Non, les rapports sont différents</label>
</div>
</div>

<div class="question" data-answer="b">
<p>17. Configuration papillon : OA=3, OD=6, OB=4 et AB // DE. Calculer OE.</p>
<div class="options">
<label class="option"><input type="radio" name="q17" value="a"> 6</label>
<label class="option"><input type="radio" name="q17" value="b"> 8</label>
<label class="option"><input type="radio" name="q17" value="c"> 9</label>
<label class="option"><input type="radio" name="q17" value="d"> 12</label>
</div>
</div>

<div class="question" data-answer="c">
<p>18. Dans la même configuration, OA=3, OD=6 et AB=5. Calculer DE.</p>
<div class="options">
<label class="option"><input type="radio" name="q18" value="a"> 2,5</label>
<label class="option"><input type="radio" name="q18" value="b"> 5</label>
<label class="option"><input type="radio" name="q18" value="c"> 10</label>
<label class="option"><input type="radio" name="q18" value="d"> 15</label>
</div>
</div>

<div class="question" data-answer="a">
<p>19. OM'=4,2, OD=6, ON'=5,6 et OE=8. Quelle conclusion ?</p>
<div class="options">
<label class="option"><input type="radio" name="q19" value="a"> (M'N') // (DE)</label>
<label class="option"><input type="radio" name="q19" value="b"> (M'N') perpendiculaire à (DE)</label>
<label class="option"><input type="radio" name="q19" value="c"> M'=D</label>
<label class="option"><input type="radio" name="q19" value="d"> Impossible de conclure</label>
</div>
</div>

<div class="question" data-answer="d">
<p>20. Quelle propriété permet de démontrer que deux droites sont parallèles ?</p>
<div class="options">
<label class="option"><input type="radio" name="q20" value="a"> Théorème de Pythagore</label>
<label class="option"><input type="radio" name="q20" value="b"> Somme des angles</label>
<label class="option"><input type="radio" name="q20" value="c"> Distributivité</label>
<label class="option"><input type="radio" name="q20" value="d"> Réciproque du théorème de Thalès</label>
</div>
</div>
</section>

<button class="correct" onclick="corriger()">Corriger mon QCM</button>
<button class="reset" onclick="recommencer()">Recommencer</button>

<div id="result"></div>

</main>

<script>
function corriger() {
  const questions = document.querySelectorAll(".question");
  let score = 0;
  let answered = 0;

  questions.forEach((q) => {
    const answer = q.dataset.answer;
    const selected = q.querySelector("input:checked");
    const previous = q.querySelector(".feedback");

    if (previous) previous.remove();

    const feedback = document.createElement("div");
    feedback.className = "feedback";

    if (!selected) {
      feedback.textContent = "Question sans réponse.";
      feedback.classList.add("bad");
    } else {
      answered++;

      if (selected.value === answer) {
        score++;
        feedback.textContent = "Bonne réponse ✓";
        feedback.classList.add("good");
      } else {
        const correctOption = q.querySelector(
          'input[value="' + answer + '"]'
        );
        feedback.textContent =
          "Mauvaise réponse. Réponse correcte : " +
          correctOption.parentElement.textContent.trim();
        feedback.classList.add("bad");
      }
    }

    q.appendChild(feedback);
  });

  const result = document.getElementById("result");
  result.style.display = "block";
  result.innerHTML =
    "<h2>Votre résultat</h2>" +
    "<h1>" + score + " / 20</h1>" +
    "<p>Note sur 20 : " + (score).toFixed(2) + "</p>" +
    "<p>Questions répondues : " + answered + " / 20</p>";

  result.scrollIntoView({behavior:"smooth"});
}

function recommencer() {
  document.querySelectorAll('input[type="radio"]').forEach(input => {
    input.checked = false;
  });

  document.querySelectorAll(".feedback").forEach(el => el.remove());

  const result = document.getElementById("result");
  result.style.display = "none";
  result.innerHTML = "";
}
</script>

</body>
</html>
