<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Academic homepage of Soumyajit Sarkar, PhD student in Mathematics at IIT Delhi.">
    <title>Soumyajit Sarkar | Mathematics</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: Georgia, "Times New Roman", serif;
            background: #fafafa;
            color: #252b36;
            line-height: 1.8;
        }

        a {
            color: #244c78;
            text-decoration: none;
        }

        a:hover {
            text-decoration: underline;
        }

        .container {
            max-width: 1050px;
            margin: auto;
            padding: 0 28px;
        }

        header {
            background: white;
            border-bottom: 1px solid #e7e9ed;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        nav {
            max-width: 1050px;
            margin: auto;
            padding: 17px 28px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 20px;
        }

        .logo {
            font-size: 21px;
            font-weight: bold;
            color: #183653;
        }

        .nav-links {
            display: flex;
            gap: 23px;
            flex-wrap: wrap;
            font-family: Arial, sans-serif;
            font-size: 13px;
        }

        .hero {
            padding: 90px 0 65px;
            background: #f1f4f8;
        }

        .hero-content {
            display: grid;
            grid-template-columns: 1fr 230px;
            align-items: center;
            gap: 55px;
        }

        .hero h1 {
            font-size: clamp(36px, 5vw, 51px);
            color: #173653;
            line-height: 1.2;
            margin-bottom: 12px;
        }

        .subtitle {
            font-family: Arial, sans-serif;
            font-size: 16px;
            color: #536477;
            margin-bottom: 22px;
        }

        .hero p {
            font-size: 17px;
            max-width: 650px;
        }

        .profile-placeholder {
            width: 210px;
            height: 245px;
            background: #dce4ed;
            border: 1px solid #cbd5df;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: #526579;
            font-family: Arial, sans-serif;
            font-size: 13px;
            padding: 15px;
        }

        .buttons {
            display: flex;
            gap: 12px;
            margin-top: 25px;
            flex-wrap: wrap;
        }

        .btn {
            padding: 9px 19px;
            border: 1px solid #244c78;
            border-radius: 4px;
            font-family: Arial, sans-serif;
            font-size: 13px;
        }

        .btn-primary {
            background: #244c78;
            color: white;
        }

        .btn-primary:hover {
            background: #173653;
            text-decoration: none;
        }

        section {
            padding: 55px 0;
            border-bottom: 1px solid #e9ebef;
        }

        h2 {
            font-size: 27px;
            color: #173653;
            margin-bottom: 22px;
            font-weight: normal;
        }

        h3 {
            color: #263f59;
            font-size: 18px;
            margin-bottom: 5px;
        }

        .interests {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 17px;
        }

        .tag {
            background: #edf2f7;
            border: 1px solid #dce4ed;
            color: #244c78;
            padding: 5px 13px;
            border-radius: 3px;
            font-family: Arial, sans-serif;
            font-size: 13px;
        }

        .item {
            margin-bottom: 24px;
            padding-left: 18px;
            border-left: 2px solid #cbd8e5;
        }

        .date {
            font-family: Arial, sans-serif;
            font-size: 13px;
            color: #718096;
        }

        .note {
            color: #687587;
            font-size: 15px;
            font-style: italic;
        }

        footer {
            text-align: center;
            padding: 28px 15px;
            color: #758092;
            font-family: Arial, sans-serif;
            font-size: 12px;
        }

        @media (max-width: 700px) {
            nav {
                flex-direction: column;
            }

            .nav-links {
                justify-content: center;
                gap: 13px;
            }

            .hero {
                padding: 55px 0;
            }

            .hero-content {
                grid-template-columns: 1fr;
                gap: 25px;
            }

            .profile-placeholder {
                width: 180px;
                height: 210px;
            }

            section {
                padding: 40px 0;
            }
        }
    </style>
</head>

<body>

<header>
    <nav>
        <a href="#" class="logo">Soumyajit Sarkar</a>

        <div class="nav-links">
            <a href="#about">About</a>
            <a href="#research">Research</a>
            <a href="#education">Education</a>
            <a href="#publications">Publications</a>
            <a href="#teaching">Teaching</a>
            <a href="#contact">Contact</a>
        </div>
    </nav>
</header>

<main>

    <!-- INTRODUCTION -->
    <div class="hero">
        <div class="container hero-content">

            <div>
                <h1>Soumyajit Sarkar</h1>

                <div class="subtitle">
                    PhD Student in Mathematics<br>
                    Department of Mathematics<br>
                    Indian Institute of Technology Delhi
                </div>

                <p>
                    Welcome to my academic homepage. I am a PhD student
                    in Mathematics at the Indian Institute of Technology
                    Delhi. My mathematical interests lie primarily in
                    Algebraic Geometry.
                </p>

                <div class="buttons">
                    <a href="#research" class="btn btn-primary">
                        Research Interests
                    </a>

                    <a href="#contact" class="btn">
                        Get in Touch
                    </a>
                </div>
            </div>

            <div class="profile-placeholder">
                Add your professional photograph here
            </div>

        </div>
    </div>


    <!-- ABOUT -->
    <section id="about">
        <div class="container">

            <h2>About Me</h2>

            <p>
                
