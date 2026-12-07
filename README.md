<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Открытка-извинение</title>
  <style>
    body { font-family: sans-serif; display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; background: #f5f7fa; }
    .wrapper { text-align: center; width: 90%; max-width: 400px; }
    input, button { padding: 12px; width: 100%; margin-bottom: 20px; border-radius: 8px; border: 1px solid #ddd; font-size: 16px; }
    button { background: #ff6b6b; color: white; cursor: pointer; border: none; transition: .3s; }
    button:hover { background: #e74c3c; }
    .card { position: relative; perspective: 1000px; margin: 20px auto; width: 320px; height: 420px; }
    .card-inner { width: 100%; height: 100%; transition: transform 0.8s; transform-style: preserve-3d; border-radius: 12px; box-shadow: 0 10px 25px rgba(0,0,0,.1); }
    .card.flipped .card-inner { transform: rotateY(180deg); }
    .card-face { position: absolute; width: 100%; height: 100%; backface-visibility: hidden; border-radius: 12px; overflow: hidden; display: flex; flex-direction: column; justify-content: center; align-items: center; padding: 20px; box-sizing: border-box; }
    .front { background: url('https://via.placeholder.com/320x420/FFE5B4/FF8C00?text=Открытка') no-repeat center/cover; color: #fff; text-shadow: 1px 1px 3px rgba(0,0,0,.5); }
    .ticket { background: #fffbe6; border: 2px dashed #ffd700; border-radius: 10px; padding: 15px; width: 90%; max-width: 280px; cursor: pointer; line-height: 1.5; font-style: italic; box-shadow: 0 4px 10px rgba(0,0,0,.1); }
    .back { background: #fff; transform: rotateY(180deg); display: flex; justify-content: center; align-items: center; }
    .back img { max-width: 100%; max-height: 100%; object-fit: contain; border-radius: 10px; }
  </style>
</head>
<body>

<div class="wrapper">
  <h2>Где мы познакомились?</h2>
  <input type="text" id="placeInput" placeholder="Напиши место нашей встречи...">
  <button onclick="openCard()">Открыть открытку</button>

  <div class="card" id="card">
    <div class="card-inner">
      <!-- Лицевая сторона -->
      <div class="card-face front">
        <h3>Твоя открытка</h3>
        <p id="placeText"></p>
        <div class="ticket" onclick="flipCard()">
          Нажми на билетик, чтобы прочитать...
        </div>
      </div>
      <!-- Оборотная сторона с фото -->
      <div class="card-face back">
