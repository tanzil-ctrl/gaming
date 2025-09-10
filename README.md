# gaming
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #111;
  color: #fff;
  text-align: center;
}

header {
  background: #222;
  padding: 15px;
}

header h1 {
  margin: 0;
  color: #00ffcc;
}

nav a {
  color: #fff;
  text-decoration: none;
  margin: 0 15px;
}

nav a:hover {
  color: #00ffcc;
}

.hero {
  padding: 50px;
  background: linear-gradient(135deg, #00ffcc, #0066ff);
  color: #111;
}

.games {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  padding: 20px;
}

.game-card {
  background: #222;
  border-radius: 10px;
  margin: 15px;
  padding: 15px;
  width: 220px;
  transition: transform 0.3s;
}

.game-card:hover {
  transform: scale(1.05);
}

.game-card img {
  width: 100%;
  border-radius: 8px;
}

.contact {
  padding: 30px;
}

form {
  display: flex;
  flex-direction: column;
  max-width: 400px;
  margin: auto;
}

form input, form textarea, form button {
  margin: 10px 0;
  padding: 10px;
  border: none;
  border-radius: 5px;
}

form button {
  background: #00ffcc;
  color: #111;
  font-weight: bold;
  cursor: pointer;
}