<!-- ABOUT ME -->
<section id="about">
    <div class="container">

        <h2>About Me</h2>

        <p>
            Hi! My name is <strong>Soumyajit Sarkar</strong>, and I come
            from Kalyani, a city in West Bengal, India.
        </p>

        <p style="margin-top: 15px;">
            I completed my schooling at Kalyani University Experimental
            High School. Subsequently, I pursued my Bachelor's degree
            in Mathematics and Computing at the
            <strong>Institute of Mathematics and Applications,
            Bhubaneswar (2021–2024)</strong>. During my undergraduate
            studies, I worked on a project on
            <strong>Double Sequences</strong> under the supervision of
            <strong>Professor Pinakidhar Baliarsingh</strong>.
        </p>

        <p style="margin-top: 15px;">
            I went on to pursue my Master's degree in Mathematics at
            the <strong>Indian Institute of Technology Delhi
            (IIT Delhi)</strong>, graduating with the 2024–2026 batch.
            My Master's thesis was conducted under the supervision
            of <strong>Professor Ekata Saha</strong>, where I worked
            on topics related to <strong>Modular Forms</strong>.
        </p>

        <p style="margin-top: 15px;">
            Currently, I am a PhD student in Mathematics at
            <strong>IIT Delhi</strong>, working under the supervision
            of <strong>Professor Pinakinath Saha</strong>. My current
            research interests lie in <strong>Algebraic Geometry</strong>,
            and I look forward to exploring various problems and ideas
            in this fascinating area of mathematics.
        </p>

    </div>
</section>


<!-- BEYOND MATHEMATICS -->
<section id="beyond">
    <div class="container">

        <h2>Beyond Mathematics</h2>

        <p>
            Beyond mathematics, I enjoy an active and creative lifestyle.
            I play badminton, chess, and football, and I am passionate
            about running and going to the gym.
        </p>

        <p style="margin-top: 15px;">
            In my leisure time, I enjoy reading fiction, listening
            to music, and watching films. I am particularly passionate
            about <strong>Pink Floyd</strong> and their music.
            I also love drawing and painting, which provide me with
            a creative outlet beyond my mathematical pursuits.
        </p>

    </div>
</section>

            </p>

            <p style="margin-top: 15px;">
                I am interested in exploring problems in pure
                mathematics, particularly those arising in Number
                Theory and Algebra.
            </p>

        </div>
    </section>


    <!-- RESEARCH -->
    <section id="research">
        <div class="container">

            <h2>Research Interests</h2>

            <p>
                My primary areas of mathematical interest include:
            </p>

            <div class="interests">
                <span class="tag">Number Theory</span>
                <span class="tag">Modular Forms</span>
                <span class="tag">Analytic Number Theory</span>
                <span class="tag">Algebraic Number Theory</span>
                <span class="tag">Abstract Algebra</span>
                <span class="tag">Representation Theory</span>
            </div>

        </div>
    </section>


    <!-- EDUCATION -->
    <section id="education">
        <div class="container">

            <h2>Education</h2>

            <div class="item">
                <h3>PhD in Mathematics</h3>
                <div class="date">Indian Institute of Technology Delhi</div>
                <p>Currently pursuing.</p>
            </div>

            <div class="item">
                <h3>Master of Science in Mathematics</h3>
                <div class="date">Indian Institute of Technology Delhi</div>
            </div>

            <div class="item">
                <h3>Bachelor of Science</h3>
                <div class="date">
                    Institute of Mathematics and Applications, Bhubaneswar
                </div>
            </div>

        </div>
    </section>


    <!-- PUBLICATIONS -->
    <section id="publications">
        <div class="container">

            <h2>Publications & Preprints</h2>

            <p class="note">
                This section will be updated as my research work develops.
            </p>

        </div>
    </section>


    <!-- TEACHING -->
    <section id="teaching">
        <div class="container">

            <h2>Teaching</h2>

            <p class="note">
                Information about teaching experience and academic
                responsibilities will be added here.
            </p>

        </div>
    </section>


    <!-- CONTACT -->
    <section id="contact">
        <div class="container">

            <h2>Contact</h2>

            <p>
                Department of Mathematics<br>
                Indian Institute of Technology Delhi<br>
                Hauz Khas, New Delhi, India
            </p>

            <p style="margin-top: 15px;">
                Email:
                <a href="mailto:YOUR_EMAIL@iitd.ac.in">
                    YOUR_EMAIL@iitd.ac.in
                </a>
            </p>

            <p>
                <a href="https://github.com/soumyajit0909"
                   target="_blank" rel="noopener">
                    GitHub Profile
                </a>
            </p>

        </div>
    </section>

</main>


<footer>
    ©️ <span id="year"></span> Soumyajit Sarkar.
    All rights reserved.
</footer>

<script>
    document.getElementById("year").textContent =
        new Date().getFullYear();
</script>

</body>
</html>
