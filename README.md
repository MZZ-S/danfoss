# danfoss
la Journée Technique Variateur de Vitesse DANFOSS
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Inscription Journée Technique DANFOSS</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }
        .container {
            background-color: #fff;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.2);
            width: 400px;
        }
        h2 {
            text-align: center;
            color: #003366;
        }
        form {
            display: flex;
            flex-direction: column;
        }
        label {
            margin-top: 15px;
            font-weight: bold;
        }
        input, select, textarea {
            padding: 10px;
            margin-top: 5px;
            border-radius: 5px;
            border: 1px solid #ccc;
        }
        button {
            margin-top: 20px;
            padding: 12px;
            background-color: #003366;
            color: #fff;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        button:hover {
            background-color: #0055aa;
        }
        .success {
            text-align: center;
            color: green;
            margin-top: 15px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h2>Inscription Journée Technique DANFOSS</h2>
        <form id="registrationForm">
            <label for="name">Nom et Prénom</label>
            <input type="text" id="name" name="name" required>

            <label for="company">Société</label>
            <input type="text" id="company" name="company" required>

            <label for="email">Email</label>
            <input type="email" id="email" name="email" required>

            <label for="phone">Téléphone</label>
            <input type="tel" id="phone" name="phone">

            <label for="message">Message / Questions</label>
            <textarea id="message" name="message" rows="3"></textarea>

            <button type="submit">S’inscrire</button>
        </form>
        <div class="success" id="successMessage" style="display:none;">
            Merci pour votre inscription ! Nous vous contacterons bientôt.
        </div>
    </div>

    <script>
        const form = document.getElementById('registrationForm');
        const successMessage = document.getElementById('successMessage');

        form.addEventListener('submit', function(e) {
            e.preventDefault();

            // Ici, vous pouvez ajouter l'envoi des données à votre serveur ou par email
            // Exemple : via API, formulaire Google, ou PHP backend

            form.style.display = 'none';
            successMessage.style.display = 'block';
        });
    </script>
</body>
</html>
