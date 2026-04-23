<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Mi Página Web</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #f4f6f9;
        }

        /* HEADER */
        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: #1e3a5f;
            color: white;
            padding: 20px;
        }

        .header img {
            width: 90px;
            height: 90px;
            border-radius: 10px;
            background-color: white;
        }

        .titulo {
            text-align: center;
        }

        .titulo h1 {
            margin: 0;
            font-size: 28px;
        }

        .titulo p {
            margin: 5px 0;
            font-size: 18px;
        }

        /* SEPARADOR */
        .separador {
            border-top: 4px solid #1e3a5f;
            margin: 0;
        }

        .actividad {
            text-align: center;
            font-size: 22px;
            font-weight: bold;
            padding: 10px;
            background-color: #e3eaf2;
            color: #1e3a5f;
        }

        /* LINKS */
        .links {
            text-align: center;
            margin-top: 60px;
        }

        .links a {
            display: block;
            margin: 15px;
            font-size: 18px;
            text-decoration: none;
            color: white;
            background-color: #2563eb;
            padding: 12px;
            width: 200px;
            margin-left: auto;
            margin-right: auto;
            border-radius: 8px;
            transition: 0.3s;
        }

        .links a:hover {
            background-color: #1e40af;
            transform: scale(1.05);
        }
    </style>
</head>

<body>

<!-- ENCABEZADO -->
<div class="header">
    <img src="imagenu.jfif">

    <div class="titulo">
        <h1>UNIVERSIDAD TECNOLOGICA DE LOS ANDES</h1>
        <p>Escuela Profesional</p>
        <p>de Ing. de Sistemas</p>
    </div>

    <img src="logocu.jfif">
</div>

<hr class="separador">

<div class="actividad">Actividad 4</div>
<div class="actividad">HECHO POR LUIS EDWIN FUENTES MARIN</div>

<hr class="separador">

<!-- ENLACES -->
<div class="links">
    <a href="https://luis-fuentes-marin.github.io/CUBO3D-1/" target="_blank">Ir al primer ejercicio</a>
    <a href="https://luis-fuentes-marin.github.io/CUBO-2/" target="_blank">Ir al segundo ejercicio</a>
    <a href="https://luis-fuentes-marin.github.io/CUBO-3/" target="_blank">Ir al tercer ejercicio</a>
</div>

</body>
</html>
