`<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Página Editorial</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f0f0;
            color: #333;
            margin: 0;
            padding: 0;
        }
        header {
            background-color: #333;
            color: #fff;
            padding: 20px;
            text-align: center;
        }
        nav {
            background-color: #444;
            overflow: hidden;
        }
        nav a {
            float: left;
            display: block;
            color: #f2f2f2;
            text-align: center;
            padding: 14px 16px;
            text-decoration: none;
        }
        nav a:hover {
            background-color: #ddd;
            color: black;
        }
        section {
            padding: 20px;
        }
        h2 {
            color: #333;
            border-bottom: 2px solid #333;
            padding-bottom: 10px;
            margin-bottom: 20px;
        }
        .content {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-around;
        }
        .content div {
            background-color: #fff;
            margin: 10px;
            padding: 20px;
            border: 1px solid #ddd;
            width: 30%;
            box-sizing: border-box;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        .footer {
            background-color: #333;
            color: #fff;
            text-align: center;
            padding: 10px;
            position: fixed;
            width: 100%;
            bottom: 0;
        }
    </style>
</head>
<body>
    <header>
        <h1>Página Editorial</h1>
    </header>
    <nav>
        <a href="#inicio">Inicio</a>
        <a href="#noticias">Noticias</a>
        <a href="#reseñas">Reseñas</a>
        <a href="#articulos">Artículos</a>
        <a href="#contacto">Contacto</a>
    </nav>
    <section id="inicio">
        <h2>Inicio</h2>
        <div class="content">
            <div>
                <h3>Artículo Destacado 1</h3>
                <p>Resumen del artículo...</p>
            </div>
            <div>
                <h3>Artículo Destacado 2</h3>
                <p>Resumen del artículo...</p>
            </div>
            <div>
                <h3>Artículo Destacado 3</h3>
                <p>Resumen del artículo...</p>
            </div>
        </div>
    </section>
    <section id="noticias">
        <h2>Noticias</h2>
        <div class="content">
            <div>
                <h3>Noticia 1</h3>
                <p>Resumen de la noticia...</p>
            </div>
            <div>
                <h3>Noticia 2</h3>
                <p>Resumen de la noticia...</p>
            </div>
            <div>
                <h3>Noticia 3</h3>
                <p>Resumen de la noticia...</p>
            </div>
        </div>
    </section>
    <section id="reseñas">
        <h2>Reseñas</h2>
        <div class="content">
            <div>
                <h3>Reseña 1</h3>
                <p>Resumen de la reseña...</p>
            </div>
            <div>
                <h3>Reseña 2</h3>
                <p>Resumen de la reseña...</p>
            </div>
            <div>
                <h3>Reseña 3</h3>
                <p>Resumen de la reseña...</p>
            </div>
        </div>
    </section>
    <section id="articulos">
        <h2>Artículos</h2>
        <div class="content">
            <div>
                <h3>Artículo 1</h3>
                <p>Resumen del artículo...</p>
            </div>
            <div>
                <h3>Artículo 2</h3>
                <p>Resumen del artículo...</p>
            </div>
            <div>
                <h3>Artículo 3</h3>
                <p>Resumen del artículo...</p>
            </div>
        </div>
    </section>
    <section id="contacto">
        <h2>Contacto</h2>
        <div class="content">
            <div>
                <h3>Envíanos un mensaje</h3>
                <form>
                    <label for="name">Nombre:</label><br>
                    <input type="text" id="name" name="name"><br><br>
                    <label for="email">Correo electrónico:</label><br>
                    <input type="email" id="email" name="email"><br><br>
                    <label for="message">Mensaje:</label><br>
                    <textarea id="message" name="message" rows="4" cols="50"></textarea><br><br>
                    <input type="submit" value="Enviar">
                </form>
            </div>
        </div>
    </section>
    <footer class="footer">
        &copy; 2024 Página Editorial
    </footer>
</body>
</html>
