<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>

<body>

    <style>
        /* =========================
   VARIABLES
========================= */
        :root {
            --color-primary: hsl(212, 86%, 64%);
            --color-accent: hsl(75, 94%, 57%);
            --color-white: #ffffff;
            --color-gray-900: #141414;
            --color-gray-800: #1f1f1f;
            --color-gray-500: #5f5f5f;
            /****/
            --color-green: hsl(75, 94%, 57%);
            --color-yellow: #fdc21c;
            --color-grey-700: hsl(0, 0%, 20%);
            --color-cream: hsl(30, 38%, 92%);
            --color-rojo-oscuro: #c00000;
            --color-green-500: hsl(158, 36%, 37%);
        }

        /* =========================
   BASE
========================= */
        .page {
            font-family: "Montserrat", sans-serif;
            background-color: var(--color-cream);
            color: var(--color-gray-900);
            flex-direction: column;
            display: flex;
            min-height: 100vh;
            margin: 2rem;
            padding: 1.5rem;
            transition:
                background-color 0.3s,
                color 0.3s;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        ul {
            list-style: none;
        }

        /* =========================
   HERO (BLOCK)
========================= */

        .hero {
            /* text-align: center; */
            margin-top: 1rem;
        }

        .hero__tag {
            background-color: var(--color-accent);
            font-size: 0.875rem;
            font-weight: 600;
            padding: 0.25rem 0.75rem;
            border-radius: 0.5rem;
            width: fit-content;
        }

        .hero__title {
            font-size: clamp(1rem, 3vw, 2rem);
            font-weight: 700;
            white-space: nowrap;
            text-align: justify;
        }

        .hero__typing {
            display: inline-block;
            vertical-align: bottom;
            overflow: hidden;
            border-right: 2px solid currentColor;
            width: 0;
            max-width: max-content;
            animation:
                typing 4.5s steps(12) infinite,
                cursor 0.8s step-end infinite;
        }

        .hero__description {
            margin: 1.5rem 0;
            color: var(--color-gray-800);
        }

        .hero__social-list {
            display: flex;
            justify-content: left;
            gap: 1rem;
            flex-wrap: wrap;
            margin-top: 2rem;
        }

        .hero__social-link {
            border: 1px solid var(--color-gray-800);
            background-color: var(--color-gray-800);
            color: var(--color-white);
            padding: 0.5rem 1.5rem;
            border-radius: 2rem;
            transition:
                transform 0.3s,
                background 0.3s;
        }

        .hero__social-link:hover {
            background-color: var(--color-gray-500);
            color: var(--color-white);
            border-color: inherit;
            transform: scale(1.05);
        }

        /* =========================
   ANIMATIONS
========================= */

        @keyframes typing {

            0%,
            100% {
                width: 0;
            }

            45%,
            65% {
                width: 100%;
            }
        }

        @keyframes cursor {
            50% {
                border-color: transparent;
            }
        }
    </style>
    <!-- HERO -->
    <section id="about" class="hero">
        <h1 class="hero__title">
            Liliana Nataly
            <span class="hero__typing">Arcila Diaz</span>
        </h1>
        <p class="hero__description">
            Desarrolladora de Software con <strong>+3 años</strong> de experiencia,
            enfocada en calidad, mejora continua y soluciones tecnológicas.
            Docente en formación académica con interés en investigación científica.
        </p>
        <span class="hero__tag">Disponibilidad Inmediata</span>

        <ul class="hero__social-list">
            <li><a class="hero__social-link" href="#"><i class="fa-regular fa-envelope"></i> Email</a></li>
            <li><a class="hero__social-link" href="#"><i class="fa-brands fa-github"></i> GitHub</a></li>
            <li><a class="hero__social-link" href="#"><i class="fa-brands fa-linkedin-in"></i> LinkedIn</a>
            </li>
            <li><a class="hero__social-link" href="#"><i class="fa-regular fa-file-lines"></i> CV</a></li>
        </ul>

    </section>
</body>

</html><!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>

<body>

    <style>
        /* =========================
   VARIABLES
========================= */
        :root {
            --color-primary: hsl(212, 86%, 64%);
            --color-accent: hsl(75, 94%, 57%);
            --color-white: #ffffff;
            --color-gray-900: #141414;
            --color-gray-800: #1f1f1f;
            --color-gray-500: #5f5f5f;
            /****/
            --color-green: hsl(75, 94%, 57%);
            --color-yellow: #fdc21c;
            --color-grey-700: hsl(0, 0%, 20%);
            --color-cream: hsl(30, 38%, 92%);
            --color-rojo-oscuro: #c00000;
            --color-green-500: hsl(158, 36%, 37%);
        }

        /* =========================
   BASE
========================= */
        .page {
            font-family: "Montserrat", sans-serif;
            background-color: var(--color-cream);
            color: var(--color-gray-900);
            flex-direction: column;
            display: flex;
            min-height: 100vh;
            margin: 2rem;
            padding: 1.5rem;
            transition:
                background-color 0.3s,
                color 0.3s;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        ul {
            list-style: none;
        }

        /* =========================
   HERO (BLOCK)
========================= */

        .hero {
            /* text-align: center; */
            margin-top: 1rem;
        }

        .hero__tag {
            background-color: var(--color-accent);
            font-size: 0.875rem;
            font-weight: 600;
            padding: 0.25rem 0.75rem;
            border-radius: 0.5rem;
            width: fit-content;
        }

        .hero__title {
            font-size: clamp(1rem, 3vw, 2rem);
            font-weight: 700;
            white-space: nowrap;
            text-align: justify;
        }

        .hero__typing {
            display: inline-block;
            vertical-align: bottom;
            overflow: hidden;
            border-right: 2px solid currentColor;
            width: 0;
            max-width: max-content;
            animation:
                typing 4.5s steps(12) infinite,
                cursor 0.8s step-end infinite;
        }

        .hero__description {
            margin: 1.5rem 0;
            color: var(--color-gray-800);
        }

        .hero__social-list {
            display: flex;
            justify-content: left;
            gap: 1rem;
            flex-wrap: wrap;
            margin-top: 2rem;
        }

        .hero__social-link {
            border: 1px solid var(--color-gray-800);
            background-color: var(--color-gray-800);
            color: var(--color-white);
            padding: 0.5rem 1.5rem;
            border-radius: 2rem;
            transition:
                transform 0.3s,
                background 0.3s;
        }

        .hero__social-link:hover {
            background-color: var(--color-gray-500);
            color: var(--color-white);
            border-color: inherit;
            transform: scale(1.05);
        }

        /* =========================
   ANIMATIONS
========================= */

        @keyframes typing {

            0%,
            100% {
                width: 0;
            }

            45%,
            65% {
                width: 100%;
            }
        }

        @keyframes cursor {
            50% {
                border-color: transparent;
            }
        }
    </style>
    <!-- HERO -->
    <section id="about" class="hero">
        <h1 class="hero__title">
            Liliana Nataly
            <span class="hero__typing">Arcila Diaz</span>
        </h1>
        <p class="hero__description">
            Desarrolladora de Software con <strong>+3 años</strong> de experiencia,
            enfocada en calidad, mejora continua y soluciones tecnológicas.
            Docente en formación académica con interés en investigación científica.
        </p>
        <span class="hero__tag">Disponibilidad Inmediata</span>

        <ul class="hero__social-list">
            <li><a class="hero__social-link" href="#"><i class="fa-regular fa-envelope"></i> Email</a></li>
            <li><a class="hero__social-link" href="#"><i class="fa-brands fa-github"></i> GitHub</a></li>
            <li><a class="hero__social-link" href="#"><i class="fa-brands fa-linkedin-in"></i> LinkedIn</a>
            </li>
            <li><a class="hero__social-link" href="#"><i class="fa-regular fa-file-lines"></i> CV</a></li>
        </ul>

    </section>
</body>

</html>
